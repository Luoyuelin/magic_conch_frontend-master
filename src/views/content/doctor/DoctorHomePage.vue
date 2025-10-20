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
        <div class="section-header">
          <h2>今日手术安排</h2>
          <button @click="surgeriesExpanded = !surgeriesExpanded" class="toggle-btn">
            <i :class="surgeriesExpanded ? 'fas fa-chevron-up' : 'fas fa-chevron-down'"></i>
          </button>
        </div>
        <div v-show="surgeriesExpanded" class="surgeries-table">
          <div class="search-filters">
            <el-date-picker
              v-model="searchDate"
              type="date"
              placeholder="选择日期"
              size="small"
              @change="filterSurgeries"
              style="width: 150px; margin-right: 15px;">
            </el-date-picker>
            <el-input
              v-model="searchName"
              placeholder="输入患者姓名"
              size="small"
              @input="filterSurgeries"
              style="width: 200px;">
              <template #prefix>
                <el-icon><Search /></el-icon>
              </template>
            </el-input>
          </div>
          <el-table
            :data="surgeries"
            style="width: 100%"
            :header-cell-style="{ background: '#f5f5f5', color: '#333' }"
            :row-style="{ height: '45px' }"
            size="small">
            <el-table-column prop="time" label="手术时间" min-width="100" align="center"></el-table-column>
            <el-table-column prop="patient" label="患者姓名" min-width="100" align="center"></el-table-column>
            <el-table-column prop="procedure" label="手术类型" min-width="120" align="center"></el-table-column>
            <el-table-column prop="room" label="手术室" min-width="90" align="center"></el-table-column>
            <el-table-column label="状态" min-width="90" align="center">
              <template #default="scope">
                <el-tag :type="getStatusType(scope.row.status)" size="small">
                  {{ scope.row.statusText }}
                </el-tag>
              </template>
            </el-table-column>
          </el-table>
        </div>
      </div>

    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const surgeriesExpanded = ref(true);
const assessmentsExpanded = ref(true);
const equipmentExpanded = ref(true);
const searchDate = ref('');
const searchName = ref('');

const toggleAllSections = () => {
  const allExpanded = surgeriesExpanded.value && assessmentsExpanded.value && equipmentExpanded.value;
  if (allExpanded) {
    surgeriesExpanded.value = false;
    assessmentsExpanded.value = false;
    equipmentExpanded.value = false;
  } else {
    surgeriesExpanded.value = true;
    assessmentsExpanded.value = true;
    equipmentExpanded.value = true;
  }
};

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

const getStatusType = (status: string) => {
  const typeMap = {
    'preparing': 'warning',
    'scheduled': 'primary',
    'confirmed': 'success'
  }
  return typeMap[status as keyof typeof typeMap] || ''
}

const filterSurgeries = () => {
  // 过滤逻辑可以在这里实现
  // 目前数据是静态的，实际应用中可以根据searchDate和searchName过滤数据
  console.log('过滤条件:', { date: searchDate.value, name: searchName.value })
}
</script>

<style scoped>
.doctor-home-page {
  min-height: 100vh;
  background: #ffffff;
  color: #333;
  padding: 20px;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 15px;
  padding: 20px;
  color: white;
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

.global-controls {
  text-align: center;
  margin-bottom: 20px;
}

.global-toggle-btn {
  background: linear-gradient(90deg, #00d2ff, #3a7bd5);
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 25px;
  cursor: pointer;
  font-size: 1em;
  transition: all 0.3s ease;
  box-shadow: 0 0 10px rgba(0, 210, 255, 0.2);
}

.global-toggle-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 0 20px rgba(0, 210, 255, 0.5);
}

.content {
  display: grid;
  grid-template-columns: 1fr;
  gap: 20px;
}

.section {
  background: linear-gradient(135deg,
    rgba(0, 105, 224, 0.08),
    rgba(0, 56, 148, 0.08)
  );
  border-radius: 15px;
  padding: 20px;
  color: #333;
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid rgba(255, 255, 255, 0.3);
  padding-bottom: 10px;
  margin-bottom: 15px;
}

.section-header h2 {
  margin: 0;
}

.toggle-btn {
  background: none;
  border: none;
  color: #333;
  cursor: pointer;
  font-size: 1.2em;
  padding: 5px;
  border-radius: 5px;
  transition: background 0.3s;
}

.toggle-btn:hover {
  background: rgba(0, 0, 0, 0.1);
}

/* 搜索过滤器样式 */
.search-filters {
  display: flex;
  align-items: center;
  margin-bottom: 15px;
  padding: 10px;
  background: rgba(255, 255, 255, 0.8);
  border-radius: 8px;
  border: 1px solid rgba(0, 0, 0, 0.1);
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
