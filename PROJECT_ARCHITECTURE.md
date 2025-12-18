# پێکھاتە و لۆجیکی تەواوی بەرنامەی کلینیکی ددان

## 📋 پێکھاتەی گشتی

بەرنامەکە بە شێوەیەکی ساکارکراو و بە شێوەیەکی باش پێک هاتووە بە بەکارهێنانی **Flutter/Dart** و **Material Design 3**.

---

## 🏗️ پێکھاتەی فایلەکان

### 1. **Models (مۆدێلەکان)**
پێکھاتەی داتا و زانیاریەکان

#### `lib/models/patient.dart`
- **کلاس**: `Patient`
- **فیلدەکان**:
  - `id` (String) - ID یەکی تایبەت
  - `name` (String) - ناوی نەخۆش
  - `age` (int) - تەمەن
  - `gender` (String) - جێندەر (نێر/مێ)
  - `phone` (String) - ژمارەی تەلەفۆن
  - `address` (String) - ناونیشان
  - `bloodType` (String) - جۆری خوێن (O+, O-, A+, A-, B+, B-, AB+, AB-)
  - `barcode` (String) - بارکۆد
  - `notes` (String?) - تێبیین/نەخۆشیەکان (دەکرێت بەتاڵ بێت)
- **مەتۆدەکان**:
  - `fromJson()` - دروستکردنی نەخۆش لە JSON
  - `toJson()` - گۆڕینی نەخۆش بۆ JSON

#### `lib/models/transaction.dart`
- **Enum**: `TransactionType` (income, expense)
- **کلاس**: `Transaction`
- **فیلدەکان**:
  - `id` (String) - ID یەکی تایبەت
  - `type` (TransactionType) - جۆری تۆمار (داهات/خەرج)
  - `description` (String) - وەسف
  - `amount` (double) - بڕی پارە
  - `date` (DateTime) - بەروار
  - `category` (String?) - پۆلی تۆمار (دەکرێت بەتاڵ بێت)
  - `notes` (String?) - تێبیین (دەکرێت بەتاڵ بێت)
- **مەتۆدەکان**:
  - `fromJson()` - دروستکردنی تۆمار لە JSON
  - `toJson()` - گۆڕینی تۆمار بۆ JSON

#### `lib/models/debt.dart`
- **کلاس**: `Debt`
- **فیلدەکان**:
  - `id` (String) - ID یەکی تایبەت
  - `patientId` (String) - ID ی نەخۆش
  - `patientName` (String) - ناوی نەخۆش
  - `amount` (double) - بڕی قەرز
  - `date` (DateTime) - بەرواری قەرز
  - `description` (String?) - وەسف (دەکرێت بەتاڵ بێت)
  - `isPaid` (bool) - ئایا پارە دراوە (default: false)
- **مەتۆدەکان**:
  - `fromJson()` - دروستکردنی قەرز لە JSON
  - `toJson()` - گۆڕینی قەرز بۆ JSON
  - `copyWith()` - دروستکردنی کۆپی بە گۆڕانکاری

#### `lib/models/patient_visit.dart`
- **کلاس**: `PatientVisit`
- **فیلدەکان**:
  - `id` (String) - ID یەکی تایبەت
  - `patientId` (String) - ID ی نەخۆش
  - `visitDate` (DateTime) - بەرواری سەردان
  - `diagnosis` (String?) - دەستنیشانکردن (دەکرێت بەتاڵ بێت)
  - `treatment` (String?) - چارەسەر (دەکرێت بەتاڵ بێت)
  - `notes` (String?) - تێبیین (دەکرێت بەتاڵ بێت)
- **مەتۆدەکان**:
  - `fromJson()` - دروستکردنی سەردان لە JSON
  - `toJson()` - گۆڕینی سەردان بۆ JSON

---

### 2. **Services (خزمەتگوزاریەکان)**
بەڕێوەبردنی داتا و لۆجیکی بزنس

#### `lib/services/patient_service.dart`
- **پاترنی**: Singleton
- **کلاس**: `PatientService`
- **مەتۆدەکان**:
  - `addPatient(Patient patient)` - زیادکردنی نەخۆش
  - `getAllPatients()` - گەڕاندنەوەی هەموو نەخۆشەکان
  - `getPatientById(String id)` - گەڕاندنەوەی نەخۆش بەپێی ID
  - `getPatientByBarcode(String barcode)` - گەڕاندنەوەی نەخۆش بەپێی بارکۆد
  - `getPatientByIdOrBarcode(String idOrBarcode)` - گەڕاندنەوەی نەخۆش بەپێی ID یان بارکۆد
  - `generateId()` - دروستکردنی ID یەکی تایبەت (PAT + timestamp)
  - `generateBarcode()` - دروستکردنی بارکۆدی تایبەت (BC + timestamp)
- **داتا**: `List<Patient> _patients` - لیستی نەخۆشەکان

#### `lib/services/financial_service.dart`
- **پاترنی**: Singleton
- **کلاس**: `FinancialService`
- **مەتۆدەکان**:
  - `addTransaction(Transaction transaction)` - زیادکردنی تۆمار
  - `getAllTransactions()` - گەڕاندنەوەی هەموو تۆمارەکان
  - `getIncomeTransactions()` - گەڕاندنەوەی تۆمارەکانی داهات
  - `getExpenseTransactions()` - گەڕاندنەوەی تۆمارەکانی خەرج
  - `getTotalIncome()` - کۆی داهات
  - `getTotalExpense()` - کۆی خەرج
  - `getProfit()` - سود (داهات - خەرج)
  - `generateId()` - دروستکردنی ID یەکی تایبەت (TXN + timestamp)
  - `deleteTransaction(String id)` - سڕینەوەی تۆمار
- **داتا**: `List<Transaction> _transactions` - لیستی تۆمارەکان

#### `lib/services/debt_service.dart`
- **پاترنی**: Singleton
- **کلاس**: `DebtService`
- **مەتۆدەکان**:
  - `addDebt(Debt debt)` - زیادکردنی قەرز
  - `getAllDebts()` - گەڕاندنەوەی هەموو قەرزەکان
  - `getDebtsByPatientId(String patientId)` - گەڕاندنەوەی قەرزەکانی نەخۆشێکی دیاریکراو
  - `getTotalDebtByPatientId(String patientId)` - کۆی قەرزی نەخۆشێکی دیاریکراو
  - `getUnpaidDebtByPatientId(String patientId)` - کۆی قەرزی نەپاردراو
  - `getPaidDebtByPatientId(String patientId)` - کۆی قەرزی پاردراو
  - `markDebtAsPaid(String debtId)` - نیشاندانی قەرز وەک پاردراو
  - `generateId()` - دروستکردنی ID یەکی تایبەت (DEBT + timestamp)
  - `deleteDebt(String id)` - سڕینەوەی قەرز
- **داتا**: `List<Debt> _debts` - لیستی قەرزەکان

#### `lib/services/visit_service.dart`
- **پاترنی**: Singleton
- **کلاس**: `VisitService`
- **مەتۆدەکان**:
  - `addVisit(PatientVisit visit)` - زیادکردنی سەردان
  - `getAllVisits()` - گەڕاندنەوەی هەموو سەردانەکان
  - `getVisitsByPatientId(String patientId)` - گەڕاندنەوەی سەردانەکانی نەخۆشێکی دیاریکراو
  - `generateId()` - دروستکردنی ID یەکی تایبەت (VISIT + timestamp)
- **داتا**: `List<PatientVisit> _visits` - لیستی سەردانەکان

---

### 3. **Screens (پەیجەکان)**
UI و بەکارهێنانی بەرنامە

#### `lib/main.dart`
- **کلاس**: `DentalClinicApp` (StatefulWidget)
- **تایبەتمەندیەکان**:
  - Theme management (ڕووناک/تاریک/سیستەم)
  - Material Design 3
  - ڕەنگی سەرەکی: `Color(0xFF2E7D32)` (سەوز)
  - فۆنت: Cairo
  - پشتگیری Desktop (Windows, Linux, macOS) و Web
- **Navigation**: `DashboardScreen` وەک home

#### `lib/screens/dashboard_screen.dart`
- **کلاس**: `DashboardScreen` (StatelessWidget)
- **تایبەتمەندیەکان**:
  - Statistics Cards (نەخۆشی ئەمڕۆ، داهات، نەخۆشی ئەم هەفتەیە، کۆی نەخۆش)
  - Quick Actions Cards:
    - تۆمارکردنی نەخۆش → `PatientRegistrationScreen`
    - بەشی دارایی → `FinancialScreen`
    - جەدوەلی نەخۆشەکان → `AppointmentsScreen`
    - بەشی دکتۆر (mobile) / لیستی نەخۆشەکان (desktop) → `DoctorScreen` / `PatientsListScreen`
  - Responsive design (mobile/desktop)
  - Theme toggle button
- **Navigation**: بۆ هەموو بەشەکانی تر

#### `lib/screens/patient_registration_screen.dart`
- **کلاس**: `PatientRegistrationScreen` (StatefulWidget)
- **تایبەتمەندیەکان**:
  - Form validation
  - Auto-generated ID و Barcode
  - فیلدەکان:
    - ID (read-only, auto-generated)
    - ناوی تەواو (required)
    - تەمەن (required, number)
    - جێندەر (dropdown: نێر/مێ)
    - ژمارەی تەلەفۆن (required)
    - جۆری خوێن (dropdown: O+, O-, A+, A-, B+, B-, AB+, AB-)
    - بارکۆد (auto-generated, editable)
    - ناونیشان (required)
    - تێبیین - نەخۆشیەکان (optional)
  - دوای تۆمارکردن:
    - دایالۆگی سەرکەوتن
    - دوگمە: "برو بۆ بەشی دکتۆر" → `DoctorScreen` (لەگەڵ نەخۆش)
    - دوگمە: "باشە" → گەڕانەوە بۆ داشبۆرد
- **Service**: `PatientService`

#### `lib/screens/doctor_screen.dart`
- **کلاس**: `DoctorScreen` (StatefulWidget)
- **تایبەتمەندیەکان**:
  - دوو دۆخی UI:
    1. **لیستی نەخۆشەکان**: نیشاندانی هەموو نەخۆشەکان
    2. **زانیاریەکانی نەخۆش**: نیشاندانی زانیاری تەواوی نەخۆشێکی دیاریکراو
  - Search functionality (بە ID یان بارکۆد)
  - زانیاریەکانی نەخۆش:
    - ناوی تەواو، تەمەن، جێندەر
    - ژمارەی تەلەفۆن، ناونیشان
    - جۆری خوێن، بارکۆد
    - تێبیین - نەخۆشیەکان
  - قەرزەکان:
    - کۆی قەرز، نەپاردراو
    - لیستی قەرزەکان (پاردراو/نەپاردراو)
    - زیادکردنی قەرز
    - نیشاندانی قەرز وەک پاردراو
  - سەردانەکان:
    - لیستی سەردانەکان
    - زیادکردنی سەردان (دەستنیشانکردن)
  - دوگمەکان:
    - "زیادکردنی قەرز" → دایالۆگی زیادکردنی قەرز
    - "دەستنیشانکردن" → دایالۆگی زیادکردنی سەردان
- **Services**: `PatientService`, `DebtService`, `VisitService`, `FinancialService`
- **پەیوەندی**: کاتێک قەرز زیاد دەکرێت یان پارە دراو دەکرێت، تۆمارێک بۆ `FinancialService` زیاد دەکرێت

#### `lib/screens/financial_screen.dart`
- **کلاس**: `FinancialScreen` (StatefulWidget)
- **تایبەتمەندیەکان**:
  - Summary Cards:
    - کۆی داهات
    - کۆی خەرج
    - سود (داهات - خەرج)
  - Filter (هەموو/داهات/خەرج)
  - لیستی تۆمارەکان:
    - وەسف، بڕی پارە، بەروار
    - جۆری تۆمار (داهات/خەرج)
    - پۆل
  - زیادکردنی تۆمار (FloatingActionButton):
    - جۆری تۆمار (داهات/خەرج)
    - وەسف (required)
    - بڕی پارە (required, number)
    - بەروار (date picker)
    - پۆل (optional)
    - تێبیین (optional)
  - سڕینەوەی تۆمار
  - Auto-add sample transactions (ئەگەر لیست بەتاڵ بێت)
- **Service**: `FinancialService`

#### `lib/screens/appointments_screen.dart`
- **کلاس**: `AppointmentsScreen` (StatefulWidget)
- **تایبەتمەندیەکان**:
  - Date picker (بۆ هەڵبژاردنی بەروار)
  - Summary Cards:
    - سەردانی ئەمڕۆ
    - کۆی سەردان
  - لیستی سەردانەکان بۆ بەرواری هەڵبژێردراو:
    - ناوی نەخۆش
    - کات (HH:mm)
    - دەستنیشان (ئەگەر هەبێت)
  - Tap بۆ سەردان → `DoctorScreen` (لەگەڵ نەخۆش)
- **Services**: `VisitService`, `PatientService`

#### `lib/screens/patients_list_screen.dart`
- **کلاس**: `PatientsListScreen` (StatefulWidget)
- **تایبەتمەندیەکان**:
  - Search bar (بە ناو، ID، بارکۆد، تەلەفۆن)
  - Summary Cards:
    - کۆی نەخۆش
    - نەخۆشی دۆزراو
  - لیستی نەخۆشەکان:
    - ناوی نەخۆش
    - تەمەن، جێندەر
    - ID، بارکۆد
    - قەرز (ئەگەر هەبێت)
  - Tap بۆ نەخۆش → `DoctorScreen` (لەگەڵ نەخۆش)
- **Services**: `PatientService`, `DebtService`

---

### 4. **Utils (ئامرازەکان)**

#### `lib/utils/theme_helper.dart`
- **کلاس**: `ThemeHelper`
- **مەتۆدەکان**:
  - `getCardColor(BuildContext context)` - ڕەنگی کارت
  - `getBackgroundColor(BuildContext context)` - ڕەنگی background
  - `getTextColor(BuildContext context)` - ڕەنگی text
  - `getSecondaryTextColor(BuildContext context)` - ڕەنگی text کەمتر

---

## 🔄 پەیوەندیەکان نێوان بەشەکان

### 1. **Patient Registration → Doctor Screen**
- کاتێک نەخۆشێک تۆمار دەکرێت، دەکرێت بچێتە بەشی دکتۆر لەگەڵ نەخۆش

### 2. **Doctor Screen → Financial Service**
- کاتێک قەرز زیاد دەکرێت → تۆماری خەرج زیاد دەکرێت بۆ `FinancialService`
- کاتێک قەرز وەک پاردراو نیشان دەکرێت → تۆماری داهات زیاد دەکرێت بۆ `FinancialService`

### 3. **Appointments Screen → Doctor Screen**
- کاتێک سەردانێک دەگرێت → بچێتە بەشی دکتۆر لەگەڵ نەخۆش

### 4. **Patients List Screen → Doctor Screen**
- کاتێک نەخۆشێک دەگرێت → بچێتە بەشی دکتۆر لەگەڵ نەخۆش

---

## 🎨 دیزاین و Theme

### ڕەنگەکان
- **سەرەکی**: `Color(0xFF2E7D32)` (سەوز)
- **داهات**: `Color(0xFF4CAF50)` (سەوز)
- **خەرج**: `Color(0xFFF44336)` (سور)
- **قەرز**: `Color(0xFFFF9800)` (نارەنجی)
- **دکتۆر**: `Color(0xFF9C27B0)` (مۆر)
- **تۆمارکردن**: `Color(0xFF2196F3)` (شین)

### فۆنت
- **Cairo** (ئەگەر دامەزراو بێت)

### Material Design 3
- بەکارهێنانی Material Design 3 بۆ هەموو widgets
- Card design بە shadow
- Border radius: 12-15px
- Padding: 15-20px

---

## 📱 Responsive Design

### Mobile (< 800px)
- Column layout بۆ feature cards
- Single column بۆ statistics
- Full width cards

### Desktop (≥ 800px)
- Grid layout (2 columns) بۆ feature cards
- Row layout بۆ statistics (4 cards)
- Constrained width (max 1400px)

### Platform Detection
- `kIsWeb` بۆ web detection
- `Platform.isWindows/Linux/MacOS` بۆ desktop detection

---

## 🔍 ID Generation Pattern

هەموو services بە شێوەیەکی یەکسان ID دروست دەکەن:
- **Patient**: `PAT{timestamp}`
- **Transaction**: `TXN{timestamp}`
- **Debt**: `DEBT{timestamp}`
- **Visit**: `VISIT{timestamp}`
- **Barcode**: `BC{timestamp}`

---

## ⚠️ کێشەکان و چارەسەرەکان

### ✅ کێشەی Financial Screen (چارەسەر کرا)
- **کێشە**: بەشێک جاران crash دەکات کاتێک دەکرێتەوە
- **هۆکار**: Logging زیادە و error handling نەبوو
- **چارەسەر**: 
  - ✅ لابردنی logging زیادە
  - ✅ `mounted` check لە `setState` پێشتر
  - ✅ `WidgetsBinding.instance.addPostFrameCallback` بۆ initialization
  - ✅ Error handling بە `try-catch` و error UI
  - ✅ ساکارکردنی کۆد

### ✅ Platform Compatibility (چارەسەر کرا)
- **کێشە**: `dart:io` لە web کار ناکات
- **چارەسەر**: 
  - ✅ لابردنی `dart:io` imports لە screens
  - ✅ `kIsWeb` check لە dashboard بۆ platform detection
  - ✅ `print` statements بۆ logging لە web
  - ✅ ساکارکردنی logging بۆ console output

### ✅ Error Handling (چارەسەر کرا)
- **چارەسەر**: 
  - ✅ Error handling لە `FinancialScreen` build method
  - ✅ Error UI بۆ نیشاندانی کێشەکان
  - ✅ `debugPrint` بۆ logging
  - ✅ `mounted` checks لە async operations

### ✅ State Management (چارەسەر کرا)
- **چارەسەر**: 
  - ✅ `mounted` check لە `setState` لە `initState` callback
  - ✅ Error handling لە state mutations
  - ✅ ساکارکردنی service methods

---

## 📝 تێبینیەکان

1. **Data Persistence**: ئێستا هەموو داتا لە memory دا دەمێنێتەوە. بۆ production، دەبێت database (SQLite, Hive, یان backend) بەکاربهێنرێت.

2. **Validation**: Form validation لە `PatientRegistrationScreen` و `FinancialScreen` هەیە.

3. **Navigation**: هەموو navigation بە `Navigator.push` و `MaterialPageRoute` دەکرێت.

4. **State Management**: ئێستا `setState` بەکارهاتووە. بۆ بەرنامەی گەورەتر، دەکرێت Provider, Riverpod، یان Bloc بەکاربهێنرێت.

5. **Error Handling**: هەندێک لە services دا `try-catch` هەیە، بەڵام دەبێت زیاتر بکرێت.

---

## 🚀 بەکارهێنان

### Navigation Flow
```
Dashboard
├── Patient Registration → Doctor Screen (with patient)
├── Financial Screen
├── Appointments Screen → Doctor Screen (with patient)
└── Doctor Screen / Patients List Screen
    └── Doctor Screen (with patient)
        ├── Add Debt → Financial Service
        └── Add Visit
```

### Data Flow
```
Patient Registration
    ↓
PatientService.addPatient()
    ↓
Doctor Screen
    ↓
DebtService.addDebt() → FinancialService.addTransaction()
    ↓
VisitService.addVisit()
```

---

## 📚 Dependencies

- `flutter/material.dart` - UI framework
- `intl` - Date formatting
- `flutter/foundation.dart` - Platform detection (`kIsWeb`)
- `dart:io` - Platform detection (desktop only)

---

## ✅ Checklist بۆ چارەسەرکردنی کێشەکان

کاتێک کێشەیەک هەیە، سەیری ئەمانە بکە:

- [ ] Service singleton pattern کار دەکات؟
- [ ] Navigation routes دروستن؟
- [ ] Form validation کار دەکات؟
- [ ] State management (setState) دروست کار دەکات؟
- [ ] Platform compatibility (web/desktop)؟
- [ ] Error handling هەیە؟
- [ ] Data flow دروستە؟
- [ ] UI responsive design کار دەکات؟
- [ ] Theme و colors دروستن؟
- [ ] ID generation کار دەکات؟

---

**ئەم بەندە تەواوی لۆجیک و کردارەکانی بەرنامەکە لەخۆ دەگرێت. لە کاتی چارەسەرکردنی کێشەکان، سەیری ئەم بەندە بکە بۆ تێگەیشتن لە پێکھاتە و پەیوەندیەکان.**
