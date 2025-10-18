<template>
  <div class="patient-detail-container">
    <!-- 左侧导航面板 -->
    <div class="nav-panel">
      <div class="back-button-container">
        <button class="back-btn" @click="goBack">
          返回列表
          <el-icon class="back-icon">
            <ArrowLeft/>
          </el-icon>
        </button>
      </div>
      <div class="patient-summary">
        <div class="patient-avatar">
          <img src="@/assets/images/user.png" alt="Patient Avatar">
        </div>
        <div class="patient-basic">
          <h3>{{ patient.name }}</h3>
          <p>{{ patient.age }}岁 {{ patient.gender }}</p>
          <p>床号: {{ patient.bedNumber }}</p>
          <el-tag :type="getStatusType(patient.status)" size="small">
            {{ getStatusText(patient.status) }}
          </el-tag>
        </div>
      </div>
      <div class="quick-nav">
        <h4>快速导航</h4>
        <ul class="nav-list">
          <li @click="scrollToSection('basic-info')" :class="{ active: activeSection === 'basic-info' }">
            基本信息
          </li>
          <li @click="scrollToSection('surgery-info')" :class="{ active: activeSection === 'surgery-info' }">
            手术信息
          </li>
          <li @click="scrollToSection('medical-history')" :class="{ active: activeSection === 'medical-history' }">
            既往史
          </li>
          <li @click="scrollToSection('preoperative-checks')" :class="{ active: activeSection === 'preoperative-checks' }">
            术前检查
          </li>
          <li @click="scrollToSection('risk-assessment')" :class="{ active: activeSection === 'risk-assessment' }">
            风险评估
          </li>
          <li @click="scrollToSection('preoperative-prep')" :class="{ active: activeSection === 'preoperative-prep' }">
            术前准备
          </li>
        </ul>
      </div>
    </div>

    <!-- 右侧病历单内容 -->
    <div class="medical-record-wrapper">
      <div class="medical-record-panel">
        <div class="record-header">
          <div class="hospital-info">
            <h1>北京协和医院</h1>
            <h2>麻醉科术前评估单</h2>
          </div>
          <div class="record-info">
            <p>评估日期: {{ new Date().toLocaleDateString('zh-CN') }}</p>
            <p>评估医生: {{ currentDoctor }}</p>
          </div>
        </div>

        <div class="record-content" ref="recordContentRef">
          <!-- 基本信息 -->
          <div id="basic-info" class="record-section">
            <h3 class="section-title">一、基本信息</h3>
            <div class="info-table">
              <table>
                <tr>
                  <td class="label">姓名:</td>
                  <td class="value">{{ patient.name }}</td>
                  <td class="label">年龄:</td>
                  <td class="value">{{ patient.age }}岁</td>
                  <td class="label">性别:</td>
                  <td class="value">{{ patient.gender }}</td>
                </tr>
                <tr>
                  <td class="label">床号:</td>
                  <td class="value">{{ patient.bedNumber }}</td>
                  <td class="label">联系电话:</td>
                  <td class="value">{{ patient.phone || '未填写' }}</td>
                  <td class="label">紧急联系人:</td>
                  <td class="value">{{ patient.emergencyContact || '未填写' }}</td>
                </tr>
              </table>
            </div>
          </div>

          <!-- 手术信息 -->
          <div id="surgery-info" class="record-section">
            <h3 class="section-title">二、手术信息</h3>
            <div class="info-table">
              <table>
                <tr>
                  <td class="label">手术类型:</td>
                  <td class="value">{{ patient.surgeryType }}</td>
                  <td class="label">手术日期:</td>
                  <td class="value">{{ patient.surgeryDate }}</td>
                  <td class="label">手术医生:</td>
                  <td class="value">{{ patient.surgeon }}</td>
                </tr>
                <tr>
                  <td class="label">预计时长:</td>
                  <td class="value">{{ patient.duration }} 小时</td>
                  <td class="label">手术室:</td>
                  <td class="value">{{ patient.room || '待分配' }}</td>
                  <td class="label">麻醉方式:</td>
                  <td class="value">{{ patient.anesthesiaType || '待确定' }}</td>
                </tr>
              </table>
            </div>
          </div>

          <!-- 既往史 -->
          <div id="medical-history" class="record-section">
            <h3 class="section-title">三、既往史</h3>
            <div class="medical-history-content">
              <div v-if="patient.medicalHistory.length === 0" class="no-history">
                无既往史记录
              </div>
              <div v-else class="history-list">
                <div class="history-item" v-for="condition in patient.medicalHistory" :key="condition">
                  <span class="bullet">•</span>
                  {{ condition }}
                </div>
              </div>
            </div>
          </div>

          <!-- 术前检查 -->
          <div id="preoperative-checks" class="record-section">
            <h3 class="section-title">四、术前检查</h3>
            <div class="checks-content">
              <div class="check-item" v-for="check in preoperativeChecks" :key="check.id">
                <div class="check-box">
                  <el-checkbox v-model="check.completed" :disabled="!check.required" size="large">
                    {{ check.name }}
                  </el-checkbox>
                </div>
                <div class="check-status">
                  <span :class="{ completed: check.completed, pending: !check.completed }">
                    {{ check.completed ? '✓ 已完成' : '○ 待完成' }}
                  </span>
                </div>
              </div>
            </div>
          </div>

          <!-- 风险评估 -->
          <div id="risk-assessment" class="record-section">
            <h3 class="section-title">五、风险评估</h3>
            <div class="risk-content">
              <div class="risk-level-row">
                <label>麻醉风险等级:</label>
                <el-tag :type="getRiskType(patient.riskLevel)" size="large">
                  {{ getRiskText(patient.riskLevel) }}
                </el-tag>
              </div>
              <div class="risk-factors-row">
                <label>风险因素:</label>
                <div class="factors-display">
                  <span v-for="factor in patient.riskFactors" :key="factor" class="factor-chip">
                    {{ factor }}
                  </span>
                </div>
              </div>
              <div class="assessment-notes-row">
                <label>评估备注:</label>
                <div class="notes-content">
                  {{ patient.assessmentNotes || '暂无备注' }}
                </div>
              </div>

              <!-- AI评估区域 -->
              <div class="ai-assessment-section">
                <div class="ai-button-row">
                  <el-button
                    v-if="!aiAssessmentResult"
                    type="primary"
                    @click="runAIAnalysis"
                    :loading="aiLoading"
                    size="small">
                    AI智能评估
                  </el-button>
                </div>

                <div v-if="aiAssessmentResult" class="ai-result-section">
                  <h4>AI智能评估结果</h4>
                  <div class="ai-result-content">
                    <div class="ai-risk-level">
                      <span>AI评估等级:</span>
                      <el-tag :type="getRiskType(aiAssessmentResult.riskLevel)" size="small">
                        {{ getRiskText(aiAssessmentResult.riskLevel) }}
                      </el-tag>
                    </div>
                    <div class="ai-factors">
                      <strong>识别风险因素:</strong>
                      <ul>
                        <li v-for="factor in aiAssessmentResult.riskFactors" :key="factor">{{ factor }}</li>
                      </ul>
                    </div>
                    <div class="ai-recommendations">
                      <strong>麻醉建议:</strong>
                      <ul>
                        <li v-for="rec in aiAssessmentResult.recommendations" :key="rec">{{ rec }}</li>
                      </ul>
                    </div>
                    <div class="ai-confidence">
                      <strong>评估置信度:</strong>
                      <el-progress
                        :percentage="aiAssessmentResult.confidence"
                        :color="getConfidenceColor(aiAssessmentResult.confidence)"
                        :show-text="false"
                        style="width: 200px;">
                      </el-progress>
                      <span class="confidence-text">{{ aiAssessmentResult.confidence }}%</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- 术前准备 -->
          <div id="preoperative-prep" class="record-section">
            <h3 class="section-title">六、术前准备</h3>
            <div class="preparation-content">
              <div class="prep-category" v-for="prep in preoperativePrep" :key="prep.id">
                <div class="category-header">
                  <h5>{{ prep.category }}</h5>
                  <el-tag :type="prep.completed ? 'success' : 'warning'" size="small">
                    {{ prep.completed ? '已完成' : '进行中' }}
                  </el-tag>
                </div>
                <ul class="prep-steps">
                  <li v-for="step in prep.steps" :key="step" :class="{ completed: step.completed }">
                    {{ step.text }}
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>

        <!-- 操作按钮区域 -->
        <div class="record-actions">
          <el-button
            v-if="patient.status === 'pending'"
            type="primary"
            size="large"
            @click="startAssessment">
            开始评估
          </el-button>
          <el-button
            v-if="patient.status === 'in-progress'"
            type="success"
            size="large"
            @click="completeAssessment">
            完成评估
          </el-button>
          <el-button
            type="info"
            size="large"
            @click="printReport">
            打印报告
          </el-button>
          <el-button
            type="warning"
            size="large"
            @click="editPatient">
            编辑信息
          </el-button>
        </div>

        <!-- 页脚 -->
        <div class="record-footer">
          <p>评估医生签名: ____________________ 日期: _______________</p>
          <p>注: 本评估单仅供参考，具体麻醉方案以术前访视为准</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { ElMessage } from 'element-plus'

const router = useRouter()

// AI评估相关状态
const aiLoading = ref(false)
const aiAssessmentResult = ref(null)

// 导航相关状态
const activeSection = ref('basic-info')
const recordContentRef = ref(null)
const currentDoctor = ref('张医生')

// 模拟患者数据（实际应用中应该从路由参数或API获取）
const patient = ref({
  id: 1,
  name: '李先生',
  age: 45,
  gender: '男',
  bedNumber: 'A-101',
  phone: '13800138000',
  emergencyContact: '李太太 13900139000',
  surgeryType: '阑尾切除术',
  surgeryDate: '2025-10-20',
  surgeon: '王主任',
  duration: 1.5,
  room: '手术室1',
  anesthesiaType: '全身麻醉',
  medicalHistory: ['高血压', '糖尿病'],
  status: 'pending',
  riskLevel: 'medium',
  riskFactors: ['高血压', '糖尿病', '年龄较大'],
  assessmentNotes: '患者血压控制良好，血糖稳定。建议术前继续降压治疗。'
})

// 术前检查清单
const preoperativeChecks = ref([
  { id: 1, name: '血常规检查', completed: true, required: true },
  { id: 2, name: '生化检查', completed: true, required: true },
  { id: 3, name: '心电图检查', completed: false, required: true },
  { id: 4, name: '胸部X光', completed: true, required: true },
  { id: 5, name: '凝血功能', completed: false, required: true },
  { id: 6, name: '尿常规', completed: true, required: false }
])

// 术前准备
const preoperativePrep = ref([
  {
    id: 1,
    category: '饮食准备',
    completed: true,
    steps: [
      { text: '术前12小时禁食', completed: true },
      { text: '术前6小时禁饮', completed: true },
      { text: '遵医嘱调整降压药', completed: true }
    ]
  },
  {
    id: 2,
    category: '药物调整',
    completed: false,
    steps: [
      { text: '继续使用降压药', completed: true },
      { text: '遵医嘱调整降糖药', completed: false },
      { text: '停用抗凝药', completed: false }
    ]
  },
  {
    id: 3,
    category: '心理准备',
    completed: false,
    steps: [
      { text: '了解手术过程', completed: true },
      { text: '签署知情同意书', completed: false },
      { text: '家属沟通', completed: false }
    ]
  }
])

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

const goBack = () => {
  // 调用全局方法切换回术前评估列表
  if ((window as any).switchToPreOpAssessment) {
    (window as any).switchToPreOpAssessment()
  } else {
    // 如果全局方法不存在，则使用路由跳转
    router.push('/main')
  }
}

const startAssessment = () => {
  patient.value.status = 'in-progress'
  ElMessage.success('开始评估患者')
}

const completeAssessment = () => {
  patient.value.status = 'completed'
  ElMessage.success('评估完成')
}

const printReport = () => {
  ElMessage.info('打印功能开发中')
}

const runAIAnalysis = async () => {
  aiLoading.value = true

  // 基于患者信息生成个性化AI评估
  const patientInfo = patient.value
  let riskLevel = 'low'
  let riskFactors = []
  let recommendations = []
  let confidence = 85

  // 分析年龄风险
  if (patientInfo.age > 65) {
    riskFactors.push('年龄超过65岁')
    riskLevel = 'high'
  } else if (patientInfo.age > 45) {
    riskFactors.push('年龄超过45岁')
    if (riskLevel === 'low') riskLevel = 'medium'
  }

  // 分析既往史风险
  if (patientInfo.medicalHistory.includes('高血压')) {
    riskFactors.push('高血压史')
    if (riskLevel === 'low') riskLevel = 'medium'
    recommendations.push('术前需完善心血管评估')
    recommendations.push('建议术中监测动脉血压')
  }

  if (patientInfo.medicalHistory.includes('糖尿病')) {
    riskFactors.push('糖尿病史')
    if (riskLevel === 'low') riskLevel = 'medium'
    recommendations.push('术前评估血糖控制情况')
    recommendations.push('术中监测血糖变化')
  }

  if (patientInfo.medicalHistory.includes('心脏病')) {
    riskFactors.push('心脏病史')
    riskLevel = 'high'
    recommendations.push('建议使用全身麻醉，避免椎管内麻醉')
    recommendations.push('术中加强心电监测')
  }

  if (patientInfo.medicalHistory.includes('肾功能不全')) {
    riskFactors.push('肾功能不全')
    riskLevel = 'high'
    recommendations.push('术前评估肾功能')
    recommendations.push('避免使用肾毒性药物')
  }

  if (patientInfo.medicalHistory.includes('哮喘')) {
    riskFactors.push('哮喘史')
    if (riskLevel === 'low') riskLevel = 'medium'
    recommendations.push('术前评估呼吸功能')
    recommendations.push('准备支气管扩张剂')
  }

  if (patientInfo.medicalHistory.includes('过敏史')) {
    riskFactors.push('过敏史')
    recommendations.push('详细询问过敏史')
    recommendations.push('准备过敏急救药品')
  }

  // 分析手术类型风险
  if (patientInfo.surgeryType.includes('心脏') || patientInfo.surgeryType.includes('血管')) {
    riskFactors.push('心脏血管手术')
    riskLevel = 'high'
    recommendations.push('术中加强血流动力学监测')
  }

  if (patientInfo.duration > 3) {
    riskFactors.push('手术时长较长')
    if (riskLevel === 'low') riskLevel = 'medium'
    recommendations.push('建议延长术后监测时间')
  }

  // 如果没有识别到风险因素，添加基础建议
  if (riskFactors.length === 0) {
    riskFactors.push('无明显高风险因素')
    recommendations.push('常规麻醉监测')
    recommendations.push('术后常规镇痛')
  }

  // 确保至少有基本建议
  if (recommendations.length === 0) {
    recommendations.push('常规麻醉管理')
    recommendations.push('术后加强护理')
  }

  // 根据风险等级调整置信度
  if (riskLevel === 'high') {
    confidence = Math.min(confidence + 10, 95)
  } else if (riskLevel === 'medium') {
    confidence = Math.min(confidence + 5, 90)
  }

  // 模拟AI分析过程
  setTimeout(() => {
    aiAssessmentResult.value = {
      riskLevel,
      riskFactors,
      recommendations,
      confidence
    }

    aiLoading.value = false
    ElMessage.success('AI评估完成')
  }, 2000)
}

const getConfidenceColor = (confidence: number) => {
  if (confidence >= 80) return '#4CAF50'
  if (confidence >= 60) return '#FF9800'
  return '#F44336'
}

const scrollToSection = (sectionId: string) => {
  activeSection.value = sectionId
  const element = document.getElementById(sectionId)
  if (element && recordContentRef.value) {
    element.scrollIntoView({ behavior: 'smooth', block: 'start' })
  }
}

const editPatient = () => {
  ElMessage.info('编辑功能开发中')
}

onMounted(() => {
  // 从路由参数获取患者ID，实际应用中需要实现
  // const patientId = route.params.id
  // fetchPatientDetails(patientId)
})
</script>

<style scoped>
/* 整体容器 - 类似ChatPage的左右分栏布局 */
.patient-detail-container {
  display: flex;
  height: 100vh;
  font-family: Arial, sans-serif;
}

/* 左侧导航面板 */
.nav-panel {
  width: 280px;
  background: linear-gradient(135deg, rgba(230, 240, 255, 0.01), rgba(240, 230, 255, 0.01));
  background-color: #ffffff;
  padding: 20px;
  overflow-y: auto;
  border-right: 1px solid #e0e0e0;
}

.back-button-container {
  margin-bottom: 20px;
}

.back-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  padding: 10px;
  background: linear-gradient(to right, #0069e0, #0052bc);
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: opacity 0.3s;
  font-size: 14px;
}

.back-btn:hover {
  opacity: 0.9;
}

.back-icon {
  margin-left: 8px;
}

.patient-summary {
  display: flex;
  align-items: center;
  margin-bottom: 20px;
  padding: 15px;
  background: #f8f9fa;
  border-radius: 8px;
  border: 1px solid #e9ecef;
}

.patient-avatar {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  background-color: #ffffff;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 15px;
  overflow: hidden;
}

.patient-avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 50%;
}

.patient-basic h3 {
  margin: 0 0 5px 0;
  color: #333;
  font-size: 16px;
}

.patient-basic p {
  margin: 2px 0;
  color: #666;
  font-size: 14px;
}

.quick-nav {
  margin-top: 20px;
}

.quick-nav h4 {
  margin: 0 0 15px 0;
  color: #333;
  font-size: 16px;
  font-weight: bold;
}

.nav-list {
  list-style-type: none;
  padding: 0;
  margin: 0;
}

.nav-list li {
  padding: 10px 15px;
  margin-bottom: 5px;
  cursor: pointer;
  border-radius: 6px;
  transition: background-color 0.3s;
  font-size: 14px;
  color: #666;
}

.nav-list li:hover,
.nav-list li.active {
  background-color: rgba(0, 105, 224, 0.15);
  color: #0052bc;
}

/* 右侧病历单内容 */
.medical-record-wrapper {
  flex: 1;
  display: flex;
  flex-direction: column;
  background: linear-gradient(135deg,
  rgba(0, 105, 224, 0.08),
  rgba(0, 56, 148, 0.08)
  );
  overflow-y: auto;
  padding: 0;
}

.medical-record-panel {
  flex: 1;
  margin: 10px;
  background-color: #ffffff;
  border-radius: 8px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.1);
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

/* 病历单头部 */
.record-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 20px 30px;
  text-align: center;
  position: relative;
}

.hospital-info h1 {
  margin: 0 0 8px 0;
  font-size: 22px;
  font-weight: bold;
  line-height: 1.2;
}

.hospital-info h2 {
  margin: 0;
  font-size: 16px;
  opacity: 0.9;
  line-height: 1.3;
}

.record-info {
  margin-top: 15px;
  font-size: 13px;
  display: flex;
  justify-content: space-between;
  max-width: 400px;
  margin-left: auto;
  margin-right: auto;
}

.record-info p {
  margin: 3px 0;
  opacity: 0.9;
}

/* 病历单内容 */
.record-content {
  padding: 30px;
  max-height: calc(100vh - 200px);
  overflow-y: auto;
}

.record-section {
  margin-bottom: 30px;
  page-break-inside: avoid;
}

.section-title {
  font-size: 18px;
  color: #333;
  margin: 0 0 15px 0;
  padding-bottom: 8px;
  border-bottom: 2px solid #0069e0;
  font-weight: bold;
}

/* 信息表格样式 */
.info-table table {
  width: 100%;
  border-collapse: collapse;
  margin-bottom: 15px;
}

.info-table td {
  padding: 8px 12px;
  border: 1px solid #e0e0e0;
  font-size: 14px;
}

.info-table .label {
  background-color: #f8f9fa;
  font-weight: bold;
  color: #333;
  width: 120px;
  text-align: right;
}

.info-table .value {
  background-color: #ffffff;
  color: #666;
}

/* 既往史样式 */
.medical-history-content {
  padding: 15px;
  background: #f8f9fa;
  border-radius: 6px;
  border: 1px solid #e9ecef;
}

.no-history {
  color: #999;
  font-style: italic;
  text-align: center;
  margin: 0;
}

.history-list {
  margin: 0;
  padding: 0;
  list-style: none;
}

.history-item {
  display: flex;
  align-items: center;
  padding: 8px 0;
  border-bottom: 1px solid #e9ecef;
}

.history-item:last-child {
  border-bottom: none;
}

.bullet {
  color: #FF9800;
  font-weight: bold;
  margin-right: 10px;
  font-size: 16px;
}

/* 术前检查样式 */
.checks-content {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.check-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px;
  background: #f8f9fa;
  border-radius: 6px;
  border: 1px solid #e9ecef;
}

.check-box {
  flex: 1;
}

.check-status {
  font-size: 12px;
  font-weight: bold;
  padding: 4px 8px;
  border-radius: 12px;
  min-width: 60px;
  text-align: center;
}

.check-status.completed {
  background: #4CAF50;
  color: white;
}

.check-status.pending {
  background: #FF9800;
  color: white;
}

/* 风险评估样式 */
.risk-content {
  padding: 20px;
  background: #f8f9fa;
  border-radius: 8px;
  border: 1px solid #e9ecef;
}

.risk-level-row,
.risk-factors-row,
.assessment-notes-row {
  margin-bottom: 15px;
}

.risk-level-row label,
.risk-factors-row label,
.assessment-notes-row label {
  font-weight: bold;
  color: #333;
  display: block;
  margin-bottom: 8px;
}

.factors-display {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.factor-chip {
  background: #FFF3E0;
  color: #F57C00;
  padding: 4px 8px;
  border-radius: 12px;
  font-size: 12px;
  border: 1px solid #FFCC02;
}

.notes-content {
  padding: 10px;
  background: white;
  border-radius: 4px;
  border: 1px solid #e0e0e0;
  min-height: 60px;
  line-height: 1.5;
}

/* AI评估样式 */
.ai-assessment-section {
  margin-top: 20px;
  padding-top: 20px;
  border-top: 1px solid #e0e0e0;
}

.ai-button-row {
  text-align: center;
  margin-bottom: 20px;
}

.ai-result-section h4 {
  color: #333;
  margin: 0 0 15px 0;
  font-size: 16px;
}

.ai-result-content {
  padding: 20px;
  background: white;
  border-radius: 8px;
  border: 1px solid #e0e0e0;
}

.ai-risk-level {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 15px;
}

.ai-factors,
.ai-recommendations,
.ai-confidence {
  margin-bottom: 15px;
}

.ai-factors strong,
.ai-recommendations strong,
.ai-confidence strong {
  color: #F57C00;
  display: block;
  margin-bottom: 8px;
}

.ai-factors ul,
.ai-recommendations ul {
  margin: 0;
  padding-left: 20px;
}

.ai-factors li,
.ai-recommendations li {
  margin-bottom: 5px;
  line-height: 1.4;
}

/* 术前准备样式 */
.preparation-content {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.prep-category {
  padding: 15px;
  background: #f8f9fa;
  border-radius: 6px;
  border: 1px solid #e9ecef;
}

.category-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.category-header h5 {
  margin: 0;
  color: #333;
  font-size: 16px;
}

.prep-steps {
  list-style: none;
  padding: 0;
  margin: 0;
}

.prep-steps li {
  padding: 6px 0;
  position: relative;
  padding-left: 20px;
  font-size: 14px;
}

.prep-steps li:before {
  content: '•';
  color: #4CAF50;
  font-weight: bold;
  position: absolute;
  left: 0;
}

.prep-steps li.completed {
  color: #4CAF50;
  text-decoration: line-through;
}

/* 操作按钮区域 */
.record-actions {
  padding: 20px 30px;
  background: #f8f9fa;
  border-top: 1px solid #e0e0e0;
  display: flex;
  justify-content: center;
  gap: 15px;
  flex-wrap: wrap;
}

/* 页脚 */
.record-footer {
  padding: 15px 30px;
  background: #f8f9fa;
  border-top: 1px solid #e0e0e0;
  text-align: center;
  font-size: 12px;
  color: #666;
}

.record-footer p {
  margin: 5px 0;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .patient-detail-container {
    flex-direction: column;
  }

  .nav-panel {
    width: 100%;
    height: auto;
    max-height: 200px;
    border-right: none;
    border-bottom: 1px solid #e0e0e0;
  }

  .medical-record-wrapper {
    padding: 10px;
  }

  .record-header {
    padding: 20px;
  }

  .record-content {
    padding: 20px;
  }

  .info-table .label {
    width: 100px;
    font-size: 12px;
  }

  .record-actions {
    padding: 15px 20px;
  }

  .record-footer {
    padding: 10px 20px;
  }
}
</style>
