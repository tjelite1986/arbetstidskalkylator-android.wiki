# 🔧 Utvecklarguide

> **Komplett guide för att sätta upp utvecklingsmiljön och bidra till projektet**

## 🛠️ Utvecklingsmiljö

### Systemkrav

- **☕ JDK**: OpenJDK 17 (inkluderad i projektet: `jdk-17.0.2/`)
- **📱 Android SDK**: Version 34 (inkluderad: `android-sdk/`)
- **🏗️ Gradle**: Version 8.1 (använd systeminstallation)
- **💻 IDE**: Android Studio Iguana eller senare (rekommenderat)

### Utvecklingsverktyg

- **Build Tools**: Android build tools 33.0.1 och 34.0.0
- **Compile SDK**: 34
- **Min SDK**: 21 (Android 5.0)
- **Target SDK**: 34

## 🚀 Kom igång

### 1. Klona repository

```bash
git clone https://github.com/tjelite1986/Tidsregistrering-och-Lon-Kalkylator-.git
cd Tidsregistrering-och-Lon-Kalkylator-
```

### 2. Projektstruktur

```
📂 Tidsregistrering-och-Lon-Kalkylator-/
├── 📁 TimeReportCalculator/     # Huvudapp (Kotlin + Compose)
│   ├── 📁 app/src/main/java/com/example/timereportcalculator/
│   │   ├── 📁 data/            # Datamodeller
│   │   ├── 📁 ui/              # UI komponenter
│   │   ├── 📁 calculator/      # Affärslogik
│   │   ├── 📁 export/          # Exportfunktioner
│   │   └── 📁 debug/           # Debug-verktyg
│   ├── 📄 build.gradle.kts     # App-specifik byggkonfiguration
│   └── 📄 gradle.properties    # Gradle-inställningar
├── 📁 MyAndroidApp/            # Enkel Java-app
├── 📁 SimpleNotePad/           # Anteckningsapp
├── 📁 webserver/               # Web-baserad kalkylator
├── 📁 android-sdk/             # Android SDK (lokal)
├── 📁 jdk-17.0.2/              # OpenJDK 17 (lokal)
└── 📄 CLAUDE.md                # AI-assistensinstruktioner
```

### 3. Sätt upp Android Studio

1. **Öppna Android Studio**
2. **Välj "Open an Existing Project"**
3. **Navigera till projektmappen** och välj `TimeReportCalculator/`
4. **Vänta på Gradle sync**

### 4. Konfigurera SDK-sökvägar

Android Studio bör automatiskt hitta SDK:n, men om inte:

1. **File** > **Project Structure** > **SDK Location**
2. **Android SDK Location**: `/path/to/project/android-sdk`
3. **JDK Location**: `/path/to/project/jdk-17.0.2`

## 🏗️ Byggprocess

### Gradle Commands

```bash
# Bygg debug APK
./gradlew assembleDebug

# Bygg release APK  
./gradlew assembleRelease

# Rensa byggfiler
./gradlew clean

# Kör enhetstester
./gradlew test

# Kör UI-tester (kräver emulator/enhet)
./gradlew connectedAndroidTest

# Installera debug på ansluten enhet
./gradlew installDebug
```

**Obs**: Gradle wrapper saknas - använd systemets Gradle-installation.

### Build-varianter

- **Debug**: Utvecklingsversion med debugging aktiverat
- **Release**: Produktionsversion, optimerad och signerad

## 🏛️ Arkitektur

### MVVM + Jetpack Compose

```kotlin
// Huvudkomponenter
📁 ui/
├── 📄 TimeReportApp.kt          # Rot-komponent
├── 📁 screens/
│   ├── 📄 SettingsScreen.kt     # Inställningsskärm
│   └── 📄 StatisticsScreen.kt   # Statistikskärm
└── 📁 components/
    ├── 📄 AddDayDialog.kt       # Dialog för att lägga till dag
    ├── 📄 TimeEntry.kt          # Tidsregistrering
    └── 📄 PayCalculation.kt     # Löneberäkning
```

### Datamodeller

```kotlin
// data/TimeEntry.kt
data class TimeEntry(
    val id: String,
    val date: LocalDate,
    val startTime: LocalTime,
    val endTime: LocalTime,
    val breakMinutes: Int,
    val description: String? = null
)

// data/TimeReportData.kt
data class TimeReportData(
    val entries: List<TimeEntry>,
    val settings: Settings
)
```

### Affärslogik

```kotlin
// calculator/PayCalculator.kt
class PayCalculator {
    fun calculateOvertimeBonus(entry: TimeEntry, workplaceType: WorkplaceType): Double
    fun calculateTotalPay(entries: List<TimeEntry>): PaySummary
    fun calculateTax(grossPay: Double, taxRate: Double): Double
}
```

## 🧪 Testning

### Enhetstest

```bash
# Kör alla enhetstester
./gradlew test

# Specifik testklass
./gradlew test --tests PayCalculatorTest
```

**Testfiler**: `app/src/test/java/`

### UI-tester

```bash
# Kör alla instrumenterade tester
./gradlew connectedAndroidTest

# Specifik testklass
./gradlew connectedAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=com.example.AddDayDialogTest
```

**Testfiler**: `app/src/androidTest/java/`

### Exempel testfall

```kotlin
@Test
fun `calculate overtime bonus for evening work`() {
    val entry = TimeEntry(
        date = LocalDate.of(2024, 1, 15), // Måndag
        startTime = LocalTime.of(18, 0),   // 18:00
        endTime = LocalTime.of(21, 0),     // 21:00
        breakMinutes = 0
    )
    
    val bonus = payCalculator.calculateOvertimeBonus(entry, WorkplaceType.STORE)
    
    // Förväntat: 1 timme 50%, 2 timmar 70%
    assertEquals(expectedBonus, bonus, 0.01)
}
```

## 📱 Debugging

### Debug SHA1 Fingerprint

För Google Play Console integration:

```kotlin
// debug/DebugUtils.kt
fun logSHA1Fingerprint(context: Context) {
    // Loggar SHA1 fingerprint för debug builds
    // Används för Google Drive API setup
}
```

### Loggning

```kotlin
import android.util.Log

// Använd strukturerad loggning
Log.d("PayCalculator", "Calculating OB for date: $date")
Log.e("FileManager", "Failed to export data", exception)
```

### Debugging i Android Studio

1. **Sätt breakpoints** genom att klicka bredvid radnummer
2. **Kör i debug-läge** (🐛-ikonen)
3. **Använd Logcat** för att se loggar
4. **Inspektera variabler** i debugger

## 🔄 Git Workflow

### Branching-strategi

```bash
# Huvudbranch
main

# Feature-branches
feature/add-new-calculation
feature/improve-ui
bugfix/fix-timezone-issue
```

### Commit-meddelanden

Följ formatet:
```
📚 Typ: Kort beskrivning

Längre beskrivning om nödvändigt.

🤖 Generated with Claude Code
Co-Authored-By: Claude <noreply@anthropic.com>
```

**Typer**:
- 📚 Dokumentation
- ✨ Ny funktion  
- 🐛 Buggfix
- 🔧 Refaktorering
- 🧪 Tester

### Pull Request-process

1. **Skapa feature branch**:
   ```bash
   git checkout -b feature/my-new-feature
   ```

2. **Utveckla och testa**:
   ```bash
   ./gradlew test
   ./gradlew assembleDebug
   ```

3. **Commit ändringar**:
   ```bash
   git add .
   git commit -m "✨ Add new calculation feature"
   ```

4. **Pusha och skapa PR**:
   ```bash
   git push origin feature/my-new-feature
   # Skapa PR via GitHub interface
   ```

## 📦 Dependencies

### Compose BOM

```kotlin
// build.gradle.kts (app)
implementation(platform("androidx.compose:compose-bom:2024.02.00"))
implementation("androidx.compose.ui:ui")
implementation("androidx.compose.ui:ui-tooling-preview")
implementation("androidx.compose.material3:material3")
```

### Navigering

```kotlin
implementation("androidx.navigation:navigation-compose:2.7.6")
```

### JSON-hantering

```kotlin
implementation("com.google.code.gson:gson:2.10.1")
```

### Tester

```kotlin
testImplementation("junit:junit:4.13.2")
androidTestImplementation("androidx.test.ext:junit:1.1.5")
androidTestImplementation("androidx.compose.ui:ui-test-junit4")
```

## 🚀 Release-process

### 1. Förbered release

```bash
# Uppdatera versionsnummer i build.gradle.kts
versionCode = 62
versionName = "1.1.62-beta"

# Kör alla tester
./gradlew test connectedAndroidTest

# Bygg release APK
./gradlew assembleRelease
```

### 2. Skapa GitHub Release

```bash
# Tagga versionen
git tag v1.1.62-beta
git push origin v1.1.62-beta

# Skapa release via GitHub interface
# Ladda upp APK från app/build/outputs/apk/release/
```

### 3. Uppdatera dokumentation

- Uppdatera README.md med nya funktioner
- Uppdatera [Changelog](Changelog) 
- Uppdatera wiki om nödvändigt

## 🔧 Felsökning

### Vanliga byggproblem

**"SDK not found"**:
```bash
# Kontrollera ANDROID_HOME
export ANDROID_HOME=/path/to/android-sdk
```

**"Gradle sync failed"**:
1. **File** > **Invalidate Caches and Restart**
2. Kontrollera internetanslutning
3. Försök med annan Gradle-version

**"Build tools not found"**:
```bash
# Installera build tools
./android-sdk/tools/bin/sdkmanager "build-tools;34.0.0"
```

### Performance-optimering

**Slow builds**:
```kotlin
// gradle.properties
org.gradle.jvmargs=-Xmx4g -XX:+UseParallelGC
org.gradle.parallel=true
org.gradle.daemon=true
```

**APK-storlek**:
```kotlin
// build.gradle.kts
android {
    buildTypes {
        release {
            isMinifyEnabled = true
            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"))
        }
    }
}
```

## 🤝 Bidra till projektet

### Kodstil

- **Kotlin**: Följ [Kotlin style guide](https://kotlinlang.org/docs/coding-conventions.html)
- **Compose**: Använd [Compose guidelines](https://developer.android.com/jetpack/compose/styleguide)
- **Kommentarer**: På svenska, kort och tydligt

### Code Review

Innan PR godkänns:
1. ✅ Alla tester passerar
2. ✅ Kod följer stilguide
3. ✅ Dokumentation uppdaterad
4. ✅ Ingen känslig information
5. ✅ APK bygger utan varningar

### Säkerhet

- **Aldrig committa**: API-nycklar, lösenord, personuppgifter
- **Validera**: All användarinput
- **Testa**: Säkerhetsaspekter

## 📚 Resurser

### Android Development
- [Jetpack Compose Documentation](https://developer.android.com/jetpack/compose)
- [Android Architecture Guidelines](https://developer.android.com/topic/architecture)
- [Material Design 3](https://m3.material.io/)

### Projekt-specifika
- [Detaljhandelsavtalet](https://www.handels.se/)
- [GitHub Issues](https://github.com/tjelite1986/Tidsregistrering-och-Lon-Kalkylator-/issues)
- [Discussions](https://github.com/tjelite1986/Tidsregistrering-och-Lon-Kalkylator-/discussions)

---

## 🎯 Nästa steg

1. 📚 **[Läs API-dokumentationen →](API-Dokumentation)** för djupare teknisk förståelse
2. 🐛 **[Rapportera buggar →](https://github.com/tjelite1986/Tidsregistrering-och-Lon-Kalkylator-/issues)** du hittar under utveckling
3. 💬 **[Diskutera idéer →](https://github.com/tjelite1986/Tidsregistrering-och-Lon-Kalkylator-/discussions)** med andra utvecklare

---

<div align="center">

**🇸🇪 Utveckla för svenska detaljhandelsanställda**

*Hjälp till att förbättra appen som hjälper arbetare få rätt betalt*

[![Contribute](https://img.shields.io/badge/🤝%20Bidra-GitHub-blue?style=for-the-badge)](https://github.com/tjelite1986/Tidsregistrering-och-Lon-Kalkylator-)

</div>