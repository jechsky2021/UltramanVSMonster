<!-- - 八分光轮（UltraSlash）：40点伤害，冷却3秒
- 光线（Beam）：25点伤害，冷却1秒
- 拳击（Punch）：20点伤害，冷却0.5秒
- 头标（HeadBlade）：15点伤害，冷却2秒 -->


<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted, watch } from 'vue';

// 横屏检测
const isLandscape = ref(window.innerWidth > window.innerHeight);
// 优先使用userAgent检测，确保手机设备无论横竖屏都能被正确识别
const isMobile = ref(/Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent));

// 打印检测结果，便于调试
// console.log('Is Mobile:', isMobile.value);
// console.log('Is Landscape:', isLandscape.value);
// console.log('Window width:', window.innerWidth);
// console.log('Window height:', window.innerHeight);
// console.log('User Agent:', navigator.userAgent);

// 检测屏幕方向变化
function checkOrientation() {
  isLandscape.value = window.innerWidth > window.innerHeight;
  // 保持手机设备检测不变，只更新屏幕方向
  
  // 打印检测结果，便于调试
  // console.log('Orientation changed - Is Mobile:', isMobile.value);
  // console.log('Orientation changed - Is Landscape:', isLandscape.value);
  // console.log('Orientation changed - Window width:', window.innerWidth);
  // console.log('Orientation changed - Window height:', window.innerHeight);
}

// 监听屏幕尺寸变化
window.addEventListener('resize', checkOrientation);

// 组件卸载时移除监听器
onUnmounted(() => {
  window.removeEventListener('resize', checkOrientation);
});

// 游戏状态
const gameState = ref('ready'); // ready, playing, gameOver, victory, roundVictory
const score = ref(0);
const highScore = ref(0);
const monstersDefeated = ref(0);
const victoryThreshold = 2;

// 奥特曼状态
const ultraman = ref({
  x: 800, // 默认在右边
  y: 300,
  width: 150,
  height: 200,
  health: 200,
  speed: 5,
  skills: {
    HeadBlade: { cooldown: 0, maxCooldown: 2000 },//头标
    Beam: { cooldown: 0, maxCooldown: 1000 },//光线
    Punch: { cooldown: 0, maxCooldown: 500 },//拳击
    UltraSlash: { cooldown: 0, maxCooldown: 3000 }//八分光轮
  }
});

// 怪兽状态
const monster = ref({
  x: 100, // 默认在左边
  y: 300,
  width: 150,
  height: 200,
  health: 200,
  speed: 2,
  verticalSpeed: 1,
  skills: {
    AtomicExhalation: { cooldown: 0, maxCooldown: 2000 }////原子吐息
  }
});

// 技能和子弹
const bullets = ref<any[]>([]);
const monsterBullets = ref<any[]>([]);
const skills = ref<any[]>([]);

// 游戏循环
let gameLoop: number;
let lastTime = 0;

// 键盘控制
const keys = ref({
  ArrowLeft: false,
  ArrowRight: false,
  ArrowUp: false,
  ArrowDown: false,
  Space: false,
  KeyQ: false,
  KeyW: false,
  KeyE: false
});

// 虚拟摇杆控制
const joystickActive = ref(false);
const joystickPosition = ref({ x: 0, y: 0 });
const joystickStyle = computed(() => {
  return {
    transform: `translate(${joystickPosition.value.x}px, ${joystickPosition.value.y}px)`
  };
});

// 摇杆事件处理
function handleJoystickStart(e: TouchEvent | MouseEvent) {
  e.preventDefault();
  joystickActive.value = true;
}

function handleJoystickMove(e: TouchEvent | MouseEvent) {
  if (!joystickActive.value) return;
  e.preventDefault();
  
  const joystickContainer = document.querySelector('.joystick-container');
  if (!joystickContainer) return;
  
  const rect = joystickContainer.getBoundingClientRect();
  const centerX = rect.left + rect.width / 2;
  const centerY = rect.top + rect.height / 2;
  
  let clientX, clientY;
  if (e instanceof TouchEvent) {
    clientX = e.touches[0].clientX;
    clientY = e.touches[0].clientY;
  } else {
    clientX = e.clientX;
    clientY = e.clientY;
  }
  
  let deltaX = clientX - centerX;
  let deltaY = clientY - centerY;
  
  // 限制摇杆移动范围
  const maxDistance = 40;
  const distance = Math.sqrt(deltaX * deltaX + deltaY * deltaY);
  
  if (distance > maxDistance) {
    const angle = Math.atan2(deltaY, deltaX);
    deltaX = Math.cos(angle) * maxDistance;
    deltaY = Math.sin(angle) * maxDistance;
  }
  
  joystickPosition.value = { x: deltaX, y: deltaY };
  
  // 更新键盘状态以保持兼容性
  keys.value.ArrowLeft = deltaX < -10;
  keys.value.ArrowRight = deltaX > 10;
  keys.value.ArrowUp = deltaY < -10;
  keys.value.ArrowDown = deltaY > 10;
}

function handleJoystickEnd() {
  joystickActive.value = false;
  joystickPosition.value = { x: 0, y: 0 };
  
  // 重置键盘状态
  keys.value.ArrowLeft = false;
  keys.value.ArrowRight = false;
  keys.value.ArrowUp = false;
  keys.value.ArrowDown = false;
}

// 技能释放控制
const activeSkill = ref('');
const skillDirection = ref({ x: 0, y: 0 });
const skillRangeVisible = ref(false);

// 技能释放处理
function fireSkill(skillType: string) {
  if (gameState.value !== 'playing') return;
  
  const skill = ultraman.value.skills[skillType as keyof typeof ultraman.value.skills];
  if (!skill || skill.cooldown > 0) return;
  
  // 激活技能
  activeSkill.value = skillType;
  skillRangeVisible.value = true;
  skillDirection.value = { x: 0, y: 0 };
}

function onSkillMove(e: TouchEvent | MouseEvent) {
  if (!activeSkill.value) return;
  e.preventDefault();
  
  const skillBtn = e.currentTarget as HTMLElement;
  const rect = skillBtn.getBoundingClientRect();
  const centerX = rect.left + rect.width / 2;
  const centerY = rect.top + rect.height / 2;
  
  let clientX, clientY;
  if (e instanceof TouchEvent) {
    clientX = e.touches[0].clientX;
    clientY = e.touches[0].clientY;
  } else {
    clientX = e.clientX;
    clientY = e.clientY;
  }
  
  skillDirection.value = { x: clientX - centerX, y: clientY - centerY };
}

function onSkillEnd(skillType: string) {
  if (!activeSkill.value) return;
  
  // 释放技能
  const skill = ultraman.value.skills[skillType as keyof typeof ultraman.value.skills];
  if (!skill || skill.cooldown > 0) {
    // 重置技能状态
    activeSkill.value = '';
    skillRangeVisible.value = false;
    skillDirection.value = { x: 0, y: 0 };
    return;
  }
  
  // 计算技能方向
  const distance = Math.sqrt(skillDirection.value.x * skillDirection.value.x + skillDirection.value.y * skillDirection.value.y);
  let directionX = 0;
  let directionY = 0;
  
  if (distance > 10) {
    directionX = skillDirection.value.x / distance;
    directionY = skillDirection.value.y / distance;
  } else {
    // 默认方向（向右）
    directionX = 1;
    directionY = 0;
  }
  
  // 重置技能冷却
  skill.cooldown = skill.maxCooldown;
  
  // 释放技能
  switch (skillType) {
    case 'Beam':
      skills.value.push({
        type: 'Beam',
        x: ultraman.value.x - 40,
        y: ultraman.value.y + ultraman.value.height / 2 - 10,
        speed: 10,
        damage: 25,
        directionX: directionX > 0 ? -1 : directionX, // 确保技能向左释放
        directionY: directionY
      });
      break;
    case 'Punch':
      // 检查是否靠近怪兽
      // 计算水平距离（奥特曼左侧到怪兽右侧的距离）
      const dx = Math.abs(ultraman.value.x - (monster.value.x + 150)); // 使用实际宽度150px
      // 计算垂直距离
      const dy = Math.abs((monster.value.y + 100) - (ultraman.value.y + 100)); // 近似中心位置
      // 计算实际距离
      const punchDistance = Math.sqrt(dx * dx + dy * dy);
      
      // 添加调试信息
      console.log('Punch distance:', punchDistance);
      console.log('Ultraman position:', ultraman.value.x, ultraman.value.y);
      console.log('Monster position:', monster.value.x, monster.value.y);
      console.log('Punch skill triggered!');
      
      if (punchDistance < 80) { // 增加判定距离
        console.log('Punch hit!');
        monster.value.health -= 20;
        console.log('Monster health:', monster.value.health);
        // 添加拳击效果
        // 计算奥特曼和怪兽之间的中点位置
        const midX = (ultraman.value.x + (monster.value.x + monster.value.width / 2)) / 2;
        const midY = (ultraman.value.y + ultraman.value.height / 2 + monster.value.y + monster.value.height / 2) / 2;
        skills.value.push({
          type: 'Punch',
          x: midX - 15, // 调整位置使蓝光居中
          y: midY - 15,
          speed: 0,
          damage: 0,
          directionX: 0,
          directionY: 0
        });
      } else {
        console.log('Punch missed, too far!');
      }
      break;
    case 'UltraSlash':
      skills.value.push({
        type: 'UltraSlash',
        x: ultraman.value.x - 40,
        y: ultraman.value.y + ultraman.value.height / 2 - 20,
        speed: 8,
        damage: 40,
        directionX: directionX > 0 ? -1 : directionX, // 确保技能向左释放
        directionY: directionY,
        rotation: 0
      });
      break;
    case 'HeadBlade':
      skills.value.push({
        type: 'HeadBlade',
        x: ultraman.value.x - 30,
        y: ultraman.value.y + ultraman.value.height / 2 - 5,
        speed: 12,
        damage: 15,
        directionX: directionX > 0 ? -1 : directionX, // 确保技能向左释放
        directionY: directionY
      });
      break;
  }
  
  // 重置技能状态
  activeSkill.value = '';
  skillRangeVisible.value = false;
  skillDirection.value = { x: 0, y: 0 };
}

// 初始化游戏
function initGame() {
  // 获取游戏区域宽度和高度
  const gameAreaWidth = Math.min(window.innerWidth || 800, 1000); // 限制最大宽度为1000px
  const gameAreaHeight = window.innerHeight || 600;
  
  // 计算垂直居中位置
  const ultramanY = (gameAreaHeight - 120) / 2;
  const monsterY = (gameAreaHeight - 120) / 2;
  
  ultraman.value = {
    x: gameAreaWidth - 200, // 初始位置在屏幕右侧
    y: ultramanY,
    width: 80,
    height: 120,
    health: 200,
    speed: 5,
    skills: {
      HeadBlade: { cooldown: 0, maxCooldown: 2000 },
      Beam: { cooldown: 0, maxCooldown: 1000 },
      Punch: { cooldown: 0, maxCooldown: 500 },
      UltraSlash: { cooldown: 0, maxCooldown: 3000 }
    }
  };
  
  monster.value = {
    x: 50, // 初始位置在屏幕左侧
    y: monsterY,
    width: 100,
    height: 120,
    health: 200,
    speed: 2, // 初始向右移动
    verticalSpeed: 1, // 初始垂直速度
    skills: {
      AtomicExhalation: { cooldown: 0, maxCooldown: 2000 }
    }
  };
  
  bullets.value = [];
  monsterBullets.value = [];
  skills.value = [];
  score.value = 0;
  monstersDefeated.value = 0;
  gameState.value = 'playing';
}

// 开始游戏
function startGame() {
  initGame();
  lastTime = performance.now();
  gameLoop = requestAnimationFrame(gameUpdate);
}

// 开始下一局
function startNextRound() {
  // 获取游戏区域宽度和高度
  const gameAreaWidth = Math.min(window.innerWidth || 800, 1000); // 限制最大宽度为1000px
  const gameAreaHeight = window.innerHeight || 600;
  
  // 计算垂直居中位置
  const monsterY = (gameAreaHeight - 120) / 2;
  
  // 重置奥特曼技能冷却
  Object.values(ultraman.value.skills).forEach(skill => {
    skill.cooldown = 0;
  });
  
  // 重置技能和子弹数组
  skills.value = [];
  bullets.value = [];
  monsterBullets.value = [];
  
  // 生成新怪兽
  monster.value = {
    x: -150, // 从屏幕左侧外进入
    y: monsterY,
    width: 100,
    height: 120,
    health: 200 + score.value * 0.1,
    speed: Math.abs(2 + score.value * 0.01), // 确保向右移动
    verticalSpeed: 1, // 初始垂直速度
    skills: {
      AtomicExhalation: { cooldown: 0, maxCooldown: 2000 }
    }
  };
  gameState.value = 'playing';
}

// 游戏更新
function gameUpdate(timestamp: number) {
  const deltaTime = timestamp - lastTime;
  lastTime = timestamp;
  
  if (gameState.value === 'playing') {
    // 更新奥特曼位置
    updateUltraman(deltaTime);
    
    // 更新怪兽位置
    updateMonster(deltaTime);
    
    // 更新子弹
    updateBullets();
    
    // 更新技能
    updateSkills();
    
    // 检查碰撞
    checkCollisions();
    
    // 检查游戏结束
    checkGameOver();
  }
  
  gameLoop = requestAnimationFrame(gameUpdate);
}

// 更新奥特曼位置
function updateUltraman(deltaTime: number) {
  const gameAreaWidth = Math.min(window.innerWidth || 800, 1000); // 限制最大宽度为1000px
  const gameAreaHeight = window.innerHeight || 600;
  
  // 奥特曼可以在整个画面自由活动
  if (keys.value.ArrowLeft && ultraman.value.x > 0) {
    ultraman.value.x -= ultraman.value.speed;
  }
  if (keys.value.ArrowRight && ultraman.value.x < gameAreaWidth - ultraman.value.width) {
    ultraman.value.x += ultraman.value.speed;
  }
  if (keys.value.ArrowUp && ultraman.value.y > 0) {
    ultraman.value.y -= ultraman.value.speed;
  }
  if (keys.value.ArrowDown && ultraman.value.y < gameAreaHeight - ultraman.value.height) {
    ultraman.value.y += ultraman.value.speed;
  }
  
  // 更新技能冷却
  Object.values(ultraman.value.skills).forEach(skill => {
    if (skill.cooldown > 0) {
      skill.cooldown -= deltaTime;
    }
  });
  
  // 处理技能释放
  if (keys.value.KeyQ && ultraman.value.skills.Beam.cooldown <= 0) {
    // 直接释放技能
    const skill = ultraman.value.skills.Beam;
    skill.cooldown = skill.maxCooldown;
    
    skills.value.push({
      type: 'Beam',
      x: ultraman.value.x - 40,
      y: ultraman.value.y + ultraman.value.height / 2 - 10,
      speed: 10,
      damage: 25,
      directionX: -1, // 确保技能向左释放
      directionY: 0
    });
  }
  if (keys.value.KeyW && ultraman.value.skills.Punch.cooldown <= 0) {
    // 直接释放技能
    const skill = ultraman.value.skills.Punch;
    skill.cooldown = skill.maxCooldown;
    
    // 检查是否靠近怪兽
    const dx = Math.abs(ultraman.value.x - (monster.value.x + 150)); // 使用实际宽度150px
    const dy = Math.abs((monster.value.y + 100) - (ultraman.value.y + 100)); // 近似中心位置
    const punchDistance = Math.sqrt(dx * dx + dy * dy);
    
    // 添加调试信息
    console.log('Keyboard Punch distance:', punchDistance);
    console.log('Keyboard Punch skill triggered!');
    
    if (punchDistance < 80) {
      console.log('Keyboard Punch hit!');
      monster.value.health -= 20;
      console.log('Monster health:', monster.value.health);
      // 计算奥特曼和怪兽之间的中点位置
      const midX = (ultraman.value.x + (monster.value.x + 150)) / 2; // 使用实际宽度150px
      const midY = (ultraman.value.y + 100 + monster.value.y + 100) / 2; // 近似中心位置
      // 添加拳击效果
      skills.value.push({
        type: 'Punch',
        x: midX - 15, // 调整位置使蓝光居中
        y: midY - 15,
        speed: 0,
        damage: 0,
        directionX: 0,
        directionY: 0
      });
    } else {
      console.log('Keyboard Punch missed, too far!');
    }
  }
  if (keys.value.KeyE && ultraman.value.skills.UltraSlash.cooldown <= 0) {
    // 直接释放技能
    const skill = ultraman.value.skills.UltraSlash;
    skill.cooldown = skill.maxCooldown;
    
    skills.value.push({
      type: 'UltraSlash',
      x: ultraman.value.x - 40,
      y: ultraman.value.y + ultraman.value.height / 2 - 20,
      speed: 8,
      damage: 40,
      directionX: -1, // 确保技能向左释放
      directionY: 0,
      rotation: 0
    });
  }
  if (keys.value.Space && ultraman.value.skills.HeadBlade.cooldown <= 0) {
    // 直接释放技能
    const skill = ultraman.value.skills.HeadBlade;
    skill.cooldown = skill.maxCooldown;
    
    skills.value.push({
      type: 'HeadBlade',
      x: ultraman.value.x - 30,
      y: ultraman.value.y + ultraman.value.height / 2 - 5,
      speed: 12,
      damage: 15,
      directionX: -1, // 确保技能向左释放
      directionY: 0
    });
  }
}

// 更新怪兽位置
function updateMonster(deltaTime: number) {
  // 获取游戏区域宽度和高度
  const gameAreaWidth = Math.min(window.innerWidth || 800, 1000); // 限制最大宽度为1000px
  const gameAreaHeight = window.innerHeight || 600;
  
  // 怪兽移动区域逻辑：默认屏幕，如果奥特曼进入了怪兽移动区域，怪兽最多只能移动到奥特曼位置
  const defaultMonsterMaxX = gameAreaWidth; // 默认最大移动到屏幕宽度的位置
  
  // 检查奥特曼是否在怪兽的移动区域内
  const ultramanInMonsterArea = ultraman.value.x < defaultMonsterMaxX;
  
  // 计算怪兽的实际最大移动位置
  const monsterMaxX = ultramanInMonsterArea 
    ? ultraman.value.x // 如果奥特曼在怪兽区域内，使用奥特曼的位置作为边界
    : defaultMonsterMaxX; // 否则使用默认的60%宽度
  
  if (monster.value.x <= 0) {
    monster.value.speed = Math.abs(monster.value.speed); // 确保向右移动
  } else if (monster.value.x >= monsterMaxX - monster.value.width) {
    monster.value.speed = -Math.abs(monster.value.speed); // 确保向左移动
  }
  monster.value.x += monster.value.speed;
  
  // 怪兽上下移动逻辑
  if (!monster.value.verticalSpeed) {
    monster.value.verticalSpeed = 1; // 初始垂直速度
  }
  
  // 上下边界检测
  if (monster.value.y <= 50) {
    monster.value.verticalSpeed = Math.abs(monster.value.verticalSpeed); // 确保向下移动
  } else if (monster.value.y >= gameAreaHeight - monster.value.height - 50) {
    monster.value.verticalSpeed = -Math.abs(monster.value.verticalSpeed); // 确保向上移动
  }
  monster.value.y += monster.value.verticalSpeed;
  
  // 更新技能冷却
  Object.values(monster.value.skills).forEach(skill => {
    if (skill.cooldown > 0) {
      skill.cooldown -= deltaTime;
    }
  });
  
  // 怪兽释放技能
  if (monster.value.skills.AtomicExhalation.cooldown <= 0) {
    monsterFireSkill('AtomicExhalation');
  }
}

// 更新子弹
function updateBullets() {
  // 更新奥特曼子弹
  bullets.value = bullets.value.filter(bullet => {
    bullet.x += bullet.speed;
    return bullet.x < 800;
  });
  
  // 更新怪兽子弹
  monsterBullets.value = monsterBullets.value.filter(bullet => {
    bullet.x -= bullet.speed;
    return bullet.x > 0;
  });
}

// 更新技能
function updateSkills() {
  skills.value = skills.value.filter(skill => {
    if (skill.type === 'Beam' || skill.type === 'UltraSlash' || skill.type === 'HeadBlade' || skill.type === 'AtomicExhalation') {
      skill.x += (skill.directionX || 1) * (skill.speed || 8);
      skill.y += (skill.directionY || 0) * (skill.speed || 8);
      
      // 旋转八分光轮
      if (skill.type === 'UltraSlash') {
        skill.rotation = (skill.rotation || 0) + 0.2;
      }
      
      return skill.x < 1000 && skill.x > -100 && skill.y < 600 && skill.y > -100;
    }
    return true;
  });
}

// 检查碰撞
function checkCollisions() {
  // 奥特曼子弹击中怪兽
  bullets.value.forEach((bullet, index) => {
    if (
      bullet.x + bullet.width > monster.value.x &&
      bullet.x < monster.value.x + monster.value.width &&
      bullet.y + bullet.height > monster.value.y &&
      bullet.y < monster.value.y + monster.value.height
    ) {
      monster.value.health -= 15;
      bullets.value.splice(index, 1);
      score.value += 10;
    }
  });
  
  // 怪兽子弹击中奥特曼
  monsterBullets.value.forEach((bullet, index) => {
    if (
      bullet.x + bullet.width > ultraman.value.x &&
      bullet.x < ultraman.value.x + ultraman.value.width &&
      bullet.y + bullet.height > ultraman.value.y &&
      bullet.y < ultraman.value.y + ultraman.value.height
    ) {
      ultraman.value.health -= 15;
      monsterBullets.value.splice(index, 1);
    }
  });
  
  // 技能击中
  skills.value.forEach((skill, index) => {
    if ((skill.type === 'Beam' || skill.type === 'UltraSlash' || skill.type === 'HeadBlade') && skill.damage) {
      if (
        skill.x + (skill.width || 40) > monster.value.x &&
        skill.x < monster.value.x + monster.value.width &&
        skill.y + (skill.height || 20) > monster.value.y &&
        skill.y < monster.value.y + monster.value.height
      ) {
        monster.value.health -= skill.damage;
        skills.value.splice(index, 1);
        score.value += 20;
      }
    } else if (skill.type === 'AtomicExhalation') {
      if (
        skill.x + (skill.width || 80) > ultraman.value.x &&
        skill.x < ultraman.value.x + ultraman.value.width &&
        skill.y + (skill.height || 30) > ultraman.value.y &&
        skill.y < ultraman.value.y + ultraman.value.height
      ) {
        ultraman.value.health -= 15;
        skills.value.splice(index, 1);
      }
    }
  });
}

// 检查游戏结束
function checkGameOver() {
  if (monster.value.health <= 0) {
    monstersDefeated.value++;
    if (monstersDefeated.value >= victoryThreshold) {
      gameState.value = 'victory';
      if (score.value > highScore.value) {
        highScore.value = score.value;
      }
    } else {
      // 显示回合胜利信息
      gameState.value = 'roundVictory';
      score.value += 50;
    }
  } else if (ultraman.value.health <= 0) {
    gameState.value = 'gameOver';
    if (score.value > highScore.value) {
      highScore.value = score.value;
    }
  }
}



// 怪兽释放技能
function monsterFireSkill(type: string) {
  if (monster.value.skills[type as keyof typeof monster.value.skills].cooldown <= 0) {
    monster.value.skills[type as keyof typeof monster.value.skills].cooldown = 
      monster.value.skills[type as keyof typeof monster.value.skills].maxCooldown;
    
    if (type === 'AtomicExhalation') {
      skills.value.push({
        type,
        owner: 'monster',
        x: monster.value.x + monster.value.width,
        y: monster.value.y + monster.value.height / 2 - 15,
        width: 80,
        height: 30,
        damage: 25,
        directionX: 1, // 向右喷射
        directionY: 0
      });
    }
  }
}

// 键盘事件处理
function handleKeyDown(e: KeyboardEvent) {
  if (keys.value.hasOwnProperty(e.code)) {
    keys.value[e.code as keyof typeof keys.value] = true;
  }
}

function handleKeyUp(e: KeyboardEvent) {
  if (keys.value.hasOwnProperty(e.code)) {
    keys.value[e.code as keyof typeof keys.value] = false;
  }
}

// 生命周期
onMounted(() => {
  window.addEventListener('keydown', handleKeyDown);
  window.addEventListener('keyup', handleKeyUp);
  gameLoop = requestAnimationFrame(gameUpdate);
});

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown);
  window.removeEventListener('keyup', handleKeyUp);
  cancelAnimationFrame(gameLoop);
});
</script>

<template>
  <div class="game-container">
    <!-- 游戏状态 -->
    <div class="game-status">
      <div class="score">得分: {{ score }}</div>
      <div class="high-score">最高分: {{ highScore }}</div>
    </div>
    
    <!-- 健康条 -->
    <div class="health-bars">
      <div class="ultraman-health">
        <div class="health-label">奥特曼</div>
        <div class="health-bar">
          <div class="health-fill" :style="{ width: (ultraman.health / 2) + '%' }"></div>
        </div>
      </div>
      <div class="monster-health">
        <div class="health-label">怪兽</div>
        <div class="health-bar">
          <div class="health-fill monster" :style="{ width: (monster.health / 2) + '%' }"></div>
        </div>
      </div>
    </div>
    
    <!-- 游戏区域 -->
    <div class="game-area">
      <!-- 奥特曼 -->
      <div 
        class="ultraman" 
        :style="{ left: ultraman.x + 'px', top: ultraman.y + 'px' }"
      >
        <img src="./images/ultraman.png" alt="奥特曼" style="width: 100%; height: 100%; object-fit: contain;" />
      </div>
      
      <!-- 怪兽 -->
      <div 
        class="monster" 
        :style="{ left: monster.x + 'px', top: monster.y + 'px' }"
      >
        <img src="./images/monster.png" alt="怪兽" style="width: 100%; height: 100%; object-fit: contain;" />
      </div>
      
      <!-- 子弹 -->
      <div 
        v-for="(bullet, index) in bullets" 
        :key="index" 
        class="bullet" 
        :style="{
          left: bullet.x + 'px',
          top: bullet.y + 'px'
        }"
      ></div>
      
      <!-- 怪兽子弹 -->
      <div 
        v-for="(bullet, index) in monsterBullets" 
        :key="index" 
        class="monster-bullet" 
        :style="{
          left: bullet.x + 'px',
          top: bullet.y + 'px'
        }"
      ></div>
      
      <!-- 技能 -->
      <div 
        v-for="(skill, index) in skills" 
        :key="index"
        class="skill"
        :class="skill.type"
        :style="{
          left: skill.x + 'px',
          top: skill.y + 'px',
          transform: skill.rotation ? `rotate(${skill.rotation}rad)` : 'none'
        }"
      >
        <!-- 技能光效 -->
        <div v-if="skill.type === 'Beam'" class="skill-effect beam-effect"></div>
        <div v-else-if="skill.type === 'UltraSlash'" class="skill-effect slash-effect"></div>
        <div v-else-if="skill.type === 'HeadBlade'" class="skill-effect headblade-effect"></div>
        <div v-else-if="skill.type === 'AtomicExhalation'" class="skill-effect atomic-effect"></div>
        <div v-else-if="skill.type === 'Punch'" class="skill-effect punch-effect"></div>
      </div>
    </div>
    
    <!-- 游戏开始/结束界面 -->
    <div v-if="gameState === 'ready'" class="game-overlay">
      <div class="overlay-content">
        <h1>Ultraman vs Monster</h1>
        <p>Use arrow keys to move, Q-Beam, W-Punch, E-UltraSlash, Space-HeadBlade</p>
        <p>On mobile: Use on-screen controls</p>
        <button @click="startGame">Start Game</button>
      </div>
    </div>
    
    <div v-if="gameState === 'gameOver'" class="game-overlay">
      <div class="overlay-content">
        <h1>怪兽胜利</h1>
        <p>奥特曼被击败了</p>
        <p>最终得分: {{ score }}</p>
        <p>最高分: {{ highScore }}</p>
        <button @click="startGame">重新开始</button>
      </div>
    </div>
    
    <div v-if="gameState === 'roundVictory'" class="game-overlay">
      <div class="overlay-content">
        <h1>奥特曼胜利</h1>
        <p>击败了第 {{ monstersDefeated }} 只怪兽</p>
        <p>得分: {{ score }}</p>
        <p>准备迎战下一只怪兽...</p>
        <button @click="startNextRound">开始下一局</button>
      </div>
    </div>
    
    <div v-if="gameState === 'victory'" class="game-overlay">
      <div class="overlay-content">
        <h1>胜利</h1>
        <p>恭喜你击败了所有怪兽</p>
        <p>最终得分: {{ score }}</p>
        <p>最高分: {{ highScore }}</p>
        <button @click="startGame">重新开始</button>
      </div>
    </div>
    
    <!-- 技能冷却提示 -->
    <div class="skill-cooldowns">m 
      <div class="cooldown-item">
        <span>Q: Beam</span>
        <div class="cooldown-bar">
          <div 
            class="cooldown-fill" 
            :style="{ width: (ultraman.skills.Beam.cooldown / ultraman.skills.Beam.maxCooldown) * 100 + '%' }"
          ></div>
        </div>
      </div>
      <div class="cooldown-item">
        <span>W: Punch</span>
        <div class="cooldown-bar">
          <div 
            class="cooldown-fill" 
            :style="{ width: (ultraman.skills.Punch.cooldown / ultraman.skills.Punch.maxCooldown) * 100 + '%' }"
          ></div>
        </div>
      </div>
      <div class="cooldown-item">
        <span>E: UltraSlash</span>
        <div class="cooldown-bar">
          <div 
            class="cooldown-fill" 
            :style="{ width: (ultraman.skills.UltraSlash.cooldown / ultraman.skills.UltraSlash.maxCooldown) * 100 + '%' }"
          ></div>
        </div>
      </div>
      <div class="cooldown-item">
        <span>Space: HeadBlade</span>
        <div class="cooldown-bar">
          <div 
            class="cooldown-fill" 
            :style="{ width: (ultraman.skills.HeadBlade.cooldown / ultraman.skills.HeadBlade.maxCooldown) * 100 + '%' }"
          ></div>
        </div>
      </div>
    </div>
    
    <!-- 手机端虚拟控制 -->
    <div class="mobile-controls">
      <!-- 技能控制 -->
      <div class="skill-controls">
        <div class="skill-btn-container">
          <button 
            class="control-btn skill-btn beam" 
            @touchstart="fireSkill('Beam')" 
            @touchmove="onSkillMove" 
            @touchend="onSkillEnd('Beam')"
            @mousedown="fireSkill('Beam')" 
            @mousemove="onSkillMove" 
            @mouseup="onSkillEnd('Beam')"
          >B</button>
          <div v-if="activeSkill === 'Beam'" class="skill-range-indicator beam-range"></div>
        </div>
        <div class="skill-btn-container">
          <button 
            class="control-btn skill-btn punch" 
            @touchstart="fireSkill('Punch')" 
            @touchmove="onSkillMove" 
            @touchend="onSkillEnd('Punch')"
            @mousedown="fireSkill('Punch')" 
            @mousemove="onSkillMove" 
            @mouseup="onSkillEnd('Punch')"
          >P</button>
          <div v-if="activeSkill === 'Punch'" class="skill-range-indicator punch-range"></div>
        </div>
        <div class="skill-btn-container">
          <button 
            class="control-btn skill-btn slash" 
            @touchstart="fireSkill('UltraSlash')" 
            @touchmove="onSkillMove" 
            @touchend="onSkillEnd('UltraSlash')"
            @mousedown="fireSkill('UltraSlash')" 
            @mousemove="onSkillMove" 
            @mouseup="onSkillEnd('UltraSlash')"
          >S</button>
          <div v-if="activeSkill === 'UltraSlash'" class="skill-range-indicator slash-range"></div>
        </div>
        <div class="skill-btn-container">
          <button 
            class="control-btn skill-btn headblade" 
            @touchstart="fireSkill('HeadBlade')" 
            @touchmove="onSkillMove" 
            @touchend="onSkillEnd('HeadBlade')"
            @mousedown="fireSkill('HeadBlade')" 
            @mousemove="onSkillMove" 
            @mouseup="onSkillEnd('HeadBlade')"
          >H</button>
          <div v-if="activeSkill === 'HeadBlade'" class="skill-range-indicator headblade-range"></div>
        </div>
      </div>
      
      <!-- 虚拟摇杆控制 -->
      <div class="joystick-container" 
           @touchstart="handleJoystickStart" 
           @touchmove="handleJoystickMove" 
           @touchend="handleJoystickEnd"
           @mousedown="handleJoystickStart" 
           @mousemove="handleJoystickMove" 
           @mouseup="handleJoystickEnd"
           @mouseleave="handleJoystickEnd"
      >
        <div class="joystick-base"></div>
        <div class="joystick-stick" :style="joystickStyle"></div>
      </div>
    </div>
    
    <!-- 横屏提示 -->
    <div v-if="isMobile && !isLandscape" class="landscape-prompt">
      <div class="landscape-content">
        <div class="rotate-icon">🔄</div>
        <h2>请旋转设备至横屏模式</h2>
        <p>游戏在横屏模式下体验更佳</p>
      </div>
    </div>
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background-color: #f0f0f0;
}

.game-container {
  width: 100%;
  height: 100vh;
  max-width: 1000px;
  margin: 0 auto;
  position: relative;
  background-color: #2e59b6;
  border: 2px solid #333;
  overflow: hidden;
}

/* 横屏模式下的高度自适应 */
@media (orientation: landscape) {
  .game-container {
    height: 100vh;
    max-height: 100vh;
    min-height: 100vh;
  }
  
  /* 确保游戏区域占满屏幕 */
  .game-area {
    height: 100%;
  }
  
  /* 调整控制按钮大小，适应横屏 */
  .control-btn {
    width: 50px;
    height: 50px;
    font-size: 20px;
  }
  
  /* 调整虚拟摇杆大小 */
  .joystick-container {
    width: 100px;
    height: 100px;
  }
  
  .joystick-stick {
    width: 35px;
    height: 35px;
  }
  
  /* 调整技能按钮间距 */
  .skill-controls {
    gap: 10px;
  }
  
  /* 确保底部控制区域不被遮挡 */
  .mobile-controls {
    position: absolute;
    bottom: 10px;
    left: 0;
    width: 100%;
    z-index: 100;
  }
  
  /* 确保技能冷却提示不被遮挡 */
  .skill-cooldowns {
    position: absolute;
    bottom: 130px;
    left: 10px;
    width: 100%;
    z-index: 99;
  }
}

/* 手机端横屏模式 */
@media (max-width: 768px) and (orientation: landscape) {
  .game-container {
    height: 100vh;
    max-height: 100vh;
    min-height: 100vh;
    border: none;
  }
  
  .game-status {
    font-size: 12px;
  }
  
  .health-bars {
    width: 120px;
  }
  
  .health-bar {
    height: 6px;
  }
  
  .skill-cooldowns {
    font-size: 10px;
    width: 100%;
    padding: 0 10px;
    bottom: 120px;
  }
  
  .cooldown-item {
    width: 22%;
  }
  
  /* 调整控制按钮大小 */
  .control-btn {
    width: 45px;
    height: 45px;
    font-size: 18px;
  }
  
  /* 调整虚拟摇杆大小 */
  .joystick-container {
    width: 90px;
    height: 90px;
  }
  
  .joystick-stick {
    width: 30px;
    height: 30px;
  }
  
  /* 调整技能按钮间距 */
  .skill-controls {
    gap: 8px;
  }
  
  /* 确保底部控制区域显示 */
  .mobile-controls {
    padding: 0 15px;
  }
}

/* 竖屏模式下的特殊处理 */
@media (orientation: portrait) {
  .game-container {
    height: 100vh;
    max-height: 100vh;
  }
}

/* 响应式布局 */
@media (max-width: 768px) {
  .game-container {
    border: none;
  }
  
  .game-status {
    font-size: 14px;
  }
  
  .health-bars {
    width: 150px;
  }
  
  .health-bar {
    height: 8px;
  }
  
  .skill-cooldowns {
    font-size: 12px;
    width: 100%;
    padding: 0 10px;
  }
  
  .cooldown-item {
    width: 22%;
  }
  
  .game-overlay h1 {
    font-size: 24px;
  }
  
  .game-overlay p {
    font-size: 16px;
  }
  
  .game-overlay button {
    font-size: 16px;
    padding: 8px 16px;
  }
}

.game-status {
  position: absolute;
  top: 10px;
  left: 10px;
  color: white;
  font-size: 18px;
  z-index: 100;
}

.score, .high-score {
  margin-bottom: 5px;
}

.health-bars {
  position: absolute;
  top: 10px;
  right: 10px;
  width: 200px;
  z-index: 100;
}

.ultraman-health, .monster-health {
  margin-bottom: 10px;
}

.health-label {
  color: white;
  font-size: 14px;
  margin-bottom: 3px;
}

.health-bar {
  width: 100%;
  height: 10px;
  background-color: #555;
  border-radius: 5px;
  overflow: hidden;
}

.health-fill {
  height: 100%;
  background-color: #27ae60;
  transition: width 0.3s ease;
}

.health-fill.monster {
  background-color: #e74c3c;
  height: 10px;
  border-radius: 5px;
}

.game-area {
  width: 100%;
  height: 100%;
  position: relative;
}

.ultraman {
  position: absolute;
  width: 150px;
  height: 200px;
  z-index: 10;
}

.ultraman-body {
  width: 100%;
  height: 100%;
  background-color: #ff6b6b;
  border-radius: 10px;
  position: relative;
}

.ultraman-body::before {
  content: '';
  position: absolute;
  top: 10px;
  left: 50%;
  transform: translateX(-50%);
  width: 20px;
  height: 20px;
  background-color: #ffd93d;
  border-radius: 50%;
}

.ultraman-body::after {
  content: '';
  position: absolute;
  top: 40px;
  left: 50%;
  transform: translateX(-50%);
  width: 40px;
  height: 60px;
  background-color: #4ecdc4;
  border-radius: 20px;
}

.monster {
  position: absolute;
  width: 150px;
  height: 200px;
  z-index: 10;
}

.monster-body {
  width: 100%;
  height: 100%;
  background-color: #7f8c8d;
  border-radius: 10px;
  position: relative;
}

.monster-body::before {
  content: '';
  position: absolute;
  top: 10px;
  left: 50%;
  transform: translateX(-50%);
  width: 30px;
  height: 15px;
  background-color: #e74c3c;
  border-radius: 5px;
}

.monster-body::after {
  content: '';
  position: absolute;
  top: 35px;
  left: 50%;
  transform: translateX(-50%);
  width: 60px;
  height: 70px;
  background-color: #95a5a6;
  border-radius: 30px;
}

.bullet {
  position: absolute;
  width: 10px;
  height: 5px;
  background-color: #ffd93d;
  border-radius: 2.5px;
  z-index: 5;
}

.monster-bullet {
  position: absolute;
  width: 10px;
  height: 5px;
  background-color: #e74c3c;
  border-radius: 2.5px;
  z-index: 5;
}

.skill {
  position: absolute;
  z-index: 5;
}

.skill {
  position: relative;
  overflow: hidden;
}

.skill.Beam {
  width: 40px;
  height: 20px;
  background-color: #ffd93d;
  border-radius: 10px;
  box-shadow: 0 0 10px #ffd93d, 0 0 20px #ffd93d;
}

.skill.UltraSlash {
  width: 40px;
  height: 40px;
  border: 3px solid #ff6b6b;
  border-radius: 50%;
  box-shadow: 0 0 15px #ff6b6b, 0 0 30px #ff6b6b;
}

.skill.HeadBlade {
  width: 30px;
  height: 10px;
  background-color: #ff6b6b;
  border-radius: 5px;
  box-shadow: 0 0 8px #ff6b6b, 0 0 16px #ff6b6b;
}

.skill.AtomicExhalation {
  width: 80px;
  height: 30px;
  background-color: #e74c3c;
  border-radius: 15px;
  box-shadow: 0 0 12px #e74c3c, 0 0 24px #e74c3c;
}

.skill.Punch {
  width: 30px;
  height: 30px;
  background-color: #3498db;
  border-radius: 50%;
  box-shadow: 0 0 15px #3498db, 0 0 30px #3498db;
  animation: punchEffect 0.5s ease-out forwards;
}

/* 技能光效 */
.skill-effect {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  border-radius: inherit;
  animation: pulse 1s infinite alternate;
}

.beam-effect {
  background: linear-gradient(90deg, rgba(255,217,61,0.8), rgba(255,217,61,0.2));
  box-shadow: 0 0 15px #ffd93d, 0 0 30px #ffd93d;
}

.slash-effect {
  background: radial-gradient(circle, rgba(255,107,107,0.6), transparent 70%);
  box-shadow: 0 0 20px #ff6b6b, 0 0 40px #ff6b6b;
  animation: rotate 2s linear infinite;
}

.headblade-effect {
  background: linear-gradient(90deg, rgba(255,107,107,0.8), rgba(255,107,107,0.3));
  box-shadow: 0 0 12px #ff6b6b, 0 0 24px #ff6b6b;
}

.atomic-effect {
  background: linear-gradient(90deg, rgba(231,76,60,0.8), rgba(231,76,60,0.3));
  box-shadow: 0 0 18px #e74c3c, 0 0 36px #e74c3c;
}

.punch-effect {
  background: radial-gradient(circle, rgba(52,152,219,0.8), transparent 70%);
  box-shadow: 0 0 15px #3498db, 0 0 30px #3498db;
  animation: punchEffect 0.5s ease-out forwards;
}

/* 动画效果 */
@keyframes pulse {
  0% {
    opacity: 0.5;
    transform: scale(0.9);
  }
  100% {
    opacity: 1;
    transform: scale(1.1);
  }
}

@keyframes rotate {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

@keyframes punchEffect {
  0% {
    opacity: 1;
    transform: scale(1);
  }
  100% {
    opacity: 0;
    transform: scale(1.5);
  }
}

.game-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.8);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  z-index: 200;
}

.overlay-content {
  display: flex !important;
  flex-direction: column !important;
  justify-content: center !important;
  align-items: center !important;
  text-align: center !important;
  width: 100% !important;
  max-width: 80% !important;
  margin: 0 auto !important;
}

.overlay-content h1 {
  color: white !important;
  font-size: 48px !important;
  margin-bottom: 20px !important;
  text-align: center !important;
  width: 100% !important;
  margin-left: auto !important;
  margin-right: auto !important;
}

.overlay-content p {
  color: white !important;
  font-size: 18px !important;
  margin-bottom: 10px !important;
  text-align: center !important;
  width: 100% !important;
  margin-left: auto !important;
  margin-right: auto !important;
}

.overlay-content button {
  padding: 15px 30px;
  font-size: 20px;
  background-color: #3498db;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  margin-top: 20px;
  text-align: center;
}

.overlay-content button:hover {
  background-color: #2980b9;
}

.skill-cooldowns {
  position: absolute;
  bottom: 10px;
  left: 10px;
  width: 780px;
  display: flex;
  justify-content: space-around;
  z-index: 100;
}

.cooldown-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 180px;
}

.cooldown-item span {
  color: white;
  font-size: 14px;
  margin-bottom: 5px;
}

.cooldown-bar {
  width: 100%;
  height: 5px;
  background-color: #555;
  border-radius: 2.5px;
  overflow: hidden;
}

.cooldown-fill {
  height: 100%;
  background-color: #f39c12;
  transition: width 0.1s linear;
}

/* 手机端虚拟控制 */
.mobile-controls {
  position: absolute;
  bottom: 20px;
  left: 0;
  width: 100%;
  display: flex;
  justify-content: space-between;
  padding: 0 20px;
  z-index: 100;
}

.skill-controls {
  order: 1;
}

.joystick-container {
  position: relative;
  width: 120px;
  height: 120px;
  touch-action: none;
  order: 2;
}

.joystick-base {
  position: absolute;
  width: 100%;
  height: 100%;
  background-color: rgba(255, 255, 255, 0.2);
  border-radius: 50%;
  border: 2px solid rgba(255, 255, 255, 0.4);
}

.joystick-stick {
  position: absolute;
  width: 40px;
  height: 40px;
  background-color: rgba(255, 255, 255, 0.5);
  border-radius: 50%;
  border: 2px solid rgba(255, 255, 255, 0.8);
  top: 40px;
  left: 40px;
  transform: translate(-50%, -50%);
  transition: transform 0.1s ease;
}

.skill-controls {
  display: flex;
  gap: 15px;
}

.skill-btn-container {
  position: relative;
}

.skill-range-indicator {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  border-radius: 50%;
  border: 2px solid rgba(255, 255, 255, 0.5);
  pointer-events: none;
  z-index: -1;
}

.beam-range {
  width: 120px;
  height: 60px;
  border-radius: 30px;
  background-color: rgba(255, 217, 61, 0.2);
}

.punch-range {
  width: 100px;
  height: 100px;
  background-color: rgba(255, 107, 107, 0.2);
}

.slash-range {
  width: 150px;
  height: 150px;
  background-color: rgba(78, 205, 196, 0.2);
}

.headblade-range {
  width: 100px;
  height: 40px;
  border-radius: 20px;
  background-color: rgba(243, 156, 18, 0.2);
}

.control-btn {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  border: 2px solid #333;
  background-color: rgba(255, 255, 255, 0.3);
  font-size: 24px;
  font-weight: bold;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  touch-action: manipulation;
  user-select: none;
}

.control-btn:active {
  background-color: rgba(255, 255, 255, 0.5);
  transform: scale(0.95);
}

.skill-btn {
  font-size: 18px;
}

.skill-btn.beam {
  background-color: rgba(255, 217, 61, 0.3);
}

.skill-btn.punch {
  background-color: rgba(255, 107, 107, 0.3);
}

.skill-btn.slash {
  background-color: rgba(78, 205, 196, 0.3);
}

.skill-btn.headblade {
  background-color: rgba(243, 156, 18, 0.3);
}

/* 响应式设计 */
@media (min-width: 768px) and (not (max-width: 1024px)) {
  /* 仅在桌面端隐藏移动控件，平板设备保持显示 */
  .mobile-controls {
    display: none;
  }
  
  .landscape-prompt {
    display: none;
  }
}

/* 确保手机端横屏时显示移动控件 */
@media (max-width: 768px) {
  .mobile-controls {
    display: flex;
  }
  
  /* 手机端横屏样式 */
  @media (orientation: landscape) {
    .game-container {
      height: 100vh;
      max-height: 100vh;
      min-height: 100vh;
      border: none;
    }
    
    .game-status {
      font-size: 12px;
    }
    
    .health-bars {
      width: 120px;
    }
    
    .health-bar {
      height: 6px;
    }
    
    .skill-cooldowns {
      font-size: 10px;
      width: 100%;
      padding: 0 10px;
      bottom: 120px;
    }
    
    .cooldown-item {
      width: 22%;
    }
    
    /* 调整控制按钮大小 */
    .control-btn {
      width: 45px;
      height: 45px;
      font-size: 18px;
    }
    
    /* 调整虚拟摇杆大小 */
    .joystick-container {
      width: 90px;
      height: 90px;
    }
    
    .joystick-stick {
      width: 30px;
      height: 30px;
    }
    
    /* 调整技能按钮间距 */
    .skill-controls {
      gap: 8px;
    }
    
    /* 确保底部控制区域显示 */
    .mobile-controls {
      padding: 0 15px;
    }
  }
}

/* 横屏提示 */
.landscape-prompt {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.9);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.landscape-content {
  text-align: center;
  color: white;
  padding: 20px;
}

.rotate-icon {
  font-size: 48px;
  margin-bottom: 20px;
  animation: rotate 2s linear infinite;
}

@keyframes rotate {
  from { transform: rotate(0deg); }
  to { transform: rotate(180deg); }
}

.landscape-content h2 {
  font-size: 24px;
  margin-bottom: 10px;
}

.landscape-content p {
  font-size: 16px;
  opacity: 0.8;
}

/* 手机端横屏适配 */
@media (max-width: 768px) {
  .game-container {
    border: none;
  }
  
  .game-status {
    font-size: 14px;
  }
  
  .health-bars {
    width: 150px;
  }
  
  .health-bar {
    height: 8px;
  }
  
  .skill-cooldowns {
    font-size: 12px;
    width: 100%;
    padding: 0 10px;
  }
  
  .cooldown-item {
    width: 22%;
  }
  
  .game-overlay h1 {
    font-size: 24px;
  }
  
  .game-overlay p {
    font-size: 16px;
  }
  
  .game-overlay button {
    font-size: 16px;
    padding: 8px 16px;
  }
}
</style>
