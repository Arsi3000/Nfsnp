# Пакет машин — 13 моделей GLB

Десять кузовов из generic passenger car pack + три лицензированных NFS-модели, каждая — отдельный GLB.
Сжатие: Draco (позиции 14 бит, нормали 10, UV 12) + текстуры WebP 1024, quality 85.

Все модели выровнены одинаково: центр в начале координат, низ на y=0, длинная ось по Z, нос в +Z.
Масштаб — метры (реальные габариты машин: 4,3–4,6 м в длину, 1,9 м в ширину).

| # | Файл | Машина | Что это | Треуг. | Текстур | Вес |
|---|---|---|---|---|---|---|
| 01 | `01_compact_hatchback.glb` | Компактный хэтчбек | Городской 5-дверный хэтчбек класса B, короткая база, высокий кузов. Цвет — бирюзовый. | 6179 | 5 | 371 КБ |
| 02 | `02_coupe.glb` | Купе | Двухдверное купе/седан в стиле 90-х, длинный капот, покатая крыша. Синий. | 5052 | 5 | 351 КБ |
| 03 | `03_hatchback.glb` | Хэтчбек | 5-дверный хэтчбек гольф-класса, практичный семейный кузов. Жёлтый. | 5674 | 5 | 365 КБ |
| 04 | `04_minivan.glb` | Минивэн | Однообъёмный минивэн на 7 мест, высокая крыша, сдвижные двери. Тёмно-красный. | 6222 | 5 | 350 КБ |
| 05 | `05_offroad.glb` | Внедорожник | Рамный внедорожник в стиле Jeep Wrangler: короткая база, запаска на двери, большие колёса. Оливковый. | 5418 | 5 | 333 КБ |
| 06 | `06_pickup.glb` | Пикап | Двухрядный пикап с открытым грузовым кузовом. Зелёный. | 5750 | 5 | 343 КБ |
| 07 | `07_sedan.glb` | Седан | Классический 4-дверный седан бизнес-класса. Бежево-золотистый. | 5938 | 5 | 357 КБ |
| 08 | `08_sport_car.glb` | Спорткар | Низкий среднемоторный суперкар с антикрылом, очень низкая посадка. Красный. | 6268 | 5 | 374 КБ |
| 09 | `09_suv.glb` | SUV / кроссовер | Полноразмерный SUV с высокой посадкой и большими колёсами. Тёмно-серый. | 6783 | 5 | 346 КБ |
| 10 | `10_wagon.glb` | Универсал | Универсал с длинной крышей и большим багажником. Светло-зелёный. | 5798 | 5 | 351 КБ |
| 11 | `11_nissan_350z_rwb.glb` | Ниссан 350Z (RWB) | Nissan 350Z с обвесом Rocket Bunny из NFS Underground 2, зелёный с фиолетовыми языками пламени. | 67030 | 42 | 1603 КБ |
| 12 | `12_bmw_m3_e46_gtr.glb` | BMW M3 E46 GTR | BMW M3 E46 GTR из NFS Most Wanted, синий с серебряной ливреей, широкий обвес, антикрыло. | 55597 | 32 | 961 КБ |
| 13 | `13_nissan_skyline_r34.glb` | Скайлайн R34 | Nissan Skyline R34 GT-R Эдди из NFS Underground, песочная ливрея, широкие арки, антикрыло. | 57367 | 38 | 2481 КБ |
| | | | **Итого** | | | **8586 КБ** |

Архив со всеми тринадцатью: [`cars_glb_pack.zip`](cars_glb_pack.zip) · таблица: [`cars.csv`](cars.csv) · каталог с 3D-превью: [`index.html`](index.html)

## Лицензии

- **01–10** — generic passenger car pack (бесплатный пакет кузовов).
- **11–13** — [Ddiaz Design](https://sketchfab.com/ddiaz-design) со Sketchfab, лицензия **CC-BY-NC-SA-4.0**:
  атрибуция обязательна, коммерческое использование запрещено, производные распространяются под той же лицензией.

  - Rachel's Nissan 350z NFS Underground 2 — https://sketchfab.com/3d-models/rachels-nissan-350z-nfs-underground-2-5b41f9a218624deaa1202efb6ff5a779
  - 2005 BMW M3 E46 GTR - NFS Most Wanted — https://sketchfab.com/3d-models/2005-bmw-m3-e46-gtr-nfs-most-wanted-2999936a393340c0a389c6bd31961a63
  - Eddie's Nissan Skyline R34 NFS Underground — https://sketchfab.com/3d-models/eddies-nissan-skyline-r34-nfs-underground-9a6bc4ed690546a1bf02832764f1c888

## Подключение

```html
<script type="importmap">
{"imports":{"three":"https://unpkg.com/three@0.161.0/build/three.module.js",
 "three/addons/":"https://unpkg.com/three@0.161.0/examples/jsm/"}}
</script>
```

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { DRACOLoader } from 'three/addons/loaders/DRACOLoader.js';

const draco = new DRACOLoader();
draco.setDecoderPath('https://unpkg.com/three@0.161.0/examples/jsm/libs/draco/');
const loader = new GLTFLoader().setDRACOLoader(draco);

loader.load('cars/13_nissan_skyline_r34.glb', g => scene.add(g.scene));
```

Проверено `gltf-transform validate`: 0 ошибок, 0 предупреждений у всех тринадцати файлов.
