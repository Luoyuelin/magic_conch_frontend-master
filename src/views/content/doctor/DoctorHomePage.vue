<template>
  <div class="doctor-home-page">
    <div class="header">
      <div class="doctor-info">
        <img src="@/assets/images/women_default1.png" alt="Doctor Avatar" class="avatar">
        <div class="info">
          <h1>Dr. 张医生</h1>
          <p>麻醉科主任医师</p>
          <p>北京协和医院麻醉科</p>
        </div>
      </div>
      <div class="stats">
        <div class="stat">
          <h3>今日手术</h3>
          <p>8</p>
        </div>
        <div class="stat">
          <h3>待评估患者</h3>
          <p>3</p>
        </div>
        <div class="stat">
          <h3>本月麻醉</h3>
          <p>45</p>
        </div>
      </div>
    </div>
    <div class="content">
      <div class="section">
        <h2>今日手术安排</h2>
        <div class="surgeries">
          <div class="surgery-card" v-for="surgery in surgeries" :key="surgery.id">
            <div class="surgery-time">{{ surgery.time }}</div>
            <div class="surgery-details">
              <h4>{{ surgery.patient }}</h4>
              <p>{{ surgery.procedure }}</p>
              <p>手术室: {{ surgery.room }}</p>
              <span class="status" :class="surgery.status">{{ surgery.statusText }}</span>
            </div>
          </div>
        </div>
      </div>
      <div class="section">
        <h2>术前评估</h2>
        <div class="assessments">
          <div class="assessment-card" v-for="assessment in assessments" :key="assessment.id">
            <div class="assessment-info">
              <h4>{{ assessment.patient }}</h4>
              <p>{{ assessment.condition }}</p>
              <p>评估时间: {{ assessment.time }}</p>
            </div>
            <div class="assessment-status">
              <span class="priority" :class="assessment.priority">{{ assessment.priority }}</span>
            </div>
          </div>
        </div>
      </div>
      <div class="section">
        <h2>设备状态</h2>
        <div class="equipment-grid">
          <div class="equipment-item" v-for="equipment in equipment" :key="equipment.id">
            <div class="equipment-icon">
              <i :class="equipment.icon"></i>
            </div>
            <div class="equipment-info">
              <h5>{{ equipment.name }}</h5>
              <span class="status" :class="equipment.status">{{ equipment.status }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const surgeries = ref([
  { id: 1, time: '08:30', patient: '李先生', procedure: '阑尾切除术', room: '手术室1', status: 'preparing', statusText: '准备中' },
  { id: 2, time: '10:00', patient: '王女士', procedure: '胆囊切除术', room: '手术室2', status: 'scheduled', statusText: '已安排' },
  { id: 3, time: '14:30', patient: '赵先生', procedure: '胃部手术', room: '手术室3', status: 'confirmed', statusText: '已确认' },
  { id: 4, time: '16:00', patient: '孙女士', procedure: '膝关节置换', room: '手术室1', status: 'scheduled', statusText: '已安排' },
]);

const assessments = ref([
  { id: 1, patient: '刘先生', condition: '高血压、心脏病史', time: '09:00', priority: 'high' },
  { id: 2, patient: '陈女士', condition: '糖尿病、肾功能不全', time: '11:00', priority: 'medium' },
  { id: 3, patient: '周先生', condition: '哮喘、过敏史', time: '15:00', priority: 'low' },
]);

const equipment = ref([
  { id: 1, name: '麻醉机', icon: 'fas fa-cogs', status: 'normal' },
  { id: 2, name: '监护仪', icon: 'fas fa-heartbeat', status: 'normal' },
  { id: 3, name: '呼吸机', icon: 'fas fa-lungs', status: 'warning' },
  { id: 4, name: '除颤器', icon: 'fas fa-bolt', status: 'normal' },
  { id: 5, name: '输液泵', icon: 'fas fa-syringe', status: 'normal' },
  { id: 6, name: '血气分析仪', icon: 'fas fa-flask', status: 'maintenance' },
]);
</script>

<style scoped>
.doctor-home-page {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 20px;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 15px;
  padding: 20px;
  backdrop-filter: blur(10px);
}

.doctor-info {
  display: flex;
  align-items: center;
}

.avatar {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  margin-right: 20px;
  border: 3px solid rgba(255, 255, 255, 0.3);
}

.info h1 {
  margin: 0;
  font-size: 2em;
}

.info p {
  margin: 5px 0;
  opacity: 0.8;
}

.stats {
  display: flex;
  gap: 20px;
}

.stat {
  text-align: center;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  padding: 15px;
  min-width: 100px;
}

.stat h3 {
  margin: 0 0 10px 0;
  font-size: 0.9em;
  opacity: 0.8;
}

.stat p {
  margin: 0;
  font-size: 2em;
  font-weight: bold;
}

.content {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 20px;
}

.section {
  background: rgba(255, 255, 255, 0.1);
  border-radius: 15px;
  padding: 20px;
  backdrop-filter: blur(10px);
}

.section h2 {
  margin-top: 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.3);
  padding-bottom: 10px;
}

.appointments {
  margin-top: 20px;
}

.appointment {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.appointment:last-child {
  border-bottom: none;
}

.time {
  font-weight: bold;
  min-width: 60px;
}

.patient {
  flex: 1;
}

.type {
  opacity: 0.8;
  font-size: 0.9em;
}

.patients {
  margin-top: 20px;
}

.patient-card {
  display: flex;
  align-items: center;
  padding: 15px 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.patient-card:last-child {
  border-bottom: none;
}

.patient-avatar {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  margin-right: 15px;
  border: 2px solid rgba(255, 255, 255, 0.3);
}

.patient-info h4 {
  margin: 0 0 5px 0;
}

.patient-info p {
  margin: 2px 0;
  opacity: 0.8;
  font-size: 0.9em;
}

/* 手术安排样式 */
.surgeries {
  margin-top: 15px;
}

.surgery-card {
  display: flex;
  align-items: center;
  padding: 15px;
  margin-bottom: 10px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
  border-left: 4px solid #4CAF50;
}

.surgery-time {
  font-weight: bold;
  font-size: 1.1em;
  color: #4CAF50;
  min-width: 60px;
  margin-right: 15px;
}

.surgery-details h4 {
  margin: 0 0 5px 0;
  font-size: 1em;
}

.surgery-details p {
  margin: 2px 0;
  opacity: 0.8;
  font-size: 0.9em;
}

.status {
  padding: 3px 8px;
  border-radius: 12px;
  font-size: 0.8em;
  font-weight: bold;
}

.status.preparing {
  background: #FF9800;
  color: white;
}

.status.scheduled {
  background: #2196F3;
  color: white;
}

.status.confirmed {
  background: #4CAF50;
  color: white;
}

/* 术前评估样式 */
.assessments {
  margin-top: 15px;
}

.assessment-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px;
  margin-bottom: 10px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
}

.assessment-info h4 {
  margin: 0 0 5px 0;
  font-size: 1em;
}

.assessment-info p {
  margin: 2px 0;
  opacity: 0.8;
  font-size: 0.9em;
}

.priority {
  padding: 4px 10px;
  border-radius: 15px;
  font-size: 0.8em;
  font-weight: bold;
  text-transform: uppercase;
}

.priority.high {
  background: #F44336;
  color: white;
}

.priority.medium {
  background: #FF9800;
  color: white;
}

.priority.low {
  background: #4CAF50;
  color: white;
}

/* 设备状态样式 */
.equipment-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 15px;
  margin-top: 15px;
}

.equipment-item {
  display: flex;
  align-items: center;
  padding: 12px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
  text-align: center;
}

.equipment-icon {
  font-size: 1.5em;
  margin-right: 10px;
  width: 30px;
  text-align: center;
}

.equipment-info h5 {
  margin: 0 0 5px 0;
  font-size: 0.9em;
}

.equipment-info .status {
  font-size: 0.8em;
  padding: 2px 6px;
  border-radius: 8px;
}

.equipment-info .status.normal {
  background: #4CAF50;
  color: white;
}

.equipment-info .status.warning {
  background: #FF9800;
  color: white;
}

.equipment-info .status.maintenance {
  background: #9C27B0;
  color: white;
}

@media (max-width: 768px) {
  .content {
    grid-template-columns: 1fr;
  }

  .header {
    flex-direction: column;
    text-align: center;
  }

  .stats {
    margin-top: 20px;
  }

  .equipment-grid {
    grid-template-columns: 1fr;
  }
}
</style>
