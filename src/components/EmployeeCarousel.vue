<template>
  <div class="carousel-container">
    <!-- 流星效果 -->
    <div class="shooting-stars">
      <div
        v-for="star in shootingStars"
        :key="star.id"
        class="shooting-star"
        :class="`shooting-star-${star.id}`"
        :style="star.style"
      ></div>
    </div>
    <!-- 多行轮播 -->
    <div
      v-for="(row, rowIndex) in carouselRows"
      :key="rowIndex"
      class="carousel-row"
      :class="{ 'paused': pausedRow === rowIndex }"
      :style="getRowStyle(rowIndex)"
    >
      <div
        class="carousel-track"
        :style="getTrackStyle(rowIndex)"
      >
        <!-- 每行的图片 (重复显示以实现无缝循环) -->
        <template v-for="repeat in 3" :key="repeat">
          <div
            v-for="(employee, index) in row.employees"
            :key="`${rowIndex}-${index}-${repeat}`"
            class="employee-card"
            :class="{
              'enlarged': isEnlargedCard(rowIndex, index, repeat)
            }"
            @click="handleEmployeeClick(rowIndex, index, employee, repeat)"
            :style="getCardStyle(rowIndex, index, repeat)"
          >
            <div class="employee-image">
              <img
                :src="employeeImage"
                :alt="employee.name"
                class="employee-photo"
              />
            </div>
            <!-- 放大时显示详情介绍 -->
            <div
              v-if="isEnlargedCard(rowIndex, index, repeat)"
              class="employee-details"
            >
              <div class="details-content">
                <p class="details-text">职位：高级工程师 部门：技术研发部</p>
              </div>
            </div>
          </div>
        </template>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted, computed } from 'vue'
import employeeImage from '@/assets/images/image1.jpg'

interface Employee {
  name: string
  color: string
}

interface CarouselRow {
  employees: Employee[]
  speed: number
  direction: number // 1 for left-to-right, -1 for right-to-left
}

interface EnlargedEmployee {
  rowIndex: number
  index: number
  employee: Employee
  repeat: number // 添加repeat字段来标识是哪个重复的卡片
}

// 生成随机颜色
const generateRandomColor = (): string => {
  const colors = [
    '#FF6B6B', '#4ECDC4', '#45B7D1', '#96CEB4', '#FFEAA7',
    '#DDA0DD', '#98D8C8', '#F7DC6F', '#BB8FCE', '#85C1E9',
    '#F8C471', '#82E0AA', '#F1948A', '#85C1E9', '#D7BDE2'
  ]
  return colors[Math.floor(Math.random() * colors.length)]
}

// 生成员工数据
const generateEmployees = (count: number): Employee[] => {
  return Array.from({ length: count }, (_, i) => ({
    name: `员工${i + 1}`,
    color: '' // 不再使用颜色，使用图片代替
  }))
}

// 轮播行数据
const carouselRows = ref<CarouselRow[]>([
  {
    employees: generateEmployees(20),
    speed: 1,
    direction: -1
  },
  {
    employees: generateEmployees(18),
    speed: 1.2,
    direction: -1
  },
  {
    employees: generateEmployees(22),
    speed: 0.8,
    direction: -1
  },
  {
    employees: generateEmployees(16),
    speed: 1.5,
    direction: -1
  },
  {
    employees: generateEmployees(24),
    speed: 0.9,
    direction: -1
  }
])

// 状态管理
const pausedRow = ref<number | null>(null)
const enlargedEmployee = ref<EnlargedEmployee | null>(null)
const animationFrameId = ref<number | null>(null)
const rowOffsets = ref<number[]>(new Array(carouselRows.value.length).fill(0))
const isAnimating = ref(true)
const autoCloseTimer = ref<number | null>(null)

// 判断卡片是否被放大
const isEnlargedCard = (rowIndex: number, index: number, repeat: number): boolean => {
  if (!enlargedEmployee.value) return false

  // 如果点击的是特定repeat的卡片，只放大该repeat的卡片
  if (enlargedEmployee.value.repeat !== -1) {
    return enlargedEmployee.value.rowIndex === rowIndex &&
           enlargedEmployee.value.index === index &&
           enlargedEmployee.value.repeat === repeat
  }

  // 兼容旧逻辑
  return enlargedEmployee.value.rowIndex === rowIndex &&
         enlargedEmployee.value.index === index &&
         repeat === 1
}

// 计算放大卡片的位置
const enlargedCardPosition = computed(() => {
  if (!enlargedEmployee.value) return null

  const rowIndex = enlargedEmployee.value.rowIndex
  const cardIndex = enlargedEmployee.value.index
  const repeat = enlargedEmployee.value.repeat
  const cardWidth = 200 // 卡片宽度 + 间距
  const offset = rowOffsets.value[rowIndex]
  const employeeCount = carouselRows.value[rowIndex].employees.length

  // 根据repeat计算实际位置
  const actualIndex = cardIndex + (repeat - 1) * employeeCount
  const cardPosition = (actualIndex * cardWidth) + offset
  const centerX = cardPosition + (cardWidth / 2)

  return {
    x: centerX,
    y: (rowIndex * 140) + 60 // 行高 + 间距
  }
})

// 动画循环
const animate = () => {
  carouselRows.value.forEach((row, index) => {
    if (pausedRow.value !== index) {
      rowOffsets.value[index] += row.speed * row.direction

      // 重置偏移量以实现无限循环
      const cardWidth = 200 // 卡片宽度 + 间距
      const totalWidth = row.employees.length * cardWidth

      // 当偏移量超过一个完整周期时，重置以实现无缝滚动
      if (Math.abs(rowOffsets.value[index]) >= totalWidth) {
        rowOffsets.value[index] = rowOffsets.value[index] + totalWidth * (row.direction > 0 ? -1 : 1)
      }
    }
  })

  animationFrameId.value = requestAnimationFrame(animate)
}

// 获取行样式
const getRowStyle = (rowIndex: number) => {
  let transform = ''
  let zIndex = '50'

  if (enlargedEmployee.value) {
    const enlargedRowIndex = enlargedEmployee.value.rowIndex

    if (rowIndex === enlargedRowIndex) {
      zIndex = '1500'
    } else {
      // 所有其他行都需要设置z-index
      const rowDistance = Math.abs(rowIndex - enlargedRowIndex)
      zIndex = `${500 - rowDistance * 50}`
    }
  }

  return {
    transform,
    zIndex,
    position: 'relative',
    transformStyle: 'preserve-3d'
  }
}

// 获取轨道样式
const getTrackStyle = (rowIndex: number) => {
  const baseTransform = `translateX(${rowOffsets.value[rowIndex]}px)`

  return {
    transform: baseTransform,
    display: 'flex',
    width: 'max-content',
    transformStyle: 'preserve-3d'
  }
}

// 获取卡片样式
const getCardStyle = (rowIndex: number, index: number, repeat: number) => {
  const isEnlarged = isEnlargedCard(rowIndex, index, repeat)

  if (isEnlarged) {
    return {
      transform: 'scale(2.5) translateZ(200px)',
      zIndex: '2000',
      position: 'relative' as const,
      transition: 'transform 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94)',
      boxShadow: '0 20px 60px rgba(0, 0, 0, 0.5)',
      transformStyle: 'preserve-3d',
      backfaceVisibility: 'hidden'
    }
  }

  // 如果有放大的卡片，计算其他卡片的弯曲效果
  if (enlargedEmployee.value && enlargedCardPosition.value) {
    const enlargedRowIndex = enlargedEmployee.value.rowIndex
    const rowDistance = Math.abs(rowIndex - enlargedRowIndex)

    // 对所有非放大行应用弯曲效果（移除距离限制）
    if (rowIndex !== enlargedRowIndex) {
      // 计算当前卡片的实际位置
      const cardWidth = 200
      const actualIndex = index + (repeat - 1) * carouselRows.value[rowIndex].employees.length
      const cardX = (actualIndex * cardWidth) + rowOffsets.value[rowIndex] + (cardWidth / 2)

      // 计算与放大卡片的水平距离
      const distanceX = Math.abs(cardX - enlargedCardPosition.value.x)

      // 根据距离计算弯曲程度
      if (distanceX < 800) { // 增大影响范围
        // 根据行距调整最大弯曲度，距离越远弯曲度越小
        const maxBend = Math.max(120 - (rowDistance * 15), 30)
        const bendFactor = 1 - (distanceX / 800)
        const bendY = maxBend * bendFactor * (rowIndex > enlargedRowIndex ? 1 : -1)
        const bendZ = -60 * bendFactor // 向后弯曲
        const rotation = 20 * bendFactor * (cardX > enlargedCardPosition.value.x ? 1 : -1)

        return {
          transform: `translateY(${bendY}px) translateZ(${bendZ}px) rotateY(${rotation}deg)`,
          transition: 'transform 0.6s cubic-bezier(0.25, 0.46, 0.45, 0.94)',
          transformStyle: 'preserve-3d',
          backfaceVisibility: 'hidden',
          zIndex: `${100 - Math.floor(distanceX / 10)}`
        }
      }
    }
  }

  return {
    transition: 'transform 0.3s ease',
    transformStyle: 'preserve-3d',
    backfaceVisibility: 'hidden',
    zIndex: '10'
  }
}

// 处理员工卡片点击
const handleEmployeeClick = (rowIndex: number, index: number, employee: Employee, repeat: number) => {
  // 如果点击的是已经放大的卡片，则关闭
  if (isEnlargedCard(rowIndex, index, repeat)) {
    closeEnlarged()
    return
  }

  // 如果有其他放大的卡片，先关闭它
  if (enlargedEmployee.value) {
    closeEnlarged()
  }

  // 放大当前点击的卡片，记录repeat信息
  enlargedEmployee.value = { rowIndex, index, employee, repeat }
  pausedRow.value = rowIndex

  // 清除之前的定时器
  if (autoCloseTimer.value) {
    clearTimeout(autoCloseTimer.value)
  }

  // 设置8秒后自动关闭
  autoCloseTimer.value = window.setTimeout(() => {
    closeEnlarged()
  }, 8000)
}

// 关闭放大显示
const closeEnlarged = () => {
  enlargedEmployee.value = null
  pausedRow.value = null

  // 清除自动关闭定时器
  if (autoCloseTimer.value) {
    clearTimeout(autoCloseTimer.value)
    autoCloseTimer.value = null
  }
}

// 流星数据
interface ShootingStar {
  id: number
  style: {
    top: string
    right: string
    animationDelay: string
    animationDuration: string
    width: string
  }
}

// 生成随机流星
const generateShootingStar = (id: number): ShootingStar => {
  return {
    id,
    style: {
      top: `${Math.random() * 50}%`, // 限制在上半部分
      right: `-10%`, // 从右侧外开始
      animationDelay: `${Math.random() * 8}s`, // 增加延迟范围
      animationDuration: `${2 + Math.random() * 3}s`, // 调整速度
      width: `${80 + Math.random() * 120}px` // 调整长度
    }
  }
}

// 流星数组
const shootingStars = ref<ShootingStar[]>([])

// 初始化流星
const initShootingStars = () => {
  shootingStars.value = Array.from({ length: 5 }, (_, i) => generateShootingStar(i)) // 从5改为8
}

// 生命周期
onMounted(() => {
  initShootingStars()
  animate()
})

onUnmounted(() => {
  if (animationFrameId.value) {
    cancelAnimationFrame(animationFrameId.value)
  }

  // 清除自动关闭定时器
  if (autoCloseTimer.value) {
    clearTimeout(autoCloseTimer.value)
  }
})
</script>

<style scoped>
.carousel-container {
  width: 100vw;
  height: 100vh;
  overflow: hidden;
  position: relative;
  perspective: 1200px;
  transform-style: preserve-3d;
  background: #0a0e17;
  background-image: url('@/assets/images/background.jpeg');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  overflow: hidden;
}

.carousel-container::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(10, 14, 23, 0.7); /* 深色滤镜 */
  z-index: 1;
}

.carousel-container > *:not(.shooting-stars) {
  position: relative;
  z-index: 2;
}

/* 流星动画 */
@keyframes meteor {
  0% {
    transform: translateX(0) translateY(0) rotate(-10deg);
    opacity: 0;
  }
  10% {
    opacity: 1;
  }
  90% {
    opacity: 1;
  }
  100% {
    transform: translateX(-180vw) translateY(100vh) rotate(-50deg);
    opacity: 0;
  }
}

@keyframes zoom {
  0%, 100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.05);
  }
}

/* 流星效果 */
.shooting-stars {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 3; /* 确保流星在背景滤镜之上 */
}

.shooting-star {
  position: absolute;
  height: 2px; /* 改为2px，更细的流星 */
  background: linear-gradient(90deg,
    transparent,
    rgba(255,255,255,0.8) 10%,
    rgba(255,255,255,1) 50%,
    rgba(173,216,230,0.8) 90%,
    transparent
  );
  animation: meteor 4s linear infinite;
  filter: drop-shadow(0 0 6px rgba(173, 216, 230, 0.8))
          drop-shadow(0 0 12px rgba(255, 255, 255, 0.5));
  transform-origin: right center; /* 添加变换原点 */
}

.carousel-row {
  width: 100%;
  height: 120px;
  margin-bottom: 20px;
  overflow: visible;
  position: relative;
  transition: transform 0.5s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  z-index: 1;
  transform-style: preserve-3d;
  backface-visibility: hidden;
}

.carousel-track {
  display: flex;
  width: max-content;
  transition: none;
  transform-style: preserve-3d;
  backface-visibility: hidden;
}

.employee-card {
  width: 180px;
  height: 100px;
  margin-right: 20px;
  cursor: pointer;
  transition: transform 0.5s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  position: relative;
  transform-origin: center center;
  transformStyle: 'preserve-3d';
  backfaceVisibility: 'hidden';
}

.employee-card:hover:not(.enlarged) {
  transform: scale(1.05) translateZ(10px);
}

.employee-card.enlarged {
  transform: scale(2.5) translateZ(50px);
  z-index: 1000 !important;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5);
  position: relative;
  backfaceVisibility: 'hidden';
  overflow: visible; /* 确保详情介绍区域可以显示 */
}

.employee-image {
  width: 100%;
  height: 100%;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
  transition: box-shadow 0.3s ease, transform 0.3s ease;
  transform-style: preserve-3d;
  backface-visibility: hidden;
  overflow: hidden;
}

.employee-photo {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.employee-card:hover .employee-photo {
  transform: scale(1.05);
}

.employee-name {
  color: white;
  font-weight: bold;
  font-size: 14px;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.5);
  position: absolute;
  bottom: 10px;
  left: 10px;
  background: rgba(0, 0, 0, 0.5);
  padding: 2px 8px;
  border-radius: 4px;
}

/* 放大时显示的详情介绍样式 */
.employee-details {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 20%; /* 5分之1区域 */
  background: rgba(0, 0, 0, 0.7); /* 黑色透明背景 */
  color: white; /* 白色字体 */
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 0 0 12px 12px;
  z-index: 1001;
}

.details-content {
  text-align: center;
  padding: 5px;
  width: 100%;
}

.details-title {
  font-size: 14px;
  font-weight: bold;
  margin: 0 0 3px 0;
}

.details-text {
  font-size: 10px;
  margin: 1px 0;
  opacity: 0.9;
}

@keyframes scaleIn {
  from {
    opacity: 0;
    transform: scale(0.8);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

.carousel-row.paused .carousel-track {
  animation-play-state: paused;
}

/* 响应式设计 */
@media (max-width: 1200px) {
  .employee-card {
    width: 150px;
    height: 85px;
    margin-right: 15px;
  }

  .employee-name {
    font-size: 12px;
  }

  .enlarged-card {
    width: 350px;
    height: 250px;
  }

  .enlarged-name {
    font-size: 20px;
  }
}

@media (max-width: 768px) {
  .carousel-row {
    height: 100px;
    margin-bottom: 15px;
  }

  .employee-card {
    width: 120px;
    height: 70px;
    margin-right: 12px;
  }

  .employee-name {
    font-size: 10px;
  }

  .enlarged-card {
    width: 280px;
    height: 200px;
  }

  .enlarged-name {
    font-size: 18px;
  }

  .close-btn {
    width: 35px;
    height: 35px;
    font-size: 20px;
  }
}

@media (max-width: 480px) {
  .employee-card {
    width: 100px;
    height: 60px;
    margin-right: 10px;
  }

  .employee-name {
    font-size: 9px;
  }

  .enlarged-card {
    width: 240px;
    height: 180px;
  }

  .enlarged-name {
    font-size: 16px;
  }
}
</style>

