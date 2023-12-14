При запуске [задания потоков данных](https://docs.monq.ru/docs/solutions/integrations/data-streams-tasks/), **Monq** передает YAML скрипт в **Monq Agent**. 
На стороне агента часть скрипта, а именно поля `with` и `with-secured` [шага служебной работы](https://docs.monq.ru/docs/solutions/integrations/data-streams-tasks/#поля-шага-служебной-работы), преобразуются в словарь объектов (`IDictionary<string, object?>`) который передается дальше в метод `Monq.Plugins.Abstractions.IPluginTaskStrategy.Run` соответствующего плагина. Этот метод имеет следующее определение:
```cs
public interface IPluginTaskStrategy
{
    Task<IDictionary<string, object?>> Run(
        IDictionary<string, object?> variables, 
        IEnumerable<string> securedVariables, 
        CancellationToken cancellationToken);
}
```
Поля `with` и `with-secured` преобразуются в один словарь и передаются в параметре `variables`. Названия переменных из раздела `with-secured` передаются списком в параметре `securedVariables`. Таким образом, защищённые переменные можно исключить из логирования сравнивая ключ переменной из словаря `variables` с ключами в списке `securedVariables`.

> [!TIP]
> За подробной информацией о YAML синтаксисе заданий обращайтесь к разделу  [Синтаксис заданий "Потоков данных" monq](https://docs.monq.ru/docs/solutions/integrations/data-streams-tasks/#синтаксис-заданий-потоков-данных-monq).

> [!IMPORTANT]
> Кроме полей из задания **Monq Agent** передает в параметр `variables` два обязательных значения: 
> * `baseUri` - Базовый URI системы Monq. Значение берется из файла конфигурации агента;
> * `userspaceId` - Идентификатор пользовательского пространства потока данных к которому подключен агент.

## Конвертация YAML
Большинство данных в YAML хранятся в виде пары ключ-значение, где ключ — это имя пары, а значение — связанные данные. Эти связанные данные преобразуются агентом в .NET объекты следующим образом.
### Скалярное значение
Скаляр представляет собой одно значение, которому соответствует имя. Например:
``` yaml
...
        with:
            scalar-1: scalar-value-1
            scalar-2: scalar-value-2
            scalar-3: scalar-value-3
```
Такие значения преобразуются в [string](https://learn.microsoft.com/dotnet/api/system.string). Параметр `variables` будет иметь следующие значения в этом случае:
``` cs
variables["scalar-1"] = "scalar-value-1"
variables["scalar-2"] = "scalar-value-2"
variables["scalar-3"] = "scalar-value-3"
```
### Последовательности
Последовательности — это структуры данных похожие на списки или массивы, которые хранят несколько значений под одним ключом. Они определяются с помощью отступов или []. Например:
``` yaml
...
        with:
            list-1:
              - list-1-value-1
              - list-1-value-2
            list-2: [list-2-value-1, list-2-value-2]
```
Такие значения преобразуются в [List<object?>](https://learn.microsoft.com/dotnet/api/system.collections.generic.list-1). Параметр `variables` будет иметь следующие значения в этом случае:
``` cs
variables["list-1"] = new List<object?>() {"list-1-value-1", "list-1-value-2"}
variables["list-2"] = new List<object?>() {"list-2-value-1", "list-2-value-2"}
```

### Словари
Словари — это коллекции пар ключ-значение, которые хранятся под одним ключом. Они позволяют разделить данные на логические категории. Например:
``` yaml
...
        with:
            dictionary:
              key-1: value-1
              key-2: value-2
```
Такие значения преобразуются в [Dictionary<string, object?>](https://learn.microsoft.com/dotnet/api/system.collections.generic.dictionary-2?view). Параметр `variables` будет иметь следующие значения в этом случае:
``` cs
variables["dictionary"] = new Dictionary<string, object?>()
{ 
    ["key-1"] = "value-1";
    ["key-2"] = "value-2";
}
```
### Вложенные последовательности и словари
Каждый элемент последовательности или словаря также может быть последовательностью, словарем или скаляром. Это позволяет задавать сложные вложенные структуры любой степени вложенности. Например:
``` yaml
...
        with:
            list-of-dictionaries:
              - dict-1-key-1: dict-1-value-1
                dict-1-key-2: dict-1-value-2
              - dict-2-key-1: dict-2-value-1
                dict-2-key-2: dict-2-value-2
            dictionary-of-lists:
              key-1: 
                list-1: [list-1-value-1, list-1-value-2]
              key-2:
                list-2: [list-2-value-1, list-2-value-2]
```
Такие значения преобразуются в `variables` следующим образом:
``` cs
variables["list-of-dictionaries"] = new List<object?>()
{
    new Dictionary<string, object?>()
    {
        ["dict-1-key-1"] = "dict-1-value-1",
        ["dict-1-key-2"] = "dict-1-value-2"
    },
    new Dictionary<string, object?>()
    {
        ["dict-2-key-1"] = "dict-2-value-1",
        ["dict-2-key-2"] = "dict-2-value-2"
    },
};
variables["dictionary-of-lists"] = new Dictionary<string, object?>()
{
    ["key-1"] = new List<object?>(){ "list-1-value-1", "list-1-value-2" };
    ["key-2"] = new List<object?>(){ "list-2-value-1", "list-2-value-2" };
}
```

## Конвертация `variables` в модель конфигурации задания.
Для удобства работы со входными переменными пакет `Monq.Plugins.Abstractions` содержит метод расширения `ToObject` который позволяет сконвертировать параметр `variables` в типизированный объект, структура которого соответствует заданию. Этот метод имеет следующее определение:
``` cs
public static T ToObject<T>(this IDictionary<string, object?> source) where T : class, new()
```
Например, задание [плагина для отправки метрик](https://github.com/MONQDL/agent-docs/wiki/%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BF%D0%BB%D0%B0%D0%B3%D0%B8%D0%BD%D0%B0-%D0%B4%D0%BB%D1%8F-%D0%BE%D1%82%D0%BF%D1%80%D0%B0%D0%B2%D0%BA%D0%B8-%D0%BC%D0%B5%D1%82%D1%80%D0%B8%D0%BA) имеет следующий вид:
``` yaml
name: System Metrics Gathering Task
jobs:
  - name: System Metrics Gathering Job
    steps:
      - plugin: SystemMetricsPlugin
        with:
            streamKey: $.vars.stream.key
```
Получив это задание **Monq Agent** вызовет метод `Run` плагина со следующими значениями параметра `variables`:
``` cs
variables["streamKey"] = "*ключ потока данных*"
variables["baseUri"] = "*Базовый URI системы Monq*"
variables["userspaceId"] = "*Идентификатор пространства*"
```
Эти значения можно сконвертировать в модель конфигурации плагина вида:
``` cs
public class TaskConfig
{
    public string BaseUri { get; set; }
    public long UserspaceId { get; set; }
    public string StreamKey { get; set; }
}
```
Вызвав сдедующий код внутри метода `Run`:
``` cs
public async Task<IDictionary<string, object?>> Run(...)
{
    var config = variables.ToObject<TaskConfig>();
    ...
}
```
