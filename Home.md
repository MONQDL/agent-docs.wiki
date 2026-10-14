# Документация по написанию плагинов Monq Agent

## ℹ️ Пользовательские плагины для **Monq Agent**.

Пользовательский плагин — это библиотека [.NET](https://dotnet.microsoft.com/), которая добавляет агенту команду обработки данных. Команда описывается через `IPluginTaskBootstrap`, а выполняется классом, реализующим `IPluginTaskStrategy`. Общая настройка и [подключение плагинов](https://docs.monq.ru/docs/guide/data-collect/monq-agent#подключение-плагинов) описаны в документации Monq Agent.

Актуальные примеры находятся в репозитории [agent-docs](https://github.com/MONQDL/agent-docs):

- `SystemInfoPlugin` — формирование логовой записи и использование DI;
- `SystemMetricsPlugin` — формирование метрик Prometheus;
- `BufferedFileReaderPlugin` — потоковая выдача записей с буферизацией на стороне агента.

## ℹ️ Предварительные условия

- **Monq Agent** версии 4.0.0 или новее;
- [подключение агента](https://docs.monq.ru/docs/guide/data-collect/monq-agent/#подключение-агента) к Monq через координатор;
- [Visual Studio](https://visualstudio.microsoft.com) или [Visual Studio Code](https://code.visualstudio.com) с [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit);
- [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0);
- NuGet-пакет `Monq.Plugins.Abstractions` версии, совместимой с установленным агентом.

## ⚠️ Общие рекомендации от вендора по проектированию плагинов

1. Используйте стабильную уникальную команду в camelCase.
2. В названии команды вызова плагина не должно быть слова `plugin`.
3. Согласуйте имя сборки, каталога и команды плагина — это упрощает загрузку и обновление.
4. Одна стратегия должна решать одну понятную задачу.
5. Уважайте `CancellationToken` во всех длительных и асинхронных операциях.
6. Не журналируйте значения, перечисленные в `context.SecuredVariables`.
7. Возвращайте итог из `Run`; для промежуточных или потоковых записей используйте `context.WriteOutput`.
8. Плагин не должен обращаться к буферу агента напрямую. Для непрерывного задания плагин выдаёт записи через `WriteOutput`, а буфер и отправка задаются в YAML.

## ▶️ Создание проекта плагина

1. Создайте библиотеку классов .NET 10 и задайте `AssemblyName` и `Version` в `.csproj`.
2. Добавьте `Monq.Plugins.Abstractions`, исключив его runtime-assets из публикации.
3. Реализуйте стратегию:

```csharp
public sealed class PluginTaskStrategy : IPluginTaskStrategy
{
    public Task<JsonObject> Run(
        PluginTaskContext context,
        CancellationToken cancellationToken)
    {
        return Task.FromResult(new JsonObject
        {
            ["result"] = "Completed",
        });
    }
}
```

`context.Variables` содержит параметры `with` и `with-secured`, `context.SystemVariables` — системные переменные агента, `context.SecuredVariables` — имена защищённых параметров.

Подробнее: [передача плагину параметров из YAML-скрипта задания](https://github.com/MONQDL/agent-docs/wiki/%D0%9F%D0%B5%D1%80%D0%B5%D0%B4%D0%B0%D1%87%D0%B0-%D0%BF%D0%BB%D0%B0%D0%B3%D0%B8%D0%BD%D1%83-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2-%D0%B8%D0%B7-YAML-%D1%81%D0%BA%D1%80%D0%B8%D0%BF%D1%82%D0%B0-%D0%B7%D0%B0%D0%B4%D0%B0%D0%BD%D0%B8%D1%8F).

4. Зарегистрируйте команду и зависимости:

```csharp
public sealed class PluginTaskBootstrap : IPluginTaskBootstrap
{
    public PluginTask PluginTask { get; } = new(
        "Custom Plugin",
        "customTask",
        typeof(PluginTaskStrategy));

    public void RegisterServiceProvider(
        IServiceCollection services,
        IConfiguration configuration)
    {
        services.AddTransient<PluginTaskStrategy>();
    }
}
```

Собственные сервисы регистрируются в этом же методе. Разрешённые сервисы агента, например `ILogger<T>`, получают через `IProxyServiceProvider`.

## ▶️ Сборка плагина и подключение к **Monq Agent**

1. Опубликуйте проект:

```shell
dotnet publish -c Release
```

2. Скопируйте содержимое каталога `publish` в отдельный каталог внутри пути `Plugins:CSharpPath` из [конфигурации агента](https://docs.monq.ru/docs/guide/data-collect/monq-agent#настройка).
3. [Перезапустите агент](https://docs.monq.ru/docs/guide/data-collect/monq-agent#запуск) и убедитесь, что плагин загружен.
4. Укажите команду плагина в поле `plugin` задания:

```yaml
name: Custom Task
jobs:
- name: Custom Job
  steps:
  - plugin: customTask
    with:
      value: example
    outputs:
      result: $._outputs.result
  artifacts:
  - type: logs
    send-to: monq
    data: $.outputs.result
```

Потоковые плагины запускаются через `continuous-jobs`; пример приведён в README `BufferedFileReaderPlugin`.

## ℹ️ Пошаговые руководства

- [[Создание плагина для отправки логов (событийной информации)]]
- [[Создание плагина для отправки метрик]]
- [[Передача плагину параметров из YAML скрипта задания]]
