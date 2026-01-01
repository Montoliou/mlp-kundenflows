# Import-Anleitung für optimierte Power Automate Flows

## 📋 Übersicht

Diese Anleitung hilft dir beim Import der optimierten Flows in Power Automate. Die Flows wurden modularisiert und nutzen jetzt einen wiederverwendbaren Child-Flow für die Kundenidentifikation.

## 🆕 Neue Dateien

### **1. ChildFlow_KundenIdentifikation.json**
- **Zweck**: Wiederverwendbare Kundensuche in SharePoint-Liste
- **Input**: EmailAbsender, DisplayName, Betreff, BodyText
- **Output**: KundeGefunden (Boolean), KundenDaten (Object), AnzahlTreffer (Integer)
- **Trigger**: Manual/Button (kann von anderen Flows aufgerufen werden)

### **2. Flow1Kundenmails_Optimiert.json**
- **Zweck**: Optimierter Hauptflow für E-Mail-Verarbeitung
- **Änderungen**:
  - Nutzt ChildFlow_KundenIdentifikation statt eigener SharePoint-Abfrage
  - Variable "KundeGefunden" wird jetzt tatsächlich verwendet
  - Klarere Struktur, einfacher wartbar

### **3. 2_Protokoll_Ablage_Optimiert.json**
- **Zweck**: Optimierter Protokoll-Flow
- **Änderungen**:
  - Nutzt denselben ChildFlow_KundenIdentifikation
  - Datum-Variable wird jetzt korrekt initialisiert (YYYY-MM-DD Format)
  - Konsistente Kundensuche wie im Hauptflow

---

## 🚀 Import-Schritte

### **Schritt 1: Child-Flow importieren (WICHTIG: Zuerst!)**

Der Child-Flow **MUSS** zuerst importiert werden, da die anderen Flows ihn referenzieren.

1. Öffne [Power Automate](https://make.powerautomate.com)
2. Navigiere zu **Meine Flows** → **Importieren** → **Paket importieren (.zip)**
3. Power Automate erwartet ZIP-Dateien, daher:

   **Option A: Manuelles Erstellen (empfohlen für Einzeldateien)**
   - Klicke auf **+ Neu Flow** → **Instant Cloud Flow**
   - Name: `ChildFlow - Kundenidentifikation`
   - Trigger: **Manually trigger a flow** auswählen
   - Klicke auf **Erstellen**
   - Öffne den Flow-Editor
   - Klicke auf **⋮** (Menü oben rechts) → **Export** → **Paket (.zip)**
   - Lade diese leere ZIP herunter
   - Öffne die ZIP und ersetze die JSON-Datei mit `ChildFlow_KundenIdentifikation.json`
   - Importiere die modifizierte ZIP

   **Option B: Direktes Erstellen**
   - Erstelle einen neuen **Instant Cloud Flow**
   - Wechsle in die **Code-Ansicht** (falls verfügbar)
   - Kopiere den Inhalt von `ChildFlow_KundenIdentifikation.json`
   - Füge ihn in den Editor ein

4. **Connections konfigurieren**:
   - SharePoint Online Connection → Wähle bestehende Connection oder erstelle neue
   - Verbinde mit: `mlpkf_sharedsharepointonline_83559` (oder deine Connection)

5. **SharePoint-Liste verifizieren**:
   - Stelle sicher, dass die Liste `722d67d0-6261-4f9f-8f3a-61278faca161` existiert
   - Falls nicht: Passe die `table`-ID in der Action "Elemente_abrufen" an

6. **Flow speichern und testen**:
   - Klicke auf **Speichern**
   - Klicke auf **Testen** → **Manuell**
   - Gib Testdaten ein (z.B. EmailAbsender: "test@example.com")
   - Verifiziere, dass der Flow läuft und ein Ergebnis zurückgibt

---

### **Schritt 2: Hauptflow importieren**

1. **WICHTIG**: Notiere dir die **Flow-ID** oder den **Namen** des Child-Flows aus Schritt 1
   - Gehe zu Flow-Details → URL enthält die Flow-ID
   - Beispiel: `https://make.powerautomate.com/environments/.../flows/12345-abcd-...`

2. Importiere `Flow1Kundenmails_Optimiert.json` wie in Schritt 1 beschrieben

3. **Child-Flow-Referenz anpassen**:
   - Öffne den importierten Flow im Editor
   - Suche die Action "ChildFlow_KundenIdentifikation_aufrufen"
   - Klicke darauf → Wähle den in Schritt 1 erstellten Child-Flow aus dem Dropdown

4. **Connections konfigurieren**:
   - Office 365 Outlook → Verbinden
   - Flow Management → Verbinden (für Child-Flow-Aufrufe)

5. **Folder-IDs prüfen**:
   Die folgenden Ordner-IDs müssen möglicherweise angepasst werden:

   ```json
   "Posteingang": "Id::AAMkADU1MzdkMDNkLTJkODYtNDlkNS05NWQ2LTBjYzEwMWVmMjNlZgAuAAAAAAAeUw1SkjGdRKuDhtn2SIeQAQB2ZkaCpTKpTZBfCEO7_MjhAAAAAAENAAA="
   "1_Kunde_offen": "Id::AAMkADU1MzdkMDNkLTJkODYtNDlkNS05NWQ2LTBjYzEwMWVmMjNlZgAuAAAAAAAeUw1SkjGdRKuDhtn2SIeQAQC0ckdikbLxTrrCennNNgYLAAOL5h96AAA="
   "2_Kunde_done": "Id::AAMkADU1MzdkMDNkLTJkODYtNDlkNS05NWQ2LTBjYzEwMWVmMjNlZgAuAAAAAAAeUw1SkjGdRKuDhtn2SIeQAQC0ckdikbLxTrrCennNNgYLAAOL5h97AAA="
   ```

   **So findest du die Folder-IDs**:
   - Öffne deinen alten Flow `Flow1Kundenmails-387D1C69...`
   - Kopiere die Folder-IDs von dort
   - ODER: Nutze die Outlook-Folder-Auswahl im Flow-Editor

6. **E-Mail-Adresse anpassen**:
   - Suche nach `julia.moeller@mlp.de`
   - Falls eine andere Adresse verwendet werden soll, anpassen

7. **Flow speichern und aktivieren**

---

### **Schritt 3: Protokoll-Flow importieren**

1. Importiere `2_Protokoll_Ablage_Optimiert.json`

2. **Child-Flow-Referenz anpassen** (wie in Schritt 2)

3. **Connections konfigurieren**:
   - Office 365 Outlook → Verbinden
   - SharePoint Online → Verbinden
   - OneDrive for Business → Verbinden
   - Flow Management → Verbinden

4. **SharePoint-Listen verifizieren**:
   - Tabelle `e39c2c73-3af1-4c2f-b461-7317090a60bd` (Ordnerliste)
   - Passe bei Bedarf an

5. **OneDrive-Pfad prüfen**:
   - Stelle sicher, dass der Pfad `/Kunden/{Ordnername}/10_Protokolle` existiert
   - Falls nicht: Der Flow wird beim ersten Durchlauf einen Fehler werfen

6. **Flow speichern und aktivieren**

---

## ✅ Validierungs-Checkliste

Nach dem Import überprüfe:

### **Child-Flow**:
- [ ] Flow läuft erfolgreich im Test-Modus
- [ ] Response enthält `KundeGefunden`, `KundenDaten`, `AnzahlTreffer`
- [ ] SharePoint-Connection funktioniert
- [ ] Flow ist **aktiviert**

### **Flow1Kundenmails_Optimiert**:
- [ ] Child-Flow-Referenz korrekt verknüpft
- [ ] Alle Connections verbunden (Office 365, Flow Management)
- [ ] Folder-IDs korrekt (Test-E-Mail verschicken)
- [ ] E-Mail-Weiterleitung funktioniert (Sachversicherungsfall testen)
- [ ] SLA-Kategorisierung funktioniert (A-Heute, B-Woche, C-Nächste)
- [ ] Flow ist **aktiviert**

### **2_Protokoll_Ablage_Optimiert**:
- [ ] Child-Flow-Referenz korrekt verknüpft
- [ ] Alle Connections verbunden
- [ ] Subject-Filter "MLP_AUTOPROTOKOLL" aktiv
- [ ] OneDrive-Pfad existiert oder wird erstellt
- [ ] Protokoll-Datei wird korrekt erstellt (YYYY-MM-DD Format)
- [ ] Flow ist **aktiviert**

---

## 🔧 Troubleshooting

### **Problem: Child-Flow wird nicht gefunden**

**Lösung**:
1. Stelle sicher, dass der Child-Flow **aktiviert** ist
2. Überprüfe, dass der Child-Flow vom Typ "Instant Cloud Flow" ist
3. Im Parent-Flow: Entferne die Child-Flow-Action und füge sie neu hinzu

### **Problem: "Ungültige Connection-Referenz"**

**Lösung**:
1. Gehe zu jeder Action mit Fehler
2. Wähle die Connection aus dem Dropdown neu aus
3. Speichere den Flow

### **Problem: SharePoint-Liste nicht gefunden**

**Lösung**:
1. Öffne SharePoint: `https://mlpse-my.sharepoint.com/personal/apeters_mlp-ag_net`
2. Navigiere zur Liste
3. Kopiere die Listen-ID aus der URL
4. Ersetze `table`-Parameter in der "Elemente_abrufen"-Action

### **Problem: Ordner-IDs funktionieren nicht**

**Lösung**:
1. Erstelle eine neue "E-Mail verschieben"-Action im Flow
2. Wähle den Zielordner interaktiv aus
3. Kopiere die generierte Folder-ID
4. Füge sie in alle relevanten Actions ein

### **Problem: Flow-Runs schlagen fehl mit "Timeout"**

**Lösung**:
- Child-Flows haben ein Standard-Timeout
- Reduziere `$top: 600` auf einen kleineren Wert (z.B. 200)
- Implementiere Pagination für große Listen

---

## 📊 Vorteile der neuen Struktur

### **Vor der Optimierung**:
```
Flow1Kundenmails: 487 Zeilen
├─ Kundensuche: 135 Zeilen Code
└─ Verarbeitung: 352 Zeilen

2_Protokoll_Ablage: 296 Zeilen
├─ Kundensuche: 55 Zeilen Code (ANDERS!)
└─ Verarbeitung: 241 Zeilen

= Duplizierte Logik, inkonsistentes Verhalten
```

### **Nach der Optimierung**:
```
ChildFlow_KundenIdentifikation: 120 Zeilen (wiederverwendbar!)

Flow1Kundenmails_Optimiert: 350 Zeilen
├─ Child-Flow-Aufruf: 10 Zeilen
└─ Verarbeitung: 340 Zeilen

2_Protokoll_Ablage_Optimiert: 200 Zeilen
├─ Child-Flow-Aufruf: 10 Zeilen (GLEICHER CHILD-FLOW!)
└─ Verarbeitung: 190 Zeilen

= Konsistente Logik, zentrale Wartung
```

### **Konkrete Verbesserungen**:
1. ✅ **Konsistenz**: Beide Flows nutzen exakt dieselbe Kundensuche
2. ✅ **Wartbarkeit**: Änderungen an der Kundensuche nur an EINER Stelle
3. ✅ **Wiederverwendbarkeit**: Weitere Flows können denselben Child-Flow nutzen
4. ✅ **Testbarkeit**: Child-Flow kann isoliert getestet werden
5. ✅ **Bugfix**: Datum-Variable in 2_Protokoll_Ablage wird jetzt initialisiert
6. ✅ **Bugfix**: KundeGefunden-Variable wird jetzt tatsächlich verwendet

---

## 🔄 Migration: Alt → Neu

### **Schritt-für-Schritt Migration**:

1. **Backup erstellen**:
   - Exportiere alle bestehenden Flows als ZIP
   - Speichere sie an einem sicheren Ort

2. **Parallel-Betrieb** (empfohlen):
   - Importiere die neuen Flows mit "_Optimiert"-Suffix
   - Deaktiviere die alten Flows NICHT sofort
   - Lass beide Flows 1-2 Wochen parallel laufen
   - Überwache die Flow-Runs im Power Automate Admin Center

3. **Vergleich der Ergebnisse**:
   - Prüfe, ob beide Flows dieselben E-Mails verarbeiten
   - Vergleiche die Kategorisierung (A/B/C)
   - Verifiziere, dass Kunden korrekt identifiziert werden

4. **Cutover**:
   - Deaktiviere die alten Flows
   - Benenne die neuen Flows um (entferne "_Optimiert")
   - Lösche die alten Flows nach 2-4 Wochen

### **Rollback-Plan**:

Falls die neuen Flows Probleme machen:
1. Deaktiviere `Flow1Kundenmails_Optimiert` und `2_Protokoll_Ablage_Optimiert`
2. Reaktiviere die alten Flows
3. Analysiere die Flow-Run-History um Fehler zu identifizieren
4. Fixe die Fehler und teste erneut

---

## 📞 Support

Bei Fragen oder Problemen:
1. Prüfe die **Flow-Run-History** in Power Automate
2. Schaue dir die Fehlerdetails an (JSON-Output der gescheiterten Action)
3. Nutze die **Test-Funktion** um Fehler zu reproduzieren
4. Dokumentiere Fehlermeldungen für spätere Analysen

---

## 🎯 Nächste Schritte (Optionale Erweiterungen)

Nach erfolgreichem Import könntest du folgendes ergänzen:

1. **Error Handling**: Scope-Actions mit Try-Catch Pattern
2. **Attachment-Verarbeitung**: Anhänge in Kundenordner speichern
3. **Erweiterte SLA-Logik**: Scoring-System statt nur Keywords
4. **Performance-Optimierung**: SharePoint-Filter statt alle 600 Items laden
5. **Benachrichtigungen**: Teams/E-Mail bei kritischen Fehlern
6. **Analytics**: Power BI Dashboard für Flow-Metriken

Viel Erfolg beim Import! 🚀
