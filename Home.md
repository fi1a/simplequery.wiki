## SimpleQuery API

Библиотека представляет собой серверную, цепочную, управляемую селекторами CSS3 объектную модель документа (DOM) похожая на библиотеку jQuery. Значительно упрощает такие вещи, как обход и манипуляции с HTML-документами.

Здесь вы найдете описание методов библиотеки SimpleQuery.

### Селекторы

| Селектор | Описание
------ | ------
| [All Selector (“*”)](All-Selector) | Выбрать все элементы.
| [Attribute Contains Prefix Selector [name\|=”value”]](Attribute-Contains-Prefix-Selector) | Выбирает элементы, которые имеют указанный атрибут со значением, равным заданной строке или начинающимся с этой строки.
| [Attribute Contains Selector [name*=”value”]](Attribute-Contains-Selector) | Выбирает элементы, которые имеют указанный атрибут со значением, содержащим данную подстроку.
| [Attribute Contains Word Selector [name~=”value”]](Attribute-Contains-Word-Selector) | Выбирает элементы, которые имеют указанный атрибут со значением, содержащим заданное слово, разделенное пробелами.
| [Attribute Ends With Selector [name$=”value”]](Attribute-Ends-With-Selector) | Выбирает элементы, которые имеют указанный атрибут со значением, оканчивающимся точно на заданную строку. При сравнении учитывается регистр.
| [Attribute Equals Selector [name=”value”]](Attribute-Equals-Selector) | Выбирает элементы, которые имеют указанный атрибут, точно равный определенному значению.
| [Attribute Not Equal Selector [name!=”value”]](Attribute-Not-Equal-Selector) | Выбирает элементы, которые либо не имеют указанного атрибута, либо имеют указанный атрибут, но не имеют определенного значения.
| [Attribute Starts With Selector [name^=”value”]](Attribute-Starts-With-Selector) | Выбирает элементы, которые имеют указанный атрибут со значением, начинающимся точно с заданной строки.
| [:button Selector](button-Selector) | Выбирает все элементы button и элементы типа button.
| [:checkbox Selector](checkbox-Selector) | Выбирает все элементы типа checkbox.
| [:checked Selector](checked-Selector) | Все отмеченные или выбранные элементы.
| [Child Selector (“parent > child”)](Child-Selector) | Выбирает все "прямые" дочерние элементы.
| [Class Selector (“.class”)](Class-Selector) | Выбирает все элементы с указанным классом.
| [:contains() Selector](contains-Selector) | Выбрать все элементы содержащие текст.
| [Descendant Selector (“ancestor descendant”)](Descendant-Selector) | Выбирает все элементы, которые являются потомками.
| [:disabled Selector](disabled-Selector) | Выбирает все "не активные" элементы.
| [Element Selector (“element”)](Element-Selector) | Выбирает все элементы с заданным именем тега.
| [:empty Selector](empty-Selector) | Выбирает все элементы, у которых нет дочерних элементов (включая текстовые узлы).
| [:enabled Selector](enabled-Selector) | Выбирает все "активные" элементы.
| [:eq() Selector](eq-Selector) | Выбрать элемент с указанным индексом.
| [:even Selector](even-Selector) | Выбирает четные элементы.
| [:file Selector](file-Selector) | Выбрать все элементы типа файл.
| [:first-child Selector](firstChild-Selector) | Выбирает все элементы, которые являются первыми дочерними элементами родителя.
| [:first Selector](first-Selector) | Выбирает первый совпавший элемент.
| [:gt() Selector](gt-Selector) | Выбрать все элементы с превышающим индексом.
| [Has Attribute Selector [name]](Has-Attribute-Selector) | Выбирает элементы с указанным атрибутом и любым значением.
| [:hidden Selector](hidden-Selector) | Выбирает все элементы с типом hidden. Не выбирает элементы со style="display: none;" и т.д.
| [ID Selector (“#id”)](ID-Selector) | Выбирает один элемент с заданным атрибутом id.
| [:input Selector](input-Selector) | Выбирает все input, textarea, select и button элементы.
| [:last-child Selector](lastСhild-Selector) | Выбирает все элементы, которые являются последними дочерними элементами родителя.
| [:last Selector](last-Selector) | Выбирает последний совпавший элемент.
| [:lt() Selector](lt-Selector) | Выбрать все элементы индексом меньшим заданного.
| [Multiple Attribute Selector [name=”value”][name2=”value2″]](Multiple-Attribute-Selector) | Выбирает элементы с указанными атрибутами.
| [Multiple Selector (“selector1, selector2, selectorN”)](Multiple-Selector) | Выбирает результаты всех указанных селекторов.
| [Next Adjacent Selector (“prev + next”)](Next-Adjacent-Selector) | Выбирает все следующие элементы, соответствующие «next», которым непосредственно предшествует элемент «prev».
| [Next Siblings Selector (“prev ~ siblings”)](Next-Siblings-Selector) | Выбирает все одноуровневые элементы, которые следуют после элемента «prev», имеют одного и того же родителя и соответствуют фильтрующему селектору.
| [:odd Selector](odd-Selector) | Выбирает нечетные элементы.
| [:parent Selector](parent-Selector) | Выбирает элемент имеющий дочерние элементы.
| [:password Selector](password-Selector) | Выбрать все элементы типа password.
| [:radio Selector](radio-Selector) | Выбрать все элементы типа radio.
| [:reset Selector](reset-Selector) | Выбрать все элементы типа reset.
| [:selected Selector](selected-Selector) | Вернуть все выбранные элементы (selected="selected").
| [:submit Selector](submit-Selector) | Выбрать все элементы типа submit.
| [:text Selector](text-Selector) | Выбрать все элементы типа text.

### Методы

| Метод | Описание
------ | ------
| [add()](add) | Добавляет элементы в текущий контекст.
| [addBack()](addBack) | Добавить предыдущий набор элементов в стек к текущему набору.
| [addClass()](addClass) | Добавляет указанный класс (классы) к каждому элементу в наборе элементов.
| [after()](after) | Добавить, после каждого элемента в наборе элементов.
| [append()](append) | Вставить в конец каждого элемента в наборе элементов.
| [appendTo()](appendTo) | Вставить набор элементов к указанной цели.
| [attr()](attr) | Возвращает или устанавливает значение атрибута.
| [before()](before) | Добавить перед каждым элементом в наборе.
| [children()](children) | Получить дочерние элементы каждого элемента в наборе элементов, при необходимости отфильтрованных с помощью селектора.
| [closest()](closest) | Для каждого элемента получить первый элемент, соответствующий селектору для самого элемента и его предков.
| [compile()](contents) | Преобразует CSS3 селектор в xpath.
| [contents()](contents) | Возвращает все дочерние элементы в том числе и текст.
| [css()](css) | Получите значение свойства стиля для первого элемента или установить одно или несколько свойств CSS для каждого элемента.
| [data()](data) | Сохранить данные, связанные с элементами, или вернуть значение данных для первого элемента.
| [end()](end) | Конец операции фильтрации в текущей цепочке.
| [eq()](eq) | Получить элемент с указанным индексом.
| [filter()](filter) | Сократите набор элементов до тех, которые соответствуют селектору.
| [find()](find) | Получите потомков каждого элемента, отфильтрованных с помощью селектора.
| [first()](first) | Получить первый элемент.
| [hasClass()](hasClass) | Определяет наличие класса у элемента.
| [html()](html) | Возвращает HTML первого элемента или установит содержимое HTML для каждого элемента.
| [insertAfter()](insertAfter) | Вставить каждый элемент после цели.
| [insertBefore()](insertBefore) | Вставить каждый элемент до цели.
| [is()](is) | Проверить элементы по селектору, элементу или объекту SimpleQuery и вернуть true, если хотя бы один из этих элементов соответствует заданным условиям.
| [last()](last) | Вернуть последний элемент.
| [next()](next) | Получить следующий элемент. Если предоставлен селектор, он извлекает следующий элемент только в том случае, если он соответствует этому селектору.
| [nextAll()](nextAll) | Выбрать все следующие элементы.
| [nextUntil()](nextUntil) | Все следующие элементы до элемента удовлетворяющего селектору.
| [not()](not) | Убрать элементы соответствующие селектору.
| [parent()](parent) | Возвращает родителей набора элементов.
| [parents()](parents) | Выбирает всех родителей набора элементов.
| [prepend()](prepend) | Добавление элемента в начало.
| [prependTo()](prependTo) | Добавление элемента в начало к указанной цели.
| [prev()](prev) | Получить предыдущий элемент. Если предоставлен селектор, он извлекает предыдущий элемент только в том случае, если он соответствует этому селектору.
| [prevAll()](prevAll) | Выбрать все предыдущие элементы.
| [remove()](remove) | Удалить набор элементов из DOM.
| [removeAttr()](removeAttr) | Удалить атрибут у набора элементов.
| [removeClass()](removeClass) | Удалить класс у набора элементов.
| [removeData()](removeData) | Удалить данные у набора элементов.
| [replaceAll()](replaceAll) | Заменить каждый элемент в наборе.
| [replaceWith()](replaceWith) | Заменить каждый элемент с помощью нового содержимого.
| [siblings()](siblings) | Получите все элементы на текущим уровне. Если передан селектор - фильтрует результат по нему.
| [slice()](slice) | Возвращает набор элементов заданного диапазоном индексов.
| [text()](text) | Возвращает текстовое содержимое первого элемента или установит текстовое содержимое для каждого элемента.
| [toggleClass()](toggleClass) | Добавить или удалить класс из каждого элемента, в зависимости от наличия класса.
| [unwrap()](unwrap) | Удаляет родительский элемент и помещает на его место.
| [wrap()](wrap) | Обернуть структуру вокруг каждого элемента.
| [wrapAll()](wrapAll) | Обернуть структуру вокруг всех элементов.
| [wrapInner()](wrapInner) | Обернуть структуру вокруг содержимого элементов.
| [xpath()](xpath) | Поиск используя ХPath селектор.

### Прочие методы

| Метод | Описание
------ | ------
| [getEncoding()](getEncoding) | Возвращает кодировку документа.
| [setDomDocument()](setDomDocument) | Устанавливает контекст (\DOMDocument).
| [getDomDocument()](getDomDocument) | Возвращает контекст (\DOMDocument).
| [setVariable()](setVariable) | Устанавливает переменную.
| [getVariable()](getVariable) | Возврашает переменную.
| [hasVariable()](hasVariable) | Возвращает true, если переменная есть.
| [addVariables()](addVariables) | Добавляет переменные.
| [deleteVariable()](deleteVariable) | Удаляет переменную.
| [getVariables()](getVariables) | Возвращает все переменные.






