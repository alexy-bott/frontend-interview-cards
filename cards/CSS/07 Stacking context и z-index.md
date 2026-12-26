# Stacking context и z-index

<!-- CARD-NAV-TOP:START -->
[← 06 Позиционирование элементов в CSS](<./06 Позиционирование элементов в CSS.md>) · [↑ CSS](<./README.md>) · [⌂ Все разделы](<../../README.md>) · [08 Адаптивный дизайн media и container queries →](<./08 Адаптивный дизайн media и container queries.md>)
<!-- CARD-NAV-TOP:END -->

## Вопрос

<br>

 💬 **Почему `z-index` иногда не работает? Что такое stacking context?**

<h2></h2>

<br>
<dl>
<dd>

Stacking context, или контекст наложения, — локальная система слоёв.

Элементы внутри неё рисуются в определённом порядке, после чего весь stacking context участвует во внешнем наложении как единое целое.

Поэтому потомок с:

```css
z-index: 9999;
```

не может оказаться выше соседнего stacking context, если родительский context этого потомка расположен ниже.

Упрощённый пример:

```html
<div class="first">
  <div class="menu">Menu</div>
</div>

<div class="second">Modal</div>
```

```css
.first {
  position: relative;
  z-index: 1;
}

.menu {
  position: absolute;
  z-index: 9999;
}

.second {
  position: relative;
  z-index: 2;
}
```

`.menu` остаётся внутри stacking context `.first`.

Во внешнем контексте сравниваются `.first` с `z-index: 1` и `.second` с `z-index: 2`. Поэтому `.second` окажется выше всей группы `.first`, включая `.menu`.

Значение `z-index` не является глобальной координатой слоя для всего документа. Оно сравнивается с другими элементами внутри соответствующего stacking context.

Новый stacking context создают, в частности:

- корневой элемент документа;
- `position: relative` или `absolute` с `z-index`, отличным от `auto`;
- `position: fixed` или `sticky`;
- flex- или grid-элемент с `z-index`, отличным от `auto`;
- `opacity` меньше `1`;
- `transform`, `translate`, `rotate` или `scale`, отличные от `none`;
- `filter` или `backdrop-filter`, отличные от `none`;
- `perspective`;
- `mix-blend-mode`, отличное от `normal`;
- `clip-path`;
- mask-свойства;
- `isolation: isolate`;
- некоторые значения `contain`;
- `will-change`, указывающий свойство, которое само создало бы контекст;
- элемент, помещённый в top layer.

Свойство создаёт context только при подходящем значении. Например:

```css
transform: none;
opacity: 1;
filter: none;
```

сами по себе новый stacking context не создают.

Само по себе `container-type: size` или `container-type: inline-size` по актуальной спецификации не создаёт stacking context. В старых реализациях поведение может отличаться.

Важно различать три механизма:

1. **Stacking context** определяет порядок наложения.
2. **Clipping** определяет, какую часть потомка разрешено рисовать.
3. **Containing block** определяет область отсчёта для размеров и координат позиционированного элемента.

Одно свойство может влиять сразу на несколько механизмов. Например, `transform` создаёт stacking context и containing block для некоторых позиционированных потомков.

`overflow: hidden`, `auto`, `scroll` или `clip` может обрезать часть содержимого. Например, если контейнер с `overflow: hidden` также задаёт содержащий блок подсказки:

```css
.container {
  position: relative;
  width: 100px;
  height: 40px;
  overflow: hidden;
}

.tooltip {
  position: absolute;
  top: 0;
  left: 80px;
  width: 40px;
  height: 20px;
  z-index: 9999;
}
```

У вложенной `.tooltip` видны только первые `20px` ширины. Увеличение `z-index` не вернёт оставшиеся `20px`. Если перенести `position: relative` с `.container` на внешнюю обёртку и не менять DOM, содержащим блоком станет обёртка. Тогда `overflow: hidden` на `.container` не обрежет подсказку.

Часто проблема выглядит так: выпадающее меню имеет большой `z-index`, но остаётся под модальным окном.

Причина может быть в родителе меню:

```css
.wrapper {
  transform: translateZ(0);
}
```

`transform` создал локальный stacking context. Меню не может выйти из него только за счёт собственного `z-index`.

Возможные решения:

- убрать ненужное свойство, создающее context;
- изменить `z-index` родительских stacking contexts;
- изменить структуру DOM;
- рендерить всплывающий слой через Portal в подходящий overlay-контейнер.

Portal помогает только тогда, когда целевой DOM-контейнер действительно находится вне проблемного stacking context или clipping ancestor.

Если Portal рендерит элемент внутрь того же обрезающего контейнера, проблема останется.

Некоторые браузерные элементы могут попасть в top layer — специальный слой над обычной иерархией stacking contexts.

Например:

- `<dialog>`, открытый через `showModal()`;
- элемент с `popover`, открытый через `showPopover()`;
- связанные с ними `::backdrop`.

Обычный элемент документа не может перекрыть top layer увеличением `z-index`.

При диагностике сначала определяют тип проблемы:

- элемент рисуется под другим слоем;
- элемент обрезается;
- элемент позиционируется относительно неожиданного containing block.

Затем проверяют цепочку родителей:

- `position`;
- `z-index`;
- `opacity`;
- `transform`;
- `filter`;
- `overflow`;
- `contain`;
- `isolation`;
- Portal-контейнер.

Шкала вроде `dropdown: 100`, `modal: 300`, `toast: 400` полезна только внутри контролируемой архитектуры stacking contexts. Если компоненты находятся в разных вложенных контекстах, простое сравнение чисел между ними ничего не гарантирует.

</dd>
</dl>
<br>


## Дополнительные вопросы

<details>
<summary><strong>Почему <code>z-index</code> на обычном static элементе не работает?</strong></summary>

<dl>
<dd>
<h2></h2>

Для обычного элемента с:

```css
position: static;
```

`z-index` обычно не меняет порядок наложения.

Для позиционированного элемента используют:

```css
.element {
  position: relative;
  z-index: 1;
}
```

Исключение — flex- и grid-элементы. Они могут использовать `z-index`, даже если их собственный `position` остаётся `static`:

```css
.container {
  display: flex;
}

.item {
  z-index: 1;
}
```

Поэтому при диагностике проверяют:

1. Является ли элемент позиционированным.
2. Является ли он непосредственным flex- или grid-элементом.
3. В каком stacking context он находится.
4. С каким элементом фактически сравнивается его `z-index`.

<h2></h2>
</dd>
</dl>

</details>

<details>
<summary><strong>Как браузер сравнивает элементы внутри одного stacking context?</strong></summary>

<dl>
<dd>
<h2></h2>

Внутри stacking context используется определённый порядок рисования.

Упрощённо группы располагаются так:

1. Фон и граница самого элемента, создавшего контекст.
2. Дочерние контексты наложения с отрицательным уровнем `z-index` (от меньшего к большему).
3. Обычное непозиционированное содержимое потока, включая блоки и текст.
4. Позиционированные элементы с `z-index: auto` и дочерние контексты наложения с нулевым уровнем. Сюда могут попасть и непозиционированные элементы, например с `opacity` меньше `1` или `transform`, отличным от `none`.
5. Дочерние контексты наложения с положительным уровнем `z-index` (от меньшего к большему).

Flex- и grid-элементы с заданным `z-index`, отличным от `auto`, попадают в соответствующую группу даже при `position: static`. При равных уровнях дополнительно учитывается порядок рисования; у Flexbox и Grid на него может влиять `order`.

Например:

```css
.behind {
  position: absolute;
  z-index: -1;
}

.front {
  position: absolute;
  z-index: 1;
}
```

`.behind` относится к отрицательной группе, а `.front` — к положительной.

Числа сравниваются только между элементами сопоставимого уровня внутри одного context.

```css
z-index: 100;
```

не позволяет перепрыгнуть через границу родительского stacking context.

<h2></h2>
</dd>
</dl>

</details>

<details>
<summary><strong>Как <code>transform</code> влияет на всплывающий слой?</strong></summary>

<dl>
<dd>
<h2></h2>

Значение `transform`, отличное от `none`, создаёт новый stacking context:

```css
.wrapper {
  transform: translateZ(0);
}
```

Всплывающий слой внутри `.wrapper` остаётся в локальном контексте:

```css
.dropdown {
  position: absolute;
  z-index: 9999;
}
```

Если весь `.wrapper` расположен ниже соседнего контекста наложения модального окна, выпадающее меню тоже останется ниже.

`transform` также создаёт containing block для абсолютных и fixed-потомков. Поэтому `position: fixed` внутри трансформированного предка может начать позиционироваться относительно этого предка, а не viewport.

Не следует добавлять `transform: translateZ(0)` только как универсальную «оптимизацию». Он способен изменить:

- наложение;
- позиционирование;
- поведение `fixed`;
- расход compositor-ресурсов.

<h2></h2>
</dd>
</dl>

</details>

<details>
<summary><strong>Чем clipping отличается от stacking context?</strong></summary>

<dl>
<dd>
<h2></h2>

Контекст наложения определяет, какой элемент рисуется поверх другого. Обрезка определяет, какая часть элемента вообще видна.

В примере с подсказкой из основного ответа `z-index` может поднять её над соседями, но не вернёт обрезанные `20px`. Бывает и наоборот: элемент виден целиком по своим границам, но его перекрывает элемент из соседнего контекста.

Практическая проверка: временно отключите свойство, которое подозреваете в обрезке (`overflow` или `clip-path`). Если скрытая часть появилась, изменение `z-index` эту причину не устранит.

<h2></h2>
</dd>
</dl>

</details>

<details>
<summary><strong>Почему выпадающее меню обрезается, хотя <code>z-index</code> большой?</strong></summary>

<dl>
<dd>
<h2></h2>

Чаще всего один из предков создаёт область обрезки:

```css
.parent {
  overflow: hidden;
}
```

или:

```css
.parent {
  overflow: auto;
}
```

`z-index` не отменяет обрезку. Для абсолютно позиционированного меню сначала найдите его содержащий блок. Если контейнер с `overflow` находится между меню и этим блоком, `overflow` этого контейнера меню не обрежет. Затем проверьте сам содержащий блок и предков над ним на `overflow`. Для других причин обрезки проверьте всех предков меню на `clip-path`, маски и `contain: paint`.

Возможные решения:

- изменить `overflow`, если обрезка не нужна;
- изменить layout;
- вынести scroll container на другой уровень;
- рендерить меню через Portal вне clipping ancestor.

При использовании Portal всё равно нужно обновлять позицию меню при scroll, resize и изменении размеров anchor-элемента.

<h2></h2>
</dd>
</dl>

</details>

<details>
<summary><strong>Как React Portal помогает с z-index?</strong></summary>

<dl>
<dd>
<h2></h2>

Portal позволяет отрисовать DOM-узел компонента в другом DOM-контейнере:

```jsx
createPortal(content, overlayRoot);
```

Например, dropdown может логически находиться внутри карточки, но физически рендериться рядом с корнем приложения.

Если `overlayRoot` расположен вне проблемного stacking context и clipping ancestor, всплывающий слой перестаёт быть ограничен ими.

Компонент при этом остаётся частью прежнего React-дерева:

- получает тот же React Context;
- сохраняет связь с parent-компонентами;
- React-события распространяются по React-иерархии.

Portal не решает всё автоматически. По-прежнему нужны:

- расчёт координат относительно anchor;
- обновление позиции при scroll и resize;
- управление focus;
- закрытие по Escape;
- обработка клика вне элемента;
- контроль порядка нескольких overlay;
- подходящий `z-index` Portal-контейнера.

Если Portal target сам находится внутри проблемного stacking context, выйти из него не получится.

<h2></h2>
</dd>
</dl>

</details>

<details>
<summary><strong>Зачем нужно <code>isolation: isolate</code>?</strong></summary>

<dl>
<dd>
<h2></h2>

`isolation: isolate` явно создаёт новый stacking context:

```css
.component {
  isolation: isolate;
}
```

При этом не требуется задавать декоративный `transform`, уменьшать `opacity` или использовать позиционирование с `z-index`.

Это полезно, когда внутренние слои компонента должны сравниваться только между собой:

```css
.card {
  position: relative;
  isolation: isolate;
}

.card__background {
  position: absolute;
  inset: 0;
  background: #eef2ff;
  z-index: -1;
}

.card__content {
  position: relative;
  z-index: 1;
}
```

`isolation: isolate` задаёт порядок слоёв внутри карточки. `position: relative` отдельно делает карточку содержащим блоком для `.card__background`.

Однако `isolation: isolate` не выводит компонент выше соседних contexts. Внешнее положение всей группы всё равно определяется наложением её родителя.

Свойство также не отменяет обрезку из-за `overflow`, `clip-path` или других свойств.

<h2></h2>
</dd>
</dl>

</details>

<details>
<summary><strong>Можно ли перекрыть открытый <code>&lt;dialog&gt;</code> очень большим <code>z-index</code>?</strong></summary>

<dl>
<dd>
<h2></h2>

Если `<dialog>` открыт через:

```js
dialog.showModal();
```

браузер помещает его в top layer. Если тот же `<dialog>` открыть через `show()`, он останется немодальным и этот вызов не поместит его в top layer.

Обычный элемент документа не сможет оказаться выше него только за счёт:

```css
z-index: 2147483647;
```

Значение `z-index` обычного документа сравнивается внутри обычной иерархии stacking contexts, а top layer находится над ней.

Если несколько элементов top layer перекрываются, выше рисуется тот, который стоит позже в порядке этого слоя.

Похожее поведение используется для открытых popover-элементов.

Если приложение должно показывать один overlay поверх другого, лучше управлять порядком открытия и закрытия top-layer элементов, а не пытаться соревноваться с ними обычным `z-index`.

<h2></h2>
</dd>
</dl>

</details>

## Где это встречается во frontend

| Проблема | Что проверить |
| --- | --- |
| Модальное окно под верхней панелью | Родительские stacking contexts |
| Tooltip обрезан | `overflow`, `clip-path`, mask или `contain: paint` у предков |
| Выпадающее меню под блоком с `transform` | `transform` создал локальный context |
| `z-index: 9999` не помог | Родительский context расположен ниже |
| Библиотека всплывающих слоёв | Portal target, clipping ancestors и шкала `z-index` |
| Несколько всплывающих слоёв | Общий overlay root и централизованный порядок |
| Модальный `<dialog>` перекрывает приложение | `showModal()` поместил его в top layer |
| Отрицательный `z-index` исчез за фоном | Порядок рисования внутри родительского context |

## Связанные темы

- [06 Позиционирование элементов в CSS](<./06 Позиционирование элементов в CSS.md>)
- [02 Box model и типы отображения](<./02 Box model и типы отображения.md>)
- [10 Анимации и transitions в CSS](<./10 Анимации и transitions в CSS.md>)
- [13 Portal](<../React/13 Portal.md>)

## Источники

- [MDN: Stacking context](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_positioned_layout/Stacking_context)
- [MDN: z-index](https://developer.mozilla.org/en-US/docs/Web/CSS/z-index)
- [MDN: overflow](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow)
- [W3C: CSS Positioned Layout Level 4 - top layer](https://www.w3.org/TR/css-position-4/#top-layer)

---

<!-- CARD-NAV-BOTTOM:START -->
[← 06 Позиционирование элементов в CSS](<./06 Позиционирование элементов в CSS.md>) · [↑ CSS](<./README.md>) · [⌂ Все разделы](<../../README.md>) · [08 Адаптивный дизайн media и container queries →](<./08 Адаптивный дизайн media и container queries.md>)
<!-- CARD-NAV-BOTTOM:END -->
