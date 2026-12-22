# Fuentes y créditos

Toda la información de `wizardry-daphne/` y `reverse-1999/` viene de las páginas de abajo, consultadas el **2026-11-15**. Los datos están reorganizados y traducidos al español; no se copian textos completos. Las ediciones de cada página pueden haber cambiado desde entonces.

Este proyecto es personal, sin fines de lucro y sin relación con los creadores del juego ni con los sitios citados. *Wizardry Variants Daphne* y sus nombres pertenecen a sus respectivos titulares.

## Páginas consultadas

| Fuente | Qué se tomó | Dónde se usa |
|---|---|---|
| [Wikiwiki: モンスター](https://wikiwiki.jp/wiz_daphne/モンスター) (JP, edición del 2026-10-17) | Tabla "raza → lugares donde cazarla", sus notas (cantidades, rutas, repeticiones) y el sub-atributo "volador" | `wizardry-daphne/data.js` (razas y lugares) |
| [Gamerch: 敵の種族と出現場所一覧](https://gamerch.com/wizardry-daphne/913125) (JP, edición del 2026-10-25) | Lista de unos 106 monstruos con su raza y sus lugares principales (la fuente no es exhaustiva: cada fila cierra con "…など") | `wizardry-daphne/monstruos.js` (base de monstruos) |
| [Guía comunitaria de fasterthoughts.io](https://wizardry.fasterthoughts.io/abyss-guides/1-beginning-abyss/maps/) (EN) | Nombres globales de los abismos y pisos, orden de la historia, exámenes de grado (orden, jefes, mecánicas) y los cinco Dens (condiciones de desbloqueo) | `data.js` (progreso, exámenes, Dens), `monstruos.js` (jefes de examen) |
| [Wizardry Wiki (wiki.gg): Monsters](https://wizardry.wiki.gg/wiki/Wizardry_Variants_Daphne/Monsters) (EN) | Nombres en inglés de unos 25 monstruos | `monstruos.js` (campo `en`) |

| Compendio del propio juego (lista de nombres con su número de bestiario, aportada por el usuario; transcrita de capturas con el OCR de Gemini y revisada por el usuario contra las capturas el 2026-11-16: los 89 nombres coinciden, incluido «Earth Creeping Coins» en plural) | Nombres oficiales en inglés de ~60 monstruos y sus variantes (Red Goblin, Earth Slime…), cruzados por número con Gamerch | `wizardry-daphne/monstruos.js` (campos `en`, `no`, `v`) |
| [AppMedia: misión «Tesoro dormido» (Creeping Coin)](https://appmedia.jp/wizdaphne/80028955) y [AppMedia: «Búsqueda de tesoros»](https://appmedia.jp/wizdaphne/79535204) (JP, 2026-11-30) | Dónde cazar Creeping Coin: Trade Waterways 6.º distrito, Bronze Exam y la Lounge del barco | `wizardry-daphne/monstruos.js` |
| [AppMedia: misiones «Camino del entrenamiento»](https://appmedia.jp/wizdaphne/80003440), [AppMedia: dónde cazar cada raza](https://appmedia.jp/wizdaphne/78564860), [AppMedia: «Adquisición de insectos grandes»](https://appmedia.jp/wizdaphne/79710050) y un [blog de misiones de caza](https://uce.tanemaki2019.com/wizdaphne/subjugation_mission/) (JP, 2026-12-13) | Pisos concretos: Flying Sword en Beginning Abyss B7F (sala con llave) y B8F; Abyssal Insect en el Goblin Den de B3F y en la Mina 1F de Isberg; la mina como sitio de «mata 100» | `wizardry-daphne/monstruos.js` (Abyssal Insect, Vorpal Bunny, Flying Sword) |
| [Wikiwiki: 属性の魔窟](https://wikiwiki.jp/wiz_daphne/属性の魔窟) y [縁深き者/クビキリ・バニー](https://wikiwiki.jp/wiz_daphne/縁深き者/クビキリ・バニー) (JP, 2026-12-13) | Qué tipos de monstruo salen en cada Den (tierra y fuego: insectos; viento y luz: Vorpal Bunny) y la quest de los 4 conejos en B4F | `wizardry-daphne/monstruos.js` |
| [Wikiwiki: 属性の魔窟](https://wikiwiki.jp/wiz_daphne/属性の魔窟) (JP, edición del 2026-11-07) y [モンスター](https://wikiwiki.jp/wiz_daphne/モンスター) (consultadas el 2026-12-22) | Entity y Pixie por Den (tierra, fuego, viento), niveles; cuevas y exámenes con espíritus y pixies | `data.js` (Fairy, Spirit), `monstruos.js` (Pixie, Entity) |
| [AppMedia: «滅びの村の鎮魂歌»](https://appmedia.jp/wizdaphne/79886033) (JP, 2026-12-22) | Den of Earth para espíritus; 別離の洞窟 requiere Guarda Fortress | igual |
| [fasterthoughts.io: Alabaster Hunting](https://wizardry.fasterthoughts.io/events/alabaster-hunting/alabaster-hunting/) y [Grade Exams](https://wizardry.fasterthoughts.io/abyss-guides/grade-exams/maps/) (EN, 2026-12-22) | Desbloqueo y piso de las pixies en Alabaster; Air Entity en el Bronze Exam | igual |
| [leveling.guide](https://leveling.guide/ja/wizva/enemies/flying-sword/) (JP, 2026-12-13) | Rangos de nivel de Flying Sword y Wind Abyssal Insect (sin pisos) | `wizardry-daphne/monstruos.js` (notas) |
| [leveling.guide: Creeping Coin](https://leveling.guide/ja/wizva/enemies/creeping-coins/) (JP) | Regiones y niveles del Creeping Coin (Trade Waterways, Herbalist Shrine, Witch's Cave) | `wizardry-daphne/monstruos.js` |
| Mapa del propio juego (captura del usuario) | Nombre global *Valeon Grasslands* (ヴァレオン大草原) | `data.js`, `monstruos.js` |

Dentro de la guía de fasterthoughts.io se consultaron estas secciones: Beginning Abyss, Port Town / Grand Legion (Trade Waterways), Guarda Fortress, Isberg, Grade Exams, y Den of Earth / Fire / Wind / Light / Water.

### Reverse: 1999 (`reverse-1999/data.js`)

| Fuente | Qué se tomó |
|---|---|
| [HostedGG: Reverse: 1999 Wiki](https://hostedgg.com/wiki/reverse-1999/) (EN, fichas leídas el 2026-11-15) | Afflatus, tipo de daño y etiquetas de rol de unos 100 personajes de 5★ y 6★ |
| Guías de fans: [allthings.how (Coppélia)](https://allthings.how/how-to-build-coppelia-in-reverse-1999-skills-psychubes-teams/), [Prydwen (Coppélia)](https://prydwen.gg/re1999/characters/coppelia), [allthings.how (The Twins)](https://allthings.how/reverse-1999-how-to-build-the-twins-the-first-dual-afflatus-arcanist/) | Datos de Coppélia y The Twins, que no están en HostedGG |
| [Prydwen: The Twins](https://www.prydwen.gg/re1999/characters/the-twins) (la web bloquea la descarga automática; se consultó por resumen de búsqueda) | Afflatus de The Twins (Mineral) |

Se leyeron datos factuales (atributos de personajes); no se copió arte ni textos. Los personajes de las versiones 3.8 y 3.9 (Everecho, Cornerstone, Hedone y Narcissus) no traen tipo de daño en la fuente, y The Twins cambia entre Mineral (Set A) y Star (Set B) según el set equipado, según la página de Prydwen (texto copiado a mano por el usuario, porque la web bloquea la descarga automática). Los cuatro personajes recientes están marcados para completar a mano.

La colección personal (qué personajes tengo y mis equipos) NO está en el repositorio: vive en `reverse-1999/mis-personajes.js`, que está en `.gitignore`.

## Observaciones propias

Algunos datos vienen de la experiencia de juego del autor, no de una página:
- Los exámenes de grado se pueden repetir, y cada personaje debe aprobarlos para subir de nivel.
- En el Lead Exam, el jefe invoca enemigos extra, entre ellos esqueletos.

## Lo que no está confirmado

- Los nombres en inglés marcados `probable: true` en los datos son deducciones, no están confirmados en el juego.
- Una hoja de cálculo comunitaria que apareció en búsquedas ya no existe (error 410) y no se usó.
- Los pisos de Vorpal Bunny, Abyssal Insect y Flying Sword salen de guías de misiones y no de un bestiario completo; el elemento exacto de cada Den por monstruo sigue sin confirmarse (Wind Abyssal Insect solo aparece en leveling.guide).
- Los datos de los sitios japoneses se tradujeron del japonés; puede haber matices perdidos.

## Cómo corregir un dato

Edita la entrada en `wizardry-daphne/data.js` o `wizardry-daphne/monstruos.js` y, si cambia la fuente, actualiza esta tabla.
