# Менеджер базы данных

Предназначен для выполнения CRUD операций над [[элементами истории|Базовая-модель-Элемент]] в рамках взаимодействия с [[SliccDB]].

---
## Интерфейс

### Конструктор
Создает экземпляр `DataBaseManager`, принимая на вход путь к файлу. Он может уже существовать, или быть создан автоматически. Расширение файла может быть любым.
```csharp
var dbm = new DataBaseManager(filepath);
```
---
### Добавление в бд
#### `Create(IElement element)`
Создает в базе данных узел `Node`, описывающий элемент, а так же его связи `Relation` с другими узлами. 
При передачи элемента, узел которого уже существует, вызывается метод `Update(IElement element)`
При попытке связать узел с несуществующим узлом, создается узел заглушка с заполненным именем, с которым и создается связь. 
```csharp
dbm.Create(IElement);
```
#### StorePlot(Plot plot)
Последовательно вызывает метод `Create(IElement element)` для каждого элемента в `Plot`.
```chasrp
dbm.StorePlot(Plot);
```

### Чтение данных в бд

#### `Read(string elementName, bool related = true)`
Возвращает элемент (`IElement`) по его имени. Если `related` установлено в `true`, метод также загружает все связанные элементы и добавляет их к возвращаемому элементу через механизм связывания (`Binder.Bind`).

**Возвращает:**
- `IElement` — экземпляр элемента с заполненными параметрами и связями.

**Исключения:**
- `Exception` — если база данных пуста.
- `ArgumentException` — если элемент с указанным именем не найден.

```csharp
IElement element = dbm.Read("Character1", related: true);
```

---

#### `ReadElementsByType(ElemType type)`
Возвращает список всех элементов определённого типа (`ElemType`). Элементы возвращаются без связей с другими элементами.

**Возвращает:**
- `List<IElement>` — список элементов указанного типа.

```csharp
List<IElement> characters = dbm.ReadElementsByType(ElemType.Character);
```

---

#### `ReadPlot()`
Загружает весь сюжет (`Plot`) из базы данных, включая все элементы и все связи между ними. Метод восстанавливает полную структуру сюжета, включая параметры элементов и их отношения.

**Возвращает:**
- `Plot` — полностью восстановленный сюжет.

```csharp
Plot plot = dbm.ReadPlot();
```

---

### Обновление данных в бд

#### `Update(IElement element, string previousName = null)`
Обновляет узел элемента в базе данных. Если `previousName` указан, метод ищет узел по старому имени и обновляет его имя на новое. Если `previousName` не указан, используется текущее имя элемента. Также обновляются все свойства элемента и его связи.

**Исключения:**
- `ArgumentNullException` — если элемент равен `null`.

```csharp
dbm.Update(updatedElement, previousName: "OldName");
```

#### Приватный метод `Update(IElement element, Node elementNode)`
Вспомогательный метод, который обновляет свойства переданного узла на основе данных элемента, а затем обновляет связи узла.

---

### Удаление данных из бд

#### `Delete(IElement element)`
Удаляет узел элемента из базы данных по его имени.

**Исключения:**
- `ArgumentNullException` — если элемент равен `null`.
- `Exception` — если произошла ошибка при удалении (оборачивает `SliccDbException`).

```csharp
dbm.Delete(elementToDelete);
```

#### `Delete(string elementName)`
Удаляет узел элемента из базы данных по имени элемента.

**Исключения:**
- `Exception` — если произошла ошибка при удалении (оборачивает `SliccDbException`).

```csharp
dbm.Delete("Character1");
```

#### `DeletePlot()`
Полностью очищает базу данных, удаляя все узлы и связи.

```csharp
dbm.DeletePlot();
```

---

## Вспомогательные методы

### `CreateRelations(Node node1, Node node2, string relationLabel, Dictionary<string, string> additionalParams = null)`
Создает двустороннюю связь между двумя узлами с указанной меткой (`relationLabel`) и дополнительными параметрами. Если связь уже существует, обновляет её метку.

### `CreateRelations(IElement element, Node centralNode)`
Создает все связи для указанного элемента с другими узлами на основе параметров элемента. Автоматически создает недостающие узлы-заглушки.

### `ClearNodeRelations(Node centralNode)`
Удаляет все исходящие связи указанного узла. Используется при обновлении связей элемента.

### `FillParams(Node node, IElement element)`
Заполняет параметры элемента (`element.Params`) на основе свойств узла. Обрабатывает как одиночные значения, так и массивы.

### `GetNodesByLabel(string label)`
Возвращает все узлы, имеющие указанную метку (`label`).

---

## Пример использования

```csharp
// Создание менеджера
var dbm = new DataBaseManager("myplot.txt");

// Создание и сохранение элемента
var character = new Element(ElemType.Character, "Hero", "Main character", time: 0);
dbm.Create(character);

// Чтение элемента
var readCharacter = dbm.Read("Hero");

// Обновление элемента
character.Description = "Updated description";
dbm.Update(character);

// Удаление элемента
dbm.Delete("Hero");

// Загрузка всего сюжета
var plot = dbm.ReadPlot();
```

---

## Зависимости

- **SliccDB** — графовая база данных, используемая для хранения узлов и связей.
- **BaseClasses** — базовые классы (`IElement`, `Element`, `Plot`, `Binder` и т.д.).
- **System.Linq** — для работы с коллекциями.

---

## Примечания

- Методы `Create` и `Update` автоматически управляют связями между элементами.
- При удалении элемента его связи также удаляются (каскадное удаление через `ClearNodeRelations`).
- Для работы с параметрами элементов используется словарь `element.Params`, где ключ — имя параметра, значение — данные произвольного типа.