# 📚 API-Dokumentation

> **Teknisk dokumentation för Tidsregistrering och Löne-Kalkylator**

## 🏛️ Arkitektur

### MVVM + Jetpack Compose

Appen följer **Model-View-ViewModel (MVVM)** arkitekturen med **Jetpack Compose** för UI:

```
📁 com.example.timereportcalculator/
├── 📄 MainActivity.kt           # Huvudentry point
├── 📄 TimeReportApp.kt          # Compose root component
├── 📁 data/                     # Modeller och business logic
├── 📁 ui/                       # UI komponenter och skärmar  
├── 📁 calculator/               # Affärslogik för löneberäkning
├── 📁 export/                   # Fil-export och molnintegration
└── 📁 navigation/               # Navigation setup
```

## 📦 Paketstruktur

### Root Package

#### `MainActivity.kt`
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?)
    // Compose setup och tema-initialization
}
```

#### `TimeReportApp.kt`
```kotlin
@Composable
fun TimeReportApp(modifier: Modifier = Modifier) {
    // Navigation setup mellan skärmar
    // Material theme wrapper
    // Bottom navigation handling
}
```

## 📊 Data Package (`/data/`)

### Huvuddatamodeller

#### `TimeEntry.kt`
```kotlin
data class TimeEntry(
    val id: String = UUID.randomUUID().toString(),
    val date: LocalDate,
    val startTime: LocalTime,
    val endTime: LocalTime,
    val breakMinutes: Int,
    val description: String = "",
    val workplaceType: WorkplaceType = WorkplaceType.STORE
) {
    // Beräkna total arbetstid (exklusive raster)
    fun getTotalWorkHours(): Double
    
    // Identifiera OB-perioder inom arbetsdagen
    fun getOBPeriods(): List<OBPeriod>
    
    // Kontrollera om dagen är helgdag
    fun isHoliday(): Boolean
    
    // Validera att tider är logiska
    fun validate(): ValidationResult
    
    // Beräkna arbetstid för specifik period
    fun getWorkHoursInPeriod(startTime: LocalTime, endTime: LocalTime): Double
}
```

#### `TimeReportData.kt`
```kotlin
data class TimeReportData(
    val timeEntries: List<TimeEntry> = emptyList(),
    val settings: Settings = Settings(),
    val lastModified: LocalDateTime = LocalDateTime.now(),
    val version: String = "1.1.62"
) {
    // Filtrera poster baserat på datumintervall
    fun getEntriesInPeriod(startDate: LocalDate, endDate: LocalDate): List<TimeEntry>
    
    // Beräkna totalt antal arbetstimmar
    fun getTotalWorkHours(): Double
    
    // Gruppera poster per vecka/månad
    fun groupEntriesByPeriod(periodType: PeriodType): Map<Period, List<TimeEntry>>
}
```

#### `Settings.kt`
```kotlin
data class Settings(
    val contractLevel: ContractLevel = ContractLevel.ADULT_18_YEARS,
    val taxRate: Double = 0.30, // 30% skatt
    val workplaceType: WorkplaceType = WorkplaceType.STORE,
    val defaultStartTime: LocalTime = LocalTime.of(9, 0),
    val defaultEndTime: LocalTime = LocalTime.of(17, 0),
    val automaticBreaks: Boolean = true,
    val vacationPayRate: Double = 0.12, // 12% semesterersättning
    val enableNotifications: Boolean = true,
    val customHolidays: List<CustomHoliday> = emptyList(),
    val obRates: OBRatesConfig = OBRatesConfig.default()
) {
    // Hämta minimilön för vald avtalsnivå
    fun getMinimumWage(): Double
    
    // Validera inställningar
    fun validate(): ValidationResult
}
```

### Enums och Typer

#### `ContractLevel.kt`
```kotlin
enum class ContractLevel(val displayName: String, val minimumWage: Double) {
    YOUTH_16_YEARS("16 år", 101.48),
    YOUTH_17_YEARS("17 år", 103.95),
    ADULT_18_YEARS("18 år", 155.51),
    ADULT_19_YEARS("19 år", 157.44),
    EXPERIENCE_1_YEAR("1 års erfarenhet", 160.95),
    EXPERIENCE_2_YEARS("2 års erfarenhet", 162.98),
    EXPERIENCE_3_PLUS_YEARS("3+ års erfarenhet", 165.84);
    
    fun getDisplayText(): String
    fun isYouthRate(): Boolean
}
```

#### `WorkplaceType.kt`
```kotlin
enum class WorkplaceType(val displayName: String) {
    STORE("Butik"),
    WAREHOUSE("Lager");
    
    fun getOBRates(): OBRatesConfig
}
```

#### `PeriodFilter.kt`
```kotlin
data class PeriodFilter(
    val type: PeriodType,
    val startDate: LocalDate,
    val endDate: LocalDate
) {
    companion object {
        fun thisWeek(): PeriodFilter
        fun thisMonth(): PeriodFilter
        fun custom(start: LocalDate, end: LocalDate): PeriodFilter
    }
}

enum class PeriodType { WEEK, MONTH, CUSTOM }
```

### Specialiserade Dataklasser

#### `OBPeriod.kt`
```kotlin
data class OBPeriod(
    val startTime: LocalTime,
    val endTime: LocalTime,
    val rate: Double, // Procentuellt tillägg (0.50 = 50%)
    val type: OBType
) {
    fun getDurationHours(): Double
    fun getDescription(): String
}

enum class OBType {
    EVENING, NIGHT, WEEKEND, HOLIDAY, EARLY_MORNING
}
```

#### `PayResult.kt`
```kotlin
data class PayResult(
    val basePay: Double,           // Grundlön
    val obBonus: Double,           // OB-tillägg totalt
    val grossPay: Double,          // Bruttolön (bas + OB)
    val tax: Double,               // Skatt
    val netPay: Double,            // Nettolön
    val vacationPay: Double,       // Semesterersättning
    val totalWorkHours: Double,    // Totalt antal arbetstimmar
    val obBreakdown: List<OBBreakdown> // Uppdelning per OB-typ
) {
    fun getTotalCompensation(): Double // Inkl. semesterersättning
}

data class OBBreakdown(
    val type: OBType,
    val hours: Double,
    val rate: Double,
    val amount: Double
)
```

## 🧮 Calculator Package (`/calculator/`)

### `PayCalculator.kt`
```kotlin
class PayCalculator {
    /**
     * Huvudmetod för löneberäkning
     * @param timeEntries Lista av arbetstider
     * @param settings Användarinställningar
     * @return Komplett löneberäkning
     */
    fun calculateTotalPay(
        timeEntries: List<TimeEntry>, 
        settings: Settings
    ): PayResult {
        val basePay = calculateBasePay(timeEntries, settings)
        val obBonus = calculateTotalOB(timeEntries, settings)
        val grossPay = basePay + obBonus
        val tax = calculateTax(grossPay, settings.taxRate)
        val netPay = grossPay - tax
        val vacationPay = calculateVacationPay(grossPay, settings.vacationPayRate)
        
        return PayResult(
            basePay = basePay,
            obBonus = obBonus,
            grossPay = grossPay,
            tax = tax,
            netPay = netPay,
            vacationPay = vacationPay,
            totalWorkHours = getTotalWorkHours(timeEntries),
            obBreakdown = getOBBreakdown(timeEntries, settings)
        )
    }
    
    /**
     * Beräkna OB-tillägg för enskild arbetsdag
     */
    fun calculateOBHours(
        timeEntry: TimeEntry, 
        workplaceType: WorkplaceType
    ): List<OBPeriod> {
        val obRates = workplaceType.getOBRates()
        return when (workplaceType) {
            WorkplaceType.STORE -> calculateStoreOB(timeEntry, obRates)
            WorkplaceType.WAREHOUSE -> calculateWarehouseOB(timeEntry, obRates)
        }
    }
    
    /**
     * Kontrollera om datum är helgdag
     */
    fun isHoliday(date: LocalDate, customHolidays: List<CustomHoliday>): Boolean
    
    /**
     * Beräkna skatt på bruttolön
     */
    fun calculateTax(grossPay: Double, taxRate: Double): Double = grossPay * taxRate
    
    /**
     * Beräkna semesterersättning (12% enligt lag)
     */
    fun calculateVacationPay(grossPay: Double, rate: Double = 0.12): Double
    
    private fun calculateStoreOB(timeEntry: TimeEntry, rates: OBRatesConfig): List<OBPeriod>
    private fun calculateWarehouseOB(timeEntry: TimeEntry, rates: OBRatesConfig): List<OBPeriod>
}
```

### `SwedishHolidayCalculator.kt`
```kotlin
object SwedishHolidayCalculator {
    /**
     * Kontrollera om datum är svensk helgdag
     */
    fun isSwedishHoliday(date: LocalDate): Boolean
    
    /**
     * Hämta alla svenska helgdagar för året
     */
    fun getSwedishHolidays(year: Int): List<Holiday>
    
    /**
     * Hämta namn på helgdag (om det är en)
     */
    fun getHolidayName(date: LocalDate): String?
    
    private fun calculateEaster(year: Int): LocalDate
    private fun calculateMovingHolidays(year: Int): List<Holiday>
}

data class Holiday(
    val date: LocalDate,
    val name: String,
    val isFixed: Boolean = true
)
```

## 🎨 UI Package (`/ui/`)

### Screens (`/ui/screens/`)

#### `HomeScreen.kt`
```kotlin
@Composable
fun HomeScreen(
    timeEntries: List<TimeEntry>,
    payResult: PayResult?,
    onAddDay: () -> Unit,
    onEditDay: (TimeEntry) -> Unit,
    onDeleteDay: (TimeEntry) -> Unit,
    onCalculatePay: () -> Unit,
    modifier: Modifier = Modifier
) {
    // Lista över arbetsdagar
    // Sammanfattningskort med löneberäkning
    // Floating Action Button för att lägga till dag
}
```

#### `SettingsScreen.kt`
```kotlin
@Composable
fun SettingsScreen(
    settings: Settings,
    onSettingsChange: (Settings) -> Unit,
    modifier: Modifier = Modifier
) {
    // Avtalsnivå-väljare
    // Arbetsplatstyp-väljare
    // Skattesats-inställning
    // Standardarbetstider
}
```

### Components (`/ui/components/`)

#### `AddDayDialog.kt`
```kotlin
@Composable
fun AddDayDialog(
    isVisible: Boolean,
    initialDate: LocalDate = LocalDate.now(),
    initialEntry: TimeEntry? = null,
    onDismiss: () -> Unit,
    onSave: (TimeEntry) -> Unit,
    settings: Settings
) {
    // Fullskärms-dialog för arbetsdag
    // Datumväljare med navigation
    // Tid-väljare för start/slut
    // Rast-konfiguration (automatisk/manuell)
    // Validering och felmeddelanden
}
```

#### `TimeEntryCard.kt`
```kotlin
@Composable
fun TimeEntryCard(
    timeEntry: TimeEntry,
    payDetails: PayDetails?,
    onClick: () -> Unit,
    onLongClick: () -> Unit,
    modifier: Modifier = Modifier
) {
    // Visar arbetsdag med datum och tider
    // OB-information och beräknad lön
    // Swipe-gester för redigering/borttagning
}
```

#### `TotalSummaryCard.kt`
```kotlin
@Composable
fun TotalSummaryCard(
    payResult: PayResult,
    workHours: Double,
    modifier: Modifier = Modifier
) {
    // Sammanfattning av total lön
    // Uppdelning: grundlön, OB, skatt, netto
    // Semesterersättning
    // Detaljerad OB-breakdown
}
```

## 📁 Export Package (`/export/`)

### `FileManager.kt`
```kotlin
class FileManager(private val context: Context) {
    /**
     * Exportera data till JSON-fil
     */
    suspend fun exportToJson(data: TimeReportData): Result<File> {
        return try {
            val json = Gson().toJson(data)
            val file = createExportFile("timereport_${getCurrentTimestamp()}.json")
            file.writeText(json)
            Result.success(file)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
    
    /**
     * Importera data från JSON-fil
     */
    suspend fun importFromJson(file: File): Result<TimeReportData> {
        return try {
            val json = file.readText()
            val data = Gson().fromJson(json, TimeReportData::class.java)
            Result.success(data)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
    
    /**
     * Exportera till Excel-kompatibel CSV
     */
    suspend fun exportToExcel(data: TimeReportData): Result<File> {
        val csvContent = buildCsvContent(data)
        val file = createExportFile("timereport_${getCurrentTimestamp()}.csv")
        file.writeText(csvContent)
        return Result.success(file)
    }
    
    /**
     * Synkronisera med Google Drive
     */
    suspend fun syncToGoogleDrive(file: File): Result<String> {
        // Google Drive API integration
        // Returnerar fil-ID vid framgång
    }
    
    /**
     * Skapa automatisk säkerhetskopia
     */
    suspend fun createBackup(data: TimeReportData): Result<File>
    
    /**
     * Återställ från säkerhetskopia
     */
    suspend fun restoreFromBackup(file: File): Result<TimeReportData>
    
    private fun createExportFile(filename: String): File
    private fun buildCsvContent(data: TimeReportData): String
    private fun getCurrentTimestamp(): String
}
```

## 🔧 Konfiguration

### OB-Rates Configuration

#### `OBRatesConfig.kt`
```kotlin
data class OBRatesConfig(
    val eveningRate: Double = 0.50,    // 50% efter 18:15 (butik)
    val nightRate: Double = 0.70,      // 70% efter 20:00 (butik)
    val weekendRate: Double = 1.00,    // 100% lördag/söndag
    val holidayRate: Double = 1.00,    // 100% helgdagar
    val earlyMorningRate: Double = 0.40 // 40% tidig morgon (lager)
) {
    companion object {
        fun forStore(): OBRatesConfig = OBRatesConfig(
            eveningRate = 0.50,  // Mån-fre 18:15-20:00
            nightRate = 0.70,    // Mån-fre efter 20:00  
            weekendRate = 1.00,  // Lördag efter 12:00, Söndag
            holidayRate = 1.00   // Helgdagar
        )
        
        fun forWarehouse(): OBRatesConfig = OBRatesConfig(
            earlyMorningRate = 0.40, // Mån-fre 06:00-07:00
            eveningRate = 0.40,      // Mån-fre 18:00-23:00
            nightRate = 0.70,        // Mån-fre 23:00-06:00
            weekendRate = 1.00,      // Söndag, Lördag special
            holidayRate = 1.00       // Helgdagar
        )
    }
}
```

## 🧪 Testning

### Test-struktur
```
📁 test/
├── 📁 unit/
│   ├── PayCalculatorTest.kt     # Löneberäkning-tester
│   ├── TimeEntryTest.kt         # Datamodell-tester
│   └── SwedishHolidayTest.kt    # Helgdags-tester
└── 📁 ui/
    ├── AddDayDialogTest.kt      # UI-komponent-tester
    └── HomeScreenTest.kt        # Skärm-tester
```

### Exempel: Unit Test
```kotlin
@Test
fun `calculate OB for evening work on weekday`() {
    val timeEntry = TimeEntry(
        date = LocalDate.of(2024, 1, 15), // Måndag
        startTime = LocalTime.of(18, 0),   // 18:00
        endTime = LocalTime.of(21, 0),     // 21:00
        breakMinutes = 0
    )
    
    val obPeriods = payCalculator.calculateOBHours(timeEntry, WorkplaceType.STORE)
    
    // Förväntat: 
    // 18:00-18:15 = 0.25h normal tid
    // 18:15-20:00 = 1.75h @ 50% 
    // 20:00-21:00 = 1.0h @ 70%
    
    assertEquals(2, obPeriods.size)
    assertEquals(0.50, obPeriods[0].rate, 0.01) // 50% kvällstid
    assertEquals(0.70, obPeriods[1].rate, 0.01) // 70% natttid
}
```

## 📱 Platform Integration

### Android-specifika funktioner
- **Material Design 3** theming
- **Jetpack Compose** UI framework
- **Local storage** med JSON-filer
- **File picker** för import/export
- **Google Drive API** för molnsynkronisering
- **Notifications** för påminnelser

### Säkerhet och integritet
- **Lokal datalagring** - ingen automatisk molnuppladdning
- **Input validation** för alla användardata
- **Secure file handling** för export/import
- **No tracking** - appen samlar ingen användardata

---

## 🔗 Externa Dependencies

### Jetpack Compose
```kotlin
implementation(platform("androidx.compose:compose-bom:2024.02.00"))
implementation("androidx.compose.ui:ui")
implementation("androidx.compose.material3:material3")
implementation("androidx.navigation:navigation-compose:2.7.6")
```

### JSON Serialization
```kotlin
implementation("com.google.code.gson:gson:2.10.1")
```

### Testing
```kotlin
testImplementation("junit:junit:4.13.2")
androidTestImplementation("androidx.compose.ui:ui-test-junit4")
```

---

<div align="center">

**🇸🇪 Teknisk dokumentation för svenska detaljhandelsanställda**

*Komplett API-referens för utvecklare och bidragsgivare*

[![GitHub](https://img.shields.io/badge/📂%20Källkod-GitHub-blue?style=for-the-badge)](https://github.com/tjelite1986/Tidsregistrering-och-Lon-Kalkylator-)

</div>