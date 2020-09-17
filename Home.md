## SimpleQuery API

Здесь вы найдете описание методов библиотеки SimpleQuery.

| Метод | Описание
------ | ------
| [add()](add) | Добавляет элементы в текущий контекст.
| [addBack()](addBack) | Добавить предыдущий набор элементов в стек к текущему набору.
| [addClass()](addClass) | Добавляет указанный класс (классы) к каждому элементу в наборе элементов.
| [after()](after) | Добавить, после каждого элемента в наборе элементов.
| [All Selector (“*”)](allSelector) | Выбрать все элементы.
| [append()](append) | Вставить в конец каждого элемента в наборе элементов.
| [appendTo()](appendTo) | Вставить набор элементов к указанной цели.
| [attr()](attr) | Возвращает или устанавливает значение атрибута.
| [Attribute Contains Prefix Selector [name\|=”value”]](attributeContainsPrefixSelector) | Выбирает элементы, которые имеют указанный атрибут со значением, равным заданной строке или начинающимся с этой строки.
| [Attribute Contains Selector [name*=”value”]](attributeContainsSelector) | Выбирает элементы, которые имеют указанный атрибут со значением, содержащим данную подстроку.
| [Attribute Contains Word Selector [name~=”value”]](attributeContainsWordSelector) | Выбирает элементы, которые имеют указанный атрибут со значением, содержащим заданное слово, разделенное пробелами.
| [Attribute Ends With Selector [name$=”value”]](attributeEndsWithSelector) | Выбирает элементы, которые имеют указанный атрибут со значением, оканчивающимся точно на заданную строку. При сравнении учитывается регистр.
| [Attribute Equals Selector [name=”value”]](attributeEqualsSelector) | Выбирает элементы, которые имеют указанный атрибут со значением, точно равным определенному значению.
| [Attribute Not Equal Selector [name!=”value”]](attributeNotEqualSelector) | Выберите элементы, которые либо не имеют указанного атрибута, либо имеют указанный атрибут, но не имеют определенного значения.
| [Attribute Starts With Selector [name^=”value”]](attributeStartsWithSelector) | Выбирает элементы, которые имеют указанный атрибут со значением, начинающимся точно с заданной строки.
| [before()](before) | Добавить перед каждым элементом в наборе.
| [:button Selector](buttonSelector) | Выбирает все элементы button и элементы типа button.
| [:checkbox Selector](checkboxSelector) | Выбирает все элементы типа checkbox.
| [:checked Selector](checkedSelector) | Все отмеченные или выбранные элементы.
| [Child Selector (“parent > child”)](сhildSelector) | Выбирает все "прямые" дочерние элементы.
| [children()](children) | Получить дочерние элементы каждого элемента в наборе элементов, при необходимости отфильтрованных с помощью селектора.
| [Class Selector (“.class”)](сlassSelector) | Выбирает все элементы с указанным классом.
| [clone()](clone) | Создайте полную копию набора элементов.
| [closest()](closest) | Для каждого элемента получить первый элемент, соответствующий селектору для самого элемента и его предков.
| [:contains() Selector](containsSelector) | Выбрать все элементы содержащие текст.
| [contents()](contents) | Возвращает все дочерние элементы в том числе и текст.
| [css()](css) | Получите значение свойства стиля для первого элемента или установить одно или несколько свойств CSS для каждого элемента.
| [data()](data) | Сохранить данные, связанные с элементами, или вернуть значение данных для первого элемента.
| [Descendant Selector (“ancestor descendant”)](descendantSelector) | Выбирает все элементы, которые являются потомками.
| [:disabled Selector](disabledSelector) | Выбирает все "не активные" элементы.
| [Element Selector (“element”)](elementSelector) | Выбирает все элементы с заданным именем тега.
| [:empty Selector](emptySelector) | Выбирает все элементы, у которых нет дочерних элементов (включая текстовые узлы).
| [:enabled Selector](enabledSelector) | Выбирает все "активные" элементы.
| [end()](end) | Конец операции фильтрации в текущей цепочке.
| [eq()](eq) | Получить элемент с указанным индексом.
| [:eq() Selector](eqSelector) | Выбрать элемент с указанным индексом.
| [:even Selector](evenSelector) | Выбирает четные элементы.
| [:file Selector](fileSelector) | Выбрать все элементы типа файл.
| [filter()](filter) | Сократите набор элементов до тех, которые соответствуют селектору.
| [find()](find) | Получите потомков каждого элемента, отфильтрованных с помощью селектора.
| [first()](first) | Получить первый элемент.
| [:first-child Selector](firstСhildSelector) | Выбирает все элементы, которые являются первыми дочерними элементами родителя.
| [:first Selector](firstSelector) | Выбирает первый совпавший элемент.
| [:gt() Selector](gtSelector) | Выбрать все элементы с превышающим индексом.
| [Has Attribute Selector [name]](hasAttributeSelector) | Выбирает элементы с указанным атрибутом и любым значением.
| [hasClass()](hasClass) | Определяет наличие класса у элемента.
| [:hidden Selector](hiddenSelector) | Выбирает все элементы с типом hidden.
| [html()](html) | Возвращает HTML первого элемента или установит содержимое HTML для каждого элемента.
| [ID Selector (“#id”)](idSelector) | Выбирает один элемент с заданным атрибутом id.
| [:input Selector](inputSelector) | Выбирает все input, textarea, select и button элементы.
| [insertAfter()](insertAfter) | Вставить каждый элемент после цели.
| [insertBefore()](insertBefore) | Вставить каждый элемент до цели.
| [is()](is) | Проверить элементы по селектору, элементу или объекту SimpleQuery и вернуть true, если хотя бы один из этих элементов соответствует заданным условиям.
| [last()](last) | Вернуть последний элемент.
| [:last-child Selector](lastСhildSelector) | Выбирает все элементы, которые являются последними дочерними элементами родителя.
| [:last Selector](lastSelector) | Выбирает последний совпавший элемент.
| [:lt() Selector](ltSelector) | Выбрать все элементы индексом меньшим заданного.
| [Multiple Attribute Selector [name=”value”][name2=”value2″]](multipleAttributeSelector) | Выбирает элементы с указанными атрибутами.

