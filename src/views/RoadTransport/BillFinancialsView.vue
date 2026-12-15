<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { useRoute } from 'vue-router'
import {
  AlertCircle, ArrowDown, ArrowLeft, ArrowUp, ArrowUpDown, CalendarDays, ChevronLeft, ChevronRight,
  FileText, LayoutDashboard, PenLine, RefreshCw, Search, TrendingUp, Truck, Wallet, X,
} from 'lucide-vue-next'
import { roadExpensesService } from '@/services/roadExpensesService'
import { useAuthStore } from '@/stores/auth'
import { formatRoadDateTime, formatRials } from '@/utils/roadTransportFormat'

const vehicles = ref([])
const auth = useAuthStore()
const route = useRoute()
const section = computed(() => route.path.endsWith('/income') ? 'income' : route.path.endsWith('/costs') ? 'costs' : route.path.endsWith('/fuel') ? 'fuel' : route.path.endsWith('/entry') ? 'entry' : route.path.endsWith('/indirect-costs') ? 'indirect' : 'dashboard')
const entryMode = ref('single')
const entryType = ref('income')
const excelImportType = ref('expense')
const manualForm = ref({ company_name: '', income_date: '', working_hours: '', revenue_rials: '' })
const editingManualIncomeId = ref(null)
const savingManual = ref(false)
const manualMessage = ref('')
const manualFailed = ref(false)
const manualExpenseForm = ref({ subject: '', spent_at: '', amount_rials: '', description: '' })
const editingManualExpenseId = ref(null)
const savingManualExpense = ref(false)
const manualExpenseMessage = ref('')
const manualExpenseFailed = ref(false)
const fuelRates = ref([])
const fuelRateForm = ref({ from_date: '', to_date: '', rate_per_liter_rials: '' })
const editingFuelRateId = ref(null)
const fuelFile = ref(null)
const fuelPreview = ref(null)
const fuelBusy = ref(false)
const fuelMessage = ref('')
const fuelFailed = ref(false)
const excelImportFile = ref(null)
const excelImportInput = ref(null)
const excelImportPreview = ref(null)
const excelImportBusy = ref(false)
const excelImportMessage = ref('')
const excelImportFailed = ref(false)
const excelImportPreviewRows = computed(() => [
  ...(excelImportPreview.value?.rows || []),
  ...(excelImportPreview.value?.invalid_rows || []),
].sort((left, right) => left.row_number - right.row_number))
const report = ref(null)
const selectedDetailVehicle = ref(null)
const detailReport = ref(null)
const loadingVehicleDetail = ref(false)
const detailError = ref('')
const indirectExpenses = ref([])
const indirectLoading = ref(false)
const indirectSaving = ref(false)
const indirectMessage = ref('')
const indirectFailed = ref(false)
const indirectForm = ref({ title: '', factor: 1.6, notes: '' })
const editingIndirectId = ref(null)
const fleetSort = ref({ key: 'vehicle_code', direction: 'asc' })
const fleetQuery = ref('')
const nowJalali = new Intl.DateTimeFormat('en-US-u-ca-persian', { year: 'numeric', month: 'numeric', timeZone: 'Asia/Tehran' }).formatToParts(new Date())
const currentYear = Number(nowJalali.find((part) => part.type === 'year')?.value || 1405)
const currentMonth = Number(nowJalali.find((part) => part.type === 'month')?.value || 1)
const form = ref({ vehicle_code: '', year: currentYear, month: currentMonth })
const loadingVehicles = ref(false)
const loadingReport = ref(false)
const error = ref('')
const months = ['فروردین', 'اردیبهشت', 'خرداد', 'تیر', 'مرداد', 'شهریور', 'مهر', 'آبان', 'آذر', 'دی', 'بهمن', 'اسفند']
const years = computed(() => Array.from({ length: 8 }, (_, index) => currentYear - 5 + index))

// ---- ظاهر: کلاس‌های مشترک ----
const ui = {
  card: 'overflow-hidden rounded-2xl border border-slate-200 bg-white shadow-sm',
  cardHead: 'flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 px-5 py-4 sm:px-6',
  table: 'w-full text-right text-sm text-slate-700',
  th: 'whitespace-nowrap border-b border-slate-200 bg-slate-50 px-4 py-3 text-xs font-semibold text-slate-500',
  td: 'px-4 py-3.5',
  num: 'text-left tabular-nums',
  field: 'mt-1.5 block w-full rounded-lg border border-slate-300 bg-white px-3 py-2.5 text-sm text-slate-900 outline-none transition focus:border-emerald-600 focus:ring-2 focus:ring-emerald-600/20',
  ghostBtn: 'inline-flex items-center gap-2 rounded-lg border border-slate-200 bg-white px-3 py-2 text-xs font-bold text-slate-600 transition hover:bg-slate-50 focus:outline-none focus-visible:ring-2 focus-visible:ring-emerald-600 disabled:opacity-50',
}

// ---- قالب‌بندی ----
const faNumber = (value) => Number(value || 0).toLocaleString('fa-IR')
const faYear = (value) => Number(value).toLocaleString('fa-IR', { useGrouping: false })
const money = (value) => (value == null ? '—' : formatRials(value))
const periodLabel = computed(() => `${months[Number(form.value.month) - 1]} ${faYear(form.value.year)}`)
const pageTitle = computed(() => ({ income: 'درآمد کامیون‌ها', costs: 'هزینه‌های کامیون‌ها', fuel: 'مدیریت سوخت ناوگان', entry: 'ورود اطلاعات درآمد و هزینه', indirect: 'مدیریت ضرایب هزینه' }[section.value] || 'داشبورد درآمد و هزینه'))

const tabs = computed(() => [
  { key: 'dashboard', label: 'داشبورد', to: '/road-transport/bill-financials', icon: LayoutDashboard },
  { key: 'income', label: 'درآمدها', to: '/road-transport/bill-financials/income', icon: TrendingUp },
  { key: 'costs', label: 'هزینه‌ها', to: '/road-transport/bill-financials/costs', icon: Wallet },
  { key: 'fuel', label: 'مدیریت سوخت', to: '/road-transport/bill-financials/fuel', icon: Wallet },
  ...(auth.can('road_manual_income.create') ? [{ key: 'entry', label: 'ورود اطلاعات', to: '/road-transport/bill-financials/entry', icon: PenLine }] : []),
  ...(auth.can('road_indirect_cost.manage') ? [{ key: 'indirect', label: 'ضرایب هزینه', to: '/road-transport/bill-financials/indirect-costs', icon: Wallet }] : []),
])

const selectedVehicle = computed(() => vehicles.value.find((vehicle) => Number(vehicle.vehicle_code) === Number(form.value.vehicle_code)))
const fleetNetRials = computed(() => {
  const totals = report.value?.totals
  if (totals?.revenue_rials == null || totals?.expense_rials == null) return null
  return Number(totals.revenue_rials) - Number(totals.expense_rials)
})
const netRials = computed(() => {
  if (section.value === 'dashboard') return fleetNetRials.value
  const net = report.value?.totals?.net_rials
  return net != null ? Number(net) : fleetNetRials.value
})
const equipmentStatusMessage = computed(() => {
  const status = report.value?.equipment_status
  if (status === 'source_unavailable') return 'اتصال به دیتابیس مالی برقرار نشد؛ هزینه‌های تجهیز همگام نشد.'
  if (status === 'equipment_type_not_found') return 'نوع تجهیز «کامیون» در دیتابیس مالی پیدا نشد.'
  if (status === 'equipment_not_found') return `برای پلاک ${selectedVehicle.value?.plate} در نوع تجهیز کامیون موردی پیدا نشد.`
  return 'برای این پلاک بیش از یک تجهیز در دیتابیس مالی پیدا شد و نگاشت کد تجهیز نیاز به بررسی دارد.'
})
const manualRevenuePreview = computed(() => {
  const value = Number(manualForm.value.revenue_rials)
  return value > 0 ? formatRials(value) : ''
})

// ---- جدول ناوگان ----
const fleetColumns = [
  { key: 'vehicle_code', label: 'کد کامیون', type: 'number' },
  { key: 'plate', label: 'پلاک', type: 'text' },
  { key: 'revenue_rials', label: 'درآمد کل', type: 'number' },
  { key: 'salary_rials', label: 'هزینه کامل حقوق', type: 'number' },
  { key: 'equipment_costs_rials', label: 'هزینه تجهیز', type: 'number' },
  { key: 'fuel_cost_rials', label: 'هزینه سوخت', type: 'number' },
  { key: 'manual_expense_rials', label: 'هزینه دستی', type: 'number' },
  { key: 'expense_rials', label: 'کل هزینه', type: 'number' },
  { key: 'net_rials', label: 'مانده', type: 'number' },
  { key: 'bill_count', label: 'بارنامه', type: 'number' },
]
const sortedFleetVehicles = computed(() => {
  const { key, direction } = fleetSort.value
  const column = fleetColumns.find((item) => item.key === key)
  const multiplier = direction === 'asc' ? 1 : -1
  return [...(report.value?.vehicles || [])].sort((left, right) => {
    const leftValue = left[key] ?? (key === 'driver' ? '' : null)
    const rightValue = right[key] ?? (key === 'driver' ? '' : null)
    if (leftValue == null || rightValue == null) {
      if (leftValue == null && rightValue == null) return 0
      return leftValue == null ? 1 : -1
    }
    const comparison = column?.type === 'number'
        ? Number(leftValue) - Number(rightValue)
        : String(leftValue).localeCompare(String(rightValue), 'fa', { numeric: true, sensitivity: 'base' })
    return comparison * multiplier
  })
})

// ارقام فارسی/عربی و «ي»/«ك» را یکسان می‌کند تا جستجو با هر کیبورد کار کند
const normalizeText = (value) => String(value ?? '')
    .replace(/[۰-۹]/g, (digit) => '۰۱۲۳۴۵۶۷۸۹'.indexOf(digit))
    .replace(/[٠-٩]/g, (digit) => '٠١٢٣٤٥٦٧٨٩'.indexOf(digit))
    .replace(/ي/g, 'ی')
    .replace(/ك/g, 'ک')
    .toLowerCase()
const visibleFleetVehicles = computed(() => {
  const query = normalizeText(fleetQuery.value).trim()
  if (!query) return sortedFleetVehicles.value
  return sortedFleetVehicles.value.filter((vehicle) => normalizeText(`${vehicle.vehicle_code} ${vehicle.plate} ${vehicle.driver ?? ''} ${vehicle.personnel_code ?? ''}`).includes(query))
})

function toggleFleetSort(key) {
  if (fleetSort.value.key === key) {
    fleetSort.value = { key, direction: fleetSort.value.direction === 'asc' ? 'desc' : 'asc' }
  } else {
    fleetSort.value = { key, direction: 'asc' }
  }
}
function sortIcon(key) {
  if (fleetSort.value.key !== key) return ArrowUpDown
  return fleetSort.value.direction === 'asc' ? ArrowUp : ArrowDown
}

// ---- دوره زمانی ----
const canGoPrev = computed(() => !(Number(form.value.year) <= years.value[0] && Number(form.value.month) <= 1))
const canGoNext = computed(() => !(Number(form.value.year) >= years.value[years.value.length - 1] && Number(form.value.month) >= 12))
function shiftMonth(delta) {
  let month = Number(form.value.month) + delta
  let year = Number(form.value.year)
  if (month < 1) { month = 12; year -= 1 }
  if (month > 12) { month = 1; year += 1 }
  if (year < years.value[0] || year > years.value[years.value.length - 1]) return
  form.value = { ...form.value, year, month }
  selectAndLoad()
}

// ---- دریافت داده ----
async function loadVehicles() {
  loadingVehicles.value = true
  error.value = ''
  try {
    const { data } = await roadExpensesService.billFinancialVehicles()
    vehicles.value = Array.isArray(data) ? data : data.data || []
    if (!form.value.vehicle_code && vehicles.value.length) form.value.vehicle_code = vehicles.value[0].vehicle_code
    await loadReport()
    if (section.value === 'indirect') await loadIndirectData()
  } catch (e) {
    error.value = e.response?.data?.message || 'دریافت فهرست کشنده‌ها انجام نشد.'
  } finally {
    loadingVehicles.value = false
  }
}

async function loadReport() {
  if (section.value === 'indirect' || section.value === 'fuel') return
  if (section.value !== 'dashboard' && section.value !== 'entry' && !form.value.vehicle_code) return
  loadingReport.value = true
  error.value = ''
  try {
    const params = {
      year: Number(form.value.year),
      month: Number(form.value.month),
    }
    if (section.value === 'entry') {
      const { data } = await roadExpensesService.manualBillEntries(params)
      report.value = { vehicles: data.data || [] }
    } else {
      if (section.value !== 'dashboard') params.vehicle_code = Number(form.value.vehicle_code)
      const { data } = await roadExpensesService.monthlyBillFinancials(params)
      report.value = data.data || data
    }
  } catch (e) {
    report.value = null
    error.value = e.response?.data?.message || 'دریافت گزارش درآمد بارنامه‌ها انجام نشد.'
  } finally {
    loadingReport.value = false
  }
}

async function loadFuelRates() {
  try {
    const { data } = await roadExpensesService.fuelRates()
    fuelRates.value = data.data || []
  } catch (e) {
    fuelMessage.value = e.response?.data?.message || 'دریافت نرخ‌های سوخت انجام نشد.'
    fuelFailed.value = true
  }
}

async function saveFuelRate() {
  fuelBusy.value = true; fuelMessage.value = ''; fuelFailed.value = false
  try {
    const payload = { ...fuelRateForm.value, rate_per_liter_rials: Number(fuelRateForm.value.rate_per_liter_rials) }
    if (editingFuelRateId.value) await roadExpensesService.updateFuelRate(editingFuelRateId.value, payload)
    else await roadExpensesService.createFuelRate(payload)
    fuelRateForm.value = { from_date: '', to_date: '', rate_per_liter_rials: '' }
    fuelMessage.value = editingFuelRateId.value ? 'نرخ سوخت ویرایش شد.' : 'نرخ سوخت ثبت شد.'
    editingFuelRateId.value = null
    await Promise.all([loadFuelRates(), section.value === 'costs' ? loadReport() : Promise.resolve()])
  } catch (e) {
    fuelFailed.value = true
    fuelMessage.value = Object.values(e.response?.data?.errors || {})[0]?.[0] || e.response?.data?.message || 'ثبت نرخ سوخت انجام نشد.'
  } finally { fuelBusy.value = false }
}

function editFuelRate(rate) {
  editingFuelRateId.value = rate.id
  fuelRateForm.value = { from_date: rate.from_date, to_date: rate.to_date, rate_per_liter_rials: rate.rate_per_liter_rials }
  fuelMessage.value = ''
  fuelFailed.value = false
}

function cancelFuelRateEdit() {
  editingFuelRateId.value = null
  fuelRateForm.value = { from_date: '', to_date: '', rate_per_liter_rials: '' }
}

async function removeFuelRate(rate) {
  if (fuelBusy.value || !window.confirm(`نرخ بازهٔ ${rate.from_date} تا ${rate.to_date} حذف شود؟`)) return
  fuelBusy.value = true; fuelMessage.value = ''; fuelFailed.value = false
  try {
    await roadExpensesService.deleteFuelRate(rate.id)
    if (editingFuelRateId.value === rate.id) cancelFuelRateEdit()
    fuelMessage.value = 'نرخ سوخت حذف شد.'
    await Promise.all([loadFuelRates(), section.value === 'costs' ? loadReport() : Promise.resolve()])
  } catch (e) {
    fuelFailed.value = true
    fuelMessage.value = e.response?.data?.message || 'حذف نرخ سوخت انجام نشد.'
  } finally { fuelBusy.value = false }
}

async function previewFuelFile() {
  if (!fuelFile.value || fuelBusy.value) return
  fuelBusy.value = true; fuelMessage.value = ''; fuelFailed.value = false
  try {
    const { data } = await roadExpensesService.previewFuelUsage(fuelFile.value)
    fuelPreview.value = data.data
    fuelMessage.value = ''
  } catch (e) {
    fuelFailed.value = true
    fuelMessage.value = Object.values(e.response?.data?.errors || {})[0]?.[0] || e.response?.data?.message || 'پیش‌نمایش فایل سوخت انجام نشد.'
  } finally { fuelBusy.value = false }
}

async function confirmFuelImport() {
  if (!fuelFile.value || !fuelPreview.value || fuelBusy.value) return
  fuelBusy.value = true; fuelMessage.value = ''; fuelFailed.value = false
  try {
    const { data } = await roadExpensesService.importFuelUsage(fuelFile.value)
    fuelMessage.value = `${faNumber(data.data.rows)} ردیف سوخت ثبت شد؛ جمع ${faNumber(data.data.liters)} لیتر.`
    fuelFile.value = null
    fuelPreview.value = null
  } catch (e) {
    fuelFailed.value = true
    fuelMessage.value = Object.values(e.response?.data?.errors || {})[0]?.[0] || e.response?.data?.message || 'ورود فایل سوخت انجام نشد.'
  } finally { fuelBusy.value = false }
}

function manualIncomeRows(rows, imported = false) {
  return (rows || []).filter((income) => Boolean(income.personnel_code) === imported)
}

function manualExpenseRows(rows) {
  return (rows || []).filter((expense) => expense.subject !== 'هزینه ثبت‌شده از فایل اکسل')
}

const manualEntryVehicles = computed(() => (report.value?.vehicles || []).filter((vehicle) =>
  manualIncomeRows(vehicle.manual_incomes).length || manualExpenseRows(vehicle.manual_expenses).length,
))

function clearExcelImport() {
  excelImportFile.value = null
  excelImportPreview.value = null
  excelImportMessage.value = ''
  excelImportFailed.value = false
  if (excelImportInput.value) excelImportInput.value.value = ''
}

async function previewExcelImport() {
  if (!excelImportFile.value || excelImportBusy.value) return
  excelImportBusy.value = true
  excelImportMessage.value = ''
  excelImportFailed.value = false
  try {
    const { data } = excelImportType.value === 'income'
      ? await roadExpensesService.previewManualIncomes(excelImportFile.value)
      : await roadExpensesService.previewManualExpenses(excelImportFile.value)
    excelImportPreview.value = data.data
  } catch (e) {
    excelImportPreview.value = null
    excelImportFailed.value = true
    excelImportMessage.value = Object.values(e.response?.data?.errors || {})[0]?.[0] || e.response?.data?.message || `پیش‌نمایش فایل ${excelImportType.value === 'income' ? 'درآمد' : 'هزینه'} انجام نشد.`
  } finally { excelImportBusy.value = false }
}

async function confirmExcelImport() {
  if (!excelImportFile.value || !excelImportPreview.value || excelImportPreview.value.invalid_rows?.length || excelImportBusy.value) return
  excelImportBusy.value = true
  excelImportMessage.value = ''
  excelImportFailed.value = false
  try {
    const { data } = excelImportType.value === 'income'
      ? await roadExpensesService.importManualIncomes(excelImportFile.value)
      : await roadExpensesService.importManualExpenses(excelImportFile.value)
    const total = excelImportType.value === 'income' ? data.data.total_revenue_rials : data.data.total_amount_rials
    const successMessage = `${faNumber(data.data.rows)} ردیف ${excelImportType.value === 'income' ? 'درآمد' : 'هزینه'} ثبت شد؛ جمع ${formatRials(total)} ریال.`
    clearExcelImport()
    excelImportMessage.value = successMessage
    await loadReport()
  } catch (e) {
    excelImportFailed.value = true
    excelImportMessage.value = Object.values(e.response?.data?.errors || {})[0]?.[0] || e.response?.data?.message || `ثبت فایل ${excelImportType.value === 'income' ? 'درآمد' : 'هزینه'} انجام نشد.`
  } finally { excelImportBusy.value = false }
}

function selectAndLoad() {
  if (editingManualIncomeId.value || editingManualExpenseId.value) cancelManualEdit()
  report.value = null
  if (section.value === 'indirect') loadIndirectData()
  else loadReport()
}

async function loadIndirectData() {
  if (!auth.can('road_indirect_cost.manage')) return
  indirectLoading.value = true
  indirectFailed.value = false
  try {
    const response = await roadExpensesService.indirectExpenses()
    indirectExpenses.value = response.data.data || []
  } catch (e) {
    indirectFailed.value = true
    indirectMessage.value = e.response?.data?.message || 'دریافت ضرایب هزینه انجام نشد.'
  } finally {
    indirectLoading.value = false
  }
}

async function saveIndirectExpense() {
  indirectSaving.value = true
  indirectFailed.value = false
  indirectMessage.value = ''
  try {
    const payload = { ...indirectForm.value, factor: Number(indirectForm.value.factor) }
    if (editingIndirectId.value) {
      await roadExpensesService.updateIndirectExpense(editingIndirectId.value, payload)
      indirectMessage.value = 'ضریب هزینه ویرایش شد و در گزارش همهٔ ماه‌ها اعمال می‌شود.'
    } else {
      await roadExpensesService.createIndirectExpense(payload)
      indirectMessage.value = 'ضریب هزینه ثبت شد و در گزارش همهٔ ماه‌ها اعمال می‌شود.'
    }
    editingIndirectId.value = null
    indirectForm.value = { title: '', factor: 1.6, notes: '' }
    await loadIndirectData()
  } catch (e) {
    indirectFailed.value = true
    indirectMessage.value = Object.values(e.response?.data?.errors || {})[0]?.[0] || e.response?.data?.message || 'ثبت ضریب هزینه انجام نشد.'
  } finally {
    indirectSaving.value = false
  }
}

function editIndirectExpense(expense) {
  editingIndirectId.value = expense.id
  indirectForm.value = { title: expense.title, factor: Number(expense.factor), notes: expense.notes || '' }
  indirectMessage.value = ''
}

function cancelIndirectEdit() {
  editingIndirectId.value = null
  indirectForm.value = { title: '', factor: 1.6, notes: '' }
}

async function removeIndirectExpense(expense) {
  if (!window.confirm(`ضریب «${expense.title}» حذف شود؟ گزارش همهٔ ماه‌ها دوباره محاسبه می‌شود.`)) return
  try {
    await roadExpensesService.deleteIndirectExpense(expense.id)
    editingIndirectId.value = null
    indirectMessage.value = 'ضریب هزینه حذف شد.'
    indirectFailed.value = false
    await loadIndirectData()
  } catch (e) {
    indirectFailed.value = true
    indirectMessage.value = e.response?.data?.message || 'حذف ضریب هزینه انجام نشد.'
  }
}

async function openVehicleDetails(vehicle) {
  selectedDetailVehicle.value = vehicle
  detailReport.value = null
  detailError.value = ''
  loadingVehicleDetail.value = true
  try {
    const { data } = await roadExpensesService.monthlyBillFinancials({
      vehicle_code: Number(vehicle.vehicle_code),
      year: Number(form.value.year),
      month: Number(form.value.month),
    })
    detailReport.value = data.data || data
  } catch (e) {
    detailError.value = e.response?.data?.message || 'دریافت جزئیات کامیون انجام نشد.'
  } finally {
    loadingVehicleDetail.value = false
  }
}

function closeVehicleDetails() {
  selectedDetailVehicle.value = null
  detailReport.value = null
  detailError.value = ''
}

function onKeydown(event) {
  if (event.key === 'Escape' && selectedDetailVehicle.value) closeVehicleDetails()
}

watch(section, () => {
  report.value = null
  if (section.value === 'indirect') loadIndirectData()
  else if (section.value === 'fuel') loadFuelRates()
  else if (vehicles.value.length) loadReport()
})

async function saveManualIncome() {
  if (!form.value.vehicle_code) return
  savingManual.value = true
  manualMessage.value = ''
  manualFailed.value = false
  try {
    const { income_date, ...details } = manualForm.value
    const payload = { ...details, from_at: `${income_date} 00:00:00`, to_at: `${income_date} 23:59:59`, vehicle_code: Number(form.value.vehicle_code), working_hours: Number(manualForm.value.working_hours), revenue_rials: Number(manualForm.value.revenue_rials) }
    if (editingManualIncomeId.value) await roadExpensesService.updateManualBillIncome(editingManualIncomeId.value, payload)
    else await roadExpensesService.createManualBillIncome(payload)
    manualForm.value = { company_name: '', income_date: '', working_hours: '', revenue_rials: '' }
    manualMessage.value = editingManualIncomeId.value ? 'درآمد ویرایش شد.' : 'درآمد دستی ثبت شد.'
    editingManualIncomeId.value = null
    await loadReport()
  } catch (e) {
    manualFailed.value = true
    manualMessage.value = e.response?.data?.message || 'ثبت درآمد دستی انجام نشد.'
  } finally {
    savingManual.value = false
  }
}

async function saveManualExpense() {
  if (!form.value.vehicle_code) return
  savingManualExpense.value = true
  manualExpenseMessage.value = ''
  manualExpenseFailed.value = false
  try {
    const payload = {
      ...manualExpenseForm.value,
      vehicle_code: Number(form.value.vehicle_code),
      amount_rials: Number(manualExpenseForm.value.amount_rials),
    }
    if (editingManualExpenseId.value) await roadExpensesService.updateManualBillExpense(editingManualExpenseId.value, payload)
    else await roadExpensesService.createManualBillExpense(payload)
    manualExpenseForm.value = { subject: '', spent_at: '', amount_rials: '', description: '' }
    manualExpenseMessage.value = editingManualExpenseId.value ? 'هزینه ویرایش شد.' : 'هزینه ثبت شد.'
    editingManualExpenseId.value = null
    await loadReport()
  } catch (e) {
    manualExpenseFailed.value = true
    manualExpenseMessage.value = Object.values(e.response?.data?.errors || {})[0]?.[0] || e.response?.data?.message || 'ثبت هزینه انجام نشد.'
  } finally {
    savingManualExpense.value = false
  }
}

function editManualIncome(income, vehicle) {
  editingManualExpenseId.value = null
  editingManualIncomeId.value = income.id
  entryType.value = 'income'
  entryMode.value = 'single'
  form.value.vehicle_code = vehicle.vehicle_code
  manualForm.value = {
    company_name: income.company_name || '',
    income_date: String(income.from_at || '').slice(0, 10),
    working_hours: income.working_hours,
    revenue_rials: income.revenue_rials,
  }
  manualMessage.value = ''
  manualFailed.value = false
  manualExpenseForm.value = { subject: '', spent_at: '', amount_rials: '', description: '' }
}

function editManualExpense(expense, vehicle) {
  editingManualIncomeId.value = null
  editingManualExpenseId.value = expense.id
  entryType.value = 'expense'
  entryMode.value = 'single'
  form.value.vehicle_code = vehicle.vehicle_code
  manualExpenseForm.value = {
    subject: expense.subject || '',
    spent_at: String(expense.spent_at || '').slice(0, 10),
    amount_rials: expense.amount_rials,
    description: expense.description || '',
  }
  manualExpenseMessage.value = ''
  manualExpenseFailed.value = false
  manualForm.value = { company_name: '', income_date: '', working_hours: '', revenue_rials: '' }
}

function cancelManualEdit() {
  editingManualIncomeId.value = null
  editingManualExpenseId.value = null
  manualForm.value = { company_name: '', income_date: '', working_hours: '', revenue_rials: '' }
  manualExpenseForm.value = { subject: '', spent_at: '', amount_rials: '', description: '' }
}

function switchManualEntryType() {
  if (editingManualIncomeId.value || editingManualExpenseId.value) cancelManualEdit()
}

function switchToExcelEntry() {
  if (editingManualIncomeId.value || editingManualExpenseId.value) cancelManualEdit()
  entryMode.value = 'excel'
}

async function removeManualIncome(income) {
  if (!window.confirm(`درآمد «${income.company_name}» در تاریخ ${String(income.from_at).slice(0, 10)} حذف شود؟`)) return
  savingManual.value = true
  try {
    await roadExpensesService.deleteManualBillIncome(income.id)
    if (editingManualIncomeId.value === income.id) cancelManualEdit()
    manualMessage.value = 'درآمد حذف شد.'
    manualFailed.value = false
    await loadReport()
  } catch (e) {
    manualMessage.value = Object.values(e.response?.data?.errors || {})[0]?.[0] || e.response?.data?.message || 'حذف درآمد انجام نشد.'
    manualFailed.value = true
  } finally { savingManual.value = false }
}

async function removeManualExpense(expense) {
  if (!window.confirm(`هزینهٔ «${expense.subject}» در تاریخ ${String(expense.spent_at).slice(0, 10)} حذف شود؟`)) return
  savingManualExpense.value = true
  try {
    await roadExpensesService.deleteManualBillExpense(expense.id)
    if (editingManualExpenseId.value === expense.id) cancelManualEdit()
    manualExpenseMessage.value = 'هزینه حذف شد.'
    manualExpenseFailed.value = false
    await loadReport()
  } catch (e) {
    manualExpenseMessage.value = Object.values(e.response?.data?.errors || {})[0]?.[0] || e.response?.data?.message || 'حذف هزینه انجام نشد.'
    manualExpenseFailed.value = true
  } finally { savingManualExpense.value = false }
}

onMounted(() => {
  if (section.value === 'indirect') loadIndirectData()
  else if (section.value === 'fuel') loadFuelRates()
  else {
    loadVehicles()
  }
  window.addEventListener('keydown', onKeydown)
})
onBeforeUnmount(() => {
  window.removeEventListener('keydown', onKeydown)
})
</script>

<template>
  <main class="mx-auto max-w-7xl space-y-5 pb-10" dir="rtl">
    <!-- سربرگ: عنوان، انتخاب کشنده و دوره، تب‌ها -->
    <header :class="ui.card">
      <div class="flex flex-col gap-5 px-5 py-5 sm:px-6 lg:flex-row lg:items-end lg:justify-between">
        <div>
          <h1 class="text-xl font-extrabold text-slate-900 sm:text-2xl">{{ pageTitle }}</h1>
          <p class="mt-1.5 text-sm text-slate-500">گزارش مالی کامیون‌های پیلسان بر اساس کامیون و ماه</p>
        </div>

        <div class="flex flex-wrap items-end gap-3">
          <label v-if="section !== 'dashboard' && section !== 'indirect' && section !== 'fuel' && section !== 'entry'" class="block text-xs font-semibold text-slate-600">
            کشنده
            <select v-model="form.vehicle_code" class="mt-1.5 block min-w-44 rounded-xl border border-slate-300 bg-white px-3 py-2.5 text-sm font-bold text-slate-900 outline-none focus:border-emerald-600 focus:ring-2 focus:ring-emerald-600/20" @change="selectAndLoad">
              <option value="" disabled>انتخاب کشنده</option>
              <option v-for="vehicle in vehicles" :key="vehicle.vehicle_code" :value="vehicle.vehicle_code">{{ vehicle.vehicle_code }} · {{ vehicle.plate }}</option>
            </select>
          </label>

          <div v-if="section !== 'indirect' && section !== 'fuel'">
            <span id="period-label" class="block text-xs font-semibold text-slate-600">دوره</span>
            <div class="mt-1.5 flex items-center gap-1 rounded-xl border border-slate-300 bg-slate-50 p-1" role="group" aria-labelledby="period-label">
              <button type="button" class="grid h-9 w-9 place-items-center rounded-lg text-slate-600 transition hover:bg-white focus:outline-none focus-visible:ring-2 focus-visible:ring-emerald-600 disabled:opacity-30" aria-label="ماه قبل" :disabled="!canGoPrev || loadingReport" @click="shiftMonth(-1)"><ChevronRight :size="18" /></button>
              <select v-model.number="form.month" aria-label="ماه" class="rounded-lg bg-transparent px-2 py-2 text-sm font-bold text-slate-900 outline-none focus:bg-white focus:ring-2 focus:ring-emerald-600/30" @change="selectAndLoad">
                <option v-for="(month, index) in months" :key="month" :value="index + 1">{{ month }}</option>
              </select>
              <select v-model.number="form.year" aria-label="سال شمسی" class="rounded-lg bg-transparent px-2 py-2 text-sm font-bold text-slate-900 outline-none focus:bg-white focus:ring-2 focus:ring-emerald-600/30" @change="selectAndLoad">
                <option v-for="year in years" :key="year" :value="year">{{ faYear(year) }}</option>
              </select>
              <button type="button" class="grid h-9 w-9 place-items-center rounded-lg text-slate-600 transition hover:bg-white focus:outline-none focus-visible:ring-2 focus-visible:ring-emerald-600 disabled:opacity-30" aria-label="ماه بعد" :disabled="!canGoNext || loadingReport" @click="shiftMonth(1)"><ChevronLeft :size="18" /></button>
            </div>
          </div>
        </div>
      </div>

      <nav class="flex gap-1 overflow-x-auto border-t border-slate-100 px-3" aria-label="بخش‌های درآمد و هزینه بارنامه">
        <RouterLink
            v-for="tab in tabs"
            :key="tab.key"
            :to="tab.to"
            :aria-current="section === tab.key ? 'page' : undefined"
            class="inline-flex items-center gap-2 whitespace-nowrap border-b-2 px-4 py-3 text-sm font-bold transition focus:outline-none focus-visible:bg-slate-50"
            :class="section === tab.key ? 'border-slate-900 text-slate-900' : 'border-transparent text-slate-500 hover:text-slate-800'"
        >
          <component :is="tab.icon" :size="16" />{{ tab.label }}
        </RouterLink>
      </nav>
    </header>

    <div v-if="error" role="alert" class="flex flex-wrap items-center gap-3 rounded-2xl border border-red-200 bg-red-50 px-4 py-3 text-sm text-red-800">
      <AlertCircle :size="18" class="shrink-0" />
      <span class="min-w-0 flex-1">{{ error }}</span>
      <button type="button" class="inline-flex items-center gap-1.5 rounded-lg border border-red-200 bg-white px-3 py-1.5 text-xs font-bold hover:bg-red-100" @click="vehicles.length ? loadReport() : loadVehicles()"><RefreshCw :size="14" />تلاش دوباره</button>
    </div>

    <div v-if="loadingVehicles" class="h-40 animate-pulse rounded-2xl bg-slate-200" />

    <template v-else-if="section === 'dashboard' || section === 'indirect' || section === 'fuel' || section === 'entry' || selectedVehicle">
      <!-- خلاصه مالی: درآمد − هزینه = خالص -->
      <section v-if="section !== 'entry' && section !== 'indirect'" :class="ui.card" aria-label="خلاصه مالی ماه">
        <div class="grid divide-y divide-slate-100 md:grid-cols-[1fr_auto_1fr_auto_1.1fr] md:divide-y-0">
          <div class="p-5 sm:p-6">
            <p class="flex items-center gap-2 text-sm font-semibold text-emerald-800"><span class="h-2.5 w-2.5 rounded-full bg-emerald-600" />درآمد ماه</p>
            <span v-if="loadingReport" class="mt-3 block h-9 w-44 animate-pulse rounded-lg bg-slate-100" />
            <p v-else class="mt-3 text-2xl font-black tabular-nums text-slate-900 sm:text-3xl">{{ formatRials(report?.totals?.revenue_rials) }} <small class="text-xs font-semibold text-slate-500">ریال</small></p>
            <p class="mt-1.5 text-xs text-slate-500">از کرایه بارنامه‌ها</p>
          </div>

          <div class="hidden items-center px-1 text-3xl font-light text-slate-300 md:flex" aria-hidden="true">−</div>

          <div class="p-5 sm:p-6">
            <p class="flex items-center gap-2 text-sm font-semibold text-amber-800"><span class="h-2.5 w-2.5 rounded-full bg-amber-500" />هزینه‌های ماه</p>
            <span v-if="loadingReport" class="mt-3 block h-9 w-44 animate-pulse rounded-lg bg-slate-100" />
            <p v-else class="mt-3 text-2xl font-black tabular-nums text-slate-900 sm:text-3xl">{{ money(report?.totals?.expense_rials) }} <small class="text-xs font-semibold text-slate-500">ریال</small></p>
            <p class="mt-1.5 text-xs text-slate-500">حقوق و هزینه‌های محاسبه‌شده با ضرایب + هزینه‌های تجهیز</p>
          </div>

          <div class="hidden items-center px-1 text-3xl font-light text-slate-300 md:flex" aria-hidden="true">=</div>

          <div class="bg-slate-900 p-5 text-white sm:p-6">
            <p class="text-sm font-semibold text-slate-300">{{ section === 'dashboard' ? 'خالص ناوگان در این ماه' : 'خالص این کشنده در این ماه' }}</p>
            <span v-if="loadingReport" class="mt-3 block h-9 w-44 animate-pulse rounded-lg bg-white/10" />
            <p v-else dir="ltr" class="mt-3 text-right text-2xl font-black tabular-nums sm:text-3xl" :class="netRials != null && netRials < 0 ? 'text-rose-300' : 'text-white'">{{ netRials == null ? '—' : formatRials(netRials) }} <small class="text-xs font-semibold text-slate-400">ریال</small></p>
            <p class="mt-1.5 text-xs text-slate-400">{{ netRials == null && !loadingReport ? 'پس از دریافت هزینه‌ها محاسبه می‌شود' : 'درآمد منهای هزینه' }}</p>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-x-6 gap-y-1.5 border-t border-slate-100 bg-slate-50 px-5 py-3 text-xs text-slate-600 sm:px-6">
          <span class="inline-flex items-center gap-1.5 font-semibold text-slate-700"><FileText :size="14" />{{ loadingReport ? '…' : faNumber(report?.totals?.bill_count) }} بارنامه صادرشده در {{ periodLabel }}</span>
          <span v-if="section === 'dashboard' && report?.totals?.expense_complete === false" class="inline-flex items-center gap-1.5 text-amber-800"><AlertCircle :size="14" />خالص با هزینه‌های دریافت‌شده محاسبه شده؛ هزینهٔ بعضی کامیون‌ها ناقص است.</span>
        </div>
      </section>

      <!-- داشبورد: جدول ناوگان -->
      <section v-if="section === 'dashboard'" :class="ui.card">
        <div :class="ui.cardHead">
          <div>
            <h2 class="text-base font-extrabold text-slate-900">عملکرد همهٔ کامیون‌های کشنده جاده‌ای</h2>
            <p class="mt-1 text-xs text-slate-500">{{ faNumber(report?.vehicle_count) }} کامیون · {{ periodLabel }} · مبالغ به ریال</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <label class="relative block">
              <span class="sr-only">جستجوی کامیون</span>
              <Search :size="15" class="pointer-events-none absolute right-3 top-1/2 -translate-y-1/2 text-slate-400" />
              <input v-model="fleetQuery" type="search" placeholder="جستجوی کد، پلاک یا راننده" class="w-60 rounded-lg border border-slate-300 bg-white py-2 pl-3 pr-9 text-sm text-slate-900 outline-none transition focus:border-emerald-600 focus:ring-2 focus:ring-emerald-600/20" />
            </label>
            <button type="button" :class="ui.ghostBtn" :disabled="loadingReport" @click="loadReport"><RefreshCw :size="15" :class="loadingReport && 'animate-spin'" />به‌روزرسانی</button>
          </div>
        </div>

        <div v-if="loadingReport" class="space-y-3 p-5"><div v-for="i in 5" :key="i" class="h-12 animate-pulse rounded-xl bg-slate-100" /></div>
        <template v-else-if="report?.vehicles?.length">
          <p v-if="report?.totals?.incomplete_cost_vehicles" class="flex items-start gap-2 border-b border-amber-100 bg-amber-50 px-5 py-3 text-xs leading-6 text-amber-900"><AlertCircle :size="15" class="mt-1 shrink-0" />هزینهٔ نهایی {{ faNumber(report.totals.incomplete_cost_vehicles) }} کامیون کامل نیست؛ حقوق، هزینهٔ تجهیز یا نرخ سوخت بعضی روزها موجود نیست و ماندهٔ ناوگان محاسبه نمی‌شود.</p>
          <div class="overflow-x-auto">
            <table :class="[ui.table, 'min-w-[1200px]']">
              <thead>
              <tr class="text-xs font-bold">
                <th colspan="3" class="bg-white" />
                <th colspan="5" class="border-b-2 border-amber-500 bg-white px-4 pb-1.5 pt-3 text-center text-amber-800">هزینه‌ها</th>
                <th colspan="2" class="bg-white" />
              </tr>
              <tr>
                <th
                    v-for="column in fleetColumns"
                    :key="column.key"
                    scope="col"
                    :aria-sort="fleetSort.key === column.key ? (fleetSort.direction === 'asc' ? 'ascending' : 'descending') : 'none'"
                    :class="[ui.th, column.type === 'number' && 'text-left', column.key === 'vehicle_code' && 'sticky right-0 z-10']"
                >
                  <button type="button" class="inline-flex items-center gap-1 rounded font-semibold transition hover:text-slate-900 focus:outline-none focus-visible:ring-2 focus-visible:ring-emerald-600" :class="fleetSort.key === column.key && 'text-slate-900'" :aria-label="`مرتب‌سازی بر اساس ${column.label}`" @click="toggleFleetSort(column.key)">
                    {{ column.label }}<component :is="sortIcon(column.key)" :size="13" :class="fleetSort.key === column.key ? 'text-emerald-700' : 'text-slate-300'" aria-hidden="true" />
                  </button>
                </th>
              </tr>
              </thead>
              <tbody class="divide-y divide-slate-100">
              <tr v-for="vehicle in visibleFleetVehicles" :key="vehicle.vehicle_code" class="group cursor-pointer transition hover:bg-slate-50" @click="openVehicleDetails(vehicle)">
                <td :class="[ui.td, 'sticky right-0 bg-white font-extrabold tabular-nums text-slate-900 group-hover:bg-slate-50']">{{ vehicle.vehicle_code }}</td>
                <td :class="ui.td"><span v-if="vehicle.plate" class="plate">{{ vehicle.plate }}</span><span v-else class="text-slate-400">—</span></td>
                <td :class="[ui.td, ui.num, 'font-bold text-emerald-800']">{{ formatRials(vehicle.revenue_rials) }}</td>
                <td :class="[ui.td, ui.num]">{{ money(vehicle.salary_rials) }}</td>
                <td :class="[ui.td, ui.num]">{{ money(vehicle.equipment_costs_rials) }}</td>
                <td :class="[ui.td, ui.num]">{{ formatRials(vehicle.fuel_cost_rials) }}</td>
                <td :class="[ui.td, ui.num]">{{ formatRials(vehicle.manual_expense_rials) }}</td>
                <td :class="[ui.td, ui.num]">
                  <span v-if="vehicle.expense_rials == null" class="rounded-md bg-amber-50 px-2 py-1 text-[11px] font-bold text-amber-800" title="هزینه این کامیون هنوز کامل دریافت نشده است">ناقص</span>
                  <span v-else class="font-semibold text-amber-900">{{ formatRials(vehicle.expense_rials) }}</span>
                </td>
                <td :class="[ui.td, ui.num]">
                  <span v-if="vehicle.net_rials == null" class="text-slate-400">—</span>
                  <span v-else dir="ltr" class="inline-block rounded-md px-2 py-1 text-xs font-extrabold" :class="Number(vehicle.net_rials) >= 0 ? 'bg-emerald-50 text-emerald-800' : 'bg-rose-50 text-rose-700'">{{ formatRials(vehicle.net_rials) }}</span>
                </td>
                <td :class="[ui.td, ui.num]">{{ faNumber(vehicle.bill_count) }}</td>
              </tr>
              </tbody>
            </table>
          </div>
          <div v-if="!visibleFleetVehicles.length" class="px-5 py-12 text-center">
            <p class="font-bold text-slate-700">کامیونی با این مشخصات پیدا نشد</p>
            <button type="button" class="mt-3 text-sm font-bold text-emerald-700 hover:underline" @click="fleetQuery = ''">پاک کردن جستجو</button>
          </div>
        </template>
        <div v-else class="px-5 py-12 text-center text-sm text-slate-500">اطلاعاتی برای کامیون‌ها در این بازه پیدا نشد.</div>
      </section>

      <!-- هزینه‌ها: فیش حقوق -->
      <section v-if="section === 'fuel'" :class="ui.card">
        <div :class="ui.cardHead"><div><h2 class="text-base font-extrabold text-slate-900">مدیریت سوخت ناوگان</h2><p class="mt-1 text-xs text-slate-500">نرخ هر لیتر را برای بازهٔ شمسی ثبت کنید و فایل لیتراژ کامیون‌ها را وارد کنید؛ هزینه از حاصل‌ضرب لیتر در نرخ همان روز محاسبه می‌شود.</p></div></div>
        <div class="grid gap-5 p-5 lg:grid-cols-2 sm:px-6">
          <form v-if="auth.can('road_manual_income.create')" class="space-y-3 rounded-xl border border-slate-200 p-4" @submit.prevent="saveFuelRate">
            <h3 class="font-bold text-slate-800">{{ editingFuelRateId ? 'ویرایش نرخ هر لیتر (ریال)' : 'ثبت نرخ هر لیتر (ریال)' }}</h3>
            <div class="grid grid-cols-2 gap-3"><label class="text-xs font-semibold text-slate-600">از تاریخ شمسی<input v-model.trim="fuelRateForm.from_date" required placeholder="1405/06/01" :class="ui.field" /></label><label class="text-xs font-semibold text-slate-600">تا تاریخ شمسی<input v-model.trim="fuelRateForm.to_date" required placeholder="1405/06/31" :class="ui.field" /></label></div>
            <label class="block text-xs font-semibold text-slate-600">نرخ هر لیتر<input v-model="fuelRateForm.rate_per_liter_rials" required type="number" min="1" step="1" :class="ui.field" /></label>
            <div class="flex flex-wrap gap-2"><button type="submit" :disabled="fuelBusy" class="rounded-lg bg-emerald-700 px-4 py-2 text-sm font-bold text-white disabled:opacity-50">{{ editingFuelRateId ? 'ذخیرهٔ ویرایش' : 'ثبت بازهٔ نرخ' }}</button><button v-if="editingFuelRateId" type="button" :disabled="fuelBusy" class="rounded-lg border border-slate-300 px-4 py-2 text-sm font-bold text-slate-600 disabled:opacity-50" @click="cancelFuelRateEdit">انصراف</button></div>
            <div v-if="fuelRates.length" class="max-h-52 space-y-2 overflow-auto border-t border-slate-100 pt-2 text-xs text-slate-600"><div v-for="rate in fuelRates" :key="rate.id" class="flex flex-wrap items-center justify-between gap-2 rounded-lg bg-slate-50 p-2"><span>{{ rate.from_date }} تا {{ rate.to_date }}: {{ formatRials(rate.rate_per_liter_rials) }} ریال/لیتر</span><div class="flex gap-2"><button type="button" :disabled="fuelBusy" class="font-bold text-emerald-700 disabled:opacity-50" @click="editFuelRate(rate)">ویرایش</button><button type="button" :disabled="fuelBusy" class="font-bold text-rose-700 disabled:opacity-50" @click="removeFuelRate(rate)">حذف</button></div></div></div>
          </form>
          <form v-if="auth.can('road_manual_income.create')" class="space-y-3 rounded-xl border border-slate-200 p-4" @submit.prevent="previewFuelFile">
            <h3 class="font-bold text-slate-800">بارگذاری لیتراژ از Excel</h3>
            <p class="text-xs leading-6 text-slate-500">سه ستون به‌ترتیب تاریخ، کد کامیون و لیتر؛ نمونه: ۱۴۰۵/۰۶/۰۲، ۵۵۲، ۱۰۰۰. فایل می‌تواند xlsx، xls یا csv باشد.</p>
            <input type="file" accept=".xlsx,.xls,.csv" required class="block w-full text-sm text-slate-600 file:ml-3 file:rounded-lg file:border-0 file:bg-slate-100 file:px-3 file:py-2" @change="fuelFile = $event.target.files?.[0] || null; fuelPreview = null; fuelMessage = ''" />
            <button type="submit" :disabled="fuelBusy || !fuelFile" class="rounded-lg bg-emerald-700 px-4 py-2 text-sm font-bold text-white disabled:opacity-50">{{ fuelBusy ? 'در حال بررسی…' : 'محاسبه و پیش‌نمایش' }}</button>
          </form>
        </div>
        <div v-if="fuelPreview" class="border-t border-slate-100 p-5 sm:px-6">
          <div class="flex flex-wrap items-center justify-between gap-3"><div><h3 class="font-extrabold text-slate-900">پیش‌نمایش لیتراژ و هزینهٔ سوخت</h3><p class="mt-1 text-xs text-slate-500">برآورد هزینه با نرخ‌های ثبت‌شده؛ روزهای فاقد نرخ در مبلغ لحاظ نشده‌اند.</p></div><div class="flex flex-wrap gap-4 text-sm"><span>{{ faNumber(fuelPreview.vehicle_count) }} کامیون</span><span>{{ faNumber(fuelPreview.total_liters) }} لیتر</span><strong class="text-amber-900">{{ formatRials(fuelPreview.total_rials) }} ریال</strong></div></div>
          <div class="mt-4 overflow-x-auto rounded-xl border border-slate-200"><table :class="[ui.table, 'min-w-[650px]']"><thead><tr><th :class="ui.th">کد کامیون</th><th :class="ui.th">پلاک</th><th :class="ui.th">روزهای ثبت</th><th :class="ui.th">لیتر مصرفی</th><th :class="ui.th">هزینهٔ محاسبه‌شده (ریال)</th><th :class="ui.th">لیتر بدون نرخ</th></tr></thead><tbody class="divide-y divide-slate-100"><tr v-for="vehicle in fuelPreview.vehicles" :key="vehicle.vehicle_code"><td :class="ui.td">{{ vehicle.vehicle_code }}</td><td :class="ui.td">{{ vehicle.plate || '—' }}</td><td :class="ui.td">{{ faNumber(vehicle.days) }}</td><td :class="ui.td">{{ faNumber(vehicle.total_liters) }}</td><td :class="ui.td">{{ formatRials(vehicle.total_rials) }}</td><td :class="[ui.td, vehicle.unpriced_liters ? 'font-bold text-rose-700' : '']">{{ faNumber(vehicle.unpriced_liters) }}</td></tr></tbody></table></div>
          <div class="mt-4 flex flex-wrap items-center gap-3"><button type="button" :disabled="fuelBusy" class="rounded-lg bg-emerald-700 px-5 py-2.5 text-sm font-bold text-white disabled:opacity-50" @click="confirmFuelImport">{{ fuelBusy ? 'در حال ثبت…' : 'تأیید و ثبت نهایی' }}</button><button type="button" :disabled="fuelBusy" class="rounded-lg border border-slate-300 px-5 py-2.5 text-sm font-bold text-slate-600 disabled:opacity-50" @click="fuelPreview = null; fuelFile = null">لغو فایل</button></div>
        </div>
        <p v-if="fuelMessage" role="status" class="mx-5 mb-4 rounded-lg px-3 py-2 text-sm" :class="fuelFailed ? 'bg-red-50 text-red-800' : 'bg-emerald-50 text-emerald-800'">{{ fuelMessage }}</p>
      </section>



      <section v-if="section === 'costs' && selectedVehicle && report?.fuel" :class="ui.card">
        <div :class="ui.cardHead"><div><h2 class="text-base font-extrabold text-slate-900">هزینه سوخت {{ selectedVehicle.vehicle_code }} در {{ periodLabel }}</h2><p class="mt-1 text-xs text-slate-500">محاسبه بر اساس لیتراژ ثبت‌شده و نرخ همان روز</p></div><strong class="text-sm font-black text-amber-900">{{ formatRials(report.fuel.total_rials) }} ریال</strong></div>
        <div class="flex flex-wrap gap-x-6 gap-y-2 p-5 text-sm"><span>مصرف: {{ faNumber(report.fuel.total_liters) }} لیتر</span><span v-if="report.fuel.unpriced_days" class="text-rose-700">{{ faNumber(report.fuel.unpriced_days) }} روز بدون نرخ</span></div>
        <div v-if="report.fuel.details?.length" class="overflow-auto px-5 pb-5"><table :class="ui.table"><thead><tr><th :class="ui.th">تاریخ</th><th :class="ui.th">لیتر</th><th :class="ui.th">نرخ هر لیتر</th><th :class="ui.th">هزینه (ریال)</th></tr></thead><tbody class="divide-y divide-slate-100"><tr v-for="(row, index) in report.fuel.details" :key="`${row.used_at}-${index}`"><td :class="ui.td">{{ row.used_at }}</td><td :class="ui.td">{{ faNumber(row.liters) }}</td><td :class="ui.td">{{ row.rate_per_liter_rials == null ? '—' : formatRials(row.rate_per_liter_rials) }}</td><td :class="ui.td">{{ formatRials(row.amount_rials) }}</td></tr></tbody></table></div>
      </section>

      <section v-if="section === 'costs' && report?.salary" :class="[ui.card, 'p-5 sm:p-6']">
        <h2 class="text-base font-extrabold text-slate-900">خلاصه فیش حقوق راننده</h2>
        <dl class="mt-4 grid gap-px overflow-hidden rounded-xl border border-slate-200 bg-slate-200 sm:grid-cols-2 lg:grid-cols-4">
          <div class="bg-white p-4"><dt class="text-xs text-slate-500">روزکارکرد مؤثر</dt><dd class="mt-1.5 text-lg font-bold tabular-nums text-slate-900">{{ faNumber(report.salary.effective_days) }}</dd></div>
          <div class="bg-white p-4"><dt class="text-xs text-slate-500">جمع مزایا</dt><dd class="mt-1.5 text-lg font-bold tabular-nums text-slate-900">{{ formatRials(report.salary.total_benefits) }} <small class="text-xs font-medium text-slate-500">ریال</small></dd></div>
          <div class="bg-white p-4"><dt class="text-xs text-slate-500">جمع کسورات</dt><dd class="mt-1.5 text-lg font-bold tabular-nums text-slate-900">{{ formatRials(report.salary.total_deductions) }} <small class="text-xs font-medium text-slate-500">ریال</small></dd></div>
          <div class="bg-amber-50 p-4"><dt class="text-xs font-semibold text-amber-800">هزینهٔ کامل حقوق</dt><dd class="mt-1.5 text-lg font-black tabular-nums text-amber-950">{{ formatRials(report.salary.salary_cost_rials) }} <small class="text-xs font-medium text-amber-800">ریال</small></dd><p class="mt-1 text-[11px] text-amber-800">خالص دریافتی × ضریب {{ report.totals.cost_coefficients?.map(item => item.title + ' × ' + item.factor).join('، ') || 'بدون ضریب' }}</p></div>
        </dl>
      </section>



      <!-- هزینه‌ها: تجهیز -->
      <section v-if="section === 'costs' && selectedVehicle && report?.manual_expenses?.length" :class="ui.card">
        <div :class="ui.cardHead"><div><h2 class="text-base font-extrabold text-slate-900">هزینه‌های دستی ثبت‌شده در {{ periodLabel }}</h2></div><strong class="text-sm font-black tabular-nums text-amber-900">جمع هزینه‌های دستی: {{ formatRials(report.totals.manual_expense_rials) }} ریال</strong></div>
        <div class="overflow-x-auto p-5"><table :class="[ui.table, 'min-w-[680px]']">
          <thead><tr><th :class="ui.th">موضوع</th><th :class="ui.th">راننده / کد پرسنلی</th><th :class="ui.th">تاریخ</th><th :class="ui.th">توضیحات</th><th :class="[ui.th, 'text-left']">مبلغ (ریال)</th></tr></thead>
          <tbody class="divide-y divide-slate-100"><tr v-for="expense in report.manual_expenses" :key="expense.id"><td :class="[ui.td, 'font-semibold']">{{ expense.subject }}</td><td :class="ui.td">{{ expense.employee_name || '—' }}<span v-if="expense.personnel_code" class="mr-1 text-xs text-slate-400">({{ expense.personnel_code }})</span></td><td :class="ui.td">{{ formatRoadDateTime(expense.spent_at) }}</td><td :class="ui.td">{{ expense.description || '—' }}</td><td :class="[ui.td, ui.num, 'font-bold text-amber-900']">{{ formatRials(expense.amount_rials) }}</td></tr></tbody>
          <tfoot><tr class="border-t-2 border-slate-200 bg-amber-50"><th colspan="4" class="px-4 py-3 text-right font-extrabold">جمع هزینه‌های دستی</th><td :class="[ui.td, ui.num, 'font-black text-amber-900']">{{ formatRials(report.totals.manual_expense_rials) }}</td></tr></tfoot>
        </table></div>
      </section>

      <section v-if="section === 'costs' && report?.equipment" :class="ui.card">
        <div :class="ui.cardHead">
          <div>
            <h2 class="text-base font-extrabold text-slate-900">هزینه‌های ثبت‌شده برای تجهیز</h2>
            <p class="mt-1 text-xs text-slate-500">{{ report.equipment.title }} · کد {{ report.equipment.code }} · {{ report.equipment.type_title }} ({{ report.equipment.type_id }})</p>
          </div>
          <dl class="flex flex-wrap gap-x-6 gap-y-1 text-sm">
            <div class="flex items-center gap-2"><dt class="text-slate-500">هزینه بدهکار:</dt><dd class="font-extrabold tabular-nums text-amber-900">{{ formatRials(report.totals.equipment_costs_rials) }} ریال</dd></div>
            <div class="flex items-center gap-2"><dt class="text-slate-500">درآمد بستانکار:</dt><dd class="font-extrabold tabular-nums text-emerald-800">{{ formatRials(report.totals.equipment_income_rials) }} ریال</dd></div>
          </dl>
        </div>
        <div v-if="report.equipment_costs?.length" class="overflow-x-auto">
          <table :class="[ui.table, 'min-w-[1000px]']">
            <thead><tr>
              <th :class="ui.th">تاریخ سند</th><th :class="ui.th">شماره سند</th><th :class="ui.th">ردیف</th><th :class="ui.th">حساب</th><th :class="ui.th">شرح سند</th>
              <th :class="[ui.th, 'text-left']">هزینه بدهکار (ریال)</th><th :class="[ui.th, 'text-left']">درآمد بستانکار (ریال)</th>
            </tr></thead>
            <tbody class="divide-y divide-slate-100">
            <tr v-for="cost in report.equipment_costs" :key="cost.id" class="hover:bg-slate-50">
              <td :class="ui.td">{{ formatRoadDateTime(cost.voucher_date) }}</td>
              <td :class="[ui.td, 'font-semibold']">{{ cost.voucher_number || cost.voucher_id }}</td>
              <td :class="ui.td">{{ cost.row_number }}</td>
              <td :class="ui.td">{{ cost.account_title || '—' }}<span v-if="cost.account_code" class="mr-1 text-xs text-slate-400">({{ cost.account_code }})</span><span v-if="cost.excluded_from_total" class="mr-2 rounded bg-slate-100 px-1.5 py-0.5 text-[10px] text-slate-600">سوخت؛ در جمع محاسبه نشده</span></td>
              <td :class="[ui.td, 'max-w-xs truncate']" :title="cost.voucher_description">{{ cost.voucher_description || '—' }}<span v-if="cost.excluded_from_income_total" class="mr-2 rounded bg-slate-100 px-1.5 py-0.5 text-[10px] text-slate-600">در جمع درآمد لحاظ نگردید</span></td>
              <td :class="[ui.td, ui.num, 'font-bold', cost.excluded_from_total ? 'text-slate-400 line-through' : 'text-amber-900']">{{ formatRials(cost.debit) }}</td>
              <td :class="[ui.td, ui.num, 'font-bold', cost.excluded_from_income_total ? 'text-slate-400 line-through' : 'text-emerald-800']">{{ formatRials(cost.credit) }}</td>
            </tr>
            </tbody>
          </table>
        </div>
        <p v-else class="px-5 py-10 text-center text-sm text-slate-500">برای این تجهیز در بازهٔ انتخاب‌شده سند هزینه‌ای ثبت نشده است.</p>
      </section>
      <div v-else-if="section === 'costs' && report?.equipment_status && report.equipment_status !== 'available'" role="status" class="flex items-start gap-3 rounded-2xl border border-amber-200 bg-amber-50 px-4 py-3 text-sm leading-7 text-amber-900">
        <AlertCircle :size="18" class="mt-1 shrink-0" />
        <p>
          {{ equipmentStatusMessage }}
          <span v-if="report.equipment_type"> نوع: {{ report.equipment_type.title }} ({{ report.equipment_type.id }})</span>
          <span v-if="report.equipment_types?.length">{{ report.equipment_types.map((type) => `${type.title} (${type.id})`).join('، ') }}</span>
        </p>
      </div>

      <section v-if="section === 'costs' && report?.indirect_expenses?.length" :class="ui.card">
        <div :class="ui.cardHead"><div><h2 class="text-base font-extrabold text-slate-900">هزینه‌های محاسبه‌شده با ضرایب</h2><p class="mt-1 text-xs text-slate-500">خالص دریافتی فیش × ضریب هر ردیف</p></div><strong class="text-sm tabular-nums text-amber-900">{{ formatRials(report.totals.salary_rials) }} ریال</strong></div>
        <div class="overflow-x-auto"><table :class="ui.table"><thead><tr><th :class="ui.th">عنوان</th><th :class="ui.th">راننده</th><th :class="[ui.th, 'text-left']">روزکارکرد</th><th :class="[ui.th, 'text-left']">مبلغ سهم (ریال)</th></tr></thead><tbody class="divide-y divide-slate-100"><tr v-for="cost in report.indirect_expenses" :key="cost.id"><td :class="ui.td">{{ cost.title }}<p v-if="cost.notes" class="mt-1 text-xs text-slate-500">{{ cost.notes }}</p></td><td :class="ui.td">{{ cost.employee_name }} <span class="text-xs text-slate-400">({{ cost.personnel_code }})</span></td><td :class="[ui.td, ui.num]">{{ cost.effective_days == null ? '—' : faNumber(cost.effective_days) }}</td><td :class="[ui.td, ui.num, 'font-bold text-amber-900']">{{ formatRials(cost.amount_rials) }}</td></tr></tbody></table></div>
      </section>

      <!-- ورود اطلاعات -->
      <section v-if="section === 'indirect' && auth.can('road_indirect_cost.manage')" :class="ui.card">
        <div :class="ui.cardHead">
          <div><h2 class="text-base font-extrabold text-slate-900">ضرایب هزینهٔ غیرمستقیم</h2><p class="mt-1 text-xs leading-6 text-slate-500">برای هر نوع هزینه مثل بیمه یا مالیات، عنوان و ضریب جداگانه تعریف کنید. هر ضریب روی خالص دریافتی فیش در تمام ماه‌های دارای فیش اعمال می‌شود.</p></div>
          <span class="rounded-full bg-blue-50 px-3 py-1.5 text-xs font-bold text-blue-800">اعمال برای محاسبه از خالص فیش</span>
        </div>
        <form  class="grid gap-4 p-5 sm:grid-cols-2 sm:p-6" @submit.prevent="saveIndirectExpense">
          <label class="text-xs font-semibold text-slate-700">عنوان کارت
            <input v-model.trim="indirectForm.title" required maxlength="150" :class="ui.field" />
          </label>
          <label class="text-xs font-semibold text-slate-700">ضریب
            <input v-model.number="indirectForm.factor" required type="number" min="0.0001" max="100" step="0.0001" inputmode="decimal" :class="ui.field" />
          </label>
          <label class="text-xs font-semibold text-slate-700 sm:col-span-2">یادداشت (اختیاری)
            <input v-model.trim="indirectForm.notes" maxlength="2000" placeholder="توضیح" :class="ui.field" />
          </label>
          <div class="flex flex-wrap items-center gap-3 sm:col-span-2">
            <button type="submit" :disabled="indirectSaving || indirectLoading" class="rounded-lg bg-emerald-700 px-5 py-2.5 text-sm font-bold text-white transition hover:bg-emerald-800 disabled:opacity-50">{{ indirectSaving ? 'در حال ذخیره…' : editingIndirectId ? 'ذخیرهٔ تغییرات' : 'افزودن ضریب' }}</button>
            <button v-if="editingIndirectId" type="button" :class="ui.ghostBtn" @click="cancelIndirectEdit">انصراف</button>
            <span v-if="indirectMessage" role="status" class="rounded-lg px-3 py-2 text-xs font-bold" :class="indirectFailed ? 'bg-red-50 text-red-800' : 'bg-emerald-50 text-emerald-800'">{{ indirectMessage }}</span>
          </div>
        </form>
        <div v-if="indirectLoading" class="space-y-3 p-5"><div v-for="i in 2" :key="i" class="h-28 animate-pulse rounded-xl bg-slate-100" /></div>
        <div v-else-if="indirectExpenses.length" class="grid gap-4 p-5 sm:grid-cols-2 sm:p-6">
          <article v-for="expense in indirectExpenses" :key="expense.id" class="rounded-2xl border border-amber-200 bg-amber-50/60 p-5">
            <div class="flex items-start justify-between gap-3">
              <div><h3 class="font-extrabold text-slate-900">{{ expense.title }}</h3><p class="mt-2 text-3xl font-black tabular-nums text-amber-950">× {{ Number(expense.factor).toLocaleString('fa-IR') }}</p><p v-if="expense.notes" class="mt-2 text-sm text-slate-600">{{ expense.notes }}</p></div>
              <span class="rounded-full bg-white px-3 py-1 text-xs font-bold text-emerald-800">همهٔ ماه‌ها</span>
            </div>
            <p class="mt-4 text-xs leading-6 text-slate-600">مبلغ این هزینه در هر ماهی که فیش حقوقی موجود باشد، از خالص فیش × ضریب محاسبه می‌شود.</p>
            <div class="mt-4 flex flex-wrap gap-2">
              <button type="button" :class="ui.ghostBtn" @click="editIndirectExpense(expense)"><PenLine :size="15" />ویرایش</button>
              <button type="button" class="inline-flex items-center gap-2 rounded-lg border border-red-200 bg-white px-3 py-2 text-xs font-bold text-red-700 transition hover:bg-red-50" @click="removeIndirectExpense(expense)"><X :size="15" />حذف</button>
            </div>
          </article>
        </div>
        <p v-else-if="!indirectLoading" class="px-5 py-10 text-center text-sm text-slate-500">هنوز ضریبی تعریف نشده است.</p>
        <div v-if="indirectMessage && !editingIndirectId" class="px-5 pb-5 text-sm font-semibold" :class="indirectFailed ? 'text-red-700' : 'text-emerald-700'" role="status">{{ indirectMessage }}</div>
      </section>

      <!-- ورود اطلاعات -->
      <section v-if="section === 'entry' && auth.can('road_manual_income.create')" :class="ui.card">
        <div class="border-b border-slate-100 px-5 py-4 sm:px-6">
          <h2 class="text-base font-extrabold text-slate-900">ثبت اطلاعات درآمد و هزینه</h2>
          <p class="mt-1 text-xs text-slate-500">فهرست سوابق بر اساس ماه برای همهٔ کامیون‌ها نمایش داده می‌شود؛ برای ثبت مورد جدید، کامیون را در فرم انتخاب کنید.</p>
        </div>
        <div class="flex gap-1 border-b border-slate-100 px-4" role="tablist" aria-label="نوع ورود اطلاعات">
          <button type="button" role="tab" :aria-selected="entryMode === 'single'" class="border-b-2 px-4 py-3 text-sm font-bold" :class="entryMode === 'single' ? 'border-slate-900 text-slate-900' : 'border-transparent text-slate-500'" @click="entryMode = 'single'; clearExcelImport()">ورود اطلاعات تکی</button>
          <button type="button" role="tab" :aria-selected="entryMode === 'excel'" class="border-b-2 px-4 py-3 text-sm font-bold" :class="entryMode === 'excel' ? 'border-slate-900 text-slate-900' : 'border-transparent text-slate-500'" @click="switchToExcelEntry">ورود اطلاعات از اکسل</button>
        </div>
        <div v-if="entryMode === 'single'">
          <div class="p-5 pb-0 sm:px-6">
          <label class="block max-w-xs text-xs font-semibold text-slate-700">نوع اطلاعات
            <select v-model="entryType" :class="ui.field" @change="switchManualEntryType"><option value="income">درآمد</option><option value="expense">هزینه</option></select>
          </label>
        </div>
        <div class="px-5 pt-4 sm:px-6">
          <label class="block max-w-xs text-xs font-semibold text-slate-700">کامیون برای ثبت
            <select v-model="form.vehicle_code" required :class="ui.field"><option value="" disabled>انتخاب کامیون</option><option v-for="vehicle in vehicles" :key="vehicle.vehicle_code" :value="vehicle.vehicle_code">{{ vehicle.vehicle_code }} · {{ vehicle.plate }}</option></select>
          </label>
        </div>
        <form v-if="entryType === 'income'" class="grid gap-x-4 gap-y-5 p-5 sm:grid-cols-2 sm:p-6 lg:grid-cols-3" @submit.prevent="saveManualIncome">
          <label class="text-xs font-semibold text-slate-700 sm:col-span-2 lg:col-span-1">نام شرکت<input v-model.trim="manualForm.company_name" required maxlength="150" :class="ui.field" /></label>
          <div><label for="manual-income-date" class="text-xs font-semibold text-slate-700">تاریخ درآمد</label><DatePicker id="manual-income-date" v-model="manualForm.income_date" required class="road-date-picker mt-1.5 block w-full" format="YYYY-MM-DD" display-format="jYYYY/jMM/jDD" type="date" locale="fa" :auto-submit="true" :convert-numbers="true" :input-class="'road-date-input'" color="#b45309" /></div>
          <label class="text-xs font-semibold text-slate-700">مدت کار (ساعت)<input v-model="manualForm.working_hours" required type="number" min="0.01" step="0.01" :class="ui.field" /></label>
          <label class="text-xs font-semibold text-slate-700">
            درآمد (ریال)
            <input v-model="manualForm.revenue_rials" required type="number" min="0" step="1" inputmode="numeric" :class="ui.field" />
            <span class="mt-1.5 block h-4 text-xs font-bold tabular-nums text-emerald-800">{{ manualRevenuePreview && `${manualRevenuePreview} ریال` }}</span>
          </label>
          <div class="flex flex-wrap items-center gap-3 sm:col-span-2 lg:col-span-3">
            <button type="submit" :disabled="savingManual" class="rounded-lg bg-emerald-700 px-6 py-2.5 text-sm font-bold text-white transition hover:bg-emerald-800 focus:outline-none focus-visible:ring-2 focus-visible:ring-emerald-600 focus-visible:ring-offset-2 disabled:opacity-50">{{ savingManual ? 'در حال ثبت…' : editingManualIncomeId ? 'ذخیرهٔ ویرایش' : 'ثبت درآمد' }}</button>
            <button v-if="editingManualIncomeId" type="button" :disabled="savingManual" class="rounded-lg border border-slate-300 px-4 py-2.5 text-sm font-bold text-slate-600 disabled:opacity-50" @click="cancelManualEdit">انصراف</button>
            <span v-if="manualMessage" role="status" class="rounded-lg px-3 py-2 text-xs font-bold" :class="manualFailed ? 'bg-red-50 text-red-800' : 'bg-emerald-50 text-emerald-800'">{{ manualMessage }}</span>
          </div>
        </form>
        <form v-else class="grid gap-4 p-5 sm:grid-cols-2 sm:p-6 lg:grid-cols-4" @submit.prevent="saveManualExpense">
          <label class="text-xs font-semibold text-slate-700">موضوع هزینه<input v-model.trim="manualExpenseForm.subject" required maxlength="150" :class="ui.field" placeholder="مثلاً تعمیرات یا عوارض" /></label>
          <div><label for="manual-expense-date" class="text-xs font-semibold text-slate-700">تاریخ هزینه</label><DatePicker id="manual-expense-date" v-model="manualExpenseForm.spent_at" required class="road-date-picker mt-1.5 block w-full" format="YYYY-MM-DD" display-format="jYYYY/jMM/jDD" type="date" locale="fa" :auto-submit="true" :convert-numbers="true" :input-class="'road-date-input'" color="#b45309" /></div>
          <label class="text-xs font-semibold text-slate-700">مبلغ (ریال)<input v-model="manualExpenseForm.amount_rials" required type="number" min="1" step="1" inputmode="numeric" :class="ui.field" /></label>
          <label class="text-xs font-semibold text-slate-700">توضیحات<input v-model.trim="manualExpenseForm.description" maxlength="2000" :class="ui.field" placeholder="اختیاری" /></label>
          <div class="flex flex-wrap items-center gap-3 sm:col-span-2 lg:col-span-4">
            <button type="submit" :disabled="savingManualExpense" class="rounded-lg bg-amber-700 px-5 py-2.5 text-sm font-bold text-white transition hover:bg-amber-800 disabled:opacity-50">{{ savingManualExpense ? 'در حال ثبت…' : editingManualExpenseId ? 'ذخیرهٔ ویرایش' : 'ثبت هزینه' }}</button>
            <button v-if="editingManualExpenseId" type="button" :disabled="savingManualExpense" class="rounded-lg border border-slate-300 px-4 py-2.5 text-sm font-bold text-slate-600 disabled:opacity-50" @click="cancelManualEdit">انصراف</button>
            <span v-if="manualExpenseMessage" role="status" class="rounded-lg px-3 py-2 text-xs font-bold" :class="manualExpenseFailed ? 'bg-red-50 text-red-800' : 'bg-emerald-50 text-emerald-800'">{{ manualExpenseMessage }}</span>
          </div>
        </form>
        </div>
        <div v-if="entryMode === 'single'" class="space-y-5 border-t border-slate-100 p-5 sm:p-6">
          <section v-for="vehicle in manualEntryVehicles" :key="vehicle.vehicle_code" class="overflow-hidden rounded-xl border border-slate-200">
            <div class="border-b border-slate-100 bg-slate-50 px-4 py-3"><h3 class="font-extrabold text-slate-900">کامیون {{ vehicle.vehicle_code }}<span v-if="vehicle.plate" class="plate mr-2">{{ vehicle.plate }}</span></h3></div>
            <div v-if="manualIncomeRows(vehicle.manual_incomes).length" class="overflow-x-auto border-b border-slate-100">
              <h4 class="px-4 pt-4 font-bold text-emerald-800">درآمدهای تکی</h4>
              <table :class="[ui.table, 'min-w-[760px]']">
                <thead><tr><th :class="ui.th">شرکت</th><th :class="ui.th">تاریخ</th><th :class="ui.th">مدت کار</th><th :class="[ui.th, 'text-left']">درآمد (ریال)</th><th :class="ui.th">عملیات</th></tr></thead>
                <tbody class="divide-y divide-slate-100"><tr v-for="income in manualIncomeRows(vehicle.manual_incomes)" :key="income.id">
                  <td :class="ui.td">{{ income.company_name }}</td><td :class="ui.td">{{ formatRoadDateTime(income.from_at) }}</td><td :class="ui.td">{{ Number(income.working_hours).toLocaleString('fa-IR') }} ساعت</td><td :class="[ui.td, ui.num, 'font-bold text-emerald-800']">{{ formatRials(income.revenue_rials) }}</td>
                  <td :class="ui.td"><div class="flex gap-3"><button type="button" :disabled="savingManual || savingManualExpense" class="font-bold text-emerald-700 disabled:opacity-50" @click="editManualIncome(income, vehicle)">ویرایش</button><button type="button" :disabled="savingManual || savingManualExpense" class="font-bold text-rose-700 disabled:opacity-50" @click="removeManualIncome(income)">حذف</button></div></td>
                </tr></tbody>
              </table>
            </div>
            <div v-if="manualExpenseRows(vehicle.manual_expenses).length" class="overflow-x-auto">
              <h4 class="px-4 pt-4 font-bold text-amber-800">هزینه‌های تکی</h4>
              <table :class="[ui.table, 'min-w-[760px]']">
                <thead><tr><th :class="ui.th">موضوع</th><th :class="ui.th">تاریخ</th><th :class="ui.th">توضیحات</th><th :class="[ui.th, 'text-left']">هزینه (ریال)</th><th :class="ui.th">عملیات</th></tr></thead>
                <tbody class="divide-y divide-slate-100"><tr v-for="expense in manualExpenseRows(vehicle.manual_expenses)" :key="expense.id">
                  <td :class="ui.td">{{ expense.subject }}</td><td :class="ui.td">{{ formatRoadDateTime(expense.spent_at) }}</td><td :class="ui.td">{{ expense.description || '—' }}</td><td :class="[ui.td, ui.num, 'font-bold text-amber-900']">{{ formatRials(expense.amount_rials) }}</td>
                  <td :class="ui.td"><div class="flex gap-3"><button type="button" :disabled="savingManual || savingManualExpense" class="font-bold text-emerald-700 disabled:opacity-50" @click="editManualExpense(expense, vehicle)">ویرایش</button><button type="button" :disabled="savingManual || savingManualExpense" class="font-bold text-rose-700 disabled:opacity-50" @click="removeManualExpense(expense)">حذف</button></div></td>
                </tr></tbody>
              </table>
            </div>
          </section>
          <p v-if="!manualEntryVehicles.length" class="text-center text-sm text-slate-500">در {{ periodLabel }} برای هیچ کامیونی اطلاعات تکی ثبت نشده است.</p>
        </div>
        <div v-else class="space-y-5 p-5 sm:p-6">
          <div class="grid gap-4 sm:grid-cols-2">
            <label class="text-xs font-semibold text-slate-700">نوع اطلاعات فایل
              <select v-model="excelImportType" :class="ui.field" @change="clearExcelImport"><option value="expense">هزینه</option><option value="income">درآمد</option></select>
            </label>
            <label class="text-xs font-semibold text-slate-700">فایل اکسل
              <input ref="excelImportInput" :key="excelImportType" type="file" accept=".xlsx,.xls,.csv" required class="mt-2 block w-full text-sm text-slate-600 file:ml-3 file:rounded-lg file:border-0 file:bg-slate-100 file:px-3 file:py-2" @change="excelImportFile = $event.target.files?.[0] || null; excelImportPreview = null; excelImportMessage = ''" />
            </label>
          </div>
          <p class="text-xs leading-6 text-slate-500">ترتیب ستون‌ها: {{ excelImportType === 'income' ? 'تاریخ درآمد، کد کامیون، کد پرسنلی، مبلغ درآمد به ریال، توضیحات درآمد' : 'تاریخ هزینه، کد کامیون، کد پرسنلی، مبلغ هزینه به ریال، توضیحات' }}. فایل xlsx، xls یا csv با سطر عنوان هم پذیرفته می‌شود.</p>
          <button type="button" :disabled="excelImportBusy || !excelImportFile" class="rounded-lg bg-blue-700 px-4 py-2.5 text-sm font-bold text-white disabled:opacity-50" @click="previewExcelImport">{{ excelImportBusy ? 'در حال بررسی…' : 'پیش‌نمایش فایل' }}</button>
          <div v-if="excelImportPreview" class="rounded-xl border border-slate-200 p-4">
            <div class="flex flex-wrap gap-x-6 gap-y-2 text-sm"><span>{{ faNumber(excelImportPreview.row_count) }} ردیف فایل</span><span>{{ faNumber(excelImportPreview.valid_count) }} ردیف معتبر</span><span>{{ faNumber(excelImportPreview.vehicle_count) }} کامیون</span><strong class="text-amber-900">جمع {{ excelImportType === 'income' ? 'درآمدها' : 'هزینه‌ها' }}ی معتبر: {{ formatRials(excelImportType === 'income' ? excelImportPreview.total_revenue_rials : excelImportPreview.total_amount_rials) }} ریال</strong></div>
            <div v-if="excelImportPreviewRows.length" class="mt-4 max-h-80 overflow-auto rounded-lg border border-slate-200">
              <table :class="[ui.table, 'min-w-[760px]']"><thead><tr><th :class="ui.th">ردیف</th><th :class="ui.th">تاریخ</th><th :class="ui.th">کد کامیون</th><th :class="ui.th">کد پرسنلی</th><th :class="ui.th">پلاک</th><th :class="[ui.th, 'text-left']">مبلغ (ریال)</th><th :class="ui.th">توضیحات / خطا</th></tr></thead>
                <tbody class="divide-y divide-slate-100"><tr v-for="row in excelImportPreviewRows" :key="row.row_number" :class="row.error ? 'bg-rose-50' : ''"><td :class="ui.td">{{ faNumber(row.row_number) }}</td><td :class="ui.td">{{ row.spent_at || row.income_date ? formatRoadDateTime(row.spent_at || row.income_date) : '—' }}</td><td :class="ui.td">{{ row.vehicle_code ?? '—' }}</td><td :class="ui.td">{{ row.personnel_code ?? '—' }}</td><td :class="ui.td">{{ row.plate || '—' }}</td><td :class="[ui.td, ui.num]">{{ row.amount_rials == null ? '—' : formatRials(row.amount_rials) }}</td><td :class="[ui.td, row.error ? 'text-rose-700' : '']">{{ row.error || row.description || '—' }}</td></tr></tbody>
              </table>
            </div>
            <div class="mt-4 flex flex-wrap items-center gap-3"><button type="button" :disabled="excelImportBusy || !excelImportPreview.valid_count || excelImportPreview.invalid_rows?.length" class="rounded-lg bg-emerald-700 px-5 py-2.5 text-sm font-bold text-white disabled:cursor-not-allowed disabled:opacity-50" @click="confirmExcelImport">{{ excelImportBusy ? 'در حال ثبت…' : 'تأیید و ثبت نهایی' }}</button><button type="button" :disabled="excelImportBusy" class="rounded-lg border border-slate-300 px-4 py-2.5 text-sm font-bold text-slate-600 disabled:opacity-50" @click="clearExcelImport">لغو فایل</button><span v-if="excelImportPreview.invalid_rows?.length" class="text-sm font-semibold text-rose-700">خطاهای فایل را اصلاح و مجدداً پیش‌نمایش کنید.</span></div>
          </div>
          <p v-if="excelImportMessage" role="status" class="rounded-lg px-3 py-2 text-sm" :class="excelImportFailed ? 'bg-rose-50 text-rose-800' : 'bg-emerald-50 text-emerald-800'">{{ excelImportMessage }}</p>
        </div>
      </section>

      <!-- درآمدها -->
      <section v-if="section === 'income'" :class="ui.card">
        <div :class="ui.cardHead">
          <div>
            <h2 class="text-base font-extrabold text-slate-900">جزئیات درآمد بارنامه‌ها</h2>
            <p class="mt-1 flex flex-wrap items-center gap-2 text-xs text-slate-500">کشنده {{ selectedVehicle.vehicle_code }}<span v-if="selectedVehicle.plate" class="plate">{{ selectedVehicle.plate }}</span>· {{ periodLabel }} · مبالغ به ریال</p>
          </div>
          <button type="button" :class="ui.ghostBtn" :disabled="loadingReport" @click="loadReport"><RefreshCw :size="15" :class="loadingReport && 'animate-spin'" />به‌روزرسانی</button>
        </div>

        <div v-if="loadingReport" class="space-y-3 p-5"><div v-for="i in 4" :key="i" class="h-14 animate-pulse rounded-xl bg-slate-100" /></div>
        <div v-else-if="!report?.bills?.length && !report?.manual_incomes?.length" class="px-5 py-14 text-center">
          <span class="mx-auto grid h-12 w-12 place-items-center rounded-2xl bg-slate-100 text-slate-400"><CalendarDays :size="22" /></span>
          <p class="mt-3 font-bold text-slate-700">برای این ماه بارنامه‌ای پیدا نشد</p>
          <p class="mt-1 text-sm text-slate-500">پس از همگام‌سازی بارنامه‌های بی‌تا، درآمد این ماه نمایش داده می‌شود.</p>
        </div>
        <template v-else>
          <div class="overflow-x-auto">
            <table :class="[ui.table, 'min-w-[900px]']">
              <thead><tr>
                <th :class="ui.th">تاریخ صدور</th><th :class="ui.th">شماره بارنامه</th><th :class="ui.th">پلاک</th><th :class="ui.th">راننده</th><th :class="ui.th">مسیر</th>
                <th :class="[ui.th, 'text-left']">درآمد بارنامه (ریال)</th>
              </tr></thead>
              <tbody class="divide-y divide-slate-100">
              <tr v-for="bill in report.bills" :key="bill.id" class="hover:bg-slate-50">
                <td :class="[ui.td, 'text-slate-600']">{{ formatRoadDateTime(bill.bill_issued_at) }}</td>
                <td :class="[ui.td, 'font-bold text-slate-900']">{{ bill.bill_number }}</td>
                <td :class="ui.td"><span v-if="bill.vehicle_plate" class="plate">{{ bill.vehicle_plate }}</span></td>
                <td :class="[ui.td, 'font-semibold']">{{ bill.driver_name || '—' }}</td>
                <td :class="ui.td"><span class="inline-flex items-center gap-2">{{ bill.origin || '—' }}<ArrowLeft :size="14" class="text-slate-400" aria-label="به" />{{ bill.destination || '—' }}</span></td>
                <td :class="[ui.td, ui.num, 'font-extrabold text-emerald-800']">{{ formatRials(bill.revenue_rials) }}</td>
              </tr>
              </tbody>
              <tfoot>
              <tr class="border-t-2 border-slate-200 bg-slate-50">
                <th colspan="5" class="px-4 py-4 text-right text-sm font-extrabold text-slate-800">جمع ماه</th>
                <td :class="[ui.td, ui.num, 'py-4 font-black text-emerald-800']">{{ formatRials(report.totals.revenue_rials) }}</td>
              </tr>
              </tfoot>
            </table>
          </div>
          <div v-if="manualIncomeRows(report?.manual_incomes).length" class="border-t border-slate-200 p-5 sm:p-6">
            <h3 class="mb-3 font-extrabold text-slate-900">درآمدهای ثبت‌شده بدون بارنامه</h3>
            <div class="overflow-x-auto rounded-xl border border-slate-200">
              <table :class="[ui.table, 'min-w-[700px]']">
                <thead><tr>
                  <th :class="ui.th">شرکت</th><th :class="ui.th">از</th><th :class="ui.th">تا</th><th :class="ui.th">مدت کار</th><th :class="[ui.th, 'text-left']">درآمد (ریال)</th>
                </tr></thead>
                <tbody class="divide-y divide-slate-100">
                <tr v-for="income in manualIncomeRows(report.manual_incomes)" :key="income.id">
                  <td :class="[ui.td, 'font-semibold']"><span class="ml-2 rounded-full bg-amber-100 px-2 py-1 text-[10px] font-bold text-amber-800">دستی</span>{{ income.company_name }}</td>
                  <td :class="ui.td">{{ formatRoadDateTime(income.from_at) }}</td>
                  <td :class="ui.td">{{ formatRoadDateTime(income.to_at) }}</td>
                  <td :class="ui.td">{{ Number(income.working_hours).toLocaleString('fa-IR') }} ساعت</td>
                  <td :class="[ui.td, ui.num, 'font-bold text-emerald-800']">{{ formatRials(income.revenue_rials) }}</td>
                </tr>
                </tbody>
              </table>
            </div>
          </div>
          <div v-if="manualIncomeRows(report?.manual_incomes, true).length" class="border-t border-slate-200 p-5 sm:p-6">
            <h3 class="mb-3 font-extrabold text-slate-900">درآمدهای واردشده از اکسل</h3>
            <div class="overflow-x-auto rounded-xl border border-slate-200"><table :class="[ui.table, 'min-w-[700px]']">
              <thead><tr><th :class="ui.th">تاریخ درآمد</th><th :class="ui.th">کد پرسنلی</th><th :class="ui.th">توضیحات درآمد</th><th :class="[ui.th, 'text-left']">مبلغ (ریال)</th></tr></thead>
              <tbody class="divide-y divide-slate-100"><tr v-for="income in manualIncomeRows(report.manual_incomes, true)" :key="income.id"><td :class="ui.td">{{ formatRoadDateTime(income.from_at) }}</td><td :class="ui.td">{{ income.personnel_code }}</td><td :class="ui.td">{{ income.description || '—' }}</td><td :class="[ui.td, ui.num, 'font-bold text-emerald-800']">{{ formatRials(income.revenue_rials) }}</td></tr></tbody>
            </table></div>
          </div>
        </template>
      </section>
    </template>

    <section v-else-if="!loadingVehicles" class="rounded-2xl border border-dashed border-slate-300 bg-white px-5 py-14 text-center">
      <Truck :size="28" class="mx-auto text-slate-400" />
      <p class="mt-3 font-bold text-slate-700">{{ vehicles.length ? 'یک کشنده را انتخاب کنید' : 'فهرست کشنده‌ها در دسترس نیست' }}</p>
      <button v-if="!vehicles.length" type="button" class="mt-3 text-sm font-bold text-emerald-700 hover:underline" @click="loadVehicles">دریافت دوباره فهرست</button>
    </section>

    <!-- جزئیات کامل یک کامیون -->
    <div v-if="selectedDetailVehicle" class="fixed inset-0 z-50 flex items-end justify-center bg-slate-950/60 sm:items-center sm:p-6" @click.self="closeVehicleDetails">
      <section role="dialog" aria-modal="true" aria-labelledby="truck-detail-title" class="flex max-h-[94dvh] w-full max-w-5xl flex-col overflow-hidden rounded-t-2xl bg-white shadow-2xl sm:rounded-2xl">
        <header class="flex items-start justify-between gap-4 border-b border-slate-200 px-5 py-4 sm:px-7">
          <div>
            <h2 id="truck-detail-title" class="text-lg font-black text-slate-900">جزئیات کامیون {{ selectedDetailVehicle.vehicle_code }}</h2>
            <p class="mt-1.5 flex flex-wrap items-center gap-2 text-sm text-slate-500"><span v-if="selectedDetailVehicle.plate" class="plate">{{ selectedDetailVehicle.plate }}</span>{{ periodLabel }}</p>
          </div>
          <button type="button" class="rounded-lg p-2 text-slate-500 transition hover:bg-slate-100 focus:outline-none focus-visible:ring-2 focus-visible:ring-emerald-600" aria-label="بستن جزئیات" @click="closeVehicleDetails"><X :size="20" /></button>
        </header>

        <div class="overflow-y-auto">
          <div v-if="loadingVehicleDetail" class="space-y-3 p-6"><div v-for="i in 4" :key="i" class="h-16 animate-pulse rounded-xl bg-slate-100" /></div>
          <div v-else-if="detailError" role="alert" class="m-5 rounded-xl border border-red-200 bg-red-50 p-4 text-sm text-red-800">{{ detailError }}</div>
          <div v-else-if="detailReport" class="space-y-6 p-5 sm:p-7">
            <dl class="grid gap-px overflow-hidden rounded-xl border border-slate-200 bg-slate-200 sm:grid-cols-2 lg:grid-cols-5">
              <div class="bg-white p-4"><dt class="flex items-center gap-2 text-xs font-semibold text-emerald-800"><span class="h-2 w-2 rounded-full bg-emerald-600" />درآمد کل</dt><dd class="mt-1.5 text-lg font-black tabular-nums text-slate-900">{{ formatRials(detailReport.totals?.revenue_rials) }} <small class="text-xs font-medium text-slate-500">ریال</small></dd></div>
              <div class="bg-white p-4"><dt class="flex items-center gap-2 text-xs font-semibold text-amber-800"><span class="h-2 w-2 rounded-full bg-amber-500" />هزینه کل</dt><dd class="mt-1.5 text-lg font-black tabular-nums text-slate-900">{{ money(detailReport.totals?.expense_rials) }} <small v-if="detailReport.totals?.expense_rials != null" class="text-xs font-medium text-slate-500">ریال</small></dd></div>
              <div class="bg-white p-4"><dt class="flex items-center gap-2 text-xs font-semibold text-amber-800"><span class="h-2 w-2 rounded-full bg-amber-500" />هزینه سوخت</dt><dd class="mt-1.5 text-lg font-black tabular-nums text-slate-900">{{ formatRials(detailReport.totals?.fuel_cost_rials) }} <small class="text-xs font-medium text-slate-500">ریال</small></dd><small class="text-slate-500">{{ faNumber(detailReport.fuel?.total_liters) }} لیتر</small></div>
              <div class="bg-slate-900 p-4 text-white"><dt class="text-xs font-semibold text-slate-300">مانده</dt><dd dir="ltr" class="mt-1.5 text-right text-lg font-black tabular-nums" :class="Number(detailReport.totals?.net_rials) < 0 ? 'text-rose-300' : 'text-white'">{{ money(detailReport.totals?.net_rials) }} <small v-if="detailReport.totals?.net_rials != null" class="text-xs font-medium text-slate-400">ریال</small></dd></div>
              <div class="bg-white p-4"><dt class="text-xs font-semibold text-slate-600">تعداد بارنامه</dt><dd class="mt-1.5 text-lg font-black tabular-nums text-slate-900">{{ faNumber(detailReport.totals?.bill_count) }}</dd></div>
            </dl>

            <section class="rounded-xl border border-slate-200 p-4 sm:p-5">
              <h3 class="font-extrabold text-slate-900">راننده و حقوق</h3>
              <p class="mt-2 text-sm text-slate-700">{{ selectedDetailVehicle.driver || detailReport.salary?.employee_name || 'راننده ثبت نشده' }}<span v-if="selectedDetailVehicle.personnel_code || detailReport.salary?.personnel_code" class="mr-2 text-xs text-slate-400">کد پرسنلی: {{ selectedDetailVehicle.personnel_code || detailReport.salary.personnel_code }}</span></p>
              <dl class="mt-4 grid gap-px overflow-hidden rounded-lg border border-slate-200 bg-slate-200 sm:grid-cols-3">
                <div class="bg-amber-50 p-3"><dt class="text-xs text-amber-800">جمع مزایای فیش</dt><dd class="mt-1 font-bold tabular-nums text-amber-950">{{ detailReport.salary?.gross_salary == null ? '—' : `${formatRials(detailReport.salary.gross_salary)} ریال` }}</dd></div>
                <div class="bg-white p-3"><dt class="text-xs text-slate-500">روزکارکرد مؤثر</dt><dd class="mt-1 font-bold tabular-nums">{{ detailReport.salary?.effective_days == null ? '—' : faNumber(detailReport.salary.effective_days) }}</dd></div>
                <div class="bg-white p-3"><dt class="text-xs text-slate-500">جمع مزایا</dt><dd class="mt-1 font-bold tabular-nums">{{ detailReport.salary?.total_benefits == null ? '—' : `${formatRials(detailReport.salary.total_benefits)} ریال` }}</dd></div>
              </dl>
            </section>

            <section v-if="detailReport.fuel" class="overflow-hidden rounded-xl border border-amber-200 bg-white">
              <div class="flex flex-wrap items-center justify-between gap-3 border-b border-amber-100 bg-amber-50 px-4 py-3">
                <div><h3 class="font-extrabold text-amber-950">هزینهٔ سوخت ثبت‌شده از فایل لیتراژ</h3><p class="mt-1 text-xs text-amber-800">{{ faNumber(detailReport.fuel.total_liters) }} لیتر مصرف در {{ periodLabel }}</p></div>
                <strong class="text-lg font-black tabular-nums text-amber-950">{{ formatRials(detailReport.fuel.total_rials) }} ریال</strong>
              </div>
              <p v-if="detailReport.fuel.unpriced_days" class="border-b border-rose-100 bg-rose-50 px-4 py-3 text-sm text-rose-800">برای {{ faNumber(detailReport.fuel.unpriced_days) }} روز نرخ ثبت نشده است؛ این مقدار در هزینهٔ محاسبه‌شده منظور نشده.</p>
              <div v-if="detailReport.fuel.details?.length" class="overflow-x-auto">
                <table :class="[ui.table, 'min-w-[620px]']"><thead><tr><th :class="ui.th">تاریخ</th><th :class="[ui.th, 'text-left']">لیتر</th><th :class="[ui.th, 'text-left']">نرخ هر لیتر (ریال)</th><th :class="[ui.th, 'text-left']">هزینهٔ روز (ریال)</th></tr></thead>
                  <tbody class="divide-y divide-slate-100"><tr v-for="(row, index) in detailReport.fuel.details" :key="`${row.used_at}-${index}`"><td :class="ui.td">{{ row.used_at }}</td><td :class="[ui.td, ui.num]">{{ faNumber(row.liters) }}</td><td :class="[ui.td, ui.num]">{{ row.rate_per_liter_rials == null ? '—' : formatRials(row.rate_per_liter_rials) }}</td><td :class="[ui.td, ui.num, 'font-bold']">{{ row.rate_per_liter_rials == null ? 'بدون نرخ' : formatRials(row.amount_rials) }}</td></tr></tbody>
                </table>
              </div>
              <p v-else class="px-4 py-6 text-center text-sm text-slate-500">برای این کامیون در این ماه لیتراژی از فایل سوخت ثبت نشده است.</p>
            </section>

            <section class="overflow-hidden rounded-xl border border-slate-200">
              <div class="border-b border-slate-100 px-4 py-3">
                <h3 class="font-extrabold text-slate-900">ریز هزینه‌های تجهیز</h3>
                <p v-if="detailReport.equipment" class="mt-1 text-xs text-slate-500">{{ detailReport.equipment.title }} · کد {{ detailReport.equipment.code }} · {{ detailReport.equipment.type_title }} ({{ detailReport.equipment.type_id }})</p>
                <p v-else-if="detailReport.equipment_status" class="mt-1 text-xs text-amber-700">وضعیت دریافت: {{ detailReport.equipment_status }}</p>
              </div>
              <div v-if="detailReport.equipment_costs?.length" class="overflow-x-auto">
                <table :class="[ui.table, 'min-w-[800px]']">
                  <thead><tr>
                    <th :class="ui.th">تاریخ</th><th :class="ui.th">شماره سند</th><th :class="ui.th">حساب</th><th :class="ui.th">شرح</th>
                    <th :class="[ui.th, 'text-left']">بدهکار (ریال)</th><th :class="[ui.th, 'text-left']">بستانکار (ریال)</th>
                  </tr></thead>
                  <tbody class="divide-y divide-slate-100">
                  <tr v-for="cost in detailReport.equipment_costs" :key="cost.id || `${cost.voucher_id}-${cost.row_number}`" class="hover:bg-slate-50">
                    <td :class="ui.td">{{ formatRoadDateTime(cost.voucher_date) }}</td>
                    <td :class="ui.td">{{ cost.voucher_number || cost.voucher_id }}</td>
                    <td :class="ui.td">{{ cost.account_title || '—' }}<span v-if="cost.account_code" class="mr-1 text-xs text-slate-400">({{ cost.account_code }})</span><span v-if="cost.excluded_from_total" class="mr-2 rounded bg-slate-100 px-1.5 py-0.5 text-[10px] text-slate-600">سوخت؛ در جمع محاسبه نشده</span></td>
                    <td :class="ui.td">{{ cost.voucher_description || '—' }}<span v-if="cost.excluded_from_income_total" class="mr-2 rounded bg-slate-100 px-1.5 py-0.5 text-[10px] text-slate-600">در جمع درآمد لحاظ نگردید</span></td>
                    <td :class="[ui.td, ui.num, 'font-bold', cost.excluded_from_total ? 'text-slate-400 line-through' : 'text-amber-800']">{{ formatRials(cost.debit) }}</td>
                    <td :class="[ui.td, ui.num, 'font-bold', cost.excluded_from_income_total ? 'text-slate-400 line-through' : 'text-emerald-800']">{{ formatRials(cost.credit) }}</td>
                  </tr>
                  </tbody>
                </table>
              </div>
              <p v-else class="px-4 py-8 text-center text-sm text-slate-500">ریز هزینه‌ای برای این دوره ثبت نشده است.</p>
            </section>

            <section v-if="detailReport.indirect_expenses?.length" class="overflow-hidden rounded-xl border border-slate-200">
              <div class="border-b border-slate-100 px-4 py-3"><h3 class="font-extrabold text-slate-900">هزینه‌های غیرمستقیم این کامیون</h3></div>
              <div class="overflow-x-auto"><table :class="ui.table"><thead><tr><th :class="ui.th">عنوان هزینه</th><th :class="ui.th">راننده</th><th :class="[ui.th, 'text-left']">روزکارکرد</th><th :class="[ui.th, 'text-left']">مبلغ (ریال)</th></tr></thead><tbody class="divide-y divide-slate-100"><tr v-for="cost in detailReport.indirect_expenses" :key="cost.id"><td :class="ui.td">{{ cost.title }}<p v-if="cost.notes" class="mt-1 text-xs text-slate-500">{{ cost.notes }}</p></td><td :class="ui.td">{{ cost.employee_name }} ({{ cost.personnel_code }})</td><td :class="[ui.td, ui.num]">{{ cost.effective_days == null ? '—' : faNumber(cost.effective_days) }}</td><td :class="[ui.td, ui.num, 'font-bold text-amber-900']">{{ formatRials(cost.amount_rials) }}</td></tr></tbody></table></div>
            </section>

            <section class="overflow-hidden rounded-xl border border-slate-200">
              <div class="border-b border-slate-100 px-4 py-3"><h3 class="font-extrabold text-slate-900">بارنامه‌ها</h3></div>
              <div v-if="detailReport.bills?.length" class="overflow-x-auto">
                <table :class="[ui.table, 'min-w-[800px]']">
                  <thead><tr>
                    <th :class="ui.th">تاریخ</th><th :class="ui.th">شماره بارنامه</th><th :class="ui.th">راننده</th><th :class="ui.th">مسیر</th>
                    <th :class="[ui.th, 'text-left']">درآمد (ریال)</th>
                  </tr></thead>
                  <tbody class="divide-y divide-slate-100">
                  <tr v-for="bill in detailReport.bills" :key="bill.id" class="hover:bg-slate-50">
                    <td :class="ui.td">{{ formatRoadDateTime(bill.bill_issued_at) }}</td>
                    <td :class="[ui.td, 'font-semibold text-slate-900']">{{ bill.bill_number }}</td>
                    <td :class="ui.td">{{ bill.driver_name || '—' }}</td>
                    <td :class="ui.td"><span class="inline-flex items-center gap-2">{{ bill.origin || '—' }}<ArrowLeft :size="14" class="text-slate-400" aria-label="به" />{{ bill.destination || '—' }}</span></td>
                    <td :class="[ui.td, ui.num, 'font-bold text-emerald-800']">{{ formatRials(bill.revenue_rials) }}</td>
                  </tr>
                  </tbody>
                </table>
              </div>
              <p v-else class="px-4 py-8 text-center text-sm text-slate-500">بارنامه‌ای برای این دوره ثبت نشده است.</p>
            </section>

            <section v-if="detailReport.manual_expenses?.length" class="overflow-hidden rounded-xl border border-amber-200">
              <div class="flex flex-wrap items-center justify-between gap-3 border-b border-amber-100 bg-amber-50 px-4 py-3">
                <h3 class="font-extrabold text-amber-950">هزینه‌های ثبت‌شدهٔ دستی و اکسل</h3>
                <strong class="text-sm font-black tabular-nums text-amber-900">جمع: {{ formatRials(detailReport.totals?.manual_expense_rials) }} ریال</strong>
              </div>
              <div class="overflow-x-auto">
                <table :class="[ui.table, 'min-w-[650px]']">
                  <thead><tr><th :class="ui.th">عنوان</th><th :class="ui.th">راننده / کد پرسنلی</th><th :class="ui.th">تاریخ</th><th :class="ui.th">توضیحات</th><th :class="[ui.th, 'text-left']">مبلغ (ریال)</th></tr></thead>
                  <tbody class="divide-y divide-slate-100">
                    <tr v-for="expense in detailReport.manual_expenses" :key="expense.id">
                      <td :class="[ui.td, 'font-semibold']">{{ expense.subject || 'هزینهٔ ثبت‌شده' }}</td>
                      <td :class="ui.td">{{ expense.employee_name || '—' }}<span v-if="expense.personnel_code" class="mr-1 text-xs text-slate-400">({{ expense.personnel_code }})</span></td>
                      <td :class="ui.td">{{ formatRoadDateTime(expense.spent_at) }}</td>
                      <td :class="ui.td">{{ expense.description || '—' }}</td>
                      <td :class="[ui.td, ui.num, 'font-bold text-amber-900']">{{ formatRials(expense.amount_rials) }}</td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </section>

            <section v-if="manualIncomeRows(detailReport.manual_incomes).length" class="overflow-hidden rounded-xl border border-slate-200">
              <div class="border-b border-slate-100 px-4 py-3"><h3 class="font-extrabold text-slate-900">درآمدهای ثبت‌شده بدون بارنامه</h3></div>
              <div class="overflow-x-auto">
                <table :class="[ui.table, 'min-w-[650px]']">
                  <thead><tr>
                    <th :class="ui.th">شرکت</th><th :class="ui.th">از</th><th :class="ui.th">تا</th><th :class="ui.th">مدت کار</th><th :class="[ui.th, 'text-left']">درآمد (ریال)</th>
                  </tr></thead>
                  <tbody class="divide-y divide-slate-100">
                  <tr v-for="income in manualIncomeRows(detailReport.manual_incomes)" :key="income.id">
                    <td :class="ui.td">{{ income.company_name }}</td>
                    <td :class="ui.td">{{ formatRoadDateTime(income.from_at) }}</td>
                    <td :class="ui.td">{{ formatRoadDateTime(income.to_at) }}</td>
                    <td :class="ui.td">{{ Number(income.working_hours).toLocaleString('fa-IR') }} ساعت</td>
                    <td :class="[ui.td, ui.num, 'font-bold text-emerald-800']">{{ formatRials(income.revenue_rials) }}</td>
                  </tr>
                  </tbody>
                </table>
              </div>
            </section>
            <section v-if="manualIncomeRows(detailReport.manual_incomes, true).length" class="overflow-hidden rounded-xl border border-slate-200">
              <div class="border-b border-slate-100 px-4 py-3"><h3 class="font-extrabold text-slate-900">درآمدهای واردشده از اکسل</h3></div>
              <div class="overflow-x-auto"><table :class="[ui.table, 'min-w-[650px]']">
                <thead><tr><th :class="ui.th">تاریخ</th><th :class="ui.th">کد پرسنلی</th><th :class="ui.th">توضیحات</th><th :class="[ui.th, 'text-left']">مبلغ (ریال)</th></tr></thead>
                <tbody class="divide-y divide-slate-100"><tr v-for="income in manualIncomeRows(detailReport.manual_incomes, true)" :key="income.id"><td :class="ui.td">{{ formatRoadDateTime(income.from_at) }}</td><td :class="ui.td">{{ income.personnel_code }}</td><td :class="ui.td">{{ income.description || '—' }}</td><td :class="[ui.td, ui.num, 'font-bold text-emerald-800']">{{ formatRials(income.revenue_rials) }}</td></tr></tbody>
              </table></div>
            </section>
          </div>
        </div>
      </section>
    </div>
  </main>
</template>

<style scoped>
/* پلاک: قاب با نوار آبی کنار، شبیه پلاک خودرو */
.plate {
  display: inline-flex;
  align-items: center;
  white-space: nowrap;
  border: 1.5px solid #334155;
  border-left: 7px solid #1d4ed8;
  border-radius: 6px;
  background: #fff;
  padding: 1px 8px;
  font-size: 0.8125rem;
  font-weight: 700;
  color: #0f172a;
}

.road-date-picker :deep(.vpd-input-group) {
  width: 100%;
  align-items: stretch;
  overflow: hidden;
  border: 1px solid #cbd5e1;
  border-radius: 0.5rem;
  background: #fff;
  transition: border-color 0.15s, box-shadow 0.15s;
}

.road-date-picker :deep(.vpd-input-group:focus-within) {
  border-color: #b45309;
  box-shadow: 0 0 0 2px rgb(180 83 9 / 0.15);
}

.road-date-picker :deep(.vpd-input-group input.road-date-input) {
  display: block;
  width: auto;
  min-width: 0;
  flex: 1 1 auto;
  margin: 0;
  border: 0;
  border-radius: 0;
  background: transparent;
  padding: 0.625rem 0.75rem;
  font-size: 0.875rem;
  line-height: 1.5;
  color: #0f172a;
  outline: 0;
  box-shadow: none;
}

.road-date-picker :deep(.vpd-icon-btn) {
  flex: 0 0 2.75rem;
  padding: 0;
  color: #fff;
}
</style>
