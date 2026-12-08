# Laiškų šablonai

Kaip naudoti: Power Automate → **Send an email (V2)** → Body → **</>** (code view) → įklijuokite visą šablono failo turinį → kiekvieną `▢` pakeiskite reikšme iš lentelių žemiau (per Dynamic content arba fx).
Tas pats `▢` gali kartotis keliose vietose: pakeiskite visur.

## 1_adminui.html (pateikimo flow)

| Vieta | Reikšmė |
|---|---|
| ▢ID | Dynamic content: **Create item → ID** |
| ▢tipas | `triggerBody()?['tipas']` |
| ▢kategorija | `triggerBody()?['kategorija']` |
| ▢padalinys | `triggerBody()?['padalinys']` |
| ▢aprasymas | Dynamic content: **AprasymasHTML → Outputs** |

## 2_pateikejui.html (pateikimo flow)

| Vieta | Reikšmė |
|---|---|
| ▢ID | Dynamic content: **Create item → ID** |
| ▢kodas | Dynamic content: **Kodas → Outputs** (2 vietose) |

## 3_busenos_pasikeitimas.html (būsenos flow)

Prieš laišką, True šakoje, sukurkite 2 papildomus Compose ir pakeiskite `AtsakymasHTML`:

**Compose `Spalva`** (fx):
```
if(equals(triggerOutputs()?['body/field_8/Value'],'Vertinama'),'#b7791f',if(equals(triggerOutputs()?['body/field_8/Value'],'Vykdoma'),'#2563eb',if(equals(triggerOutputs()?['body/field_8/Value'],'Užbaigta'),'#1e7e4a',if(equals(triggerOutputs()?['body/field_8/Value'],'Neįgyvendinama'),'#9b3b33','#6b7280'))))
```

**Compose `Paaiskinimas`** (fx):
```
if(equals(triggerOutputs()?['body/field_8/Value'],'Vertinama'),'Ieškoma sprendimo',if(equals(triggerOutputs()?['body/field_8/Value'],'Vykdoma'),'Sprendimas įgyvendinamas',if(equals(triggerOutputs()?['body/field_8/Value'],'Užbaigta'),'Padaryta',if(equals(triggerOutputs()?['body/field_8/Value'],'Neįgyvendinama'),'Nebus įgyvendinta','Laukia peržiūros'))))
```

**Compose `AtsakymasHTML`** (fx, pakeičia ankstesnį):
```
if(empty(triggerOutputs()?['body/field_12']),'',concat('<table width="100%" cellpadding="0" cellspacing="0" border="0" style="margin-top:16px;"><tr><td style="background:#f4f4f2;border-left:4px solid ',outputs('Spalva'),';border-radius:6px;padding:14px 16px;font-size:15px;line-height:1.55;font-family:Segoe UI,Arial,sans-serif;"><b style="font-size:12px;color:#6b6b6b;text-transform:uppercase;letter-spacing:.05em;">Atsakymas</b><br>',replace(replace(replace(triggerOutputs()?['body/field_12'],'&','&amp;'),'<','&lt;'),decodeUriComponent('%0A'),'<br>'),'</td></tr></table>'))
```
(Spalva turi būti **virš** AtsakymasHTML.)

**Compose `Priminimas`** (fx), sutrumpintas ir saugus aprašymas:
```
replace(replace(replace(if(greater(length(coalesce(triggerOutputs()?['body/field_4'],'')),300),concat(substring(triggerOutputs()?['body/field_4'],0,300),'…'),coalesce(triggerOutputs()?['body/field_4'],'')),'&','&amp;'),'<','&lt;'),decodeUriComponent('%0A'),'<br>')
```

| Vieta | Reikšmė |
|---|---|
| ▢ID | Dynamic content: **ID** |
| ▢data | `formatDateTime(triggerOutputs()?['body/Created'],'yyyy-MM-dd')` |
| ▢tipas | `triggerOutputs()?['body/field_2/Value']` |
| ▢kategorija | `triggerOutputs()?['body/field_3/Value']` |
| ▢aprasymas | Dynamic content: **Priminimas → Outputs** |
| ▢spalva | Dynamic content: **Spalva → Outputs** (2 vietose) |
| ▢busena | `triggerOutputs()?['body/field_8/Value']` |
| ▢paaiskinimas | Dynamic content: **Paaiskinimas → Outputs** |
| ▢atsakymas | Dynamic content: **AtsakymasHTML → Outputs** |
| ▢kodas | `triggerOutputs()?['body/Title']` |
