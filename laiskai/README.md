# Laiškų šablonai

Šablonuose jau įrašytos visos `@{...}` išraiškos, todėl nieko įterpti rankomis nereikia.

## Kaip įdėti (patikimiausias būdas)

1. Prieš laiško veiksmą pridėkite **Compose** (pvz. `LaiskasAdmin`) ir į **Inputs** įklijuokite visą šablono failo turinį **kaip tekstą** (ne per fx).
2. **Send an email (V2)** → **Body**: įterpkite Dynamic content **LaiskasAdmin → Outputs**.

Compose HTML nevalo, todėl laiško išdėstymas nesusigadins. Įklijuojant tiesiai į Body code view, Outlook redaktorius išmeta dalį atributų.

Išraiškos šablonuose remiasi šiais veiksmų pavadinimais: `Create_item`, `Kodas`, `AprasymasHTML` (pateikimo flow) ir `Spalva`, `Paaiskinimas`, `Priminimas`, `AtsakymasHTML` (būsenos flow). Jei veiksmai vadinasi kitaip, pervadinkite juos.

| Failas | Flow | Reikalingi veiksmai prieš jį |
|---|---|---|
| `1_adminui.html` | pateikimo | Create item, AprasymasHTML |
| `2_pateikejui.html` | pateikimo | Create item, Kodas |
| `3_busenos_pasikeitimas.html` | būsenos | Spalva, Paaiskinimas, Priminimas, AtsakymasHTML |

## Būsenos flow: pagalbiniai Compose (True šakoje, tokia eilės tvarka)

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
if(empty(triggerOutputs()?['body/field_12']),'',concat('<table width="100%" cellpadding="0" cellspacing="0" border="0" style="width:100%;margin-top:16px;"><tr><td style="background:#f4f4f2;border-left:4px solid ',outputs('Spalva'),';border-radius:6px;padding:14px 16px;font-size:15px;line-height:1.55;font-family:Segoe UI,Arial,sans-serif;"><b style="font-size:12px;color:#6b6b6b;text-transform:uppercase;letter-spacing:.05em;">Atsakymas</b><br>',replace(replace(replace(triggerOutputs()?['body/field_12'],'&','&amp;'),'<','&lt;'),decodeUriComponent('%0A'),'<br>'),'</td></tr></table>'))
```
(Spalva turi būti **virš** AtsakymasHTML.)

**Compose `Priminimas`** (fx), sutrumpintas ir saugus aprašymas:
```
replace(replace(replace(if(greater(length(coalesce(triggerOutputs()?['body/field_4'],'')),300),concat(substring(triggerOutputs()?['body/field_4'],0,300),'…'),coalesce(triggerOutputs()?['body/field_4'],'')),'&','&amp;'),'<','&lt;'),decodeUriComponent('%0A'),'<br>')
```
