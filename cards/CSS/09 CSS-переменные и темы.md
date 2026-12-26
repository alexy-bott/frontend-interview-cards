# CSS-переменные и темы

<!-- CARD-NAV-TOP:START -->
[← 08 Адаптивный дизайн media и container queries](<./08 Адаптивный дизайн media и container queries.md>) · [↑ CSS](<./README.md>) · [⌂ Все разделы](<../../README.md>) · [10 Анимации и transitions в CSS →](<./10 Анимации и transitions в CSS.md>)
<!-- CARD-NAV-TOP:END -->

## Вопрос

<br>

 💬 **Что такое CSS custom properties? Чем они отличаются от SCSS-переменных и как используются для темизации?**

<h2></h2>

<br>
<dl>
<dd>

CSS custom properties, или пользовательские CSS-свойства, — свойства с именами, начинающимися с `--`:

```css
:root {
  --color-primary: #246bfe;
}
```

Их часто называют CSS variables. Они остаются в итоговом CSS, участвуют в каскаде и могут изменяться во время работы страницы.

Значение используется через функцию `var()`:

```css
.button {
  background: var(--color-primary);
}
```

Имена custom properties чувствительны к регистру:

```css
--color-primary
--Color-Primary
```

являются разными свойствами.

Незарегистрированные custom properties по умолчанию наследуются. Если значение задано на контейнере, его потомки могут использовать это значение:

```css
.card {
  --card-accent: royalblue;
}

.card__title {
  color: var(--card-accent);
}
```

Custom property можно переопределить:

- на `:root`;
- для определённой темы;
- внутри media query;
- на корне компонента;
- в конкретном DOM-поддереве;
- через атрибут `style`.

Браузер применяет обычный каскад и вычисляет подходящее значение отдельно для каждого элемента.

SCSS-переменные существуют только во время компиляции Sass:

```scss
$color-primary: #246bfe;

.button {
  background: $color-primary;
}
```

После сборки `$color-primary` исчезает, а в итоговом CSS остаётся готовое значение:

```css
.button {
  background: #246bfe;
}
```

Одна SCSS-переменная сама по себе не может измениться в уже открытой странице.

CSS custom property остаётся в браузере:

```css
.button {
  background: var(--color-primary);
}
```

Поэтому её значение можно изменить без пересборки приложения:

```js
document.documentElement.style.setProperty(
  "--color-primary",
  "#8b5cf6",
);
```

Для темы обычно переопределяют набор переменных через атрибут:

```css
:root {
  --color-bg: white;
  --color-text: black;
}

[data-theme="dark"] {
  --color-bg: #111;
  --color-text: white;
}

.page {
  background: var(--color-bg);
  color: var(--color-text);
}
```

При смене `data-theme` браузер заново применяет каскад:

```js
document.documentElement.dataset.theme = "dark";
```

Компонентам не нужно получать отдельный класс тёмной темы. Они продолжают использовать семантические переменные:

```css
.card {
  background: var(--color-bg);
  color: var(--color-text);
}
```

Design tokens, или дизайн-токены, — именованные значения дизайн-системы:

- цвета;
- типографика;
- размеры;
- отступы;
- радиусы;
- тени;
- уровни `z-index`;
- длительности анимаций.

Токены удобно разделять по уровню назначения.

Primitive token описывает конкретное значение:

```css
--blue-500: #246bfe;
--gray-900: #111827;
--white: #fff;
```

Semantic token описывает назначение:

```css
--color-action-primary: var(--blue-500);
--color-text-primary: var(--gray-900);
--color-on-action: var(--white);
```

Component token описывает конкретную часть компонента:

```css
--button-bg: var(--color-action-primary);
--button-text: var(--color-on-action);
```

Компоненты лучше связывать с semantic или component tokens, а не напрямую с палитрой:

```css
.button {
  background: var(--button-bg);
  color: var(--button-text);
}
```

Тогда другая тема или бренд могут централизованно изменить смысловые значения без редактирования каждого компонента, если зависимые токены вычисляются в той же области. Браузер подставляет `var()` на элементе, где объявлен токен, до наследования. Если вложенная тема переопределяет базовый токен, зависимый токен, унаследованный уже как готовое значение, не изменится автоматически. В таком случае его тоже нужно объявить в области темы или на компоненте.

Функция `var()` может содержать fallback:

```css
.button {
  background: var(--button-bg, blue);
}
```

`var()` использует запасное значение, если вычисленное значение `--button-bg` — `guaranteed-invalid`. Для незарегистрированной переменной это происходит, например, если значение нигде не задано и не унаследовано или если на этом элементе образовался цикл.

Fallback также может быть вложенным:

```css
.button {
  background:
    var(--button-bg, var(--color-action-primary, blue));
}
```

Но fallback не проверяет, подходит ли существующее значение конкретному CSS-свойству.

```css
.element {
  --value: 20px;
  color: var(--value, red);
}
```

`--value` существует, поэтому `red` не выбирается. После подстановки `color: 20px` становится невалидным на этапе вычисления.

В таком случае свойство ведёт себя как `unset`: наследуемое свойство получает значение родителя, а ненаследуемое — своё initial value.

Без регистрации custom property может содержать почти любую допустимую последовательность CSS-токенов:

```css
:root {
  --shadow: 0 4px 12px rgb(0 0 0 / 20%);
  --transition: color 150ms, background 150ms;
}
```

Браузер проверяет пригодность значения, когда оно подставляется в конкретное свойство.

Custom property можно зарегистрировать через `@property`:

```css
@property --progress {
  syntax: "<number>";
  inherits: false;
  initial-value: 0;
}
```

Регистрация задаёт:

- допустимый синтаксис;
- начальное значение;
- необходимость наследования.

Зарегистрированное числовое или цветовое свойство браузер может корректно интерполировать в анимации:

```css
@property --angle {
  syntax: "<angle>";
  inherits: false;
  initial-value: 0deg;
}

.loader {
  transform: rotate(var(--angle));
  transition: --angle 300ms;
}
```

`@property` не требуется для каждой переменной. Оно полезно, когда нужны типизация значения, контролируемое наследование или плавная анимация.

CSS custom properties не заменяют compile-time возможности Sass:

- карты;
- циклы;
- mixins;
- функции;
- генерацию классов;
- объединение файлов.

Эти уровни можно сочетать: Sass генерирует набор CSS custom properties, а браузер использует их для runtime-темизации.

В SSR-приложении тему желательно определить до первой видимой отрисовки.

Сервер может прочитать тему из cookie и сразу вывести:

```html
<html data-theme="dark">
```

Если выбор хранится только в `localStorage`, короткий ранний скрипт в `<head>` может установить атрибут до отображения интерфейса.

Если сначала отрисовать светлую тему, а после запуска React переключить её на тёмную, пользователь увидит вспышку неправильных цветов.

Если тема также влияет на React-разметку или начальное состояние компонентов, сервер и клиент должны использовать согласованный источник, иначе возможно несовпадение при hydration.

</dd>
</dl>
<br>


## Дополнительные вопросы

<details>
<summary><strong>Почему вложенная тема меняет базовый токен, но не цвет кнопки?</strong></summary>

<dl>
<dd>
<h2></h2>

Кнопка внутри `.theme` останется синей:

```html
<div class="theme"><button class="button">Сохранить</button></div>
```

```css
:root { --accent: royalblue; --button-bg: var(--accent); }
.theme { --accent: tomato; }
.button { background-color: var(--button-bg); }
```

Браузер подставляет `var(--accent)` при вычислении `--button-bg` на `:root`. Вложенная тема наследует уже вычисленное значение `royalblue`, поэтому её `--accent: tomato` не меняет фон кнопки. Чтобы тема поменяла и фон, объявите `--button-bg: var(--accent)` внутри `.theme` или на самой кнопке.

<h2></h2>
</dd>
</dl>

</details>

<details>
<summary><strong>Наследуются ли CSS variables?</strong></summary>

<dl>
<dd>
<h2></h2>

Незарегистрированные custom properties наследуются по умолчанию:

```css
.card {
  --card-accent: royalblue;
}

.card__title {
  color: var(--card-accent);
}
```

`.card__title` получает значение от `.card`, если на нём или более близком предке нет собственного объявления `--card-accent`.

Наследуется сама custom property, а не каждое свойство, в котором она используется.

Например, `border` обычно не наследуется, но значение для него можно получить через унаследованную переменную:

```css
.card__item {
  border-color: var(--card-accent);
}
```

Через `@property` наследование можно отключить:

```css
@property --progress {
  syntax: "<number>";
  inherits: false;
  initial-value: 0;
}
```

В этом случае потомок без собственного значения получит `initial-value`, а не значение предка.

<h2></h2>
</dd>
</dl>

</details>

<details>
<summary><strong>Как работает fallback в <code>var(--x, red)</code>?</strong></summary>

<dl>
<dd>
<h2></h2>

Запасное значение используется, когда вычисленное значение переменной — `guaranteed-invalid`. Например, пусть `--text-color` не зарегистрирована, не задана и не унаследована:

```css
.element {
  color: var(--text-color, red);
}
```

Тогда цвет будет красным. Если же зарегистрировать `--text-color` как `<color>` с `inherits: false` и `initial-value: blue`, то без явного объявления браузер подставит `blue`, а не `red`.

Fallback может содержать другие переменные:

```css
.element {
  color:
    var(--component-text, var(--color-text, black));
}
```

Но fallback не валидирует существующее значение относительно целевого свойства:

```css
.element {
  --text-color: 20px;
  color: var(--text-color, red);
}
```

Поскольку `--text-color` существует, `red` не используется.

После подстановки получается невалидное:

```css
color: 20px;
```

В результате всё объявление становится невалидным на этапе вычисления, а `color` получает унаследованное или начальное значение по правилам свойства.

<h2></h2>
</dd>
</dl>

</details>

<details>
<summary><strong>Что даёт регистрация через <code>@property</code>?</strong></summary>

<dl>
<dd>
<h2></h2>

Без регистрации custom property обычно принимает почти любую последовательность CSS-токенов:

```css
.element {
  --progress: hello;
}
```

Через `@property` можно описать допустимый тип:

```css
@property --progress {
  syntax: "<number>";
  inherits: false;
  initial-value: 0;
}
```

После регистрации браузер знает:

- какие значения допустимы;
- какое значение использовать по умолчанию;
- должно ли свойство наследоваться;
- как интерполировать его при анимации.

Например, можно зарегистрировать цвет:

```css
@property --accent {
  syntax: "<color>";
  inherits: true;
  initial-value: royalblue;
}
```

или угол:

```css
@property --angle {
  syntax: "<angle>";
  inherits: false;
  initial-value: 0deg;
}
```

Незарегистрированные custom properties в анимациях обычно изменяются дискретно. Зарегистрированные числовые, цветовые и другие поддерживаемые типы могут плавно интерполироваться.

<h2></h2>
</dd>
</dl>

</details>

<details>
<summary><strong>Как изменить custom property из JavaScript?</strong></summary>

<dl>
<dd>
<h2></h2>

Через метод `style.setProperty`:

```js
document.documentElement.style.setProperty(
  "--color-accent",
  "#8b5cf6",
);
```

Удалить inline-значение можно через:

```js
document.documentElement.style.removeProperty(
  "--color-accent",
);
```

Для тем обычно удобнее менять один атрибут:

```js
document.documentElement.dataset.theme = "dark";
```

а значения хранить в CSS:

```css
[data-theme="dark"] {
  --color-bg: #111;
  --color-text: white;
}
```

Так JavaScript управляет только состоянием темы, а конкретные цвета остаются частью дизайн-системы.

Локальное значение можно задать отдельному компоненту:

```js
card.style.setProperty("--card-accent", color);
```

Изменять большое количество отдельных CSS-свойств из JavaScript обычно хуже, чем переключить класс или атрибут и позволить каскаду применить готовый набор токенов.

<h2></h2>
</dd>
</dl>

</details>

<details>
<summary><strong>Где нельзя использовать <code>var()</code>?</strong></summary>

<dl>
<dd>
<h2></h2>

`var()` используется внутри значения CSS-свойства:

```css
.element {
  color: var(--color-text);
}
```

Его нельзя использовать вместо имени свойства:

```css
.element {
  var(--property-name): red;
}
```

Нельзя подставить переменную в селектор:

```css
var(--selector) {
  color: red;
}
```

В условии медиазапроса `var()` не работает: у `@media` нет элемента, для которого можно вычислить эту переменную.

```css
@media (min-width: var(--breakpoint)) {
}
```

С запросом к контейнеру иначе: у него есть конкретный контейнер-предок. Запрос `@container style(--theme: dark)` проверяет вычисленное значение свойства контейнера. CSS Conditional Rules Level 5 также описывает `@container (inline-size > var(--breakpoint))`: порог берётся с контейнера, а не со стилизуемого потомка. Поддержку именно `var()` в размерном запросе нужно проверять отдельно от поддержки обычных размерных запросов.

Sass-переменные могут генерировать такие части CSS во время сборки:

```scss
$breakpoint: 48rem;

@media (min-width: $breakpoint) {
}
```

Это один из случаев, где compile-time переменная и runtime custom property решают разные задачи.

<h2></h2>
</dd>
</dl>

</details>

<details>
<summary><strong>Что происходит при циклической зависимости переменных?</strong></summary>

<dl>
<dd>
<h2></h2>

Custom properties могут ссылаться друг на друга:

```css
.element {
  --first: var(--second);
  --second: var(--first);
}
```

Здесь образуется цикл. Эти незарегистрированные переменные получают `guaranteed-invalid`.

При использовании можно применить fallback:

```css
.element {
  color: var(--first, red);
}
```

Поскольку `--first` не может быть вычислена из-за цикла, будет использован `red`.

Цикл может быть длиннее двух значений:

```css
--a: var(--b);
--b: var(--c);
--c: var(--a);
```

Поэтому цепочки токенов лучше оставлять направленными:

```text
primitive → semantic → component
```

Значения передаются от примитивных токенов к семантическим, затем к компонентным. Ссылки `var()` при этом направлены от зависимого токена к его источнику: компонентный ссылается на семантический. Цикл возникнет, если семантический токен в ответ будет ссылаться на зависимый от него компонентный токен.

<h2></h2>
</dd>
</dl>

</details>

<details>
<summary><strong>Почему токены лучше сырых цветов в компонентах?</strong></summary>

<dl>
<dd>
<h2></h2>

Два цвета могут совпадать сейчас, но выполнять разные задачи. Например, фон кнопки и цвет ссылки используют один оттенок:

```css
:root {
  --blue-500: #246bfe;
  --color-button-bg: var(--blue-500);
  --color-link: var(--blue-500);
}

.button { background: var(--color-button-bg); }
.link { color: var(--color-link); }
```

Если в новой теме ссылки должны стать фиолетовыми, достаточно переопределить `--color-link`. Кнопки сохранят прежний цвет. Если оба компонента использовали бы один токен палитры напрямую, пришлось бы менять правила компонентов или перекрашивать их вместе.

<h2></h2>
</dd>
</dl>

</details>

<details>
<summary><strong>Как учитывать системную тему?</strong></summary>

<dl>
<dd>
<h2></h2>

Системную настройку можно определить через `prefers-color-scheme`:

```css
:root {
  --color-bg: white;
  --color-text: black;
  color-scheme: light;
}

@media (prefers-color-scheme: dark) {
  :root:not([data-theme]) {
    --color-bg: #111;
    --color-text: white;
    color-scheme: dark;
  }
}
```

Явный пользовательский выбор можно хранить в `data-theme`:

```css
:root[data-theme="light"] {
  --color-bg: white;
  --color-text: black;
  color-scheme: light;
}

:root[data-theme="dark"] {
  --color-bg: #111;
  --color-text: white;
  color-scheme: dark;
}
```

Условие `:not([data-theme])` позволяет использовать системную тему только тогда, когда пользователь ещё не выбрал собственную.

Свойство `color-scheme` сообщает браузеру, какую цветовую схему поддерживает страница. Это помогает согласовать встроенные элементы управления, полосы прокрутки и другие элементы интерфейса браузера с темой приложения.

<h2></h2>
</dd>
</dl>

</details>

<details>
<summary><strong>Как избежать вспышки неправильной темы при SSR?</strong></summary>

<dl>
<dd>
<h2></h2>

Если сервер не знает тему пользователя (например, нет cookie), можно отдать одну и ту же HTML-разметку и выбрать цвета через CSS:

```css
:root { --color-bg: white; }

@media (prefers-color-scheme: dark) {
  :root:not([data-theme]) { --color-bg: #111; }
}
```

Для системной темы не требуется ждать запуска React или читать `localStorage`: браузер применяет условие при расчёте стилей. Если же пользователь сделал явный выбор и он хранится только локально, нужен ранний скрипт из основного ответа. Даже изменение одного атрибута `data-theme` до hydration может вызвать предупреждение, если React гидратирует этот элемент и ожидает другое значение. Необходимо согласовать серверное и первое клиентское состояние.

<h2></h2>
</dd>
</dl>

</details>

## Где это встречается во frontend

| Сценарий | CSS variables |
| --- | --- |
| Тёмная тема | `[data-theme="dark"] { --color-bg: ... }` |
| Дизайн-система | Semantic и component tokens поверх primitive tokens |
| Варианты компонента | Локальные переменные на корне компонента |
| Настройка во время выполнения | `style.setProperty()` или атрибут `style` |
| Интеграция со SCSS | Генерация custom properties из Sass maps |
| Типизированная анимация | Регистрация через `@property` |
| Системная цветовая схема | `prefers-color-scheme` + `color-scheme` |
| SSR-темизация | Cookie или ранний скрипт до первой отрисовки |

## Связанные темы

- [11 Возможности SCSS](<./11 Возможности SCSS.md>)
- [01 Каскад наследование и специфичность CSS](<./01 Каскад наследование и специфичность CSS.md>)
- [13 CSS Modules и BEM](<./13 CSS Modules и BEM.md>)
- [09 Design system и общий UI](<../Architecture/09 Design system и общий UI.md>)

## Источники

- [MDN: CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascading_variables/Using_CSS_custom_properties)
- [MDN: var](https://developer.mozilla.org/en-US/docs/Web/CSS/var)
- [W3C: CSS Properties and Values API](https://www.w3.org/TR/css-properties-values-api-1/)
- [Sass: Variables](https://sass-lang.com/documentation/variables/)
- [CSSWG: CSS Conditional Rules Level 5 — size and style container features](https://drafts.csswg.org/css-conditional-5/#container-features)

---

<!-- CARD-NAV-BOTTOM:START -->
[← 08 Адаптивный дизайн media и container queries](<./08 Адаптивный дизайн media и container queries.md>) · [↑ CSS](<./README.md>) · [⌂ Все разделы](<../../README.md>) · [10 Анимации и transitions в CSS →](<./10 Анимации и transitions в CSS.md>)
<!-- CARD-NAV-BOTTOM:END -->
