# Log-Meldungen — samedis-care-external-sync

Diese Seite listet alle `ERROR`- und `WARN`-Meldungen des External-Syncs sowie die
`INFO`-Zeilen, die Daten melden, die der Lauf nicht verwenden konnte. Zu jeder Meldung steht,
was passiert ist, was zu prüfen ist und wo korrigiert wird. Meist gehört die Korrektur in
die **Quelldaten** (die CSV-Dateien, die das Quellsystem — CAFM, ERP, Wartungssoftware — in
`<paths.to_samedis>` schreibt), nicht in Samedis.care: Der nächste Lauf sendet die
korrigierte Zeile erneut.

Die Meldungstexte stehen im englischen Original, damit man im Log danach suchen kann.

English version: [log-messages-en.md](log-messages-en.md)

## Log lesen

- Datei: `log/Logfile_<yyyy-MM-dd>.log` neben dem Programm (bei `logging.mode` `2` oder `3`).
- Zeilenformat: `<yyyy-MM-dd HH:mm:ss> <LEVEL> <Meldung>`, `LEVEL` ist `INFO`, `WARN`, `ERROR` oder `DEBUG`.
- `logging.level: 1` zeigt `INFO`, `WARN` und `ERROR`; `2` zusätzlich `DEBUG`; `0` schreibt
  nichts — im Produktivbetrieb nie `0` verwenden.
- Im Log zuerst nach `ERROR` und `WARN` suchen. Jede zeilenbezogene Meldung nennt die Zeile:
  `id`, `inventory_number`, `issue_number`, `incident_number` oder die CSV-Zeilennummer.
  Damit die Zeile in der Quelle finden.
- Werte in spitzen Klammern (`<inventory_number>`) sind Platzhalter für das, was im Log steht.
- Jeder Upload endet mit einer Zusammenfassung, z. B.
  `Inventories Upload finished. Created: …, Updated: …, Skipped: …, Errors: …`.
  `Skipped` und `Errors` größer null heißt: Darüber stehen Zeilenmeldungen zum Abarbeiten.
- `Response: …` am Ende einer Meldung ist die Antwort der API. Sie nennt meist das
  abgelehnte Feld (z. B. `Device model can't be blank`).

Spalte **Wo korrigieren**:

| Wert | Bedeutung |
| --- | --- |
| Quelle | Zeile im Quellsystem / in der exportierten CSV korrigieren. |
| config.yml | Konfiguration dieser Installation korrigieren. |
| Samedis | Daten oder Rechte in Samedis.care korrigieren (Mandant, Sync-Konto, Stammdaten). |
| Betrieb | Server, Netzwerk, Dateisystem, Aufgabenplanung. |
| Support | Vom Kunden nicht lösbar; die Log-Zeilen an den Samedis-Support senden. |

## 1. Start und Konfiguration

Diese Meldungen beenden den Lauf, bevor etwas synchronisiert wird.

| Level | Meldung | Bedeutung / Folge | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- | --- |
| ERROR | `The file config.yml does not exists. Stopping Import.` | Keine `config.yml` im Arbeitsverzeichnis. | Arbeitsverzeichnis der geplanten Aufgabe prüfen; `config.yml` aus `config.yml.example` anlegen. | Betrieb, config.yml |
| ERROR | `config.yml could not be read near line <l>, column <c>, nothing was synced: <Grund>` (ggf. `Tab in the indentation on line(s) …; use spaces.`) | YAML-Syntaxfehler oder unbekannter Schlüssel. | Genannte Zeile korrigieren. Nur mit Leerzeichen einrücken, nie mit Tabs; Schlüssel mit `config.yml.example` vergleichen. | config.yml |
| ERROR | `formatting.decimal_separator in config.yml is invalid: <Grund>` | Kein gültiges Dezimaltrennzeichen (häufig versehentlich das CSV-Trennzeichen `;`). | `,` oder `.` eintragen. | config.yml |
| ERROR | `inventories.catalog_lookup in config.yml is invalid: <Grund>` | Ein Mapping hat keine `column`, setzt beides oder keins von `field`/`regulatory` oder nennt ein nicht suchbares Feld. Der Grund nennt das Mapping. | Genanntes Mapping korrigieren; zulässige Werte siehe README (`inventories.catalog_lookup`). | config.yml |
| ERROR | `inventories.ownership_mapping in config.yml is invalid: <Grund>` | Ein Eintrag hat keine Quelle, eine Quelle ist doppelt gemappt oder das Ziel ist kein von der API akzeptierter Eigentumswert. | Genannten Eintrag korrigieren; die Meldung listet die gültigen Ziele. | config.yml |
| ERROR | `Authentication configuration invalid, please check config.yml.` | `auth.uri`, `auth.client_id` oder `auth.client_secret` ist leer. | Alle drei ausfüllen. | config.yml |
| ERROR | `Samedis configuration invalid, please check config.yml.` | `samedis.uri`, `samedis.api_version` oder `samedis.tenant_id` ist leer. | Alle drei ausfüllen. | config.yml |
| WARN | `WARNING: TLS certificate validation is disabled (http.valid_certificate: false). Do not use in production.` | Zertifikate werden nicht geprüft. Der Lauf geht weiter. | `http.valid_certificate: true` setzen. Bricht ein Proxy TLS auf, stattdessen dessen Root-Zertifikat auf dem Server installieren. | config.yml, Betrieb |
| ERROR | `Authenticate threw an exception: <Grund>` (Bibliothek) | Login-Anfrage konnte nicht gesendet werden (DNS, Proxy, TLS, Timeout). Der Lauf geht ohne Token weiter und bricht beim nächsten Schritt ab. | `auth.uri`, Proxy (`http.proxy*`), Firewall prüfen. | Betrieb, config.yml |
| ERROR | `Tenant settings could not be read, so the location and profit-center mode of this run is unknown. Stopping. Lookup on '<Ressource>' failed with status <Code> …` | Mandant nicht lesbar: `401` = Login gescheitert (falsche Zugangsdaten, siehe `Credential checkup Status:` darüber), `403`/`404` = falsche `tenant_id` oder Konto nicht Mitglied, `5xx` = API-Problem. | `auth.client_id`/`client_secret` und `samedis.tenant_id` prüfen; sicherstellen, dass das Sync-Konto Mitglied des Mandanten ist. `5xx`: später erneut, dann Support. | config.yml, Samedis |
| ERROR | `Sync stopped. <Status> <Meldung> for <Ressource>` | Dem Sync-Konto fehlt das Recht auf eine Ressource, die diese Konfiguration braucht (z. B. Inventare, Abteilungen, Kontakte, Liegenschaften/Gebäude/Ebenen, Aufträge, Meldungen). | Dem Sync-Konto eine Rolle mit Zugriff auf die genannte Ressource geben oder den `sync.*`-Schalter, der sie braucht, abschalten. | Samedis, config.yml |
| ERROR | `Sync crashed, nothing after this point was synced: <Typ>: <Meldung>`, danach `Crash details: …` | Unerwarteter Fehler. Alles nach dieser Zeile wurde nicht verarbeitet. Ein laufender Upload endet mit `… ABORTED at row <n> of <gesamt>`. | Lautet die Meldung `Lookup on '<Ressource>' failed with status 5xx …`: Suchfeld für diese Ressource nicht unterstützt oder API nicht erreichbar — erneut versuchen, dann Support. Sonst beide Zeilen an den Support. Die in `ABORTED at row <n>` genannte Zeile zuerst ansehen. | Support |

## 2. Standorthierarchie (Liegenschaftsmodus)

Nur bei Mandanten mit erweiterten Gerätestandorten (Liegenschaft → Gebäude → Ebene → Raum).
Die Hierarchie wird vor den Inventaren aus `buildings.csv`, `floors.csv` und `rooms.csv` in
`<paths.to_samedis>` gelesen.

| Level | Meldung | Bedeutung / Folge | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- | --- |
| WARN | `Failed to read source buildings CSV '<Pfad>': <Grund>` / `… floors CSV …` / `… rooms CSV …` | Datei vorhanden, aber nicht lesbar (gesperrt, falsche Kodierung, kaputte Anführungszeichen). Wird als leer behandelt. | Prüfen, ob der Export vor dem Sync fertig war; Trennzeichen `;`, Kopfzeile, Anführungszeichen prüfen. | Quelle, Betrieb |
| WARN | `Property mode: property '<Titel>' could not be resolved/created. On-the-fly placeholder locations will not work for floor-/building-only references.` | Die nach dem Mandanten benannte Liegenschaft wurde weder gefunden noch angelegt. | Recht auf Liegenschaften prüfen; Grund steht in der Zeile `Failed to create property …` darüber. | Samedis |
| WARN | `Property mode hierarchy pre-sync skipped because no buildings/floors/rooms CSV data was found.` | Keine Hierarchiedateien. Inventare können nur vorhandene Standorte nutzen. | Erwartet, wenn die Quelle keine Hierarchie liefert. Sonst prüfen, ob die Dateien in `<paths.to_samedis>` landen. | Quelle, Betrieb |
| WARN | `Property mode hierarchy pre-sync skipped because property '<Titel>' could not be resolved/created.` | Folgt auf die Liegenschafts-Warnung oben. | Siehe oben. | Samedis |
| WARN | `Tenant location mode is standard. buildings/floors/rooms CSV data was detected but hierarchy pre-sync is skipped.` | Hierarchiedateien werden geliefert, der Mandant nutzt aber einfache Standorte. | Entweder den Export der Hierarchiedateien abstellen oder erweiterte Gerätestandorte für den Mandanten aktivieren lassen (Samedis). | Quelle, Samedis |
| WARN | `Failed to sync <building/floor/room> via PUT (match_by='<…>', id='<ID>', title='<Titel>', …, status=<Code>). Response: <…>` | Vorhandenes Gebäude/Ebene/Raum konnte nicht aktualisiert werden. Wird trotzdem verwendet. | `Response` lesen; meist ein ungültiger Wert in der Hierarchie-CSV (z. B. Titel zu lang) oder fehlendes Recht. | Quelle, Samedis |
| ERROR | `Failed to create <building/floor/room> (title='<Titel>', …, status=<Code>). Response: <…>` | Konnte nicht angelegt werden; Inventare, die darauf zeigen, bekommen keinen Standort. | `Response` lesen; Titel und Elternverweis in der CSV prüfen. | Quelle, Samedis |
| ERROR | `Failed to create <building/floor/room> (title='<Titel>', …): API returned no id.` | Auffälligkeit auf Serverseite. | In Samedis.care prüfen, ob angelegt; sonst Support. | Support |
| INFO | `Property mode hierarchy pre-sync finished. Buildings resolved: <n>, unresolved: <n>, missing title: <n>.` (ebenso Ebenen mit `missing building parent`, Räume mit `missing floor parent`) | Zähler je Ebene. `unresolved`, `missing title` und `missing … parent` sind Zeilen der Hierarchie-CSV, die **nicht** synchronisiert wurden. | `missing title`: Titelspalte füllen. `missing … parent`: Die Ebene/der Raum verweist per `parent_id` auf ein Gebäude/eine Ebene, das in der Eltern-CSV fehlt oder nicht synchronisiert wurde — Verweis korrigieren oder Elternzeile liefern. | Quelle |

## 3. Abteilungen und wirtschaftende Einheiten

| Level | Meldung | Bedeutung / Folge | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- | --- |
| WARN | `Departments preload failed to read CSV <Pfad>: <Grund>` | `departments.csv` vorhanden, aber nicht lesbar; Abteilungen werden dann nur je Inventarzeile aufgelöst. | Datei, Trennzeichen, Kodierung prüfen. | Quelle |
| WARN | `Departments preload: profit center '<Titel>' could not be resolved/created (department_title='…', cost_center_number='…', source_id='…'). Department will be synced without profit center.` | Wirtschaftende Einheit unbekannt und nicht angelegt (`sync.inventories_upload_create_departments_on_the_fly: false`) oder Anlage gescheitert. | Schreibweise von `profit_center`/`wirtschaftende_einheit` mit Samedis.care vergleichen; dort anlegen oder automatische Anlage erlauben. | Quelle, Samedis, config.yml |
| WARN | `Departments preload: could not resolve/create department (title='…', cost_center_number='…', source_id='…').` | Abteilung weder über `department_id`, Kostenstelle noch Titel gefunden und nicht angelegt. | `cost_center_number`/Titel mit Samedis.care abgleichen; für automatische Anlage `sync.inventories_upload_create_departments_on_the_fly: true`. | Quelle, Samedis, config.yml |
| WARN | `Profit center '<Titel>' could not be resolved/created for inventory row (id='…', inventory_number='…'). Department will be synced without profit center.` | Wie oben, je Inventarzeile. | Wie oben. | Quelle, Samedis |
| WARN | `Department could not be resolved/created (title='…', cost_center_number='…', id='…', inventory_number='…'). Proceeding without department reference.` | Inventar wird **ohne** Abteilung geschrieben. | Wie oben; Abteilungsspalten der Zeile prüfen (`department_id`, `department`, `cost_center_number`, `cost_center_description`, `Abteilung`). | Quelle, Samedis |
| WARN | `Failed to set department profit center (department_id='…', profit_center_title='…', status=<Code>). Response: <…>` | Abteilung vorhanden, wirtschaftende Einheit konnte nicht gesetzt werden. | `Response` lesen; Recht und Existenz der wirtschaftenden Einheit prüfen. | Samedis |
| WARN | `Profit center link check failed (profit_center_id='…', department_id='…', status=…)` / `Failed to link profit center to department (…)` | Abteilung und wirtschaftende Einheit vorhanden, Verknüpfung gescheitert. | Recht auf wirtschaftende Einheiten prüfen; bei Wiederholung Support. | Samedis, Support |

## 4. Inventar-Upload (`inventories.csv`)

### Dateiebene

| Level | Meldung | Bedeutung / Folge | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- | --- |
| ERROR | `Inventories Upload failed to read CSV <Pfad>: <Grund>` | Datei nicht lesbar; Upload übersprungen. | Trennzeichen `;`, Anführungszeichen, Kodierung, ob der Export noch geschrieben wurde. | Quelle, Betrieb |
| WARN | `Inventories Upload skipped because CSV contains no rows.` | Nur Kopfzeile. | Export im Quellsystem prüfen. | Quelle |
| ERROR | `Inventories Upload skipped. CSV missing one or more required columns: inventory_number` | Pflichtspalte fehlt. | Spalte `inventory_number` (exakte Schreibweise) ergänzen. | Quelle |
| WARN | `inventories.catalog_lookup names <n> column(s) the CSV does not contain: <Spalten>. Rows resolve without them.` | Konfigurierte Suchspalte fehlt in der CSV — die Gerätemodellsuche über Schlüssel greift nicht. | Spalte im Export ergänzen oder `column` in `inventories.catalog_lookup` korrigieren. | Quelle, config.yml |

### Standort je Zeile

Standardmodus (Spalte `location`):

| Level | Meldung | Bedeutung / Folge | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- | --- |
| WARN | `Skipped inventory row because location '<Standort>' could not be resolved/created (id='…', inventory_number='…').` | Zeile **nicht** geschrieben. Standort existiert nicht, Anlage ist aus oder gescheitert. | Standortnamen in der Quelle an Samedis.care angleichen, Standort dort anlegen oder `sync.inventories_upload_create_locations_on_the_fly: true` setzen. | Quelle, Samedis, config.yml |

Liegenschaftsmodus (Spalte `source_location_id`, optional `source_location_type`). In allen
diesen Fällen **wird** das Inventar geschrieben, aber **ohne** Standort:

| Level | Meldung | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- |
| WARN | `Property mode: source_location_id '<ID>' could not be mapped from CSV or resolved by API external_id (…)` | Die ID steht weder in `buildings/floors/rooms.csv` noch ist sie in Samedis.care bekannt. ID in der Quelle prüfen; fehlendes Gebäude/Ebene/Raum in den Hierarchiedateien liefern. | Quelle |
| WARN | `Property mode: source_location_type '<Typ>' indicates room, but source_location_id '<ID>' maps to a <building/floor> in CSV hierarchy. Falling back to placeholder room handling.` | Typ und ID passen nicht zusammen. `source_location_type` oder ID korrigieren. Das Gerät landet im Platzhalterraum (`sync.locations_room_placeholder`). | Quelle |
| WARN | `Property mode: building matched via external_id '<ID>' but the placeholder floor '<Titel>' could not be created/resolved (…)` / `Property mode: the placeholder floor '<Titel>' could not be created below building '<ID>' (…)` | Gerät verweist nur auf ein Gebäude; Platzhalterebene konnte nicht angelegt werden. Recht auf Ebenen prüfen; besser: in der Quelle auf den Raum verweisen. | Samedis, Quelle |
| WARN | `Property mode: final room title could not be determined from source_location_id '<ID>' (…)` | Der Raum in der Hierarchie hat keinen Titel. Titel in `rooms.csv` füllen. | Quelle |
| WARN | `Property mode: hierarchy property reference is missing (…)` | Folgt auf die Liegenschafts-Warnungen in Abschnitt 2. | Samedis |
| WARN | `Property mode: building '<Titel>' could not be resolved in imported hierarchy (…)` | Gebäude dieses Geräts wurde nicht synchronisiert (siehe Abschnitt 2). Gebäudezeile korrigieren. | Quelle |
| WARN | `Property mode: floor '<Titel>' requires a resolved building from source hierarchy (…)` / `Property mode: floor '<Titel>' could not be resolved in imported hierarchy (…)` | Ebene oder ihr Gebäude nicht synchronisiert. `parent_id` der Ebene und die Gebäudezeile prüfen. | Quelle |
| WARN | `Property mode: room '<Titel>' needs a resolved floor from source hierarchy (…)` / `… needs a resolved building …` | Elternelement des Raums fehlt. `parent_id` in `rooms.csv`/`floors.csv` prüfen. | Quelle |
| WARN | `Property mode: room lookup via source_location_id '<ID>' failed (…)` / `Property mode: room '<Titel>' could not be resolved in imported hierarchy (…)` | Raum nicht synchronisiert oder nicht gefunden. Raumzeile in `rooms.csv` und ihr Elternelement prüfen. | Quelle |

### Gerätemodell (`catalog_id`)

| Level | Meldung | Bedeutung / Folge | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- | --- |
| WARN | `catalog_id '<ID>' from the source resolves to no device model this facility can see (…). Leaving it out of the update; …` | Änderung: Gerät behält sein Modell, der Rest der Zeile wird geschrieben. Die ID existiert (nicht mehr) — typischerweise wurde das Modell in Samedis.care zusammengeführt. | Gerätemodell-Verweis im Quellsystem auf die aktuelle Samedis.care-ID ändern. | Quelle |
| WARN | `catalog_id '<ID>' from the source resolves to no device model this facility can see (…). Sending it unchanged; the backend will reject the row with 'Device model can't be blank'. …` | Neuanlage: Die Zeile wird scheitern (siehe `Failed to create inventory` unten). | `catalog_id` in der Quelle korrigieren oder `inventories.catalog_lookup` so konfigurieren, dass ein Schlüssel das Modell findet. | Quelle, config.yml |
| WARN | `catalog_id '<ID>' from the source resolves to no device model this facility can see; writing '<ID>' found from the configured lookup keys instead (…)` | Über `catalog_lookup` wurde ein Ersatzmodell gefunden und geschrieben. | Veraltete `catalog_id` in der Quelle korrigieren. | Quelle |
| WARN | `No device model match found for catalog lookup (title='…', manufacturer='…', inventory_number='…').` | Keine `catalog_id`, Titel/Hersteller passen zu keinem Modell. Ein neues Gerät wird übersprungen (siehe unten). | `catalog_id` in der Quelle eintragen oder `title`/`device_model_title` und `manufacturer` an den Samedis.care-Katalog angleichen; alternativ `sync.create_local_device_models_on_inventory_lookup` aktivieren. | Quelle, config.yml |
| WARN | `No device model match found and local tenant device model creation failed/skipped (…)` | Lokale Modellanlage aktiv, aber nicht möglich. Siehe die vorherige Zeile `Local device model creation skipped …` oder `Failed to create …`. | `device_type_title` und `manufacturer` füllen. | Quelle |
| WARN | `Local device model creation skipped: device_type_title missing …` / `… manufacturer missing …` | Beide Werte sind für ein lokales Modell Pflicht. | `device_type_title` / `manufacturer` in der Quelle füllen. | Quelle |
| WARN | `No device model match found for an EXISTING inventory; keeping the device model it already has and creating nothing (…)` | Änderung: Modell nicht gefunden; Gerät behält sein Modell. Meist wurde das Modell zusammengeführt — so gewollt. | Meint die Quelle wirklich ein anderes Modell, Titel/Hersteller korrigieren oder `catalog_id` setzen. | Quelle |
| WARN | `Device model lookup '<Schlüssel>' matched more than one record; the first was used. …` (Ende des Uploads) | Ein Suchschlüssel (z. B. UDI, EMDN-Code) ist im Katalog nicht eindeutig. | Prüfen, welches Modell zugeordnet wurde; für die betroffenen Geräte `catalog_id` in der Quelle setzen oder einen genaueren Schlüssel nehmen. | Quelle, config.yml |
| WARN | `<n> device model(s) the source system references were merged in samedis and affected <n> inventory row(s). The source still holds the historic id(s) -- see <Pfad>/device_model_merges.csv.` (Ende des Uploads) | Der Sync hat die aktuellen IDs geschrieben, die Quelle hält noch die alten. | Zuordnung alt → neu aus `device_model_merges.csv` übernehmen und im Quellsystem nachziehen. | Quelle |

### Weitere Felder und übersprungene Zeilen

| Level | Meldung | Bedeutung / Folge | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- | --- |
| WARN | `service_partner company '<Name>' konnte nicht aufgelöst werden (id='…', inventory_number='…') – wird ohne Service-Company hochgeladen.` | Der Service-Partner ist kein vorhandener Firmenkontakt; das Gerät wird ohne Service-Firma geschrieben. | Namen in `service_partner` exakt an den Firmenkontakt in Samedis.care angleichen oder Kontakt anlegen. | Quelle, Samedis |
| WARN | `Inventories Upload: ownership '<Wert>' is not mapped and was left out on <n> row(s). Add it to inventories.ownership_mapping in config.yml.` (Ende des Uploads) | Der Eigentumswert der Quelle ist unbekannt; das Feld wurde weggelassen. | Wert in `inventories.ownership_mapping` aufnehmen oder Tippfehler in der Quelle korrigieren. | config.yml, Quelle |
| WARN | `Skipped inventory row because no writable fields were provided (id='…', inventory_number='…').` | Zeile hat nur Kennungen. | Export prüfen: Sind die Datenspalten leer oder anders benannt? | Quelle |
| WARN | `Skipped inventory row because no existing inventory was found and catalog_id is missing (id='…', inventory_number='…').` | Neues Gerät ohne Gerätemodell. Zeile **nicht** geschrieben. | `catalog_id` liefern oder Modell auflösbar machen (siehe Gerätemodell oben). Sollte das Gerät schon existieren: `id`/`external_id` prüfen oder `sync.inventories_upload_fallback_by_device_number` aktivieren. | Quelle, config.yml |

### Ausmusterung und Wiederinbetriebnahme

| Level | Meldung | Bedeutung / Folge | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- | --- |
| ERROR | `Failed to retire inventory via device_retired issue (id='…', title='…', inventory_number='…', status=<Code>). Response: <…>` | Gerät ist in der Quelle ausgemustert, konnte in Samedis.care aber nicht ausgemustert werden. | `Response` lesen; `retirement_date` (gültiges Datum) und das Recht auf Aufträge prüfen. | Quelle, Samedis |
| WARN | `Inventory created but device_retired issue failed (…)` | Neues Gerät angelegt, aber nicht ausgemustert. Es ist in Samedis.care jetzt **aktiv**. | Wie oben; Gerät ggf. in Samedis.care von Hand ausmustern. | Quelle, Samedis |
| WARN | `Create was rejected with "Device retired." -- an existing retired device was not resolvable by id/external_id/device_number (…). Check the identity mapping; no recommission attempted.` | Samedis.care hat ein ausgemustertes Gerät, das zu dieser Zeile passt, der Sync konnte es aber nicht zuordnen. | `id` oder korrekte `external_id` in der Quelle liefern oder `sync.inventories_upload_fallback_by_device_number` aktivieren. | Quelle, config.yml |
| WARN | `Recommission issue creation failed (…)` | Gerät in der Quelle aktiv, in Samedis.care ausgemustert; Wiederinbetriebnahme gescheitert. Die Änderung scheitert danach. | `Response` lesen; Recht auf Aufträge prüfen. Ist das Gerät wirklich ausgemustert: `operation_status` in der Quelle korrigieren. | Quelle, Samedis |
| WARN | `Update was rejected with "Device retired." although the device reports device_retired=false (…). Skipping recommission -- needs backend investigation.` | Inkonsistenter Zustand in Samedis.care. | An den Support. | Support |
| WARN | `Inconsistent retirement state (device_retired=true but operation_status='…'): … Creating a device_retired issue to normalize first (…)` | Reparaturversuch, zur Information. | Nichts, sofern nicht eine der beiden nächsten Meldungen folgt. | — |
| WARN | `Normalizing device_retired issue was rejected (…)` / `Recommission issue was created but the update retry was still rejected (…)` | Wiederinbetriebnahme hat nicht funktioniert. | An den Support. | Support |

### Anlegen/Ändern gescheitert und Zusammenfassung

| Level | Meldung | Bedeutung / Folge | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- | --- |
| ERROR | `Failed to create inventory (…, status=<Code>). Response: <…>` / `Failed to update inventory (…)` | Die API hat die Zeile abgelehnt. `Response` nennt das Feld, z. B. `Device model can't be blank` (siehe Gerätemodell), ein ungültiges Datum oder ein Aufzählungswert, den die API nicht kennt. | Genanntes Feld in der Quellzeile korrigieren. | Quelle |
| ERROR | `Inventories Upload ABORTED at row <n> of <gesamt>. Created: …` | Upload an dieser Zeile abgebrochen (siehe `Sync crashed` in Abschnitt 1). Spätere Zeilen wurden nicht verarbeitet. | Zeile `<n>` und die Crash-Zeile prüfen; dann Support. | Support, Quelle |

## 5. Auftrags-Upload (`tasks.csv`)

| Level | Meldung | Bedeutung / Folge | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- | --- |
| WARN | `Tasks Upload skipped. CSV not found: <Pfad>` | `sync.tasks_upload: true`, aber keine Datei. | Export prüfen oder `sync.tasks_upload: false`. | Quelle, config.yml |
| ERROR | `Tasks Upload failed to read CSV <Pfad>: <Grund>` | Datei nicht lesbar. | Trennzeichen `;`, Anführungszeichen, Kodierung. | Quelle |
| WARN | `Tasks Upload skipped because CSV contains no rows.` | Nur Kopfzeile. | Export prüfen. | Quelle |
| ERROR | `Tasks Upload skipped. CSV missing one or more required columns: <Spalten>` | Pflichtspalte fehlt. | Genannte Spalten ergänzen (siehe README „Tasks Upload CSV“). | Quelle |
| WARN | `Skipped task row <n> because document filename is empty (…)` | Jeder Auftrag braucht ein Dokument (Protokoll). | `filename` füllen (oder `document_filename`, `file_name`, `document_name`, `dateiname`). | Quelle |
| WARN | `Skipped task row <n> because document file '<Datei>' was not found (…)` | Die Datei liegt nicht in `<paths.to_samedis>/task_documents/`. | Datei liefern; Schreibweise und Endung prüfen (`.pdf` wird ergänzt, wenn sie fehlt). | Quelle, Betrieb |
| WARN | `Skipped task row <n> because inventory_device_number is empty.` | Kein Geräteverweis. | `inventory_device_number` füllen. | Quelle |
| WARN | `Skipped task row <n> because inventory_device_number '<Nr>' could not be resolved to an inventory id.` | Kein Gerät mit dieser Inventarnummer in Samedis.care. | Nummer prüfen (führende Nullen, Leerzeichen); Gerät vorher hochladen. | Quelle |
| ERROR | `Failed to process task row <n> (…): <Grund>` | Ungültiger Wert; Zeile nicht gesendet. Gründe: `Unsupported issue_type '<v>'. Allowed: …`, `Unsupported status '<v>'. Allowed: _new, pending, in_progress, done.`, `done_at is required to set due_on and done_at.`, `Unsupported maintenance_passed '<v>'. …`, `Unsupported test_result '<v>'. …`, `inventory_id could not be resolved.` | Genannte Spalte auf einen zulässigen Wert korrigieren. | Quelle |
| WARN | `Task row <n> warning (…): <Grund>` | Zeile wird gesendet, aber: `test_result '<v>' conflicts with maintenance_passed '<v>'. Using maintenance_passed-derived …` oder `inventory_operation_status '<v>' overridden to 'limited_use' …` | `test_result` und `maintenance_passed` widerspruchsfrei liefern. Die zweite Meldung ist erwartet, wenn `sync.tasks_upload_set_inventory_operation_status_on_failed_maintenance` an ist. | Quelle |
| ERROR | `Failed to create task (…)` / `Failed to update task (…, status=<Code>). Response: <…>` | API hat den Auftrag abgelehnt. | `Response` lesen; genanntes Feld korrigieren. | Quelle |
| ERROR | `Task document upload failed because file vanished before upload (…)` | Datei während des Laufs gelöscht/verschoben. | Das Quellsystem darf `task_documents/` nicht aufräumen, während der Sync läuft. | Betrieb |
| ERROR | `Task document upload failed because issue id is empty (…)` | Auftrag gespeichert, aber keine ID zurück. | Auftrag in Samedis.care prüfen; sonst Support. | Support |
| ERROR | `Failed to upload task document (…, file='<Datei>', status=<Code>). Response: <…>` | Dokument abgelehnt (zu groß, falscher Typ, defektes PDF). | Datei prüfen. | Quelle |
| ERROR | `Tasks Upload ABORTED at row <n> of <gesamt>. …` | Upload an dieser Zeile abgebrochen (siehe `Sync crashed`). | Zeile `<n>` prüfen; Support. | Support |

## 6. Meldungs-Upload (`requests.csv`, `request-messages.csv`)

### Statusänderungen (`requests.csv`)

| Level | Meldung | Bedeutung / Folge | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- | --- |
| WARN | `Requests Upload: status CSV not found, skipping: <Pfad>` | Keine Datei. | Export oder `sync.requests_upload` prüfen. | Quelle, config.yml |
| ERROR | `Requests Upload failed to read CSV <Pfad>: <Grund>` | Datei nicht lesbar. | Trennzeichen, Anführungszeichen, Kodierung. | Quelle |
| WARN | `Requests Upload skipped because requests.csv contains no rows.` | Nur Kopfzeile. | — | Quelle |
| ERROR | `Requests Upload skipped. requests.csv missing one or more required columns: id, incident_number` | Pflichtspalte fehlt (Zellen dürfen leer sein, die Spalten müssen existieren). | Spalten ergänzen. | Quelle |
| WARN | `Skipped request row <n> because no existing request could be resolved (id='…', incident_number='…').` | Meldung nicht gefunden. | `id`/`incident_number` prüfen; dieser Upload ändert nur vorhandene Meldungen. | Quelle |
| WARN | `Request row <n> (…): inventory_device_number '<Nr>' could not be resolved to an inventory.` | Gerät nicht zugeordnet; der Rest der Zeile wird geschrieben. | Nummer prüfen. | Quelle |
| WARN | `responsible_email '<Mail>' cannot be resolved without an inventory (provide inventory_id or inventory_device_number).` | Verantwortliche Person nicht gesetzt. | `inventory_id` oder `inventory_device_number` in der Zeile liefern. | Quelle |
| WARN | `responsible_email '<Mail>' did not match any incident supporter for inventory '<ID>'.` | Die E-Mail gehört zu keiner Person, die Meldungen für dieses Gerät bearbeiten darf. | E-Mail in der Quelle korrigieren oder die Person in Samedis.care als Meldungsbearbeiter für das Gerät hinterlegen. | Quelle, Samedis |
| ERROR | `Failed to process request row <n> (…): <Grund>` | Ungültiger Wert: `Unsupported status '<v>'. Allowed values: new, pending, in_progress, done.` oder `Unsupported needs_transport '<v>'. …` | Spalte korrigieren. | Quelle |
| WARN | `Request row <n> warning (…): No writable fields populated; nothing to update.` | Zeile hat keine Daten. | Export prüfen. | Quelle |
| ERROR | `Failed to update request (id='…', incident_number='…', status=<Code>). Response: <…>` | API hat die Änderung abgelehnt. | `Response` lesen. | Quelle |
| ERROR | `Requests Upload (status updates) ABORTED at row <n> of <gesamt>. …` | Upload abgebrochen (siehe `Sync crashed`). | Support. | Support |

### Nachrichten (`request-messages.csv`)

| Level | Meldung | Bedeutung / Folge | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- | --- |
| WARN | `Requests Upload: messages CSV not found, skipping: <Pfad>` | Keine Datei. | Export prüfen. | Quelle |
| ERROR | `Requests Upload failed to read CSV <Pfad>: <Grund>` | Datei nicht lesbar. | Trennzeichen, Anführungszeichen, Kodierung. | Quelle |
| WARN | `Requests Upload skipped messages because request-messages.csv contains no rows.` | Nur Kopfzeile. | — | Quelle |
| ERROR | `Requests Upload skipped messages. request-messages.csv missing one or more required columns: id, incident_id, incident_number, content` | Pflichtspalte fehlt. | Spalten ergänzen. | Quelle |
| WARN | `Skipped message row <n> because parent request could not be resolved (incident_id='…', incident_number='…').` | Meldung unbekannt. | `incident_id`/`incident_number` prüfen. | Quelle |
| ERROR | `Failed to process message row <n> (…): content is empty.` | Kein Text. | `content` füllen. | Quelle |
| ERROR | `Failed to create message (…, status=<Code>). Response: <…>` | API hat die Nachricht abgelehnt. | `Response` lesen. | Quelle |
| WARN | `Skipped asset for message row <n> because file '<Datei>' was not found under <Pfad>/request_documents/.` | Nachricht angelegt, Anhang fehlt. | Datei in `request_documents/` liefern. | Quelle, Betrieb |
| ERROR | `Asset upload failed because resulting message id is empty (…)` | Nachricht ohne ID gespeichert. | Support. | Support |
| ERROR | `Failed to upload message asset (…, status=<Code>). Response: <…>` | Anhang abgelehnt (Größe/Typ). | Datei prüfen. | Quelle |
| ERROR | `Requests Upload (messages) ABORTED at row <n> of <gesamt>. …` | Upload abgebrochen. | Support. | Support |

## 7. Downloads (Samedis.care → `<paths.from_samedis>`)

| Level | Meldung | Bedeutung / Folge | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- | --- |
| ERROR | `Request URI: <URI>` | Eine Listenabfrage (Download von Inventaren, Aufträgen, Meldungen …) hat mit Status ≥ 400 geantwortet. Die Exportdatei ist ggf. unvollständig. | `401/403`: Rechte des Sync-Kontos; `5xx`: erneut versuchen, dann Support. Der Status steht in der `DEBUG`-Zeile davor. | Samedis, Support |
| WARN | `Property mode export: failed room lookup for source_location_id fallback (…)` / `… failed floor lookup …` | `source_location_id` bleibt im Export für dieses Gerät leer. | Standort des Geräts in Samedis.care prüfen; bei Wiederholung Support. | Samedis |
| WARN | `Task document not ready after retries for task <ID>: <Datei>` / `Task protocol not ready after retries …` / `Request document not ready after retries for request <ID>: <Datei>` (auch aus der Bibliothek: `Download not ready after <n> attempts: <URL>`) | Das PDF wird in Samedis.care noch erzeugt. Fehlt in diesem Export. | Erledigt sich meist im nächsten Lauf. | — |
| ERROR | `Failed to download task document for task <ID>: <Grund>` / `… task protocol …` / `Failed to download request document for request <ID>: <Grund>` | Download gescheitert (Netzwerk, Platte, Rechte). | Netzwerk/Proxy, freien Speicher und Schreibrecht auf `<paths.from_samedis>` prüfen. | Betrieb |

## 8. Archivieren der Upload-Dateien

| Level | Meldung | Bedeutung / Folge | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- | --- |
| WARN | `CSV archive step skipped because archive path could not be determined from upload folder '<Pfad>'.` / `CSV archive step skipped because archive folder resolves to the upload folder.` | Upload-CSVs wurden **nicht** archiviert und werden im nächsten Lauf erneut gesendet. | `paths.to_samedis` auf einen Unterordner setzen (Archiv liegt unter `<Elternordner>/archive/<Ordner>`). | config.yml |
| WARN | `Failed to archive upload CSV '<Quelle>' to '<Ziel>': <Grund>` | Datei bleibt im Upload-Ordner und wird im nächsten Lauf erneut verarbeitet. | Schreibrecht prüfen und ob das Quellsystem die Datei noch offen hält. | Betrieb |

## 9. Meldungen aus der gemeinsamen Bibliothek

Diese kommen aus `SamedisCare.Api` und erscheinen bei jedem Datensatz, den der Sync
nebenbei anlegt (Abteilung, wirtschaftende Einheit, Liegenschaft, Gerätetyp, Hersteller,
Gerätemodell):

| Level | Meldung | Bedeutung / Folge | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- | --- |
| ERROR | `Failed to create <Datensatz> '<Titel>' (…): status <Code>. <Grund>` | Nicht angelegt; die Zeile läuft ohne diesen Verweis weiter (siehe die folgende WARN). | `403`: Recht des Sync-Kontos; `422`: ungültiger Wert — Titel oder Feld in der Quelle korrigieren. | Quelle, Samedis |
| ERROR | `Failed to create <Datensatz> '<Titel>' (…): the request was accepted but the response carried no id.` | Auffälligkeit auf Serverseite. | In Samedis.care prüfen; Support. | Support |
| WARN | `Failed to update <Datensatz> '<Titel>' (id='<ID>'): status <Code>. <Grund>` | Vorhandener Datensatz nicht aktualisiert; wird trotzdem verwendet. | Grund lesen. | Quelle, Samedis |
| INFO | `<Datensatz> '<Titel>' already existed; reusing the record the server named …` | Kein Fehler — der Datensatz wurde beim Anlegen gefunden. | — | — |

## 10. Was das Log nicht zeigt

- Hierarchiezeilen ohne Titel oder mit fehlendem Elternelement werden nur **gezählt**
  (Abschnitt 2, `INFO … pre-sync finished`), nicht einzeln aufgeführt — auch nicht auf
  `DEBUG`. `buildings.csv`/`floors.csv`/`rooms.csv` auf leere Titel und auf `parent_id`-Werte
  prüfen, die in der Elterndatei nicht vorkommen.
- Eine zusammengeführte `catalog_id`, die aufgelöst werden konnte, steht auf `INFO`
  (`Device model '<alt>' was merged into '<neu>'`) und in `device_model_merges.csv` — die
  Quelle sollte trotzdem nachgezogen werden.
