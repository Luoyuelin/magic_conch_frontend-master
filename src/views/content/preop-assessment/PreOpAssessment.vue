<template>
  <div class="pre-op-assessment">
    <div class="header">
      <h2>术前评估</h2>
      <div class="stats">
        <span>今日待评估: {{ pendingAssessments.length }}</span>
        <span>已完成评估: {{ completedAssessments.length }}</span>
        <span>高风险患者: {{ highRiskPatients.length }}</span>
      </div>
    </div>

    <div class="filters">
      <el-select v-model="statusFilter" placeholder="筛选状态" size="small" @change="filterPatients" style="width: 120px;">
        <el-option label="全部" value="all"></el-option>
        <el-option label="待评估" value="pending"></el-option>
        <el-option label="评估中" value="in-progress"></el-option>
        <el-option label="已完成" value="completed"></el-option>
      </el-select>
      <el-input
        v-model="searchText"
        placeholder="搜索患者姓名或手术类型"
        size="small"
        @input="filterPatients"
        style="width: 250px; margin-left: 15px;">
        <template #prefix>
          <el-icon><Search /></el-icon>
        </template>
      </el-input>
    </div>

    <div class="table-container">
      <el-table
        :data="filteredPatients"
        style="width: 100%"
        :header-cell-style="{ background: '#f5f5f5', color: '#333' }"
        :row-style="{ height: '45px' }"
        size="small"
        @selection-change="handleSelectionChange">
        <el-table-column type="selection" width="55" align="center"></el-table-column>
        <el-table-column label="编号" min-width="60" align="center">
          <template #default="scope">
            {{ scope.$index + 1 }}
          </template>
        </el-table-column>
        <el-table-column prop="surgeryDate" label="日期" min-width="100" align="center"></el-table-column>
        <el-table-column label="医疗单元" min-width="90" align="center">
          <template #default="scope">
            {{ getMedicalUnit(scope.row.bedNumber) }}
          </template>
        </el-table-column>
        <el-table-column prop="bedNumber" label="床号" min-width="70" align="center"></el-table-column>
        <el-table-column label="患者" min-width="80" align="center">
          <template #default="scope">
            <span class="patient-name" @click="viewPatientDetails(scope.row)">
              {{ scope.row.name }}
            </span>
          </template>
        </el-table-column>
        <el-table-column label="手术间" min-width="80" align="center">
          <template #default="scope">
            {{ getOperatingRoom(scope.row) }}
          </template>
        </el-table-column>
        <el-table-column prop="surgeryType" label="拟实施手术" min-width="120" align="center"></el-table-column>
        <el-table-column label="术前诊断" min-width="120" align="center">
          <template #default="scope">
            {{ getPreoperativeDiagnosis(scope.row) }}
          </template>
        </el-table-column>
        <el-table-column prop="surgeon" label="主刀医生" min-width="90" align="center"></el-table-column>
        <el-table-column label="评估状态" min-width="90" align="center">
          <template #default="scope">
            <el-tag :type="getStatusType(scope.row.status)" size="small">
              {{ getStatusText(scope.row.status) }}
            </el-tag>
          </template>
        </el-table-column>
      </el-table>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { ElMessage } from 'element-plus'
import { Search } from '@element-plus/icons-vue'

const statusFilter = ref('all')
const searchText = ref('')
const selectedPatients = ref([])

const patients = ref([
  {
    id: 1,
    name: '李先生',
    age: 45,
    gender: '男',
    bedNumber: 'A-101',
    surgeryType: '阑尾切除术',
    surgeryDate: '2025-10-20',
    surgeon: '王主任',
    duration: 1.5,
    medicalHistory: ['高血压', '糖尿病'],
    status: 'pending',
    riskLevel: 'medium'
  },
  {
    id: 2,
    name: '王女士',
    age: 32,
    gender: '女',
    bedNumber: 'B-205',
    surgeryType: '胆囊切除术',
    surgeryDate: '2025-10-20',
    surgeon: '李主任',
    duration: 2.0,
    medicalHistory: ['过敏史'],
    status: 'in-progress',
    riskLevel: 'low'
  },
  {
    id: 3,
    name: '赵先生',
    age: 58,
    gender: '男',
    bedNumber: 'C-112',
    surgeryType: '胃部手术',
    surgeryDate: '2025-10-21',
    surgeon: '张主任',
    duration: 3.0,
    medicalHistory: ['心脏病', '高血压', '肾功能不全'],
    status: 'pending',
    riskLevel: 'high'
  },
  {
    id: 4,
    name: '孙女士',
    age: 28,
    gender: '女',
    bedNumber: 'A-203',
    surgeryType: '膝关节置换',
    surgeryDate: '2025-10-21',
    surgeon: '刘主任',
    duration: 4.0,
    medicalHistory: ['哮喘'],
    status: 'completed',
    riskLevel: 'medium'
  },
  {
    id: 5,
    name: '周先生',
    age: 65,
    gender: '男',
    bedNumber: 'D-308',
    surgeryType: '前列腺手术',
    surgeryDate: '2025-10-22',
    surgeon: '陈主任',
    duration: 2.5,
    medicalHistory: ['高血压', '心脏病', '前列腺肥大'],
    status: 'pending',
    riskLevel: 'high'
  }
])

const filteredPatients = computed(() => {
  let filtered = patients.value

  // 状态筛选
  if (statusFilter.value !== 'all') {
    filtered = filtered.filter(patient => patient.status === statusFilter.value)
  }

  // 搜索筛选
  if (searchText.value) {
    const search = searchText.value.toLowerCase()
    filtered = filtered.filter(patient =>
      patient.name.toLowerCase().includes(search) ||
      patient.surgeryType.toLowerCase().includes(search)
    )
  }

  return filtered
})

const pendingAssessments = computed(() =>
  patients.value.filter(patient => patient.status === 'pending')
)

const completedAssessments = computed(() =>
  patients.value.filter(patient => patient.status === 'completed')
)

const highRiskPatients = computed(() =>
  patients.value.filter(patient => patient.riskLevel === 'high')
)

const getStatusText = (status: string) => {
  const statusMap = {
    'pending': '待评估',
    'in-progress': '评估中',
    'completed': '已完成'
  }
  return statusMap[status as keyof typeof statusMap] || status
}

const getRiskText = (risk: string) => {
  const riskMap = {
    'low': '低风险',
    'medium': '中风险',
    'high': '高风险'
  }
  return riskMap[risk as keyof typeof riskMap] || risk
}

const getRiskType = (risk: string) => {
  const typeMap = {
    'low': 'success',
    'medium': 'warning',
    'high': 'danger'
  }
  return typeMap[risk as keyof typeof typeMap] || ''
}

const getStatusType = (status: string) => {
  const typeMap = {
    'pending': 'warning',
    'in-progress': 'primary',
    'completed': 'success'
  }
  return typeMap[status as keyof typeof typeMap] || ''
}

const filterPatients = () => {
  // 筛选逻辑已在computed中实现
}

const startAssessment = (patient: any) => {
  patient.status = 'in-progress'
  ElMessage.success(`开始评估患者 ${patient.name}`)
}

const completeAssessment = (patient: any) => {
  patient.status = 'completed'
  ElMessage.success(`完成评估患者 ${patient.name}`)
}

const viewPatientDetails = (patient: any) => {
  // 调用全局方法切换到患者详情页面
  if ((window as any).switchToPatientDetail) {
    (window as any).switchToPatientDetail()
  }
}

const viewDetails = (patient: any) => {
  ElMessage.info(`查看患者 ${patient.name} 的详细信息`)
}

const handleSelectionChange = (selection: any[]) => {
  selectedPatients.value = selection
  console.log('选中的患者:', selection)
}

const getMedicalUnit = (bedNumber: string) => {
  // 根据床号提取医疗单元
  const unitMap: { [key: string]: string } = {
    'A': '外科一区',
    'B': '外科二区',
    'C': '内科一区',
    'D': '内科二区'
  }
  const unit = bedNumber.charAt(0)
  return unitMap[unit] || '未知单元'
}

const getOperatingRoom = (patient: any) => {
  // 根据手术类型分配手术间
  const roomMap: { [key: string]: string } = {
    '阑尾切除术': '手术室1',
    '胆囊切除术': '手术室2',
    '胃部手术': '手术室3',
    '膝关节置换': '手术室4',
    '前列腺手术': '手术室5'
  }
  return roomMap[patient.surgeryType] || '待分配'
}

const getPreoperativeDiagnosis = (patient: any) => {
  // 根据既往史生成术前诊断
  if (patient.medicalHistory && patient.medicalHistory.length > 0) {
    return patient.medicalHistory.join('、')
  }
  return '无特殊既往史'
}

onMounted(() => {
  // 初始化数据
})
</script>

<style scoped>
.pre-op-assessment {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 15px;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  padding: 15px;
  backdrop-filter: blur(10px);
}

.header h2 {
  margin: 0;
  font-size: 1.8em;
  font-weight: bold;
  color: #81C784;
}

.stats {
  display: flex;
  gap: 15px;
  font-size: 0.9em;
}

.stats span {
  background: rgba(255, 255, 255, 0.1);
  padding: 8px 12px;
  border-radius: 6px;
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.filters {
  display: flex;
  align-items: center;
  margin-bottom: 15px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 8px;
  padding: 12px;
  backdrop-filter: blur(10px);
}

.table-container {
  background: rgba(255, 255, 255, 0.98);
  border-radius: 10px;
  padding: 15px;
  backdrop-filter: blur(10px);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  position: relative;
  z-index: 1;
  min-height: 400px;
}

.basic-info {
  font-size: 0.85em;
  line-height: 1.4;
}

.bed-number {
  color: #666;
  font-weight: 500;
}

.medical-history {
  display: flex;
  flex-wrap: wrap;
  gap: 4px;
  justify-content: center;
}

.history-tag {
  background: #E3F2FD;
  color: #1976D2;
  padding: 2px 6px;
  border-radius: 8px;
  font-size: 0.75em;
  border: 1px solid #BBDEFB;
}

.more-tag {
  background: #FFF3E0;
  color: #F57C00;
  padding: 2px 6px;
  border-radius: 8px;
  font-size: 0.75em;
  font-weight: bold;
}

.patient-name {
  color: #1976D2;
  cursor: pointer;
  text-decoration: none;
  font-weight: 500;
  transition: color 0.3s ease;
}

.patient-name:hover {
  color: #0D47A1;
  text-decoration: underline;
}

@media (max-width: 768px) {
  .header {
    flex-direction: column;
    text-align: center;
  }

  .stats {
    margin-top: 15px;
    flex-wrap: wrap;
    justify-content: center;
  }

  .filters {
    flex-direction: column;
    gap: 10px;
  }

  .filters .el-input {
    margin-left: 0 !important;
    width: 100% !important;
  }
}
</style>
