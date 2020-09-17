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
| [:disabled Selector](disabledSelector) | Выбирает все "отключенные" элементы.
