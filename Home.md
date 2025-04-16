# Документация по написанию плагинов Monq Agent

## ℹ️ Пользовательские плагины для **Monq Agent**.
В дополнение к [многочисленным встроенным](https://docs.monq.ru/docs/guide/data-collect/monq-agent#подключение-плагинов) плагинам, [**Monq Agent**](docs.monq.ru/docs/guide/data-collect/monq-agent) позволяет создавать и использовать свои собственные пользовательские плагины. Плагин это отдельная [.NET](https://dotnet.microsoft.com/) библиотека которая содержит всю необходимую первичную ETL логику для работы агента с конкретным источником данных, а именно: 
1. Извлечение данных из источника;
2. Преобразование, очистка и обогащение данных, чтобы они соответствовали потребностям дальнейшей обработки в Monq;
3. Загрузка преобразованных данных в Monq с помощью [API потоков данных](https://docs.monq.ru/docs/reference/api/data-streams) для дальнейшей обработки.

Данное руководство описывает основные шаги создания такого пользовательского плагина. За более подробными примерами обращайтесь к разделу [Пошаговые руководства](#Пошаговые-руководства).

## ℹ️ Предварительные условия
* Поток данных, куда вы можете добавлять [задания](https://docs.monq.ru/docs/guide/data-collect/data-streams#задания);
* Установленный **Monq Agent** версии 1.4.0 или новее. Чтобы узнать версию агента выполните консольную команду `monq-agent --version`. Актуальную версию можно установить из раздела [Агенты -> Установка](https://docs.monq.ru/docs/guide/data-collect/monq-agent/#подключение-агента).
* **Monq Agent** должен быть [подключен](https://docs.monq.ru/docs/guide/data-collect/monq-agent/#подключение-агента) к вашему потоку данных через координатор;
* Установленная платформа [Visual Studio](https://visualstudio.microsoft.com) или [Visual Studio Code](https://code.visualstudio.com) с установленным пакетом [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit);
* [Пакет SDK для .NET 7](https://dotnet.microsoft.com/en-us/download/dotnet/7.0).

## ⚠️ Общие рекомендации от вендора по проектированию плагинов

1. Команда вызова плагина должна называться так же, как и итоговый DLL-файл собранного плагина;
2. Команда вызова плагина должна быть сформирована в camelCase;
3. В названии команды вызова плагина не должно быть слова "plugin";
4. Плагин должен представлять собой функцию, направленную на выполнение одной конкретной задачи.  
   Соответственно нельзя запускать через плагин различные фоновые процессы и занимать ресурсы на время, большее, чем время непосредственного выполнения команды плагина.
5. В рамках одного проекта и соответственно, в рамках одного собранного DLL-файла, плагин должен содержать только одну команду вызова.

## ▶️ Создание проекта плагина
1. Создайте новый проект библиотеки классов как описано на странице [[Создание нового проекта плагина]]. В файле проекта (*.csproj) укажите версию плагина и название сборки.
В файле проекта **SystemInfoPlugin.csproj** укажите название плагина и версию.
``` xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <Version>1.0.0</Version>
    <AssemblyName>CustomPlugin</AssemblyName>
    …
  </PropertyGroup>
``` 
2. Добавьте в проект NuGet пакет `Monq.Plugins.Abstractions` как описано в разделе [[NuGet пакеты необходимые для работы плагина]].
> [!NOTE] 
> Необходимо исключить из публикации все NuGet пакеты [[используемые агентом|NuGet-пакеты-необходимые-для-работы-плагина#список-nuget-пакетов-используемых-monq-agentом]].
3. Создайте новый класс, который будет выполнять задание и имплементируйте в нем интерфейс `Monq.Plugins.Abstractions.IPluginTaskStrategy`. Этот интерфейс содержит только метод `Run` который вызывается **Monq Agent'ом** при получении соответствующего задания.
    ``` cs
    public class PluginTaskStrategy : IPluginTaskStrategy
    {
        public Task<IDictionary<string, object?>> Run(
            IDictionary<string, object?> variables, 
            IEnumerable<string> securedVariables, 
            CancellationToken cancellationToken)
        {
            // Считать параметры задания из параметра variables.
            // Выполнить задачу.
            // Сформировать результат выполнения - taskResult типа IDictionary<string, object?>.
            return taskResult;
        }
    }
    ```
> [!NOTE] 
> За подробной информацией о том как параметры задания передаются в метод `Run` обратитесь к разделу [Передача плагину параметров из YAML скрипта задания](https://github.com/MONQDL/agent-docs/wiki/%D0%9F%D0%B5%D1%80%D0%B5%D0%B4%D0%B0%D1%87%D0%B0-%D0%BF%D0%BB%D0%B0%D0%B3%D0%B8%D0%BD%D1%83-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2-%D0%B8%D0%B7-YAML-%D1%81%D0%BA%D1%80%D0%B8%D0%BF%D1%82%D0%B0-%D0%B7%D0%B0%D0%B4%D0%B0%D0%BD%D0%B8%D1%8F).
4. Добавьте новый класс, который будет выполнять регистрацию сервисов необходимых для выполнения задания и имплементируйте в нем интерфейс `Monq.Plugins.Abstractions.IPluginTaskBootstrap`. Этот интерфейс предназначен для регистрации зависимостей в DI контейнере, прежде всего зависимости от класса `PluginTaskStrategy` созданного на предыдущем шаге.
``` cs
    public class PluginTaskBootstrap : IPluginTaskBootstrap
    {
        const string Name = "Custom Plugin";
        const string Command = "pluginCommand";
    
        public PluginTask PluginTask => new(Name, Command, typeof(PluginTaskStrategy));

        public void RegisterServiceProvider(IServiceCollection services, IConfiguration configuration)
        {
            services.AddTransient<PluginTaskStrategy>();
            // регистрация прочих сервисов.
        }
    }
```
## ▶️ Сборка плагина и подключение к **Monq Agent**
1. Для дальнейшего использования плагина необходимо собрать проект со всеми зависимостями. Этот процесс детально описан на странице [[Сборка проекта плагина]].
2. Перейдите в директорию с плагинами **Monq Agent**, создайте там новую директорию с названием плагина и скопируйте все файлы плагина (файлы из ~/publish директории). Таким образом, если директория с плагинами расположена по пути `c:\monq-agent\plugins\`, файлы плагина надо положить в директорию `c:\monq-agent\plugins\*customPlugin*`.
> [!NOTE] 
> Директория с плагинами указывается в [конфигурационном файле](https://docs.monq.ru/docs/guide/data-collect/monq-agent#настройка) агента. По умолчанию, это файл **monq-agent.conf** который находится в директории с **Monq Agent**. В этом файле находим свойство `CSharpPath` которое и содержит требуемый путь.
3. [Запустите **Monq Agent**](https://docs.monq.ru/docs/guide/data-collect/monq-agent#запуск) выполнив консольную команду `monq-agent start`. Если агент уже запущен, его надо остановить и запустить заново. Если все предыдущие шаги были выполнены успешно, в консоли вы увидите название своего плагина среди остальных загруженных плагинов:
```
c:\monq-agent>monq-agent start
Loading plugins from c:\monq-agent\plugins\...
[Http Plugin v1.3.3.0] was loaded.
[Custom Plugin v1.0.0.0] was loaded.
…
N plugins was loaded.
```
Плагин готов к работе.

4. Перейдите в свой существующий или новый [поток данных](https://docs.monq.ru/docs/guide/data-collect/data-streams) на вкладке [конфигурация потока](https://docs.monq.ru/docs/guide/data-collect/data-streams#конфигурация-потока) создать новое [задание](https://docs.monq.ru/docs/guide/data-collect/data-streams#задания) с шаблоном [Default template](https://docs.monq.ru/docs/reference/data-streams-templates/#default-template). В сценарии задания в поле `plugin` укажите название команды вашего пользовательского плагина.
``` yaml
name: *You Task Name*
jobs:
  - name: *Your Job Name*
    steps:
      - plugin: pluginCommand
        with:
            streamKey: $.vars.stream.key
            *Список прочих необходимых параметров*
            …
```
В поле Агент (Agent)  выберите метку вашего агента.
Сохраните это задание и запустите.
Убедитесь что поток запущен.
5. После запуска задания в консоли **Monq Agent** должны появиться логи показывающие что агент получил задание.
```
[2023-11-29 13:31:48 +03:00 INF]  Task received 11a978eb-bb95-456c-b486-81a4e0914b84 - *You Task Name*. Owner: Stream *Your stream Id*.
```
Если задание выполнилось успешно в консоли агента будет следующая запись.
```
[2023-11-29 13:31:48 +03:00 INF]  Agent task 11a978eb-bb95-456c-b486-81a4e0914b84 was completed with result: Ok. Details:
```


## ℹ️ Пошаговые руководства
* [[Создание плагина для отправки логов (событийной информации)]]
* [[Создание плагина для отправки метрик]]