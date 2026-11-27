# Log messages — samedis-care-external-sync

This page lists every `ERROR` and `WARN` message the external sync writes, plus the `INFO`
lines that report data the run could not use. For each one it says what happened, what to
check and where to fix it. In most cases the fix belongs in the **source data** (the CSV
files the source system — CAFM, ERP, maintenance software — writes into
`<paths.to_samedis>`), not in Samedis.care: the next run sends the corrected row again.

German version: [log-messages-de.md](log-messages-de.md)

## Reading the log

- File: `log/Logfile_<yyyy-MM-dd>.log` next to the executable (when `logging.mode` is `2` or `3`).
- Line format: `<yyyy-MM-dd HH:mm:ss> <LEVEL> <message>`, `LEVEL` is `INFO`, `WARN`, `ERROR` or `DEBUG`.
- `logging.level: 1` shows `INFO`, `WARN` and `ERROR`; `2` adds `DEBUG`; `0` writes nothing —
  never run in production with `0`.
- Search the log for `ERROR` and `WARN` first. Every row-level message names the row:
  `id`, `inventory_number`, `issue_number`, `incident_number` or the CSV row number. Use it
  to find the row in the source.
- Values in angle brackets (`<inventory_number>`) are placeholders for what the log prints.
- Each upload ends with a summary line, e.g.
  `Inventories Upload finished. Created: …, Updated: …, Skipped: …, Errors: …`.
  `Skipped` and `Errors` greater than zero mean there are row messages above to work through.
- `Response: …` at the end of a message is the API's answer. It usually names the rejected
  field (e.g. `Device model can't be blank`, `serial_number is invalid`).

**Where to fix** column:

| Value | Meaning |
| --- | --- |
| Source | Correct the row in the source system / the exported CSV. |
| config.yml | Correct the configuration of this installation. |
| Samedis | Correct data or permissions in Samedis.care (tenant, sync account, master data). |
| Operations | Server, network, file system, scheduler. |
| Support | Not fixable by the customer; send the log lines to Samedis support. |

## 1. Start and configuration

These messages stop the run before anything is synced.

| Level | Message | Meaning / effect | Check and fix | Where to fix |
| --- | --- | --- | --- | --- |
| ERROR | `The file config.yml does not exists. Stopping Import.` | No `config.yml` in the working directory. | Check the working directory of the scheduled task; create `config.yml` from `config.yml.example`. | Operations, config.yml |
| ERROR | `config.yml could not be read near line <l>, column <c>, nothing was synced: <reason>` (optionally `Tab in the indentation on line(s) …; use spaces.`) | YAML syntax error or unknown key. | Fix the named line. Indent with spaces only, never tabs; check spelling of keys against `config.yml.example`. | config.yml |
| ERROR | `formatting.decimal_separator in config.yml is invalid: <reason>` | Value is not a valid decimal separator (often the CSV delimiter `;` entered by mistake). | Use `,` or `.`. | config.yml |
| ERROR | `inventories.catalog_lookup in config.yml is invalid: <reason>` | A mapping has no `column`, sets both or neither of `field`/`regulatory`, or names a field that cannot be looked up. The reason names the mapping. | Correct the named mapping; allowed values are listed in the README (`inventories.catalog_lookup`). | config.yml |
| ERROR | `inventories.ownership_mapping in config.yml is invalid: <reason>` | A mapping has no source, maps a source twice, or targets an ownership value the API does not accept. | Correct the named entry; the message lists the valid targets. | config.yml |
| ERROR | `Authentication configuration invalid, please check config.yml.` | `auth.uri`, `auth.client_id` or `auth.client_secret` is empty. | Fill in all three. | config.yml |
| ERROR | `Samedis configuration invalid, please check config.yml.` | `samedis.uri`, `samedis.api_version` or `samedis.tenant_id` is empty. | Fill in all three. | config.yml |
| WARN | `WARNING: TLS certificate validation is disabled (http.valid_certificate: false). Do not use in production.` | Certificates are not checked. The run continues. | Set `http.valid_certificate: true`. If a proxy breaks TLS, install its root certificate on the server instead. | config.yml, Operations |
| ERROR | `Authenticate threw an exception: <reason>` (library) | Login request could not be sent (DNS, proxy, TLS, timeout). The run continues without a token and stops at the next step. | Check `auth.uri`, proxy settings (`http.proxy*`), firewall. | Operations, config.yml |
| ERROR | `Tenant settings could not be read, so the location and profit-center mode of this run is unknown. Stopping. Lookup on '<resource>' failed with status <code> …` | The tenant cannot be read: `401` = login failed (wrong credentials, see `Credential checkup Status:` above), `403`/`404` = wrong `tenant_id` or account not a member, `5xx` = API problem. | Check `auth.client_id`/`client_secret` and `samedis.tenant_id`; make sure the sync account is a member of the tenant. `5xx`: retry later, then Support. | config.yml, Samedis |
| ERROR | `Sync stopped. <status> <message> for <resource>` | The sync account lacks permission for a resource this configuration needs (e.g. inventories, departments, contacts, properties/buildings/floors, issues, incidents). | Give the sync account a role with access to the named resource, or disable the `sync.*` switch that needs it. | Samedis, config.yml |
| ERROR | `Sync crashed, nothing after this point was synced: <type>: <message>` followed by `Crash details: …` | Unexpected error. Everything after this line was not processed. An upload that was running ends with `… ABORTED at row <n> of <total>`. | If the message is `Lookup on '<resource>' failed with status 5xx …`: a lookup field is not supported for that resource or the API is unavailable — retry, then Support. Otherwise send both lines to Support. The row named in `ABORTED at row <n>` is a good first suspect. | Support |

## 2. Location hierarchy (property mode)

Only in tenants with extended device locations (property → building → floor → room). The
hierarchy is read from `buildings.csv`, `floors.csv` and `rooms.csv` in `<paths.to_samedis>`
before the inventories.

| Level | Message | Meaning / effect | Check and fix | Where to fix |
| --- | --- | --- | --- | --- |
| WARN | `Failed to read source buildings CSV '<path>': <reason>` / `… floors CSV …` / `… rooms CSV …` | The file exists but cannot be read (locked, wrong encoding, broken quoting). It is treated as empty. | Check that the export finished before the sync started; check delimiter `;`, header row and quoting. | Source, Operations |
| WARN | `Property mode: property '<title>' could not be resolved/created. On-the-fly placeholder locations will not work for floor-/building-only references.` | The property named after the tenant could not be found or created. | Check the permission for properties; see the `Failed to create property …` line above for the reason. | Samedis |
| WARN | `Property mode hierarchy pre-sync skipped because no buildings/floors/rooms CSV data was found.` | No hierarchy files. Inventories can only use locations that already exist. | Expected if the source delivers no hierarchy. Otherwise check that the files are written to `<paths.to_samedis>`. | Source, Operations |
| WARN | `Property mode hierarchy pre-sync skipped because property '<title>' could not be resolved/created.` | Follows the property warning above. | See above. | Samedis |
| WARN | `Tenant location mode is standard. buildings/floors/rooms CSV data was detected but hierarchy pre-sync is skipped.` | Hierarchy files are delivered but the tenant uses simple locations. | Either stop exporting the hierarchy files, or have extended device locations enabled for the tenant (Samedis). | Source, Samedis |
| WARN | `Failed to sync <building/floor/room> via PUT (match_by='<…>', id='<id>', title='<title>', …, status=<code>). Response: <…>` | An existing building/floor/room could not be updated. It is still used. | Read `Response`; usually an invalid value in the hierarchy CSV (e.g. title too long) or missing permission. | Source, Samedis |
| ERROR | `Failed to create <building/floor/room> (title='<title>', …, status=<code>). Response: <…>` | Could not be created; inventories pointing at it get no location. | Read `Response`; check title and parent reference in the CSV. | Source, Samedis |
| ERROR | `Failed to create <building/floor/room> (title='<title>', …): API returned no id.` | Server anomaly. | Check in Samedis.care whether it was created; otherwise Support. | Support |
| INFO | `Property mode hierarchy pre-sync finished. Buildings resolved: <n>, unresolved: <n>, missing title: <n>.` (same for floors with `missing building parent`, rooms with `missing floor parent`) | Counts per level. `unresolved`, `missing title` and `missing … parent` are rows of the hierarchy CSV that were **not** synced. | `missing title`: fill the title column. `missing … parent`: the floor/room refers via `parent_id` to a building/floor that is missing in the parent CSV or was not synced — correct the reference or deliver the parent. | Source |

## 3. Departments and profit centers

| Level | Message | Meaning / effect | Check and fix | Where to fix |
| --- | --- | --- | --- | --- |
| WARN | `Departments preload failed to read CSV <path>: <reason>` | `departments.csv` exists but cannot be read; departments are then only resolved per inventory row. | Check file, delimiter, encoding. | Source |
| WARN | `Departments preload: profit center '<title>' could not be resolved/created (department_title='…', cost_center_number='…', source_id='…'). Department will be synced without profit center.` | Profit center unknown and not created (`sync.inventories_upload_create_departments_on_the_fly: false`) or creation failed. | Check the spelling of `profit_center`/`wirtschaftende_einheit` against Samedis.care; create it there or allow on-the-fly creation. | Source, Samedis, config.yml |
| WARN | `Departments preload: could not resolve/create department (title='…', cost_center_number='…', source_id='…').` | Department not found by `department_id`, cost center or title, and not created. | Check `cost_center_number`/title against Samedis.care; for automatic creation set `sync.inventories_upload_create_departments_on_the_fly: true`. | Source, Samedis, config.yml |
| WARN | `Profit center '<title>' could not be resolved/created for inventory row (id='…', inventory_number='…'). Department will be synced without profit center.` | Same as above, per inventory row. | As above. | Source, Samedis |
| WARN | `Department could not be resolved/created (title='…', cost_center_number='…', id='…', inventory_number='…'). Proceeding without department reference.` | Inventory is written **without** department. | As above; check the department columns of this row (`department_id`, `department`, `cost_center_number`, `cost_center_description`, `Abteilung`). | Source, Samedis |
| WARN | `Failed to set department profit center (department_id='…', profit_center_title='…', status=<code>). Response: <…>` | The department exists but the profit center could not be set on it. | Read `Response`; check permission and whether the profit center exists. | Samedis |
| WARN | `Profit center link check failed (profit_center_id='…', department_id='…', status=…)` / `Failed to link profit center to department (…)` | Department and profit center exist but could not be linked. | Check permission for profit centers; if it repeats, Support. | Samedis, Support |

## 4. Inventories upload (`inventories.csv`)

### File level

| Level | Message | Meaning / effect | Check and fix | Where to fix |
| --- | --- | --- | --- | --- |
| ERROR | `Inventories Upload failed to read CSV <path>: <reason>` | File cannot be read; the upload is skipped. | Check delimiter `;`, quoting, encoding, whether the export was still being written. | Source, Operations |
| WARN | `Inventories Upload skipped because CSV contains no rows.` | Header only. | Check the export in the source system. | Source |
| ERROR | `Inventories Upload skipped. CSV missing one or more required columns: inventory_number` | Mandatory column missing. | Add the column `inventory_number` (exact spelling). | Source |
| WARN | `inventories.catalog_lookup names <n> column(s) the CSV does not contain: <columns>. Rows resolve without them.` | Configured lookup column missing in the CSV — device model lookup by key does nothing. | Add the column to the export or correct `column` in `inventories.catalog_lookup`. | Source, config.yml |

### Location per row

Standard mode (column `location`):

| Level | Message | Meaning / effect | Check and fix | Where to fix |
| --- | --- | --- | --- | --- |
| WARN | `Skipped inventory row because location '<location>' could not be resolved/created (id='…', inventory_number='…').` | Row **not** written. The location does not exist and on-the-fly creation is off or failed. | Correct the location name in the source to match Samedis.care, create the location there, or set `sync.inventories_upload_create_locations_on_the_fly: true`. | Source, Samedis, config.yml |

Property mode (column `source_location_id`, optional `source_location_type`). In all of these
cases the inventory **is** written, but **without** location:

| Level | Message | Check and fix | Where to fix |
| --- | --- | --- | --- |
| WARN | `Property mode: source_location_id '<id>' could not be mapped from CSV or resolved by API external_id (…)` | The id is neither in `buildings/floors/rooms.csv` nor known in Samedis.care. Check the id in the source; deliver the missing building/floor/room in the hierarchy files. | Source |
| WARN | `Property mode: source_location_type '<type>' indicates room, but source_location_id '<id>' maps to a <building/floor> in CSV hierarchy. Falling back to placeholder room handling.` | Type and id do not match. Correct `source_location_type` or the id. The device is placed in the placeholder room (`sync.locations_room_placeholder`). | Source |
| WARN | `Property mode: building matched via external_id '<id>' but the placeholder floor '<title>' could not be created/resolved (…)` / `Property mode: the placeholder floor '<title>' could not be created below building '<id>' (…)` | Device refers to a building only; the placeholder floor could not be created. Check permission for floors; better: reference the room in the source. | Samedis, Source |
| WARN | `Property mode: final room title could not be determined from source_location_id '<id>' (…)` | The room in the hierarchy has no title. Fill in the title in `rooms.csv`. | Source |
| WARN | `Property mode: hierarchy property reference is missing (…)` | Follows the property warnings in section 2. | Samedis |
| WARN | `Property mode: building '<title>' could not be resolved in imported hierarchy (…)` | Building of this device was not synced (see section 2). Fix the building row. | Source |
| WARN | `Property mode: floor '<title>' requires a resolved building from source hierarchy (…)` / `Property mode: floor '<title>' could not be resolved in imported hierarchy (…)` | Floor or its building was not synced. Check `parent_id` of the floor and the building row. | Source |
| WARN | `Property mode: room '<title>' needs a resolved floor from source hierarchy (…)` / `… needs a resolved building …` | Parent of the room missing. Check `parent_id` in `rooms.csv`/`floors.csv`. | Source |
| WARN | `Property mode: room lookup via source_location_id '<id>' failed (…)` / `Property mode: room '<title>' could not be resolved in imported hierarchy (…)` | Room not synced or not found. Check the room row in `rooms.csv` and its parent. | Source |

### Device model (`catalog_id`)

| Level | Message | Meaning / effect | Check and fix | Where to fix |
| --- | --- | --- | --- | --- |
| WARN | `catalog_id '<id>' from the source resolves to no device model this facility can see (…). Leaving it out of the update; …` | Update: device keeps its current model, the rest of the row is written. The id does not exist (anymore) — typically the model was merged in Samedis.care. | Update the device model reference in the source system to the current Samedis.care id. | Source |
| WARN | `catalog_id '<id>' from the source resolves to no device model this facility can see (…). Sending it unchanged; the backend will reject the row with 'Device model can't be blank'. …` | Create: the row will fail (see `Failed to create inventory` below). | Correct `catalog_id` in the source, or configure `inventories.catalog_lookup` so a key can find the model. | Source, config.yml |
| WARN | `catalog_id '<id>' from the source resolves to no device model this facility can see; writing '<id>' found from the configured lookup keys instead (…)` | A substitute model was found via `catalog_lookup` and written. | Correct the stale `catalog_id` in the source. | Source |
| WARN | `No device model match found for catalog lookup (title='…', manufacturer='…', inventory_number='…').` | No `catalog_id`, and title/manufacturer match no model. A new device will be skipped (see below). | Enter `catalog_id` in the source, or correct `title`/`device_model_title` and `manufacturer` to match the Samedis.care catalog; alternatively enable `sync.create_local_device_models_on_inventory_lookup`. | Source, config.yml |
| WARN | `No device model match found and local tenant device model creation failed/skipped (…)` | Local model creation enabled but not possible. See the preceding `Local device model creation skipped …` or `Failed to create …` line. | Fill `device_type_title` and `manufacturer`. | Source |
| WARN | `Local device model creation skipped: device_type_title missing …` / `… manufacturer missing …` | Both values are required to create a local model. | Fill `device_type_title` / `manufacturer` in the source. | Source |
| WARN | `No device model match found for an EXISTING inventory; keeping the device model it already has and creating nothing (…)` | Update: model not found; the device keeps its model. Usually the model was merged away — intended. | If the source really means a different model, correct the title/manufacturer or set `catalog_id`. | Source |
| WARN | `Device model lookup '<key>' matched more than one record; the first was used. …` (end of upload) | A lookup key (e.g. UDI, EMDN code) is not unique in the catalog. | Check which model was assigned; set `catalog_id` in the source for the affected devices, or use a more specific key. | Source, config.yml |
| WARN | `<n> device model(s) the source system references were merged in samedis and affected <n> inventory row(s). The source still holds the historic id(s) -- see <path>/device_model_merges.csv.` (end of upload) | The sync wrote the current ids, but the source still holds the old ones. | Take the mapping old → new from `device_model_merges.csv` and update the source system. | Source |

### Other fields and skipped rows

| Level | Message | Meaning / effect | Check and fix | Where to fix |
| --- | --- | --- | --- | --- |
| WARN | `service_partner company '<name>' konnte nicht aufgelöst werden (id='…', inventory_number='…') – wird ohne Service-Company hochgeladen.` | The service partner is not an existing company contact; the device is written without service company. | Correct the name in `service_partner` to match the company contact in Samedis.care exactly, or create the contact. | Source, Samedis |
| WARN | `Inventories Upload: ownership '<value>' is not mapped and was left out on <n> row(s). Add it to inventories.ownership_mapping in config.yml.` (end of upload) | The ownership value of the source is unknown; the field was left out. | Add the value to `inventories.ownership_mapping`, or correct the typo in the source. | config.yml, Source |
| WARN | `Skipped inventory row because no writable fields were provided (id='…', inventory_number='…').` | Row only has identifiers. | Check the export: are the data columns empty or named differently? | Source |
| WARN | `Skipped inventory row because no existing inventory was found and catalog_id is missing (id='…', inventory_number='…').` | New device without device model. Row **not** written. | Provide `catalog_id`, or make the model resolvable (see device model above). If the device should already exist: check `id`/`external_id`, or enable `sync.inventories_upload_fallback_by_device_number`. | Source, config.yml |

### Retire and recommission

| Level | Message | Meaning / effect | Check and fix | Where to fix |
| --- | --- | --- | --- | --- |
| ERROR | `Failed to retire inventory via device_retired issue (id='…', title='…', inventory_number='…', status=<code>). Response: <…>` | Device is retired in the source but could not be retired in Samedis.care. | Read `Response`; check `retirement_date` (valid date) and the permission for issues. | Source, Samedis |
| WARN | `Inventory created but device_retired issue failed (…)` | New device created, but not retired. It is now **active** in Samedis.care. | As above; retire the device in Samedis.care by hand if needed. | Source, Samedis |
| WARN | `Create was rejected with "Device retired." -- an existing retired device was not resolvable by id/external_id/device_number (…). Check the identity mapping; no recommission attempted.` | Samedis.care has a retired device that matches this row, but the sync could not identify it. | Provide `id` or the correct `external_id` in the source, or enable `sync.inventories_upload_fallback_by_device_number`. | Source, config.yml |
| WARN | `Recommission issue creation failed (…)` | The device is active in the source but retired in Samedis.care; reactivation failed. The update then fails. | Read `Response`; check the permission for issues. If the device really is retired: correct `operation_status` in the source. | Source, Samedis |
| WARN | `Update was rejected with "Device retired." although the device reports device_retired=false (…). Skipping recommission -- needs backend investigation.` | Inconsistent state in Samedis.care. | Send to Support. | Support |
| WARN | `Inconsistent retirement state (device_retired=true but operation_status='…'): … Creating a device_retired issue to normalize first (…)` | Repair attempt, informational. | Nothing, unless followed by one of the next two messages. | — |
| WARN | `Normalizing device_retired issue was rejected (…)` / `Recommission issue was created but the update retry was still rejected (…)` | Reactivation did not work. | Send to Support. | Support |

### Create/update failed and summary

| Level | Message | Meaning / effect | Check and fix | Where to fix |
| --- | --- | --- | --- | --- |
| ERROR | `Failed to create inventory (…, status=<code>). Response: <…>` / `Failed to update inventory (…)` | The API rejected the row. `Response` names the field. For example `Device model can't be blank` (see device model), an invalid date or an enum value the API does not know. | Correct the named field in the source row. | Source |
| ERROR | `Inventories Upload ABORTED at row <n> of <total>. Created: …` | The upload stopped at this row (see `Sync crashed` in section 1). Rows after it were not processed. | Check row `<n>` and the crash line; then Support. | Support, Source |

## 5. Tasks upload (`tasks.csv`)

| Level | Message | Meaning / effect | Check and fix | Where to fix |
| --- | --- | --- | --- | --- |
| WARN | `Tasks Upload skipped. CSV not found: <path>` | `sync.tasks_upload: true` but no file. | Check the export, or set `sync.tasks_upload: false`. | Source, config.yml |
| ERROR | `Tasks Upload failed to read CSV <path>: <reason>` | File unreadable. | Delimiter `;`, quoting, encoding. | Source |
| WARN | `Tasks Upload skipped because CSV contains no rows.` | Header only. | Check the export. | Source |
| ERROR | `Tasks Upload skipped. CSV missing one or more required columns: <columns>` | Mandatory column missing. | Add the columns listed (see README "Tasks Upload CSV"). | Source |
| WARN | `Skipped task row <n> because document filename is empty (…)` | Every task needs a document (protocol). | Fill `filename` (or `document_filename`, `file_name`, `document_name`, `dateiname`). | Source |
| WARN | `Skipped task row <n> because document file '<file>' was not found (…)` | The file is not in `<paths.to_samedis>/task_documents/`. | Deliver the file; check spelling and extension (`.pdf` is added if missing). | Source, Operations |
| WARN | `Skipped task row <n> because inventory_device_number is empty.` | No device reference. | Fill `inventory_device_number`. | Source |
| WARN | `Skipped task row <n> because inventory_device_number '<no>' could not be resolved to an inventory id.` | No device with this inventory number in Samedis.care. | Check the number (leading zeros, spaces); upload the device first. | Source |
| ERROR | `Failed to process task row <n> (…): <reason>` | Row has an invalid value; not sent. Reasons: `Unsupported issue_type '<v>'. Allowed: …`, `Unsupported status '<v>'. Allowed: _new, pending, in_progress, done.`, `done_at is required to set due_on and done_at.`, `Unsupported maintenance_passed '<v>'. …`, `Unsupported test_result '<v>'. …`, `inventory_id could not be resolved.` | Correct the named column to one of the allowed values. | Source |
| WARN | `Task row <n> warning (…): <reason>` | Row is sent, but: `test_result '<v>' conflicts with maintenance_passed '<v>'. Using maintenance_passed-derived …` or `inventory_operation_status '<v>' overridden to 'limited_use' …` | Make `test_result` and `maintenance_passed` consistent. The second one is expected when the switch `sync.tasks_upload_set_inventory_operation_status_on_failed_maintenance` is on. | Source |
| ERROR | `Failed to create task (…)` / `Failed to update task (…, status=<code>). Response: <…>` | API rejected the task. | Read `Response`; correct the named field. | Source |
| ERROR | `Task document upload failed because file vanished before upload (…)` | File deleted/moved during the run. | Do not let the source system clean up `task_documents/` while the sync runs. | Operations |
| ERROR | `Task document upload failed because issue id is empty (…)` | Task was saved but no id returned. | Check the task in Samedis.care; otherwise Support. | Support |
| ERROR | `Failed to upload task document (…, file='<file>', status=<code>). Response: <…>` | Document rejected (too large, wrong type, broken PDF). | Check the file. | Source |
| ERROR | `Tasks Upload ABORTED at row <n> of <total>. …` | Upload stopped at this row (see `Sync crashed`). | Check row `<n>`; Support. | Support |

## 6. Requests upload (`requests.csv`, `request-messages.csv`)

### Status updates (`requests.csv`)

| Level | Message | Meaning / effect | Check and fix | Where to fix |
| --- | --- | --- | --- | --- |
| WARN | `Requests Upload: status CSV not found, skipping: <path>` | No file. | Check the export or `sync.requests_upload`. | Source, config.yml |
| ERROR | `Requests Upload failed to read CSV <path>: <reason>` | File unreadable. | Delimiter, quoting, encoding. | Source |
| WARN | `Requests Upload skipped because requests.csv contains no rows.` | Header only. | — | Source |
| ERROR | `Requests Upload skipped. requests.csv missing one or more required columns: id, incident_number` | Mandatory column missing (cells may be empty, the columns must exist). | Add the columns. | Source |
| WARN | `Skipped request row <n> because no existing request could be resolved (id='…', incident_number='…').` | Request not found. | Check `id`/`incident_number`; this upload only updates existing requests. | Source |
| WARN | `Request row <n> (…): inventory_device_number '<no>' could not be resolved to an inventory.` | Device not assigned; the rest of the row is written. | Check the number. | Source |
| WARN | `responsible_email '<mail>' cannot be resolved without an inventory (provide inventory_id or inventory_device_number).` | Responsible person not set. | Provide `inventory_id` or `inventory_device_number` in the row. | Source |
| WARN | `responsible_email '<mail>' did not match any incident supporter for inventory '<id>'.` | The e-mail is not among the persons allowed to handle requests for this device. | Correct the e-mail in the source, or add the person as incident supporter for the device in Samedis.care. | Source, Samedis |
| ERROR | `Failed to process request row <n> (…): <reason>` | Invalid value: `Unsupported status '<v>'. Allowed values: new, pending, in_progress, done.` or `Unsupported needs_transport '<v>'. …` | Correct the column. | Source |
| WARN | `Request row <n> warning (…): No writable fields populated; nothing to update.` | Row has no data. | Check the export. | Source |
| ERROR | `Failed to update request (id='…', incident_number='…', status=<code>). Response: <…>` | API rejected the update. | Read `Response`. | Source |
| ERROR | `Requests Upload (status updates) ABORTED at row <n> of <total>. …` | Upload stopped (see `Sync crashed`). | Support. | Support |

### Messages (`request-messages.csv`)

| Level | Message | Meaning / effect | Check and fix | Where to fix |
| --- | --- | --- | --- | --- |
| WARN | `Requests Upload: messages CSV not found, skipping: <path>` | No file. | Check the export. | Source |
| ERROR | `Requests Upload failed to read CSV <path>: <reason>` | File unreadable. | Delimiter, quoting, encoding. | Source |
| WARN | `Requests Upload skipped messages because request-messages.csv contains no rows.` | Header only. | — | Source |
| ERROR | `Requests Upload skipped messages. request-messages.csv missing one or more required columns: id, incident_id, incident_number, content` | Mandatory column missing. | Add the columns. | Source |
| WARN | `Skipped message row <n> because parent request could not be resolved (incident_id='…', incident_number='…').` | Request unknown. | Check `incident_id`/`incident_number`. | Source |
| ERROR | `Failed to process message row <n> (…): content is empty.` | No text. | Fill `content`. | Source |
| ERROR | `Failed to create message (…, status=<code>). Response: <…>` | API rejected the message. | Read `Response`. | Source |
| WARN | `Skipped asset for message row <n> because file '<file>' was not found under <path>/request_documents/.` | Message created, attachment missing. | Deliver the file into `request_documents/`. | Source, Operations |
| ERROR | `Asset upload failed because resulting message id is empty (…)` | Message saved without id. | Support. | Support |
| ERROR | `Failed to upload message asset (…, status=<code>). Response: <…>` | Attachment rejected (size/type). | Check the file. | Source |
| ERROR | `Requests Upload (messages) ABORTED at row <n> of <total>. …` | Upload stopped. | Support. | Support |

## 7. Downloads (Samedis.care → `<paths.from_samedis>`)

| Level | Message | Meaning / effect | Check and fix | Where to fix |
| --- | --- | --- | --- | --- |
| ERROR | `Request URI: <uri>` | A list request (download of inventories, tasks, requests, …) answered with status ≥ 400. The export file may be incomplete. | `401/403`: permission of the sync account; `5xx`: retry, then Support. Status is in the `DEBUG` line before. | Samedis, Support |
| WARN | `Property mode export: failed room lookup for source_location_id fallback (…)` / `… failed floor lookup …` | `source_location_id` stays empty in the export for this device. | Check the device's location in Samedis.care; if it repeats, Support. | Samedis |
| WARN | `Task document not ready after retries for task <id>: <file>` / `Task protocol not ready after retries …` / `Request document not ready after retries for request <id>: <file>` (also from the library: `Download not ready after <n> attempts: <url>`) | The PDF is still being generated in Samedis.care. Missing in this export. | Usually fixes itself in the next run. | — |
| ERROR | `Failed to download task document for task <id>: <reason>` / `… task protocol …` / `Failed to download request document for request <id>: <reason>` | Download failed (network, disk, permission). | Check network/proxy, free disk space and write permission on `<paths.from_samedis>`. | Operations |

## 8. Archiving upload files

| Level | Message | Meaning / effect | Check and fix | Where to fix |
| --- | --- | --- | --- | --- |
| WARN | `CSV archive step skipped because archive path could not be determined from upload folder '<path>'.` / `CSV archive step skipped because archive folder resolves to the upload folder.` | Upload CSVs were **not** archived and will be sent again next run. | Set `paths.to_samedis` to a subfolder (archive goes to `<parent>/archive/<folder>`). | config.yml |
| WARN | `Failed to archive upload CSV '<source>' to '<target>': <reason>` | File stays in the upload folder and is processed again next run. | Check write permission and whether the source system holds the file open. | Operations |

## 9. Messages from the shared library

These come from `SamedisCare.Api` and appear with any record the sync creates on the fly
(department, profit center, property, device type, manufacturer, device model):

| Level | Message | Meaning / effect | Check and fix | Where to fix |
| --- | --- | --- | --- | --- |
| ERROR | `Failed to create <record> '<title>' (…): status <code>. <reason>` | Could not be created; the row continues without that reference (see the follow-up WARN). | `403`: permission of the sync account; `422`: invalid value — correct the title or field in the source. | Source, Samedis |
| ERROR | `Failed to create <record> '<title>' (…): the request was accepted but the response carried no id.` | Server anomaly. | Check in Samedis.care; Support. | Support |
| WARN | `Failed to update <record> '<title>' (id='<id>'): status <code>. <reason>` | Existing record not updated; still used. | Read the reason. | Source, Samedis |
| INFO | `<record> '<title>' already existed; reusing the record the server named …` | Not an error — the record was found on create. | — | — |

## 10. What the log does not show

- Hierarchy rows without title or with a missing parent are only **counted** (section 2,
  `INFO … pre-sync finished`), not listed one by one — not even at `DEBUG`. Check
  `buildings.csv`/`floors.csv`/`rooms.csv` for empty titles and for `parent_id` values that
  do not exist in the parent file.
- A `catalog_id` that was merged and could be resolved is logged at `INFO`
  (`Device model '<old>' was merged into '<new>'`) and collected in `device_model_merges.csv` —
  the source should still be updated.
