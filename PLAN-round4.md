# План: раунд 4 (правки главной из Figma) и раунд 5 (два языка)

> **Статус:** черновик плана, вёрстку не начинали.
> **Создан:** 15 декабря 2026.
> Макет: главная `2338:6460` (заменяет `2236:32409`). Рендер: `_figma/round4/home-2338.png`.

## Этап 1. Правки главной по макету `2338:6460`

### 1.1. Тексты

| Блок | Сейчас на сайте | В макете |
|---|---|---|
| OZON, подпись второй метрики | Drop-off rate | **Relative drop-off reduction** |
| OZON, My role | Research, UX/UI, Prototyping, Usability Testing, Launch Support | **Sole Product Designer,** Research, UX/UI, Prototyping, Usability Testing, Launch Support |
| Kaspersky, описание | I designed a unified platform for managing products and licenses, helping businesses identify gaps, overlaps, and recommended solutions. The project required cross-team collaboration to standardize data and simplify a complex product ecosystem. | **I designed a unified platform for managing security products and licenses, helping businesses identify gaps, avoid overlaps, and discover relevant solutions. The challenge was bringing inconsistent product information from different teams into one coherent experience.** |
| Energotronika, метрика | 100% / participants successfully completed the setup | **5/5 participants** / **completed the setup unassisted during prototype testing** |
| A bit about me, конец 3-го абзаца | …work for users, the business, and the people building the product. | …work for **people, the business, and the team.** |

Hero, заголовки карточек, «View case study», футер (кроме Download CV) без изменений. Неразрывные пробелы по правилу проекта.

Замечание: у Energotronika метрика «5/5 participants» шириной 241 px, а у OZON колонка метрики 203 px (`.case__metrics li:not(:last-child)`). У Energotronika метрика одна, правило её не задевает, но проверить на 1024 и 390.

### 1.2. Картинки

- **OZON** (`2338:6493`): экраны телефонов теперь на английском («Ozon Pickup Point») и собраны из векторов. Переэкспортировать всю иллюстрацию заново (рендер ПВЗ + два экрана) → `img/home/ozon-illustration.webp`, размеры те же (686×400, файл 2x).
- **Energotronika** (`2340:27147`): скриншот мастера на английском («Add and configure a node», «Enter device settings»), 512×347 вместо 513×348. Переэкспорт → `img/home/energotronika-screen.webp`, тень `0 4px 40px rgba(0,0,0,.16)` как сейчас. Обновить `alt`.
- **Фото Ульяны** (`2339:12570`): кадр 486×339 из портрета 549×976 (`PXL_20261119_102015547.PORTRAIT 1`). Экспорт кадра в 2x → `img/home/portrait.webp` (972×678). `alt`: «Portrait of Ulyana Fisenko».

### 1.3. Блок «A bit about me» (`2338:6524`)

Новая раскладка:

- Заголовок «A bit about me» сверху (Montserrat Bold 40), под ним с зазором 24 ряд: фото 486×339 слева, текст справа (занимает остаток, зазор 20). Отступы секции 60 сверху, 160 снизу.
- Сейчас заголовок слева, текст справа. Меняется и CSS, и разметка.
- Адаптив: < 1024 фото над текстом, ширина фото до 486 px; < 768 фото на всю колонку с сохранением пропорций.

### 1.4. Download CV

- **Шапка главной** (`2338:6464`): «Download CV» между «RU» и «LinkedIn», тем же стилем (Hind Madurai Bold 16, uppercase), без иконки.
- **Футер** (`2338:6527`): четвёртой ссылкой после LinkedIn, **иконка скачивания слева** (20 px, зазор 4), у остальных стрелка справа. Иконка → `img/icons/download.svg`.
- Футер общий, поэтому ссылку добавляем во **все** страницы: главная, три кейса и `404.html` (там пути от корня).
- Ссылка: `<a href="cv/cv.pdf" download="Ulyana-Fisenko-CV.pdf">` (в кейсах `../cv/cv.pdf`), событие GoatCounter `data-goatcounter-click="download-cv"`. Атрибут `download` задаёт понятное имя файла при скачивании.
- **`cv/cv.pdf` — английское резюме** (положено 17 декабря 2026). Русское `cv/cv-ru.pdf` — для этапа 2.

### 1.5. «RU» в шапке

На этапе 1 не показываем, переходит в этап 2: без русской версии ссылке некуда вести.

### 1.6. Остальное

- `og:description` главной не меняется. `og/home.png` не меняется (hero тот же).
- `CLAUDE.md`: главная `2338:6460`, «Download CV» больше не скрыт, фото в «A bit about me», папка `cv/`.
- `BACKLOG.md`: снять пункт «Download CV — пока не надо»; мобильная раскладка «A bit about me» на ревью Ульяне.
- Проверка: 1440, 1280, 1024, 768, 390; сверка с рендером макета; вес картинок; относительные пути.

### Порядок этапа 1

1. Тексты и картинки OZON, Kaspersky, Energotronika. → коммит
2. «A bit about me» с фото. → коммит
3. Download CV в шапке и футере всех страниц (когда будет PDF). → коммит

## Этап 2. Две языковые версии (отдельные копии страниц)

### 2.1. Решения (15 декабря 2026)

1. **Адреса:** английская версия остаётся в корне (адреса не меняются), русская в `ru/` (`/ru/`, `/ru/cases/…`).
2. **Объём:** переводим все четыре страницы сразу.
3. **Перевод:** делает Claude; Ульяна вычитывает до публикации.
4. **Картинки:** в английской версии скриншоты на английском, в русской на русском (нужно найти или экспортировать русские версии всех скриншотов с текстом, включая картинки главной и OG).
5. **Резюме:** два PDF, английское и русское; русская версия ссылается на `cv/cv-ru.pdf`.
6. **Шрифты без кириллицы** (Hind Madurai, Homenaje): аналоги предложены, выбирает Ульяна. Заменяем только в русской версии (`:lang(ru)`), английская как в макете. Кандидаты:
   - Hind Madurai → **Source Sans 3** (ближе всего по ширине и рисунку, есть Light для «к портфолио»); запасной — PT Sans (нет Light, «к портфолио» будет Regular).
   - Homenaje → **Sofia Sans Extra Condensed** (такой же узкий, близкий рисунок); запасной — Fira Sans Extra Condensed (шире и плотнее).

### 2.2. Что делаем

- Копия страниц в `ru/` (`ru/index.html`, `ru/cases/*.html`), общие CSS, картинки и иконки по относительным путям (`../css/…`, `../../img/…`).
- Переключатель языка в шапке главной («RU» / «EN») и в шапке кейсов. Ведёт на ту же страницу на другом языке.
- В `<head>`: `lang="ru"`, свои `title`, `description`, Open Graph (`og:locale`), `canonical` на свой адрес, `<link rel="alternate" hreflang="en|ru|x-default">` на обеих версиях.
- Русские OG-картинки (`og/ru/*.png`), если на превью есть текст.
- Неразрывные пробелы по русским правилам: после предлогов и союзов (в, к, с, о, у, и, а, но, на, по, за, из, от, до…), перед тире.
- GoatCounter: тот же счётчик, страницы с `/ru/` считаются отдельно. События кликов те же.
- `404.html`: один, на английском (GitHub Pages отдаёт один `404.html` на весь сайт), со ссылкой на обе главные.
- `CLAUDE.md`: новое правило — правка вёрстки делается в обеих копиях; таблица страниц с русскими файлами.
- `robots.txt` и `sitemap.xml` с обеими версиями (пункт из бэклога заодно закроем).

### Порядок этапа 2

1. Ульяна выбирает шрифты.
2. Русская главная + переключатель. → коммит
3. Русские кейсы по одному. → коммит на каждый
4. OG-картинки, `sitemap.xml`, `CLAUDE.md`. → коммит
