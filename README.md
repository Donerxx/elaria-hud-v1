# elaria-hud-v1
Original ELARIA HUD (2025) – a free-to-use and fully editable FiveM HUD. Includes source files, customizable HUD positioning via /hudedit, and additional Lua exports for icon color and blinking control. Free to use, modify and integrate into your own projects.


## 🇱🇹 LIETUVIŠKAI

Sveiki,

Nusprendžiau pasidalinti vienu iš savo pirmųjų darbų – pirmuoju **ELARIA HUD**, sukurtu dar 2025 metais.

Kadangi šiuo metu yra atsiradęs FAKE ELARIA projektas, kuriame naudojama mano kūryba, nusprendžiau paviešinti visus šio HUD source failus. Nuo šiol kiekvienas norintis gali laisvai naudotis mano darbu.

**FREE TO USE. FREE TO EDIT. NO RESTRICTIONS.**

Galite naudoti savo projektuose, redaguoti, pritaikyti pagal savo poreikius ar keisti taip, kaip jums patinka. Nereikalauju jokių papildomų sąlygų ar leidimų.

Turėkite omenyje, kad HTML ir CSS kodas nėra pats tvarkingiausias, kadangi tai buvo nemokama versija, kurios nebeturiu tikslo papildomai tobulinti. Dalinuosi būtent originalia 2025 metų versija.

**HUD pozicijų redagavimas:**
Norėdami pakeisti HUD elementų pozicijas, žaidime naudokite komandą `/hudedit`.

### Papildomi exportai

**elaria_others4 – SetBank**

Pridedamos HUD ikonų valdymo funkcijos:

- `SetVectorIconColor` – ikonos spalvos keitimas.
- `SetVectorIconBlink` – ikonos mirksėjimo įjungimas arba išjungimas.
- `Vector9_SetColor` – 9-osios ikonos spalvos valdymas.
- `Vector9_SetBlink` – 9-osios ikonos mirksėjimo valdymas.

Pavyzdys:

```lua
exports['Elaria_Others4']:SetVectorIconBlink('vector-6', false)
-- Pakeiskite 'vector-6' į norimą ikoną.
```

Dalinuosi viskuo atvirai. Galbūt kažkam šis darbas bus naudingas, kažkas panaudos savo projekte, o kažkas tiesiog pasimokys iš source kodo.

Sėkmės naudojant!

---

## 🇬🇧 ENGLISH

Hello everyone,

I've decided to share one of my earliest projects – the very first **ELARIA HUD**, originally created back in 2025.

Since a FAKE ELARIA project has appeared and my original work is being used, I've decided to make all of this HUD's source files publicly available. From now on, everyone is free to use my work.

**FREE TO USE. FREE TO EDIT. NO RESTRICTIONS.**

You are free to use this HUD in your own projects, modify it, customize it, or do whatever you want with it. No additional permissions, conditions, or restrictions.

Please keep in mind that the HTML and CSS code isn't the cleanest or most optimized. This was originally a free version, and I don't plan on spending any more time updating or polishing it. What I'm sharing is the original 2025 version.

**HUD positioning:**
To customize and reposition HUD elements, use the `/hudedit` command in-game.

### Additional exports

**elaria_others4 – SetBank**

Included HUD icon control functions:

- `SetVectorIconColor` – changes an icon's color.
- `SetVectorIconBlink` – enables or disables an icon's blinking animation.
- `Vector9_SetColor` – controls the color of vector 9.
- `Vector9_SetBlink` – controls the blinking animation of vector 9.

Example usage:

```lua
exports['Elaria_Others4']:SetVectorIconBlink('vector-6', false)
-- Replace 'vector-6' with the icon you want to control.
```

I'm sharing everything openly. Maybe someone will find it useful, use it in their own project, or simply learn something from the source code.

Enjoy!
