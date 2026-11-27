# Chromia OS 17 — ChromeOS × Android 17 Desktop Shell

<p align="center">
  <strong>تجربة سطح مكتب عصرية مستوحاة من Google ChromeOS 17 و Android 17 (Material 3 Expressive) مبنية بالكامل بلغة Kotlin و Jetpack Compose.</strong><br/>
  <em>A modern Chromebook OS 17 &amp; Android 17 (Material 3 Expressive) desktop environment for Android with a real WebView browser, multi-window multitasking, lock screen, system apps launcher, live battery sound alerts, and 4 adaptive device modes.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android"/>
  <img src="https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin"/>
  <img src="https://img.shields.io/badge/UI-Jetpack%20Compose%20M3-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose"/>
  <img src="https://img.shields.io/badge/Storage-Room%20%2B%20DataStore-0EA5E9?style=for-the-badge" alt="Room + DataStore"/>
  <img src="https://img.shields.io/badge/MinSDK-24%2B-1E293B?style=for-the-badge" alt="MinSDK 24"/>
</p>

---

## GitHub Repository Description (Ready to Copy)

> **Short "About" Description (EN):**
> `Chromebook OS 17 & Android 17 inspired desktop shell for Android built with Kotlin & Jetpack Compose — featuring multi-window multitasking, real WebView multi-tab browser, Quick Settings, Lock Screen with PIN, live battery sound alerts, system apps launcher, and Phone/Tablet/PC/Chromebook modes.`
>
> **الوصف المختصر للمستودع (AR):**
> `واجهة نظام أندرويد متكاملة مستوحاة من ChromeOS 17 و Android 17 بلغة Kotlin و Jetpack Compose، تضم نوافذ متعددة، متصفح ويب حقيقي بالتبويبات، مركز تحكم وإشعارات، شاشة قفل ذكية، أصوات تنبيهات البطارية الحقيقية، مشغل تطبيقات النظام، و4 أوضاع تشغيل (هاتف، تابلت، كمبيوتر، Chromebook).`
>
> **Recommended GitHub Topics:**
> `android` `kotlin` `jetpack-compose` `material-3` `chromeos` `android-17` `desktop-environment` `webview-browser` `room-database` `datastore`

---

## Showcase & Promo Video | صور الواجهة وفيديو الإعلان

| Desktop, Browser & Quick Settings | Lock Screen, Live Battery & Notifications |
| :---: | :---: |
| ![Chromia OS 17 Interface Showcase](docs/images/chromia_os_interface_showcase.jpg) | ![Chromia OS 17 Lock Screen Showcase](docs/images/chromia_os_lockscreen_showcase.jpg) |

- **Promotional Ad Video (1080p MP4):** [`docs/chromia_os_promo.mp4`](docs/chromia_os_promo.mp4)

---

## المميزات الرئيسية | Key Features

### 1. واجهة سطح مكتب ChromeOS 17 × Android 17 وأوضاع الأجهزة الأربعة
- تصميم **Material 3 Expressive** مع حواف دائرية، خلفيات نهارية وليلية مخصصة، ودعم كامل للوضع الفاتح والداكن.
- شريط سفلي (**ChromeOS Shelf / Dock**) يضم زر قائمة التطبيقات، التطبيقات المثبتة، شريط المهام للنوافذ المفتوحة، ومنطقة الحالة (الساعة، الشبكة، نسبة البطارية، وقفل الشاشة).
- **4 أوضاع تشغيل متكيفة (`DeviceFormMode`)** يمكن التبديل بينها من الإعدادات أو مركز التحكم السريع:
  - **Phone (هاتف):** عرض ملء شاشة مريح للهواتف مع تنقل سلس.
  - **Tablet (تابلت):** وضع مزدوج متوازن للنوافذ الكبيرة.
  - **PC (كمبيوتر مكتبي):** نوافذ حرة قابلة للسحب والتكبير والتصغير.
  - **Chromebook (كمبيوتر Chromebook):** تجربة ChromeOS الكاملة مع Shelf مدمج وتعدد مهام سريع.

### 2. متصفح ويب حقيقي متكامل (`WebView` Engine)
- متصفح ويب فعلي مبني على Android `WebView` مع دعم **JavaScript**، **Cookies**، **DOM/Local Storage**.
- إدارة متعددة للألسنة (**Multi-Tab**)، شريط عنوان ذكي للروابط والبحث، أزرار الرجوع والتقدم والتحديث، صفحة بداية سريعة، والمفضلة (**Bookmarks**) وسجل التصفح (**History**) المحفوظين محلياً.
- معالجة ذكية لأخطاء الاتصال وأوضاع عدم الاتصال.

### 3. مركز التحكم السريع والإشعارات الحقيقية (`Quick Settings & Notifications`)
- قراءة لحظية لنسبة البطارية وحالة الشحن عبر `BatteryManager` و `Intent.ACTION_BATTERY_CHANGED`.
- عرض حالة الاتصال الحقيقية عبر `ConnectivityManager`.
- تحكم حقيقي في السطوع، فلتر حماية العين الليلي (**Night Light**)، مستوى الصوت (`AudioManager`)، وضع ملء الشاشة (**Immersive Fullscreen**)، تبديل الثيم، وقفل الواجهة يدوياً.
- مركز إشعارات متكامل مع عداد وإمكانية القراءة والمسح.

### 4. شاشة قفل ذكية (`Lock Screen Overlay`)
- ساعة وتاريخ كبيران بتحديث حي، ومؤشر البطارية والشحن مباشرة على شاشة القفل.
- معاينة أحدث الإشعارات مع إمكانية فتحها أو تجاهلها.
- فتح قفل سلس عبر السحب للأعلى، زر فتح القفل، أو **رمز PIN اختياري من 4 أرقام**.

### 5. محرك أصوات وتنبيهات البطارية الحقيقية (`BatterySoundEngine`)
- مولد أصوات برمجي مدمج يعتمد على `AudioTrack` لتوليد نغمات ناعمة وعصرية دون الحاجة لملفات صوتية خارجية:
  - عند توصيل الشاحن (`Charging Connected`).
  - عند فصل الشاحن (`Unplugged / Not Charging`).
  - عند انخفاض البطارية (`Low Battery`) مع حد نسبة قابل للتخصيص (مثل 15% أو 20%).
  - عند اكتمال الشحن (`Full Battery - 100%`).
- إمكانية كتم الأصوات، التحكم بمستوى صوت التنبيهات، تفعيل/تعطيل كل تنبيه، وتجربة كل صوت من الإعدادات.

### 6. تطبيقات مدمجة + قائمة تطبيقات النظام المثبتة
- **التطبيقات المدمجة:** المتصفح (`Browser`)، مدير الملفات (`Files`)، المفكرة (`Notes`)، الآلة الحاسبة (`Calculator`)، والإعدادات (`Settings`).
- **مشغل تطبيقات النظام (`SystemAppsLoader`):** يعرض التطبيقات المثبتة على جهاز الأندرويد داخل قائمة التطبيقات مع إمكانية فتحها مباشرة بشكل متوافق مع سياسات Google Play (`<queries>`).

---

## بنية المشروع | Project Structure

```text
app/src/main/java/com/example/
├── MainActivity.kt                 # نقطة الدخول وإدارة Edge-to-Edge والنظام
├── data/local/
│   ├── ChromiaDatabase.kt          # قاعدة بيانات Room المحلية
│   ├── Entities.kt                 # الكيانات: التبويبات، المفضلة، السجل، الملاحظات، الإشعارات
│   ├── Daos.kt                     # واجهات الوصول للبيانات (DAOs)
│   ├── ChromiaRepository.kt        # مستودع البيانات الموحد
│   └── OsPreferencesRepository.kt  # حفظ التفضيلات عبر Jetpack DataStore
├── model/
│   └── OsWindowModels.kt           # نماذج النوافذ، أوضاع الأجهزة، وحالة النظام
├── system/
│   ├── BatterySoundEngine.kt       # مولد أصوات تنبيهات البطارية عبر AudioTrack
│   ├── LocalWorkspaceManager.kt    # إدارة مساحة الملفات المحلية على الجهاز
│   ├── SystemAppsLoader.kt         # قراءة وتشغيل تطبيقات النظام المثبتة
│   ├── SystemMonitor.kt            # مراقبة البطارية، الشبكة، الصوت، والتخزين
│   └── WebViewManager.kt           # محرك متصفح WebView وإدارة الجلسات
├── viewmodel/
│   └── ChromiaViewModel.kt         # إدارة حالة الواجهة والنوافذ والتنبيهات
└── ui/
    ├── apps/                       # شاشات التطبيقات المدمجة (Browser, Files, Notes, Calc, Settings)
    ├── os/                         # مكونات النظام (Desktop, Shelf, AppLauncher, QuickSettings, LockScreen)
    └── theme/                      # نظام ألوان وخطوط Material 3 Expressive
```

---

## البناء والتشغيل | Build & Run

1. افتح المشروع في **Android Studio** (أو عبر سطر الأوامر باستخدام Gradle).
2. المتطلبات:
   - `minSdk`: **24**
   - `compileSdk` / `targetSdk`: **36**
   - Kotlin + Jetpack Compose + KSP (Room) + DataStore Preferences
3. لتشغيل الاختبارات وبناء نسخة Debug:

```bash
gradle :app:testDebugUnitTest
gradle :app:assembleDebug
```
