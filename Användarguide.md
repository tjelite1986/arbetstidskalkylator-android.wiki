# 📖 Användarguide

> **Komplett guide för att använda alla funktioner i Tidsregistrering och Löne-Kalkylator**

## 🚀 Första gången du öppnar appen

### Initial konfiguration

1. **Välkommen till appen!**
   - Vid första öppningen ser du huvudskärmen
   - Appen är förkonfigurerad med standardinställningar för Detaljhandelsavtalet

2. **Grundinställningar** (rekommenderat att konfigurera först):
   - Tryck på **⚙️ Inställningar** 
   - Ställ in din **avtalsnivå** (ålder/erfarenhet)
   - Välj **arbetsplatstyp** (Butik eller Lager)
   - Konfigurera **standardarbetstider**

## 📅 Registrera arbetstid

### Lägg till en arbetsdag (AddDayDialog)

1. **Öppna dialog**:
   - Tryck på **➕-knappen** på huvudskärmen
   - En fullskärms-dialog öppnas

2. **Välj datum**:
   - Använd **←/→ knappar** för att navigera mellan datum
   - Eller tryck på datumet för att öppna datumväljaren

3. **Ange arbetstider**:
   - **Starttid**: När du började arbeta (t.ex. 09:00)
   - **Sluttid**: När du slutade arbeta (t.ex. 17:30)
   - Tiderna förfylls med dina standardvärden

4. **Konfigurera raster**:

   **Automatisk rast** (rekommenderad):
   - Systemet beräknar raster enligt lag:
     - Arbete 6+ timmar: 30 min rast
     - Arbete 8+ timmar: 45 min rast

   **Manuell rast**:
   - Aktivera "Manuell rast"
   - Ange antingen:
     - **Rast-start och slut** (t.ex. 12:00-12:30)
     - **Antal rastminuter** (t.ex. 30 min)

5. **Lägg till beskrivning** (valfritt):
   - Exempel: "Lagerarbete", "Kundtjänst", "Inventering"
   - Hjälper dig komma ihåg vad du arbetade med

6. **Spara**:
   - Tryck **"Lägg till"**
   - Dagen visas nu i din lista

### Redigera befintlig dag

1. **Tryck på dagen** i listan
2. **Uppdatera information** i samma dialog
3. **Spara ändringar**

### Ta bort dag

1. **Håll intryckt** på dagen i listan
2. **Bekräfta borttagning**

## 💰 Beräkna lön och OB

### Automatisk beräkning

1. **Registrera alla arbetsdagar** för perioden
2. **Tryck "Beräkna totalt"**
3. **Granska resultatet** i sammanfattningskortet:
   - **Totala arbetstimmar**
   - **Grundlön** (ordinarie arbetstimmar × timlön)
   - **OB-tillägg** (uppdelat per typ)
   - **Bruttolön** (grundlön + OB)
   - **Skatt** (beräknad med din skattesats)
   - **Nettolön** (efter skatt)
   - **Semesterersättning** (12% av bruttolön)

### OB-beräkning förklaring

#### Butik OB-satser:
- **Mån-fre 18:15-20:00**: +50% av grundlön
- **Mån-fre efter 20:00**: +70% av grundlön  
- **Lördag efter 12:00**: +100% av grundlön
- **Söndag**: +100% av grundlön
- **Helgdagar**: +100% av grundlön

#### Lager OB-satser:
- **Mån-fre 06:00-07:00**: +40% av grundlön
- **Mån-fre 18:00-23:00**: +40% av grundlön
- **Mån-fre 23:00-06:00**: +70% av grundlön
- **Lördag 06:00-23:00**: +40% av grundlön
- **Lördag nätter**: +70% av grundlön
- **Söndag**: +100% av grundlön
- **Helgdagar**: +100% av grundlön

## 📊 Filtrera och visa data

### Periodfiltrering

1. **Tryck på filterikonen** (📅)
2. **Välj period**:
   - **Denna vecka**
   - **Denna månad**  
   - **Anpassad period** (välj start- och slutdatum)

3. **Tillämpa filter**:
   - Endast dagar inom vald period visas
   - Beräkningar uppdateras automatiskt

### Visa detaljer

- **Tryck på en dag** för att se fullständig information
- **Tryck på "Visa detaljer"** i sammanfattningen för OB-uppdelning

## 💾 Exportera och säkerhetskopiera data

### JSON-export (rekommenderad)

1. **Öppna menyn** (☰)
2. **Välj "Exportera data"**
3. **Välj "JSON-format"**
4. **Välj sparplats**:
   - **Lokalt**: Spara på enheten
   - **Google Drive**: Automatisk molnlagring

### Excel-kompatibel export

1. **Välj "Excel-format"** istället för JSON
2. **Filen sparas** som .csv som kan öppnas i Excel
3. **Innehåller**:
   - Alla arbetsdagar med tider
   - Beräknad lön och OB per dag
   - Totalsummor

### Import av data

1. **Välj "Importera data"**
2. **Välj JSON-fil** från tidigare export
3. **Bekräfta import** - befintlig data ersätts

## ⚙️ Avancerade inställningar

### Avtalsnivåer

1. **Gå till Inställningar**
2. **Välj din kategori**:
   - **16-19 år**: Specifik minimilön per ålder
   - **1-3+ års erfarenhet**: Högre löner med erfarenhet
3. **Grundlönen uppdateras** automatiskt

### Anpassa OB-satser

1. **Avancerade inställningar** > **OB-satser**
2. **Välj arbetsplatstyp** (Butik/Lager)
3. **Anpassa procentuella tillägg** för olika tidsperioder
4. **Återställ till standard** om du vill ångra ändringar

### Helgdagar

1. **Inställningar** > **Helgdagar**
2. **Svenska helgdagar** aktiveras automatiskt
3. **Lägg till företagshelgdagar**:
   - Tryck "Lägg till anpassad helgdag"
   - Ange datum och namn
   - Exempel: "Företagsfest", "Stängningsdag"

### Arbetstidsinställningar

1. **Standardarbetstider**:
   - Ställ in dina vanliga start-/sluttider
   - Förfyller automatiskt i AddDayDialog

2. **Rastinställningar**:
   - Aktivera/inaktivera automatiska raster
   - Anpassa rastlängd per arbetstimmar

### Tema och utseende

1. **Välj tema**:
   - **Ljust tema** (standard)
   - **Mörkt tema** för arbete på kvällar

2. **Språk**: Svenska (fast inställning)

## 📱 Tips och tricks

### Snabba genvägar

- **Dubbeltryck på datum** för att snabbt lägga till samma arbetstider som föregående dag
- **Svep åt höger** på dag för snabbredigering
- **Svep åt vänster** för snabbbortagning

### Effektiv dataregistrering

1. **Registrera dagligen** för bästa noggrannhet
2. **Använd beskrivningsfält** för att komma ihåg arbetsuppgifter
3. **Exportera veckovis** för säkerhetskopiering

### Felhantering

- **Röda felmeddelanden**: Kontrollera att tider är logiska (start före slut)
- **Varningar**: Kontrollera ovanligt långa/korta arbetsdagar
- **Rastvalidering**: Systemet påminner om obligatoriska raster

## 🔔 Notifikationer och påminnelser

### Aktivera påminnelser

1. **Inställningar** > **Notifikationer**
2. **Dagliga påminnelser**:
   - Påminnelse att registrera arbetstid
   - Anpassningsbar tid (t.ex. 20:00)

3. **Veckopåminnelser**:
   - Påminnelse att beräkna och exportera veckolön
   - Skickas på söndagar

## ❓ Vanliga frågor under användning

### "Varför stämmer inte min OB?"

**Kontrollera**:
1. Att du valt rätt arbetsplatstyp (Butik/Lager)
2. Att datum och tider är korrekta
3. Att helgdagar är korrekt konfigurerade

### "Kan jag ändra gamla registreringar?"

**Ja**:
1. Tryck på dagen i listan
2. Uppdatera information
3. Spara - alla beräkningar uppdateras automatiskt

### "Vad händer med min data om jag uppdaterar appen?"

**Data bevaras**:
- All data lagras lokalt på enheten
- Uppdateringar påverkar inte befintliga registreringar
- Exportera som säkerhet innan stora uppdateringar

---

## 🎯 Nästa steg

När du känner dig bekväm med grundfunktionerna:

1. 🔧 **[Utforska utvecklarguiden →](Utvecklarguide)** om du vill bidra till projektet
2. ❓ **[Läs FAQ →](FAQ)** för lösningar på vanliga problem
3. 💬 **[Delta i diskussioner →](https://github.com/tjelite1986/Tidsregistrering-och-Lon-Kalkylator-/discussions)** med andra användare

---

<div align="center">

**🇸🇪 Framgångsrik tidsregistrering!**

*Nu kan du enkelt hålla koll på din arbetstid och få rätt betalt*

[![Support](https://img.shields.io/badge/🆘%20Support-FAQ-blue?style=for-the-badge)](FAQ)

</div>