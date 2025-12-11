# Генератор на основе большой языковой модели, `LlmAiGenerator`

## Обзор

[`LlmAiGenerator`](https://github.com/KorolOrol/ANG_GPO/blob/develop/src/AI/AIGenerator/LlmAiGenerator.cs) — это основной класс для генерации элементов истории с использованием больших языковых моделей (LLM). Он реализует интерфейсы [`IGenerator`](https://github.com/KorolOrol/ANG_GPO/blob/develop/src/base/BaseClasses/Interface/IGenerator.cs) и [`IChainGenerator`](https://github.com/KorolOrol/ANG_GPO/blob/develop/src/base/BaseClasses/Interface/IChainGenerator.cs), позволяя генерировать как отдельные элементы истории, так и цепочки связанных элементов.

Класс поддерживает интеграцию с различными текстовыми генераторами и обеспечивает объединение подготовленных данных с результатами ИИ-генерации.

## Основные возможности

- **Генерация элементов сюжета** — персонажи, локации, предметы, события
- **Цепочечная генерация** — создание связанных элементов с сохранением контекста
- **Гибридный подход** — объединение заготовленных данных с ИИ-генерацией
- **Структурированный вывод** — поддержка JSON-формата с валидацией
- **Приоритизация** — выбор приоритета между ИИ и подготовленными данными

## Публичные свойства

### `TextAiGenerator`
```csharp
public ITextAiGenerator TextAiGenerator { get; set; }
```
Генератор текста для работы с LLM. По умолчанию используется `OpenAIGenerator`.

### `SystemPrompt`
```csharp
public Dictionary<string, string> SystemPrompt { get; set; }
```
Словарь системных подсказок, загружаемых из JSON-файла. Содержит шаблоны для каждого типа элемента и сценария.

### `AIPriority`
```csharp
public bool AIPriority { get; set; } = false;
```
Если `true` — ИИ-генерированные данные приоритетнее подготовленных. Если `false` (по умолчанию) — приоритет за подготовленными данными.

### `UseStructuredOutput`
```csharp
public bool UseStructuredOutput { get; set; }
```
Определяет использование структурированного вывода в JSON-формате. Автоматически передаёт значение в `TextAiGenerator`, если тот реализует `ISupportStructuredOutput`.

## Конструкторы

### `LlmAiGenerator(string promptPath)`
```csharp
public LlmAiGenerator(string promptPath)
```
Инициализирует генератор со стандартным генератором текста (`OpenAIGenerator`).

**Параметры:**
- `promptPath` — путь к JSON-файлу с системными подсказками

**Пример:**
```csharp
var generator = new LlmAiGenerator("path/to/SystemPromptExample.json");
```

### `LlmAiGenerator(string promptPath, ITextAiGenerator textAIGenerator)`
```csharp
public LlmAiGenerator(string promptPath, ITextAiGenerator textAIGenerator)
```
Инициализирует генератор с пользовательским генератором текста.

**Параметры:**
- `promptPath` — путь к JSON-файлу с системными подсказками
- `textAIGenerator` — реализация интерфейса `ITextAiGenerator`

**Пример:**
```csharp
var customGenerator = new CustomLlmGenerator("api-key", "https://api.example.com");
var aiGen = new LlmAiGenerator("prompts.json", customGenerator);
```

## Публичные методы

### `GenerateAsync`

```csharp
public async Task<IElement> GenerateAsync(Plot plot, IElement preparedElement)
```

Генерирует один элемент истории на основе подготовленного элемента и контекста сюжета.

**Параметры:**
- `plot` — текущая история с контекстом
- `preparedElement` — предварительно подготовленный элемент (может быть пустым)

**Возвращает:** Сгенерированный/объединённый элемент истории

**Исключения:**
- `Exception` — если нейросеть вернула некорректный JSON

**Пример:**
```csharp
var plot = new Plot();
var generatedChar = await generator.GenerateAsync(plot, new Element(ElemType.Character));
```

### `GenerateChainAsync`

```csharp
public async Task<IElement> GenerateChainAsync(
    Plot plot,
    IElement preparedElement,
    Queue<(IElement, IElement, int)>? generationQueue = null,
    int recursion = 3)
```

Генерирует цепочку связанных элементов с учётом иерархии и отношений между ними.

**Параметры:**
- `plot` — текущий сюжет
- `preparedElement` — корневой элемент для генерации
- `generationQueue` — внутренняя очередь генерации (оставлять `null`)
- `recursion` — глубина рекурсии для цепочки (по умолчанию 3)

**Возвращает:** Сгенерированный элемент со всеми связанными элементами

**Исключения:**
- `Exception` — если нейросеть вернула некорректный JSON

**Пример:**
```csharp
var character = new Element(ElemType.Character, "Герой");
var fullCharacter = await generator.GenerateChainAsync(plot, character);
```

## Приватные методы

### `LoadSystemPrompt`
```csharp
public void LoadSystemPrompt(string path)
```
Загружает системные подсказки из JSON-файла в словарь `SystemPrompt`.

### `GetPromptForResponse`
```csharp
private List<string> GetPromptForResponse(Plot plot, IElement element)
```
Формирует список подсказок для отправки в нейросеть на основе:
- Типа генерируемого элемента
- Существующих персонажей, локаций, предметов и событий в сюжете
- Подготовленных данных элемента
- Параметра `UseStructuredOutput`

### `Merge`
```csharp
private IElement Merge(IElement preparedElement, IElement aiElement)
```
Объединяет подготовленный элемент с результатом ИИ-генерации с учётом приоритета `AIPriority`.

## Использование

### Базовая генерация персонажа

```csharp
var generator = new LlmAiGenerator("SystemPromptExample.json");
var plot = new Plot();

// Генерируем персонажа с пустыми данными
var character = new Element(ElemType.Character);
var generatedChar = await generator.GenerateAsync(plot, character);

Console.WriteLine(generatedChar.FullInfo());
```

### Генерация с подготовленными данными

```csharp
var preparedChar = new Element(ElemType.Character, "Герой", "Легендарный воин");
var enhanced = await generator.GenerateAsync(plot, preparedChar);
```

### Цепочечная генерация с контролем приоритета

```csharp
generator.AIPriority = true; // ИИ данные приоритетнее
generator.UseStructuredOutput = true;

var eventElement = new Element(ElemType.Event, "");
var completeEvent = await generator.GenerateChainAsync(plot, eventElement, recursion: 2);
```

### Интеграция с пользовательским генератором

```csharp
var customGen = new OpenAIGenerator("APIENVVAR", "https://api.custom.com");
customGen.Model = "gpt-4o-mini";

var aiGen = new LlmAiGenerator("prompts.json", customGen);
aiGen.TextAiGenerator.Endpoint = "http://localhost:1234/v1/";
```

## Связанные классы

- [`IGenerator`](https://github.com/KorolOrol/ANG_GPO/wiki/Базовая-модель-Интерфейсы#igenerator--интерфейс-генератора-элементов) — интерфейс генератора
- [`IChainGenerator`](https://github.com/KorolOrol/ANG_GPO/wiki/Базовая-модель-Интерфейсы#ichaingenerator--интерфейс-генератора-цепочек-элементов) — интерфейс цепочечного генератора
- [`ITextAiGenerator`]() — интерфейс текстового генератора
- [`OpenAIGenerator`]() — реализация для OpenAI API
- [`Plot`](https://github.com/KorolOrol/ANG_GPO/wiki/Базовая-модель-История#история-plot) — модель истории
- [`Element`](https://github.com/KorolOrol/ANG_GPO/wiki/Базовая-модель-Элемент#элемент-element) — элемент истории
- [`AiElement`]() — вспомогательный класс для сериализации

## Обработка ошибок

При возникновении ошибок JSON-парсинга выбрасывается `Exception` с текстом ответа от нейросети в качестве сообщения. Это помогает диагностировать проблемы с форматом вывода ИИ.

```csharp
try
{
    var result = await generator.GenerateAsync(plot, element);
}
catch (Exception ex)
{
    Console.WriteLine($"Ошибка генерации: {ex.Message}");
}
```