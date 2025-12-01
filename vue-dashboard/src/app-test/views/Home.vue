<template>
  <div class="dashboard-container">
    <!-- 顶部统计卡片区 -->
    <div class="stats-cards">
      <div class="stat-card" v-for="(stat, index) in stats" :key="index">
        <div class="stat-content">
          <div class="stat-title">{{ stat.title }}</div>
          <div class="stat-value">{{ stat.value }}</div>
          <div class="stat-trend" :class="stat.trendClass">
            {{ stat.trendSymbol }} {{ stat.trend }} Since last month
          </div>
        </div>
        <div class="stat-icon">{{ stat.icon }}</div>
      </div>
    </div>

    <!-- 最近活动日志区 -->
    <div class="recent-activities">
      <div class="activities-header">
        <h2>最近系统动态</h2>
        <button class="refresh-btn" @click="refreshActivities" :disabled="isLoading">
          {{ isLoading ? '刷新中...' : '刷新' }}
        </button>
      </div>
      <div class="activities-list">
        <div class="activity-item" v-for="(activity, index) in activities" :key="index">
          <div class="activity-time">{{ activity.time }}</div>
          <div class="activity-user">{{ activity.user }}</div>
          <div class="activity-action">{{ activity.action }}</div>
          <div class="activity-status">
            <span class="status-tag" :class="activity.statusClass">{{ activity.status }}</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue';
import Component from 'vue-class-component';

@Component({})
export default class Home extends Vue {
  // 统计数据
  stats = [
    { title: '总收入', value: '$12,345', trend: '12%', trendSymbol: '↑', trendClass: 'trend-up', icon: '💰' },
    { title: '新用户', value: '456', trend: '8%', trendSymbol: '↑', trendClass: 'trend-up', icon: '👤' },
    { title: '访问量', value: '7,890', trend: '3%', trendSymbol: '↓', trendClass: 'trend-down', icon: '📊' },
    { title: '待办任务', value: '12', trend: '5%', trendSymbol: '↑', trendClass: 'trend-up', icon: '📝' }
  ];

  // 最近活动数据
  activities = [
    { time: '10 mins ago', user: '张三', action: '提交了新的订单 #1024', status: '成功', statusClass: 'status-success' },
    { time: '25 mins ago', user: '李四', action: '更新了用户信息', status: '警告', statusClass: 'status-warning' },
    { time: '1 hour ago', user: '王五', action: '删除了商品 #5678', status: '错误', statusClass: 'status-error' },
    { time: '2 hours ago', user: '赵六', action: '创建了新的分类', status: '成功', statusClass: 'status-success' },
    { time: '3 hours ago', user: '孙七', action: '修改了订单 #1023', status: '成功', statusClass: 'status-success' }
  ];

  // 加载状态
  isLoading = false;

  // 刷新活动数据
  refreshActivities() {
    this.isLoading = true;
    // 模拟异步请求
    setTimeout(() => {
      this.isLoading = false;
      // 这里可以添加实际的刷新逻辑，比如重新获取数据
      console.log('活动数据已刷新');
    }, 1000);
  }
}
</script>

<style scoped>
.dashboard-container {
  padding: 20px;
  background-color: #f5f7fa;
  min-height: 100vh;
}

.stats-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin-bottom: 30px;
}

.stat-card {
  background-color: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  position: relative;
  transition: box-shadow 0.3s ease;
}

.stat-card:hover {
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
}

.stat-content {
  flex: 1;
}

.stat-title {
  font-size: 14px;
  color: #666;
  margin-bottom: 5px;
}

.stat-value {
  font-size: 24px;
  font-weight: bold;
  color: #333;
  margin-bottom: 5px;
}

.stat-trend {
  font-size: 12px;
  font-weight: 500;
}

.trend-up {
  color: #4CAF50;
}

.trend-down {
  color: #F44336;
}

.stat-icon {
  font-size: 32px;
  position: absolute;
  top: 10px;
  right: 15px;
}

.recent-activities {
  background-color: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.activities-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.activities-header h2 {
  margin: 0;
  font-size: 18px;
  color: #333;
}

.refresh-btn {
  background-color: #2196F3;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s ease;
}

.refresh-btn:hover:not(:disabled) {
  background-color: #1976D2;
}

.refresh-btn:disabled {
  background-color: #90CAF9;
  cursor: not-allowed;
}

.activities-list {
  border-top: 1px solid #eee;
  padding-top: 20px;
}

.activity-item {
  display: flex;
  align-items: center;
  padding: 12px 0;
  border-bottom: 1px solid #f5f5f5;
}

.activity-item:last-child {
  border-bottom: none;
}

.activity-time {
  width: 120px;
  font-size: 12px;
  color: #999;
}

.activity-user {
  width: 100px;
  font-size: 14px;
  color: #333;
  font-weight: 500;
}

.activity-action {
  flex: 1;
  font-size: 14px;
  color: #666;
  margin: 0 15px;
}

.activity-status {
  width: 80px;
  text-align: right;
}

.status-tag {
  display: inline-block;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 500;
  color: white;
}

.status-success {
  background-color: #4CAF50;
}

.status-warning {
  background-color: #FF9800;
}

.status-error {
  background-color: #F44336;
}
</style>
