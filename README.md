# Iremas pasiūlymų registras

- `index.html` – viešas puslapis: pranešimo pateikimas ir būsenos tikrinimas pagal kodą. Be prisijungimo.
- `admin.html` – atsakingiems: visų įrašų peržiūra ir redagavimas. Prisijungimas per Microsoft (MSAL), duomenys per SharePoint REST API.

Kol `index.html` faile `SUBMIT_URL` ir `STATUS_URL` tušti, puslapis veikia bandomuoju režimu (duomenys tik naršyklėje).

---

## 1. SharePoint sąrašas

Svetainė: `https://achemosgrupelt.sharepoint.com/sites/PasiulymuRegistras`
Sąrašo pavadinimas: **Pasiulymai** (be lietuviškų raidžių, kad URL ir vidiniai pavadinimai būtų paprasti).

Stulpelius kurkite **iš pradžių su pavadinimu be lietuviškų raidžių** (tada vidinis pavadinimas bus toks pat), o rodomą pavadinimą galite pakeisti vėliau.

| Vidinis pavadinimas | Tipas | Pastabos |
|---|---|---|
| `Title` | Vienos eilutės tekstas | Pervadinkite rodomą pavadinimą į **Kodas**. Settings → Indexed columns → indeksuokite. |
| `Padalinys` | Vienos eilutės tekstas | |
| `Tipas` | Pasirinkimas | Problema, Pasiūlymas, Klausimas |
| `Kategorija` | Pasirinkimas | Darbo organizavimas, Įrankiai / priemonės, Sauga / darbo sąlygos, Komunikacija, Atlygis / įvertinimas, Bendruomenė ir iniciatyvos, Kita |
| `Aprasymas` | Kelių eilučių tekstas | **Paprastas tekstas** (ne „rich text“) |
| `Sprendimas` | Kelių eilučių tekstas | Paprastas tekstas |
| `Vardas` | Vienos eilutės tekstas | |
| `Kontaktas` | Vienos eilutės tekstas | |
| `Busena` | Pasirinkimas | Gauta, Vertinama, Vykdoma, Užbaigta, Neįgyvendinama. Numatytoji: **Gauta** |
| `Atsakingas` | Vienos eilutės tekstas | |
| `Terminas` | Data | Tik data |
| `Komentarai` | Kelių eilučių tekstas | Paprastas tekstas. Vidiniai, viešai nerodomi |
| `Atsakymas` | Kelių eilučių tekstas | Paprastas tekstas. Rodomas pateikėjui pagal kodą |
| `Uzdaryta` | Data | Tik data |

**Teisės:** sąrašui nutraukite paveldėjimą ir palikite prieigą tik atsakingų grupei ir flow servisinei paskyrai.

### Papildomai: atsakingieji

- Sąraše **Pasiulymai** pridėkite stulpelį **AtsakingasEmail** (Single line of text). Jame saugomas atsakingo el. paštas, o `Atsakingas` – vardas (rodomas viešai „Sprendžia“).
- Sukurkite sąrašą **Atsakingi**: `Title` = vardas (pvz. „M. Petraitis“), `ElPastas` = el. paštas. Admin puslapyje jie rodomi kaip pasirinkimas, yra ir „Kitas (įvesti el. paštą)…“.

---

## 2. Flow „Pasiūlymai – pateikimas“

1. **When an HTTP request is received**
   - Who can trigger the flow: **Anyone**
   - Method: POST
   - Request Body JSON Schema:
     ```json
     {"type":"object","properties":{
       "tipas":{"type":"string"},"kategorija":{"type":"string"},"padalinys":{"type":"string"},
       "aprasymas":{"type":"string"},"sprendimas":{"type":"string"},
       "vardas":{"type":"string"},"kontaktas":{"type":"string"},"web":{"type":"string"}}}
     ```
2. **Condition** (expression, „is equal to“ `true`):
   ```
   and(
     empty(coalesce(triggerBody()?['web'],'')),
     contains(createArray('Problema','Pasiūlymas','Klausimas'), coalesce(triggerBody()?['tipas'],'')),
     contains(createArray('Darbo organizavimas','Įrankiai / priemonės','Sauga / darbo sąlygos','Komunikacija','Atlygis / įvertinimas','Bendruomenė ir iniciatyvos','Kita'), coalesce(triggerBody()?['kategorija'],'')),
     greater(length(trim(coalesce(triggerBody()?['padalinys'],''))), 0),
     greater(length(trim(coalesce(triggerBody()?['aprasymas'],''))), 0),
     lessOrEquals(length(coalesce(triggerBody()?['aprasymas'],'')), 2000),
     lessOrEquals(length(coalesce(triggerBody()?['sprendimas'],'')), 2000),
     lessOrEquals(length(coalesce(triggerBody()?['padalinys'],'')), 100),
     lessOrEquals(length(coalesce(triggerBody()?['vardas'],'')), 100),
     lessOrEquals(length(coalesce(triggerBody()?['kontaktas'],'')), 100)
   )
   ```
3. **If yes:**
   - **Compose** (pervadinkite į `G`): `toUpper(replace(guid(),'-',''))`
   - **Compose** (pervadinkite į `Kodas`):
     `concat(substring(outputs('G'),0,4),'-',substring(outputs('G'),4,4),'-',substring(outputs('G'),8,4))`
   - **Create item** (SharePoint, sąrašas Pasiulymai): Kodas/Title = `outputs('Kodas')`, kiti laukai iš trigger'io, Busena = Gauta.
   - **Response**: Status 200, Headers `Access-Control-Allow-Origin: https://JŪSŲ-DOMENAS`, Body:
     ```json
     { "nr": "@{outputs('Create_item')?['body/ID']}", "kodas": "@{outputs('Kodas')}" }
     ```
4. **If no:** **Response** 400, Body `{"error":"Neteisingi duomenys"}`.

Gautą URL įklijuokite į `index.html` → `SUBMIT_URL`.

## 3. Flow „Pasiūlymai – būsena“

1. **When an HTTP request is received** (Anyone, POST), schema:
   `{"type":"object","properties":{"kodas":{"type":"string"}}}`
2. **Compose** (`K`): `toUpper(trim(coalesce(triggerBody()?['kodas'],'')))`
3. **Condition**: `and(equals(length(outputs('K')),14), not(contains(outputs('K'),'''')))` is equal to `true`
   *(apsauga nuo OData injekcijos: kitaip kodo į filtrą nedėkite)*
   - **If no:** Response 404.
4. **If yes:** **Get items** (Pasiulymai): Filter Query `Title eq '@{outputs('K')}'`, Top Count `1`.
5. **Condition**: `greater(length(body('Get_items')?['value']), 0)`
   - **If yes:** **Response** 200 (su tuo pačiu `Access-Control-Allow-Origin` header'iu), Body:
     ```json
     {
       "nr":        "@{first(body('Get_items')?['value'])?['ID']}",
       "data":      "@{first(body('Get_items')?['value'])?['Created']}",
       "tipas":     "@{first(body('Get_items')?['value'])?['Tipas']?['Value']}",
       "kategorija":"@{first(body('Get_items')?['value'])?['Kategorija']?['Value']}",
       "busena":    "@{first(body('Get_items')?['value'])?['Busena']?['Value']}",
       "atsakymas": "@{first(body('Get_items')?['value'])?['Atsakymas']}",
       "uzdaryta":  "@{first(body('Get_items')?['value'])?['Uzdaryta']}",
       "padalinys": "@{first(body('Get_items')?['value'])?['Padalinys']}",
       "aprasymas": "@{first(body('Get_items')?['value'])?['Aprasymas']}",
       "sprendimas":"@{first(body('Get_items')?['value'])?['Sprendimas']}",
       "atsakingas":"@{first(body('Get_items')?['value'])?['Atsakingas']}",
       "terminas":  "@{first(body('Get_items')?['value'])?['Terminas']}"
     }
     ```
     **Vardo, kontakto ir vidinių komentarų** negrąžinkite.

     ⚠️ Šiame SharePoint sąraše vidiniai stulpelių pavadinimai yra `field_N` (žr. lentelę žemiau): išraiškose naudokite juos.

     | Stulpelis | Vidinis | | Stulpelis | Vidinis |
     |---|---|---|---|---|
     | Padalinys | field_1 | | Busena | field_8 |
     | Tipas | field_2 | | Atsakingas | field_9 |
     | Kategorija | field_3 | | Terminas | field_10 |
     | Aprasymas | field_4 | | Komentarai | field_11 |
     | Sprendimas | field_5 | | Atsakymas | field_12 |
     | Vardas | field_6 | | Uzdaryta | field_13 |
     | Kontaktas | field_7 | | | |
   - **If no:** Response 404.

Gautą URL įklijuokite į `index.html` → `STATUS_URL`.

**Abu flow'ai:** kurkite ir SharePoint connection'ą darykite ant servisinės paskyros. HTTP trigger'is ir Response yra premium, todėl reikalinga Power Automate Premium licencija.

---

## 4. Entra app registracija (admin.html)

1. App registrations → New registration, tipas **Single-page application**.
2. Redirect URI: tikslus `admin.html` adresas, pvz. `https://pasiulymai.iremas.lt/admin.html`.
3. API permissions → **SharePoint** → Delegated → **AllSites.Write** (admin consent nereikia).
   Vartotojas vis tiek mato tik tai, ką jam leidžia SharePoint teisės.
4. Enterprise applications → ši app → Properties → **Assignment required = Yes**, Users and groups → pridėkite atsakingų grupę.
5. Client ID ir Tenant ID įrašykite į `admin.html` viršuje.

---

## 5. Apsauga nuo robotų (Cloudflare Turnstile)

Puslapis prie abiejų užklausų prideda lauką `ts` (Turnstile tokeną). Abiejuose flow'uose, **iškart po trigger'io**:

1. Trigger'io schemoje pridėkite `"ts":{"type":"string"}`.
2. **Condition** `Yra tokenas`: kairė (fx) `if(empty(coalesce(triggerBody()?['ts'],'')),'ne','taip')`, *is equal to* `taip`.
   - False: **Response** 403 `{"error":"Patikra nepavyko"}` → **Terminate** (Succeeded).
3. **HTTP** (pervadinkite į `Turnstile`): POST `https://challenges.cloudflare.com/turnstile/v0/siteverify`
   - Headers: `Content-Type` = `application/x-www-form-urlencoded`
   - Body: `secret=SLAPTAS_RAKTAS&response=@{encodeUriComponent(triggerBody()?['ts'])}`
   - Settings → **Secure inputs** ir **Secure outputs**: On (raktas nesimatys run history).
4. **Condition** `Turnstile OK`: kairė (fx) `if(equals(body('Turnstile')?['success'],true),'taip','ne')`, *is equal to* `taip`.
   - False: **Response** 403 `{"error":"Patikra nepavyko"}` → **Terminate** (Succeeded).
5. Toliau – esami veiksmai be pakeitimų.

Slaptas raktas (Secret key) – tik flow'e, niekada ne puslapyje ar repo.
