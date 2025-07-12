# ❓ FAQ - Vanliga frågor

> **Svar på de mest förekommande frågorna om Tidsregistrering och Löne-Kalkylator**

## 🚀 Installation och komma igång

### Hur installerar jag appen?

**Svar**: Ladda ner senaste APK-fil från [GitHub Releases](https://github.com/tjelite1986/Tidsregistrering-och-Lon-Kalkylator-/releases/latest) och följ [installationsguiden](Installation).

**Systemkrav**: Android 5.0+ och 15 MB lagringsutrymme.

### Varför finns inte appen i Play Store?

**Svar**: Appen distribueras direkt via GitHub för att:
- Undvika Play Store-avgifter och policy-begränsningar
- Ge snabbare uppdateringar
- Behålla full kontroll över utveckling och distribution
- Säkerställa transparens genom öppen källkod

### Är appen säker att installera?

**Svar**: Ja! Appen är:
- **Öppen källkod** - alla kan granska koden
- **Lokal datalagring** - ingen data skickas till externa servrar
- **Inga annonser** eller tracking
- **Regelbundet uppdaterad** med säkerhetsförbättringar

---

## 💰 Löneberäkning och OB

### Stämmer OB-beräkningen med mitt kollektivavtal?

**Svar**: Appen följer **Detaljhandelsavtalet 2025-2026** med officiella OB-satser:

**Butik**:
- Mån-fre 18:15-20:00: +50%
- Mån-fre efter 20:00: +70%
- Lördag efter 12:00: +100%
- Söndag/helgdagar: +100%

**Lager**:
- Mån-fre 06:00-07:00: +40%
- Mån-fre 18:00-23:00: +40%
- Mån-fre 23:00-06:00: +70%
- Lördag dag: +40%, natt: +70%
- Söndag/helgdagar: +100%

### Kan jag använda appen för andra branscher?

**Svar**: Appen är optimerad för detaljhandeln, men du kan:
- **Anpassa OB-satser** i Avancerade inställningar
- **Ändra grundlöner** för din bransch
- **Lägga till egna helgdagar**

Den kommer dock inte ha branschspecifika regler för andra områden.

### Varför får jag fel OB-beräkning?

**Kontrollera**:
1. **Arbetsplatstyp**: Har du valt Butik eller Lager korrekt?
2. **Datum och tider**: Är de rätt angivna?
3. **Helgdagar**: Kontrollera att svenska helgdagar är aktiverade
4. **Avtalsnivå**: Har du valt rätt ålder/erfarenhetsnivå?

### Hur fungerar helgdagsberäkning?

**Svar**: 
- **Svenska helgdagar** detekteras automatiskt (jul, midsommar, etc.)
- **Företagshelgdagar** kan läggas till manuellt
- **100% OB-tillägg** på alla helgdagar enligt avtalet
- **Röd dag = helgdag** oavsett veckodag

---

## 📅 Tidsregistrering

### Hur registrerar jag arbetstid snabbast?

**Snabbguide**:
1. Tryck **➕**-knappen
2. **Välj datum** (förinställt på idag)
3. **Ange tider** (förfyllt med dina standardtider)
4. **Välj rast**: Automatisk (rekommenderat) eller manuell
5. **Tryck "Lägg till"**

**Tips**: Ställ in standardarbetstider i Inställningar för snabbare registrering.

### Vad är skillnaden mellan automatisk och manuell rast?

**Automatisk rast** (rekommenderad):
- **6+ timmar**: 30 min rast
- **8+ timmar**: 45 min rast
- Följer svenska arbetstidslagen

**Manuell rast**:
- Du anger exakt rasttid
- Antingen start/slut-tider eller antal minuter
- Använd när du har ovanliga rastmönster

### Kan jag ändra gamla registreringar?

**Svar**: Ja! 
1. **Tryck på dagen** i listan
2. **Uppdatera information** i samma dialog som när du lade till
3. **Spara** - alla beräkningar uppdateras automatiskt

### Varför får jag felmeddelanden när jag registrerar?

**Vanliga fel och lösningar**:
- **"Sluttid måste vara efter starttid"**: Kontrollera att tiderna är logiska
- **"Arbetstid över 12 timmar"**: Dubbelkolla att tider är korrekta
- **"Rast längre än arbetstid"**: Minska rasttiden
- **"Datum i framtiden"**: Välj ett giltigt datum

---

## 📊 Data och export

### Hur säkerhetskopierar jag min data?

**Rekommenderad metod**:
1. **Meny** > **Exportera data**
2. **Välj JSON-format** (bevarar all information)
3. **Spara lokalt** eller **Google Drive**
4. **Exportera regelbundet** (t.ex. veckovis)

### Vilken skillnad är det mellan JSON och Excel-export?

**JSON-export**:
- **Komplett data** med alla inställningar
- **Kan importeras tillbaka** till appen
- **Säkerhetskopia** för återställning

**Excel-export**:
- **CSV-format** som öppnas i Excel/Numbers
- **Läsbar tabell** med datum, tider, löner
- **Inte möjlig att importera tillbaka**

### Förlorar jag data när jag uppdaterar appen?

**Svar**: Nej! 
- All data **lagras lokalt** på enheten
- **Uppdateringar påverkar inte** befintliga registreringar
- **Rekommendation**: Exportera som säkerhet innan stora uppdateringar

### Kan jag synkronisera mellan flera enheter?

**Nuvarande lösning**:
- **Manuell synkronisering** via export/import
- **Google Drive** för molnlagring av säkerhetskopior

**Framtida planer**:
- Automatisk synkronisering mellan enheter planeras
- Se [GitHub Issues](https://github.com/tjelite1986/Tidsregistrering-och-Lon-Kalkylator-/issues) för progress

---

## ⚙️ Inställningar och anpassning

### Vilken avtalsnivå ska jag välja?

**Baserat på ålder och erfarenhet**:
- **16 år**: 101.48 kr/tim
- **17 år**: 103.95 kr/tim  
- **18 år**: 155.51 kr/tim
- **19 år**: 157.44 kr/tim
- **1 års erfarenhet**: 160.95 kr/tim
- **2 års erfarenhet**: 162.98 kr/tim
- **3+ års erfarenhet**: 165.84 kr/tim

**Obs**: Detta är **minimilöner** enligt avtalet. Din verkliga lön kan vara högre.

### Kan jag ändra skattesatsen?

**Svar**: Ja!
1. **Inställningar** > **Skattesats**
2. **Ange din faktiska skattesats** (standard: 30%)
3. **Används för nettolöneberäkning**

**Tips**: Kontrollera din senaste lönespecifikation för korrekt skattesats.

### Hur lägger jag till företagshelgdagar?

**Steg-för-steg**:
1. **Inställningar** > **Helgdagar**
2. **"Lägg till anpassad helgdag"**
3. **Ange datum och namn** (t.ex. "Företagsfest")
4. **Spara** - får automatiskt 100% OB-tillägg

---

## 🔧 Tekniska problem

### Appen kraschar när jag öppnar den

**Felsökning**:
1. **Starta om enheten**
2. **Kontrollera Android-version** (kräver 5.0+)
3. **Avinstallera och installera om** appen
4. **Frigör lagringsutrymme** (minst 50 MB ledigt)

Om problemet kvarstår: [Rapportera bugg](https://github.com/tjelite1986/Tidsregistrering-och-Lon-Kalkylator-/issues/new?template=bug_report.yml)

### Appen känns långsam

**Optimeringstips**:
1. **Starta om appen** regelbundet
2. **Exportera gamla data** och rensa listan
3. **Stäng andra appar** som kör i bakgrunden
4. **Uppdatera till senaste version**

### Kan inte exportera filer

**Kontrollera**:
1. **Tillstånd**: Har appen filåtkomst-rättigheter?
2. **Lagringsutrymme**: Finns tillräckligt ledigt utrymme?
3. **Google Drive**: Är du inloggad (för molnexport)?

**Lösning**: Gå till Android-inställningar > Appar > Tidsregistrering > Behörigheter

### Google Drive-synkronisering fungerar inte

**Felsökning**:
1. **Kontrollera internetanslutning**
2. **Logga in på Google Drive** i appen
3. **Kontrollera Google Drive-utrymme**
4. **Försök exportera lokalt först**

---

## 📱 Användning och tips

### Finns det genvägar för snabbare användning?

**Ja! Här är de bästa tipsen**:
- **Standardtider**: Ställ in dina vanliga arbetstider
- **Automatiska raster**: Låt appen beräkna raster åt dig
- **Kopiera föregående dag**: Dubbeltryck på datum för samma tider
- **Veckoexport**: Exportera data varje söndag

### Kan jag se statistik över min arbetstid?

**Nuvarande funktioner**:
- **Periodfilter**: Visa vecka, månad eller anpassad period
- **Lönesammanfattning**: Total arbetstid och lön
- **OB-uppdelning**: Detaljer per OB-typ

**Kommande funktioner**:
- Grafer och trendanalys
- Jämförelser mellan perioder
- Se [Feature Requests](https://github.com/tjelite1986/Tidsregistrering-och-Lon-Kalkylator-/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement)

### Stöder appen mörkt tema?

**Svar**: Ja! Appen följer systemets tema-inställning:
- **Ljust tema**: Standard
- **Mörkt tema**: Aktiveras automatiskt när Android använder mörkt tema

### Kan jag få påminnelser att registrera arbetstid?

**Nuvarande status**: Påminnelse-funktionen är under utveckling
**Workaround**: Ställ in en påminnelse i din telefons kalender-app

---

## 🆘 Support och hjälp

### Var rapporterar jag buggar?

**GitHub Issues** (rekommenderat):
1. Gå till [Bug Reports](https://github.com/tjelite1986/Tidsregistrering-och-Lon-Kalkylator-/issues/new?template=bug_report.yml)
2. Fyll i mall med:
   - Android-version
   - Appversion  
   - Steg för att reproducera
   - Förväntad vs faktisk funktion

### Hur föreslår jag nya funktioner?

**Feature Requests**:
1. Kontrollera [befintliga förslag](https://github.com/tjelite1986/Tidsregistrering-och-Lon-Kalkylator-/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement)
2. Skapa [ny Feature Request](https://github.com/tjelite1986/Tidsregistrering-och-Lon-Kalkylator-/issues/new?template=feature_request.yml)
3. Beskriv tydligt vad funktionen ska göra och varför

### Kan jag bidra till utvecklingen?

**Ja! Alla bidrag välkomnas**:
- **Koda**: Se [Utvecklarguide](Utvecklarguide)
- **Testa**: Rapportera buggar och föreslå förbättringar
- **Dokumentera**: Förbättra wiki och användarguider
- **Översätta**: Hjälp med andra språk (framtida funktion)

### Var kan jag diskutera med andra användare?

**Community**:
- [GitHub Discussions](https://github.com/tjelite1986/Tidsregistrering-och-Lon-Kalkylator-/discussions) - Allmänna frågor och diskussioner
- [Issues](https://github.com/tjelite1986/Tidsregistrering-och-Lon-Kalkylator-/issues) - Buggar och funktionsförslag

---

## 🔄 Uppdateringar och versioner

### Hur vet jag när det finns uppdateringar?

**Metoder**:
1. **Manuell kontroll**: Besök [Releases](https://github.com/tjelite1986/Tidsregistrering-och-Lon-Kalkylator-/releases) regelbundet
2. **Watch repository**: Klicka "Watch" på GitHub för notifikationer
3. **Follow utvecklare**: [@tjelite1986](https://github.com/tjelite1986)

**Kommande**: Automatiska uppdateringsnotifikationer i appen

### Vad betyder "beta"-versioner?

**Beta-versioner**:
- **Nya funktioner** som testas
- **Kan innehålla buggar** som inte upptäckts ännu
- **Feedback välkommen** för förbättringar
- **Rekommenderas** för användare som vill testa ny funktionalitet

**Stable-versioner**: Kommer senare med grundligt testade funktioner

### Behöver jag säkerhetskopiera innan uppdatering?

**Rekommenderat**:
- **Exportera till JSON** innan större uppdateringar
- **Data försvinner normalt inte**, men säkerhet först
- **Testa ny version** innan du förlitar dig helt på den

---

## 🏢 Företag och arbetsgivare

### Kan vårt företag använda appen officiellt?

**Svar**: Ja, men observera:
- **Öppen källkod** - gratis att använda
- **Inget officiellt support** från utvecklare
- **Företag ansvarar själva** för korrekthet i löneberäkningar
- **Rekommenderas** som kompletterande verktyg, inte ersättning för officiella lönesystem

### Kan appen integreras med våra lönesystem?

**Nuvarande**: Nej, appen är fristående
**Möjlighet**: Export till Excel kan importeras i många lönesystem
**Framtid**: API-integration kan utvecklas på förfrågan

### Är appen GDPR-kompatibel?

**Ja**:
- **Lokal datalagring** - ingen automatisk molnuppladdning
- **Användaren kontrollerar** all dataexport
- **Ingen tracking** eller användarprofiler
- **Öppen källkod** för transparens

---

<div align="center">

**🇸🇪 Har du fler frågor?**

*Kontakta oss via GitHub för snabbt svar*

[![Questions](https://img.shields.io/badge/❓%20Fler%20frågor-Discussions-blue?style=for-the-badge)](https://github.com/tjelite1986/Tidsregistrering-och-Lon-Kalkylator-/discussions)
[![Bug Report](https://img.shields.io/badge/🐛%20Rapportera-Problem-red?style=for-the-badge)](https://github.com/tjelite1986/Tidsregistrering-och-Lon-Kalkylator-/issues/new?template=bug_report.yml)

[⬆️ Tillbaka till toppen](#-faq---vanliga-frågor)

</div>