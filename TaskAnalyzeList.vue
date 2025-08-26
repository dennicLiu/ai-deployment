<template>
  <div class="app-container">
    <div class="filter-container" style="margin-bottom:20px; float:right">
      <el-select v-model="taskQuery.executor" placeholder="选择执行人员" filterable clearable style="width: 200px"
        class="filter-item" @change="handleFilter">
        <el-option v-for="item in userlist" :key="item" :label="item" :value="item" />
      </el-select>
    </div>

    <el-table :key="tableKey" v-loading="tasklistLoading" :data="taskList" border fit highlight-current-row
      style="width: 100%">
      <el-table-column label="任务">
        <template #default="{ row }">
          {{ row.taskName }}
        </template>
      </el-table-column>
      <el-table-column label="执行版本">
        <template #default="{ row }">
          {{ row.taskVersion }}
        </template>
      </el-table-column>
      <el-table-column label="创建时间">
        <template #default="{ row }">
          {{ row.createTime }}
        </template>
      </el-table-column>
      <el-table-column label="执行进度" width="100">
        <template #default="{ row }">
          {{ row.runProcess }}
        </template>
      </el-table-column>
      <el-table-column label="通过率" width="100">
        <template #default="{ row }">
          {{ row.passRate }}
        </template>
      </el-table-column>
      <el-table-column label="分析进度" width="100">
        <template #default="{ row }">
          {{ row.analysisProcess }}
        </template>
      </el-table-column>
      <el-table-column label="操作" width="100" align="center" class-name="small-padding fixed-width">
        <template #default="{ row }">
          <el-button type="primary" size="mini" @click="handleCaseFilter(row)">
            查看
          </el-button>
        </template>
      </el-table-column>
    </el-table>

    <pagination v-show="total > 0" :total="total" v-model:page="taskQuery.page" v-model:limit="taskQuery.limit"
      @pagination="getList" />

    <el-dialog v-model="dialogMsgsVisible">
      <div align="right" style="margin-bottom: 10px;">
        <a>TaskID: {{ caseQuery.taskId }}；日志仅保留14天</a>
        <el-button v-if="roles.includes('analyzer')" @click="multi_analysis" type="primary" size="mini" style="margin-left: 50px;">
          批量分析
        </el-button>
        <el-button v-if="roles.includes('analyzer')" @click="confirmSelectedAna" type="success" size="mini" style="margin-left: 10px;">
          批量确认
        </el-button>
        <el-button v-if="roles.includes('analyzer')" @click="analysisAllArti" type="primary" size="mini" style="margin-left: 10px;">
          全部分析
        </el-button>
        <el-button v-if="roles.includes('analyzer')" @click="confirmAllAna" type="success" size="mini" style="margin-left: 10px;">
          全部确认
        </el-button>
      </div>
      <div align="left" style="margin-bottom: 10px;">
        <el-input v-model="input_scriptpath" placeholder="脚本路径" class="input-item" style="width: 200px;" />
        <el-input v-model="input_testcase" placeholder="用例名" class="input-item" style="width: 200px;" />
        <el-input v-model="input_failmsg" placeholder="错误信息" class="input-item" style="width: 200px;" />
        <el-input v-model="input_intelfailclass" placeholder="智能分析大类" class="input-item" style="width: 150px;" />
        <el-input v-model="input_intelfailsubclass" placeholder="智能分析小类" class="input-item" style="width: 150px;" />
        <el-button @click="search_GetCases" type="primary" size="middle" style="margin-left: 10px;">
          搜索
        </el-button>
      </div>

      <el-table v-loading="caselistLoading" :data="caseList" height="600" border fit stripe style="width: 100%"
        @selection-change="handleMultiSelection">
        <el-table-column type="selection" width="55" />
        <el-table-column prop="parentPath" label="脚本路径" width="140" />
        <el-table-column prop="name" label="用例名" width="140" />
        <el-table-column prop="description" label="错误信息" width="240" />
        <el-table-column prop="failClass" label="失败大类" width="50" />
        <el-table-column prop="failSubClass" label="失败子类" width="50" />
        <el-table-column prop="remark" label="备注" width="100" />
        <el-table-column prop="intelligentRemark" label="自动分析说明" width="300" />
        <el-table-column prop="intelligentAnalysisFailClass" label="智能分析大类" width="50" />
        <el-table-column prop="intelligentAnalysisFailSubClass" label="智能分析子类" width="50" />
        <el-table-column label="日志" width="50">
          <template #default="{ row }">
            <el-link v-if="row.logLink != null" type="primary" :href="row.logLink" target="_blank">查看</el-link>
          </template>
        </el-table-column>

        <el-table-column v-if="roles.includes('analyzer')" label="操作" align="center" width="150"
          class-name="small-padding fixed-width">
          <template #default="{ row }">
            <div style="display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 8px; width: 100%">
              <el-button v-show="false"></el-button>
              <el-button type="primary" size="mini" @click="handleUpdate(row)" width="80">
                分析
              </el-button>
              <el-button v-if="row.intelligentAnalysisFailClass != ''" @click="confirmAna(row)" type="success" size="mini" width="80">
                确认
              </el-button>
              <el-button type="warning" size="mini" @click="handleQuickRaise(row)" width="80">
                一键提单
              </el-button>
            </div>
          </template>
        </el-table-column>

        <el-table-column v-else label="调试信息" width="150">
          <template #default>
            <span>未显示操作列，当前角色: {{ roles }}</span>
          </template>
        </el-table-column>
      </el-table>
    </el-dialog>

    <!-- 分析界面 -->
    <el-dialog v-model="dialogFormVisible" width="30%">
      <el-form ref="dataFormRef" :model="temp" label-position="left" label-width="120px"
        style="width: 80%; margin-left:50px;">
        <el-form-item label="用例" prop="name">
          <el-input v-model="temp.name" type="textarea" :disabled="true" />
        </el-form-item>
        <el-form-item label="问题大类" prop="failclass">
          <el-select v-model="temp.failClass" class="filter-item" @change="selectFailClass">
            <el-option v-for="item in failClassOptions" :key="item.key" :label="item.key" :value="item.key" />
          </el-select>
        </el-form-item>
        <el-form-item label="问题小类" prop="failsubclass">
          <el-select v-model="temp.failSubClass">
            <el-option v-for="item in failSubClassOptions" :key="item" :label="item" :value="item" />
          </el-select>
        </el-form-item>
        <el-form-item label="结果校验" prop="verification">
          <el-select v-model="temp.verification">
            <el-option v-for="item in verificationOptions" :key="item" :label="item" :value="item" />
          </el-select>
        </el-form-item>
        <el-form-item label="备注" prop="rule">
          <el-input v-model="temp.remark" type="textarea" placeholder="" />
        </el-form-item>
        <el-form-item label="关联变更单" prop="rule">
          <el-input v-model="temp.ecId" type="textarea" placeholder="" />
        </el-form-item>
        <el-form-item v-if="roles.includes('editor')" label="新增分析规则" prop="createrule">
          <el-checkbox v-model="temp.createRule" class="filter-item" />
        </el-form-item>
        <el-form-item v-if="temp.createRule" label="消息规则" prop="rule">
          <el-input v-model="temp.caseRegex" type="textarea" placeholder="填写正则表达式" />
        </el-form-item>
      </el-form>
      <template #footer>
        <div class="dialog-footer">
          <el-button @click="dialogFormVisible = false">
            取消
          </el-button>
          <el-button type="primary" @click="updateCase">
            确认
          </el-button>
        </div>
      </template>
    </el-dialog>

    <!-- 确认界面 -->
    <el-dialog v-model="confirmdialogFormVisible" width="40%">
      <el-form ref="dataFormRef" :model="temp" label-position="left" label-width="120px"
        style="width: 80%; margin-left:50px;">
        <el-form-item label="用例" prop="name">
          <el-input v-model="temp.name" type="textarea" :disabled="true" />
        </el-form-item>
        <el-form-item label="智能分析大类" prop="failClass">
          <el-input v-model="temp.failClass" type="textarea" :disabled="true" />
        </el-form-item>
        <el-form-item label="智能分析小类" prop="failSubClass">
          <el-input v-model="temp.failSubClass" type="textarea" :disabled="true" />
        </el-form-item>
        <el-form-item label="结果校验" prop="verification">
          <el-select v-model="temp.verification">
            <el-option v-for="item in verificationOptions" :key="item" :label="item" :value="item" />
          </el-select>
        </el-form-item>
        <el-form-item v-if="temp.failClass === '产品问题'" label="变更单号" prop="ecId">
          <el-input v-model="temp.ecId" type="textarea" placeholder="" />
          <div style="color: #FF0000; font-size: 13px; margin-top: 5px;">
            注：请在此处输入有效的EC或者zTest单号，无效单号将无法写入zTest
          </div>
        </el-form-item>
      </el-form>
      <template #footer>
        <div class="dialog-footer">
          <el-button @click="confirmdialogFormVisible = false">
            取消
          </el-button>
          <el-button type="primary" @click="confirmUpdateCase">
            确认
          </el-button>
        </div>
      </template>
    </el-dialog>

    <!-- 全部确认界面 -->
    <el-dialog v-model="allconfirmdialogFormVisible" width="50%">
      <el-form ref="dataFormRef" :model="caseQuery" label-position="left" label-width="120px"
        style="width: 80%; margin-left:50px;">
        <el-form-item label="结果校验" prop="verification">
          <el-select v-model="caseQuery.verification">
            <el-option v-for="item in verificationOptions" :key="item" :label="item" :value="item" />
          </el-select>
        </el-form-item>
        <el-form-item label="变更单号" prop="ecId">
          <el-input v-model="caseQuery.ecId" type="textarea" placeholder="" />
          <div style="color: #FF0000; font-size: 13px; margin-top: 5px;">
            注：请在此处输入有效的EC或者zTest单号，无效单号将无法写入zTest
          </div>
          <div style="color: #000000; font-size: 13px; margin-top: 5px;">
            此处输入的变更单号会写入所有智能分析结果为产品问题的错误脚本，其他结果不会写入
          </div>
        </el-form-item>
      </el-form>
      <template #footer>
        <div class="dialog-footer">
          <el-button @click="allconfirmdialogFormVisible = false">
            取消
          </el-button>
          <el-button type="primary" @click="allConfirmUpdateCase">
            确认
          </el-button>
        </div>
      </template>
    </el-dialog>

    <!-- 全部分析界面 -->
    <el-dialog v-model="analysisAlldialogFormVisible" width="30%">
      <el-form ref="dataFormRef" :model="caseQuery" label-position="left" label-width="120px"
        style="width: 80%; margin-left:50px;">
        <el-form-item label="问题大类" prop="failclass">
          <el-select v-model="caseQuery.failClass" class="filter-item" @change="selectFailClass">
            <el-option v-for="item in failClassOptions" :key="item.key" :label="item.key" :value="item.key" />
          </el-select>
        </el-form-item>
        <el-form-item label="问题小类" prop="failsubclass">
          <el-select v-model="caseQuery.failSubClass">
            <el-option v-for="item in failSubClassOptions" :key="item" :label="item" :value="item" />
          </el-select>
        </el-form-item>
        <el-form-item label="结果校验" prop="verification">
          <el-select v-model="caseQuery.verification">
            <el-option v-for="item in verificationOptions" :key="item" :label="item" :value="item" />
          </el-select>
        </el-form-item>
        <el-form-item label="备注" prop="rule">
          <el-input v-model="caseQuery.remark" type="textarea" placeholder="" />
        </el-form-item>
        <el-form-item label="关联变更单" prop="rule">
          <el-input v-model="caseQuery.ecId" type="textarea" placeholder="" />
        </el-form-item>
        <div style="color: #FF0000; font-size: 13px; margin-top: 5px;">
          注：此处输入的变更单号会写入分析结果为产品问题的错误脚本，其他结果不会写入
        </div>
      </el-form>
      <template #footer>
        <div class="dialog-footer">
          <el-button @click="analysisAlldialogFormVisible = false">
            取消
          </el-button>
          <el-button type="primary" @click="allUpdateCase">
            确认
          </el-button>
        </div>
      </template>
    </el-dialog>

    <!-- 批量分析界面 -->
    <el-dialog v-model="analysisSelecteddialogFormVisible" width="30%">
      <el-form ref="dataFormRef" :model="caseQuery" label-position="left" label-width="120px"
        style="width: 80%; margin-left:50px;">
        <el-form-item label="问题大类" prop="failclass">
          <el-select v-model="caseQuery.failClass" class="filter-item" @change="selectFailClass">
            <el-option v-for="item in failClassOptions" :key="item.key" :label="item.key" :value="item.key" />
          </el-select>
        </el-form-item>
        <el-form-item label="问题小类" prop="failsubclass">
          <el-select v-model="caseQuery.failSubClass">
            <el-option v-for="item in failSubClassOptions" :key="item" :label="item" :value="item" />
          </el-select>
        </el-form-item>
        <el-form-item label="结果校验" prop="verification">
          <el-select v-model="caseQuery.verification">
            <el-option v-for="item in verificationOptions" :key="item" :label="item" :value="item" />
          </el-select>
        </el-form-item>
        <el-form-item label="备注" prop="rule">
          <el-input v-model="caseQuery.remark" type="textarea" placeholder="" />
        </el-form-item>
        <el-form-item label="关联变更单" prop="rule">
          <el-input v-model="caseQuery.ecId" type="textarea" placeholder="" />
        </el-form-item>
        <div style="color: #FF0000; font-size: 13px; margin-top: 5px;">
          注：此处输入的变更单号会写入分析结果为产品问题的错误脚本，其他结果不会写入
        </div>
      </el-form>
      <template #footer>
        <div class="dialog-footer">
          <el-button @click="analysisSelecteddialogFormVisible = false">
            取消
          </el-button>
          <el-button type="primary" @click="SelectedUpdateCase">
            确认
          </el-button>
        </div>
      </template>
    </el-dialog>

    <!-- 批量确认界面 -->
    <el-dialog v-model="SelectedconfirmdialogFormVisible" width="50%">
      <el-form ref="dataFormRef" :model="caseQuery" label-position="left" label-width="120px"
        style="width: 80%; margin-left:50px;">
        <el-form-item label="结果校验" prop="verification">
          <el-select v-model="caseQuery.verification">
            <el-option v-for="item in verificationOptions" :key="item" :label="item" :value="item" />
          </el-select>
        </el-form-item>
        <el-form-item label="变更单号" prop="ecId">
          <el-input v-model="caseQuery.ecId" type="textarea" placeholder="" />
          <div style="color: #FF0000; font-size: 13px; margin-top: 5px;">
            注：请在此处输入有效的EC或者zTest单号，无效单号将无法写入zTest
          </div>
          <div style="color: #000000; font-size: 13px; margin-top: 5px;">
            此处输入的变更单号会写入所有智能分析结果为产品问题的错误脚本，其他结果不会写入
          </div>
        </el-form-item>
      </el-form>
      <template #footer>
        <div class="dialog-footer">
          <el-button @click="SelectedconfirmdialogFormVisible = false">
            取消
          </el-button>
          <el-button type="primary" @click="SelectedConfirmUpdateCase">
            确认
          </el-button>
        </div>
      </template>
    </el-dialog>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, computed, onMounted } from 'vue'
import Pagination from '@/components/Pagination'
import { ElMessage, ElNotification, ElMessageBox, FormInstance } from 'element-plus'
import { getTaskView, getFailCases, caseAnalyze, updateRecord, confirmAllCase, analysisAll, analysisSelected, confirmSelected, jhfTest, searchFailCases } from '@/api/table'

interface FailClassOption {
  key: string
  subkeys: string[]
}

interface TaskItem {
  taskId: string | number
  taskName: string
  taskVersion: string
  createTime: string
  runProcess: string | number
  passRate: string | number
  analysisProcess: string | number
  executor?: string
}

interface CaseItem {
  id: string | number
  runId: string | number
  parentPath?: string
  name: string
  description?: string
  failClass: string
  failSubClass: string
  remark?: string
  intelligentRemark?: string
  intelligentAnalysisFailClass?: string
  intelligentAnalysisFailSubClass?: string
  logLink?: string | null
}

interface TaskQuery {
  page: number
  pageSize: number
  limit: number
  executor?: string
}

interface CaseQuery {
  taskId?: string | number
  executor?: string
  ecId: string
  remark: string
  verification: string
  failClass: string
  failSubClass: string
  input_testcase?: string
  input_failmsg?: string
  input_intelfailclass?: string
  input_intelfailsubclass?: string
  input_scriptpath?: string
}

interface TempForm {
  name: string
  caseId: string | number | ''
  runId: string | number | ''
  failClass: string
  failSubClass: string
  verification: string
  remark: string
  ecId: string
  createRule: boolean
  caseRegex: string
}

interface UpdateQuery { runId: string | number | '' }

const props = defineProps<{
  name?: string
  roles?: string[]
}>()

const name = computed(() => props.name ?? '')
const roles = computed(() => props.roles ?? [])

const tableKey = ref(0)
const total = ref(0)
const userlist = ref<string[]>([])
const tasklistLoading = ref(false)
const caselistLoading = ref(false)

const taskQuery = reactive<TaskQuery>({
  page: 1,
  pageSize: 20,
  limit: 20,
  executor: undefined
})

const caseQuery = reactive<CaseQuery>({
  ecId: '',
  remark: '',
  verification: '',
  failClass: '',
  failSubClass: ''
})

const temp = reactive<TempForm>({
  name: '',
  caseId: '',
  runId: '',
  failClass: '',
  failSubClass: '',
  verification: '',
  remark: '',
  ecId: '',
  createRule: false,
  caseRegex: ''
})

const failClassOptions = ref<FailClassOption[]>([
  { key: '产品问题', subkeys: ['功能故障', '性能故障'] },
  { key: '环境问题', subkeys: ['光模块或光纤坏', '环境不满足', '仪表故障', '网卡异常', 'ONU问题', '交换机问题', '平台工具问题', '环境不稳定', '端口断链', '设备断电', '仪表版本问题'] },
  { key: '脚本问题', subkeys: ['配置清理不干净', '脚本实现与需求不一致', '脚本不稳定', '脚本兼容性', '测试用例问题', '暂未确定原因'] },
  { key: '变更问题', subkeys: ['命令变更', '需求变更', '回显变更', '功能变更'] }
])

const failSubClassOptions = ref<string[]>([])
const verificationOptions = ref<string[]>(['Passed', 'Failed', ''])

const dialogMsgsVisible = ref(false)
const dialogFormVisible = ref(false)
const confirmdialogFormVisible = ref(false)
const allconfirmdialogFormVisible = ref(false)
const analysisAlldialogFormVisible = ref(false)
const analysisSelecteddialogFormVisible = ref(false)
const SelectedconfirmdialogFormVisible = ref(false)

const pageRefresh = ref(false)
const caseList = ref<CaseItem[]>([])
const taskList = ref<TaskItem[]>([])
const updateQuery = reactive<UpdateQuery>({ runId: '' })
const multiSelection = ref<CaseItem[]>([])

const input_testcase = ref('')
const input_failmsg = ref('')
const input_intelfailclass = ref('')
const input_intelfailsubclass = ref('')
const input_scriptpath = ref('')

const dataFormRef = ref<FormInstance>()

onMounted(() => {
  if (roles.value.includes('executor') || roles.value.includes('analyzer')) {
    taskQuery.executor = name.value
  }
  getList()
})

function SelectedConfirmUpdateCase() {
  const requestconfData = {
    caseQuery: { ...caseQuery },
    multiSelection: multiSelection.value
  }
  ElNotification.success({ title: 'success', message: '您的申请已经成功提交，等待后台处理，请勿重复点击', duration: 3000 })
  SelectedconfirmdialogFormVisible.value = false
  confirmSelected(requestconfData).then(() => {
    ElNotification.success({ title: 'Success', message: 'Success', duration: 2000 })
    pageRefresh.value = true
    getCases()
  })
}

function confirmSelectedAna() {
  resetCaseQuery()
  SelectedconfirmdialogFormVisible.value = true
  for (const item of multiSelection.value) {
    if (item.intelligentRemark && item.intelligentRemark.includes('OLTC6XX-')) {
      extractRdcNumber(item.intelligentRemark)
      caseQuery.ecId = temp.ecId
      break
    }
  }
}

function SelectedUpdateCase() {
  const requestanaData = {
    caseQuery: { ...caseQuery },
    multiSelection: multiSelection.value
  }
  dataFormRef.value?.validate((valid: boolean) => {
    if (valid) {
      ElNotification.success({ title: 'success', message: '您的申请已经成功提交，等待后台处理，请勿重复点击', duration: 3000 })
      analysisSelecteddialogFormVisible.value = false
      analysisSelected(requestanaData).then(() => {
        ElNotification.success({ title: 'Success', message: 'Analysis Successfully', duration: 2000 })
        pageRefresh.value = true
        getCases()
      })
    }
  })
}

function multi_analysis() {
  resetCaseQuery()
  analysisSelecteddialogFormVisible.value = true
}

function handleMultiSelection(selected_list: CaseItem[]) {
  multiSelection.value = selected_list
}

function getList() {
  tasklistLoading.value = true
  getTaskView(taskQuery).then((response: any) => {
    taskList.value = response.data.items
    total.value = response.data.total
    userlist.value = response.data.users
    setTimeout(() => {
      tasklistLoading.value = false
    }, 500)
  })
}

function handleFilter() {
  taskQuery.page = 1
  getList()
}

function search_GetCases() {
  caselistLoading.value = true
  caseQuery.input_testcase = input_testcase.value
  caseQuery.input_failmsg = input_failmsg.value
  caseQuery.input_intelfailclass = input_intelfailclass.value
  caseQuery.input_intelfailsubclass = input_intelfailsubclass.value
  caseQuery.input_scriptpath = input_scriptpath.value
  searchFailCases(caseQuery).then((response: any) => {
    caseList.value = response.data
    setTimeout(() => {
      caselistLoading.value = false
    }, 500)
  })
}

function getCases() {
  caselistLoading.value = true
  getFailCases(caseQuery).then((response: any) => {
    caseList.value = response.data
    setTimeout(() => {
      caselistLoading.value = false
    }, 500)
  })
}

function handleCaseFilter(row: TaskItem) {
  caseQuery.taskId = row.taskId
  caseQuery.executor = taskQuery.executor
  dialogMsgsVisible.value = true
  getCases()
}

function openLog(val: string) {
  window.open(val, '_blank')
}

function handleUpdate(row: CaseItem) {
  resetTemp()
  temp.name = row.name
  temp.failClass = row.failClass
  temp.failSubClass = row.failSubClass
  temp.caseId = row.id
  temp.runId = row.runId
  dialogFormVisible.value = true
  // Element Plus does not expose clearValidate via ref type without form rules; keep for parity
  // nextTick(() => dataFormRef.value?.clearValidate())
}

function handleUpdateRecord() {
  updateQuery.runId = (caseQuery as any).runId || ''
  updateRecord(updateQuery).then(() => {
    dialogMsgsVisible.value = false
    if (pageRefresh.value === true) {
      pageRefresh.value = false
      getList()
    }
  })
}

function selectFailClass(val: string) {
  for (let i = 0; i < failClassOptions.value.length; i++) {
    const selectFailClass = failClassOptions.value[i]
    if (val === selectFailClass.key) {
      failSubClassOptions.value = selectFailClass.subkeys
    }
  }
}

function resetTemp() {
  temp.name = ''
  temp.caseId = ''
  temp.runId = ''
  temp.failClass = ''
  temp.failSubClass = ''
  temp.remark = ''
  temp.ecId = ''
  temp.createRule = false
  temp.caseRegex = ''
}

function resetCaseQuery() {
  caseQuery.ecId = ''
  caseQuery.remark = ''
  caseQuery.verification = ''
  caseQuery.failClass = ''
  caseQuery.failSubClass = ''
}

function handleQuickRaise(row: CaseItem) {
  ElMessageBox.confirm('准备提单，提单后会作为草稿可自行修改或删除，请确认是否提单', '提示', {
    confirmButtonText: '确认提单',
    cancelButtonText: '取消提单',
    type: 'warning'
  }).then(() => {
    raiseOrder(row)
  }).catch(() => {})
}

async function raiseOrder(row: CaseItem) {
  ElNotification.success({ title: 'success', message: '您的一键提单申请已经成功提交，等待后台处理，请勿重复点击', duration: 3000 })
  const raiseData = {
    name: row.name,
    id: row.id,
    runid: row.runId,
    description: row.description,
    intelligentRemark: row.intelligentRemark,
    AIfailclass: row.intelligentAnalysisFailClass,
    AIfailsubclass: row.intelligentAnalysisFailSubClass,
    logLink: row.logLink
  }
  try {
    const response = jhfTest(raiseData)
    const result = await response
    const targetObject = result.data.code
    if (targetObject.code == '0000') {
      const rdc = result.data.bo.System_Id.fullNo
      const url = `https://rdcloud.zte.com.cn/uportal/rd-uportal/workspaces/OLTC6XX/apps/wim/allWorkItems/${rdc}?areaId=bdv_92027`
      if (result.data.tag == 'success') {
        ElMessageBox.confirm(`提单成功！RDC单号为 <a href="${url}" target="_blank" style="color: #409EFF; text-decoration: underline;">${rdc}</a>，该单目前为草稿，需要自行提交`, '提示', {
          confirmButtonText: '确认',
          showCancelButton: false,
          type: 'success',
          closeOnClickModal: false,
          dangerouslyUseHTMLString: true
        }).catch(() => {})
      } else {
        ElMessageBox.confirm(`提单成功！RDC单号为 <a href="${url}" target="_blank" style="color: #409EFF; text-decoration: underline;">${rdc}</a>，但是标签添加失败，请在该单上手动添加【AI提单】标签`, '提示', {
          confirmButtonText: '确认',
          showCancelButton: false,
          type: 'warning',
          closeOnClickModal: false,
          dangerouslyUseHTMLString: true
        }).catch(() => {})
      }
      ElMessage.success('提单成功！')
    } else {
      ElMessageBox.confirm(`提单失败，失败原因：${targetObject.msg}`, '提示', {
        confirmButtonText: '确认',
        showCancelButton: false,
        type: 'error',
        closeOnClickModal: false
      }).catch(() => {})
      ElMessage.error('提单失败！')
    }
  } catch (error) {
    console.error('Error raising order:', error)
    ElMessage.error('提单失败，请稍后再试')
  }
}

function extractRdcNumber(IRemark?: string) {
  if (!IRemark) return
  const index = IRemark.indexOf('OLTC6XX-')
  if (index !== -1) {
    const regex = /OLTC6XX-\d+/
    const match = IRemark.match(regex)
    if (match) {
      temp.ecId = match[0]
    }
  }
}

function confirmAna(row: CaseItem) {
  resetTemp()
  temp.name = row.name
  temp.caseId = row.id
  temp.runId = row.runId
  temp.failClass = row.intelligentAnalysisFailClass || ''
  temp.failSubClass = row.intelligentAnalysisFailSubClass || ''
  temp.verification = 'Failed'
  temp.remark = row.remark || ''
  extractRdcNumber(row.intelligentRemark)
  confirmdialogFormVisible.value = true
}

function confirmAllAna() {
  resetCaseQuery()
  allconfirmdialogFormVisible.value = true
  for (const item of caseList.value) {
    if (item.intelligentRemark && item.intelligentRemark.includes('OLTC6XX-')) {
      extractRdcNumber(item.intelligentRemark)
      caseQuery.ecId = temp.ecId
      break
    }
  }
}

function allConfirmUpdateCase() {
  ElNotification.success({ title: 'success', message: '您的申请已经成功提交，等待后台处理，请勿重复点击', duration: 3000 })
  allconfirmdialogFormVisible.value = false
  confirmAllCase(caseQuery).then(() => {
    ElNotification.success({ title: 'Success', message: 'Success', duration: 2000 })
    pageRefresh.value = true
    getCases()
  })
}

function analysisAllArti() {
  resetCaseQuery()
  analysisAlldialogFormVisible.value = true
}

function allUpdateCase() {
  dataFormRef.value?.validate((valid: boolean) => {
    if (valid) {
      ElNotification.success({ title: 'success', message: '您的申请已经成功提交，等待后台处理，请勿重复点击', duration: 3000 })
      analysisAlldialogFormVisible.value = false
      analysisAll(caseQuery).then(() => {
        ElNotification.success({ title: 'Success', message: 'Created Successfully', duration: 2000 })
        pageRefresh.value = true
        getCases()
      })
    }
  })
}

function updateCase() {
  dataFormRef.value?.validate((valid: boolean) => {
    if (valid) {
      ElNotification.success({ title: 'success', message: '您的申请已经成功提交，等待后台处理，请勿重复点击', duration: 3000 })
      dialogFormVisible.value = false
      caseAnalyze(temp).then(() => {
        ElNotification.success({ title: 'Success', message: 'Created Successfully', duration: 2000 })
        pageRefresh.value = true
        getCases()
      })
    }
  })
}

function confirmUpdateCase() {
  dataFormRef.value?.validate((valid: boolean) => {
    if (valid) {
      ElNotification.success({ title: 'success', message: '您的申请已经成功提交，等待后台处理，请勿重复点击', duration: 3000 })
      confirmdialogFormVisible.value = false
      caseAnalyze(temp).then(() => {
        ElNotification.success({ title: 'Success', message: 'Created Successfully', duration: 2000 })
        pageRefresh.value = true
        getCases()
      })
    }
  })
}
</script>