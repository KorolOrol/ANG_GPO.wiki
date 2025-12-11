# Генератор текста с использованием OpenAI API, OpenAIGenerator

## Обзор

[`OpenAIGenerator`](https://github.com/KorolOrol/ANG_GPO/blob/develop/src/AI/AIGenerator/TextGenerator/OpenAIGenerator.cs) — это класс для интеграции с OpenAI API, реализующий интерфейсы [`ITextAiGenerator`](https://github.com/KorolOrol/ANG_GPO/blob/develop/src/AI/AIGenerator/TextGenerator/ITextAiGenerator.cs) и [`ISupportStructuredOutput`](https://github.com/KorolOrol/ANG_GPO/blob/develop/src/AI/AIGenerator/TextGenerator/ISupportStructuredOutput.cs). Он обеспечивает генерацию текста с поддержкой структурированного JSON-вывода и совместим с локальными LLM-сервисами (через пользовательский endpoint).

## Основные возможности

- **Генерация текста** — запросы к OpenAI API или совместимым сервисам
- **Структурированный вывод** — JSON Schema для гарантированного формата ответа
- **Гибкая конфигурация** — поддержка пользовательских API ключей и endpoints
- **Обработка результатов** — встроенные фильтры для очистки JSON
- **Проксирование** — работа с локальными LLM-сервисами (Ollama, LM Studio и т.д.)

## Публичные свойства

### `ApiKey`
```csharp
public string ApiKey { get; set; }
```
Ключ API для доступа к OpenAI. При установке автоматически переинициализирует клиент.

**Пример:**
```csharp
var generator = new OpenAIGenerator();
generator.ApiKey = "sk-...";
```

### `Endpoint`
```csharp
public string Endpoint { get; set; }
```
URL адреса API. По умолчанию `https://api.openai.com`. При изменении переинициализирует клиента для подключения к пользовательскому сервису.

**Пример:**
```csharp
generator.Endpoint = "http://localhost:1234/v1"; // Ollama
generator.Endpoint = "http://localhost:8000/v1"; // vLLM
```

### `UseStructuredOutput`
```csharp
public bool UseStructuredOutput { get; set; } = true;
```
Определяет использование JSON Schema для структурированного вывода. Если `true`, первое сообщение в списке интерпретируется как JSON Schema.

### `Model`
```csharp
public string Model { get; set; }
```
Название модели для генерации текста. По умолчанию `gpt-3.5-turbo-1106`. При изменении переинициализирует клиент.

**Пример:**
```csharp
generator.Model = "gpt-4o-mini";
```

### `Client`
```csharp
public ChatClient Client { get; set; }
```
Прямой доступ к экземпляру `ChatClient` для продвинутого использования.

### `ResultFilters`
```csharp
public List<Func<string, string>> ResultFilters { get; set; }
```
Цепочка фильтров для обработки результата генерации. По умолчанию:
1. Извлечение JSON-объекта из текста (regex)
2. Удаление двойных переводов строк

**Пример добавления фильтра:**
```csharp
generator.ResultFilters.Add(result => result.Trim());
```

## Конструкторы

### `OpenAIGenerator()`
```csharp
public OpenAIGenerator()
```
Инициализирует генератор со значениями по умолчанию. API ключ загружается из переменной окружения `OpenAIAPIKey`.

**Требования:**
- Переменная окружения `OpenAIAPIKey` должна содержать валидный ключ OpenAI

**Пример:**
```csharp
// Windows (User переменная)
setx OpenAIAPIKey "sk-..."

// Linux/Mac
export OpenAIAPIKey="sk-..."

// Использование
var generator = new OpenAIGenerator();
```

### `OpenAIGenerator(string keyEnvVar, string endpoint)`
```csharp
public OpenAIGenerator(string keyEnvVar, string endpoint)
```
Инициализирует генератор с пользовательским ключом окружения и endpoint.

**Параметры:**
- `keyEnvVar` — имя переменной окружения с API ключом
- `endpoint` — URL адреса API

**Пример с Ollama:**
```csharp
var generator = new OpenAIGenerator("OLLAMA_API_KEY", "http://localhost:11434/v1");
```

## Публичные методы

### `GenerateTextAsync`
```csharp
public async Task<string> GenerateTextAsync(List<string> messages)
```

Генерирует текст на основе списка сообщений.

**Параметры:**
- `messages` — список подсказок. Если `UseStructuredOutput == true`, первое сообщение должно содержать JSON Schema

**Возвращает:** Сгенерированный текст (JSON при включённом структурированном выводе)

**Исключения:**
- `Exception` — если генерация не удалась или формат ответа неверный

**Обработка структурированного вывода:**
Если `UseStructuredOutput` включен:
1. Первый элемент `messages` используется как JSON Schema
2. Удаляется из списка перед отправкой
3. Ответ парсится с применением `ResultFilters`

**Пример базовой генерации:**
```csharp
var messages = new List<string>
{
    "Напиши короткий рассказ о волшебном мече"
};
var story = await generator.GenerateTextAsync(messages);
Console.WriteLine(story);
```

**Пример со структурированным выводом:**
```csharp
var jsonSchema = @"{
  ""type"": ""object"",
  ""properties"": {
    ""name"": { ""type"": ""string"" },
    ""description"": { ""type"": ""string"" }
  }
}";

var messages = new List<string>
{
    jsonSchema,
    "Создай персонажа для фэнтези истории"
};

generator.UseStructuredOutput = true;
var result = await generator.GenerateTextAsync(messages);
```

### `GetApiKeyFromEnvironment`
```csharp
public void GetApiKeyFromEnvironment(string envVarName)
```

Загружает API ключ из переменной окружения, совместимо с Windows, Linux и macOS.

**Параметры:**
- `envVarName` — имя переменной окружения

**Логика поиска:**
- **Windows:** User → Process
- **Linux/macOS:** переменная окружения

**Пример:**
```csharp
generator.GetApiKeyFromEnvironment("CUSTOM_API_KEY");
```

## Использование

### Базовое использование с OpenAI

```csharp
var generator = new OpenAIGenerator();
generator.Model = "gpt-4o-mini";

var prompts = new List<string>
{
    "Описывай врага в фэнтези мире"
};

var response = await generator.GenerateTextAsync(prompts);
Console.WriteLine(response);
```

### Использование с Ollama (локальная модель)

```csharp
var generator = new OpenAIGenerator("OLLAMA_API_KEY", "http://localhost:11434/v1");
generator.Model = "gemma3:latest";

var result = await generator.GenerateTextAsync(new List<string>
{
    "Создай описание магического артефакта"
});
```

### Использование со структурированным выводом

```csharp
var generator = new OpenAIGenerator();
generator.UseStructuredOutput = true;
generator.Model = "gpt-4o";

var characterSchema = @"{
  ""type"": ""object"",
  ""properties"": {
    ""name"": { ""type"": ""string"" },
    ""age"": { ""type"": ""integer"" },
    ""skills"": { 
      ""type"": ""array"",
      ""items"": { ""type"": ""string"" }
    }
  },
  ""required"": [""name"", ""age"", ""skills""]
}";

var messages = new List<string>
{
    characterSchema,
    "Создай героя для приключенческой истории"
};

var character = await generator.GenerateTextAsync(messages);
// Результат: {"name":"Арон","age":28,"skills":["бой на мечах","магия"]}
```

### Интеграция с LlmAiGenerator

```csharp
var textGen = new OpenAIGenerator();
textGen.Model = "gpt-4o-mini";
textGen.UseStructuredOutput = true;

var aiGen = new LlmAiGenerator("prompts.json", textGen);
var plot = new Plot();
var character = new Element(ElemType.Character);

var generated = await aiGen.GenerateAsync(plot, character);
```

### Пользовательская обработка результатов

```csharp
var generator = new OpenAIGenerator();

// Очистить фильтры по умолчанию
generator.ResultFilters.Clear();

// Добавить собственные фильтры
generator.ResultFilters.Add(result => result.Trim());
generator.ResultFilters.Add(result => result.Replace("\\n", ""));
generator.ResultFilters.Add(result => 
{
    // Извлечение первого JSON объекта
    var match = Regex.Match(result, @"\{.*\}", RegexOptions.Singleline);
    return match.Success ? match.Value : result;
});
```

## Работа с разными LLM-сервисами

### OpenAI
```csharp
var generator = new OpenAIGenerator();
// API ключ из переменной OpenAIAPIKey
```

### Ollama
```csharp
// Запуск: 
// ollama serve &
// ollama pull gemma3:latest
var generator = new OpenAIGenerator("OLLAMA_KEY", "http://localhost:11434/v1");
generator.Model = "gemma3:latest";
```

### LM Studio
```csharp
// Запуск через LM Studio UI (http://localhost:1234)
var generator = new OpenAIGenerator("LM_STUDIO_KEY", "http://localhost:1234/v1");
generator.Model = "local-model";
```

## Обработка ошибок

```csharp
try
{
    var result = await generator.GenerateTextAsync(prompts);
}
catch (Exception ex)
{
    Console.WriteLine($"Ошибка генерации: {ex.Message}");
    // Проверить:
    // - Валидность API ключа
    // - Доступность endpoint
    // - Формат JSON Schema (если включен)
    // - Лимиты запросов
}
```

## Связанные интерфейсы

- [`ITextAiGenerator`]() — интерфейс текстового генератора
- [`ISupportStructuredOutput`]() — интерфейс поддержки структурированного вывода
- [`ChatClient`](https://github.com/openai/openai-dotnet/blob/main/src/Custom/Chat/ChatClient.cs) — клиент OpenAI SDK