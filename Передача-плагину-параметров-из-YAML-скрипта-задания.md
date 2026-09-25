При запуске [шага служебной работы](https://docs.monq.ru/docs/solutions/integrations/data-streams-tasks/#поля-шага-служебной-работы) YAML engine объединяет значения `with` и `with-secured` и передаёт их плагину в `PluginTaskContext.Variables`. [Системные переменные](https://docs.monq.ru/docs/guide/data-collect/data-streams-tasks/#%D0%B3%D1%80%D1%83%D0%BF%D0%BF%D1%8B-%D0%BF%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D1%8B%D1%85) доступны отдельно в `PluginTaskContext.SystemVariables`, а имена защищённых параметров — в `PluginTaskContext.SecuredVariables`.

```csharp
public interface IPluginTaskStrategy
{
    Task<JsonObject> Run(
        PluginTaskContext context,
        CancellationToken cancellationToken);
}
```

Плагин возвращает итоговый `JsonObject`. Потоковые или промежуточные записи публикуются вызовом `await context.WriteOutput(output, cancellationToken)`.

> [!IMPORTANT]
> Не записывайте в журнал значения параметров, имена которых присутствуют в `context.SecuredVariables`.

Полный [синтаксис YAML-заданий](https://docs.monq.ru/docs/solutions/integrations/data-streams-tasks/#синтаксис-заданий-потоков-данных-monq) приведён в документации Monq.

## Конвертация YAML

Значения из YAML представлены JSON-узлами внутри `context.Variables`. Для доступа без типизированной модели используются `JsonValue`, `JsonObject` и `JsonArray`. Скалярные строки соответствуют [.NET `string`](https://learn.microsoft.com/dotnet/api/system.string), последовательности — JSON-аналогам [`List<T>`](https://learn.microsoft.com/dotnet/api/system.collections.generic.list-1), а объекты — JSON-аналогам [`Dictionary<TKey,TValue>`](https://learn.microsoft.com/dotnet/api/system.collections.generic.dictionary-2?view).

### Скалярное значение

```yaml
with:
  address: localhost
  port: 5170
  enabled: true
```

```csharp
var address = context.Variables["address"]?.GetValue<string>();
var port = context.Variables["port"]?.GetValue<int>();
var enabled = context.Variables["enabled"]?.GetValue<bool>();
```

Числа и логические значения сохраняют свой тип и читаются непосредственно из `JsonValue`.

### Последовательности

```yaml
with:
  paths:
  - C:\logs\application.log
  - C:\logs\service.log
```

```csharp
var paths = context.Variables["paths"]?.AsArray();
foreach (var path in paths ?? [])
    Console.WriteLine(path?.GetValue<string>());
```

### Словари

```yaml
with:
  customFields:
    source: example
    priority: 1
```

```csharp
var customFields = context.Variables["customFields"]?.AsObject();
var source = customFields?["source"]?.GetValue<string>();
```

При переносе узла из входного объекта в новый `JsonObject` используйте `DeepClone()`, поскольку один `JsonNode` не может одновременно принадлежать двум родителям.

### Вложенные последовательности и словари

```yaml
with:
  sources:
  - name: application
    paths:
    - C:\logs\application.log
    - C:\logs\application-error.log
  - name: service
    paths:
    - C:\logs\service.log
```

В типизированной модели этому может соответствовать `List<SourceConfig>`, где `SourceConfig` содержит `string Name` и `List<string> Paths`. Для произвольной структуры можно продолжать работать с `JsonArray` и `JsonObject`.

## Конвертация `variables` в модель конфигурации задания.

Для конфигурации плагина рекомендуется типизированная модель и source-generated `JsonSerializerContext`:

```csharp
public sealed class TaskConfig
{
    public Dictionary<string, JsonNode?> CustomFields { get; init; } = [];
}
```

```csharp
[JsonSourceGenerationOptions(
    NumberHandling = JsonNumberHandling.AllowReadingFromString,
    PropertyNameCaseInsensitive = true,
    PropertyNamingPolicy = JsonKnownNamingPolicy.CamelCase,
    UseStringEnumConverter = true)]
[JsonSerializable(typeof(TaskConfig))]
internal partial class PluginJsonSerializerContext : JsonSerializerContext;
```

В стратегии:

```csharp
var config = JsonSerializer.Deserialize(
    context.Variables,
    PluginJsonSerializerContext.Default.TaskConfig) ?? new();
```

Пример задания из руководства [«Создание плагина для отправки метрик»](https://github.com/MONQDL/agent-docs/wiki/%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BF%D0%BB%D0%B0%D0%B3%D0%B8%D0%BD%D0%B0-%D0%B4%D0%BB%D1%8F-%D0%BE%D1%82%D0%BF%D1%80%D0%B0%D0%B2%D0%BA%D0%B8-%D0%BC%D0%B5%D1%82%D1%80%D0%B8%D0%BA):

```yaml
name: System Metrics Gathering Task
jobs:
- name: System Metrics Gathering Job
  steps:
  - plugin: systemMetricsPlugin
    with:
      customFields:
        source: system-metrics
        agentName: $.agentName
    outputs:
      result: $._outputs.result
  artifacts:
  - type: metrics
    send-to: monq
    data: $.outputs.result
```

После рендеринга выражений значения `with` доступны в `context.Variables`; системные значения при этом остаются также доступны в `context.SystemVariables`.
