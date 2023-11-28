# Создание пользовательского плагина для **Monq Agent**.
В дополнение к [многочисленным встроенным](https://docs.monq.ru/docs/guide/data-collect/monq-agent#подключение-плагинов) плагинам [**Monq Agent**](docs.monq.ru/docs/guide/data-collect/monq-agent) позволяет создавать и использовать свои собственные пользовательские плагины. Плагин это отдельная [.NET](https://dotnet.microsoft.com/) библиотека которая содержит всю необходимую первичную ETL логику для работы агента с конкретным источником данных, а именно: 
1. Извлечение данных из источника;
2. Преобразование, очистка и обогащение данных, чтобы они соответствовали потребностям дальнейшей обработки в Monq;
3. Загрузка преобразованных данных в Monq с помощью [API потоков данных](https://docs.monq.ru/docs/reference/api/data-streams) для дальнейшей обработки.

Это руководство описывает основные шаги создания такого пользовательского плагина. За более подробным описанием  обращайтесь к [пошаговым руководствам](#tutorials).

* [Предварительные требования](#prerequisites)
* [Создание проекта плагина](#project-create)
* [Сборка и использование](#build-and-use)
* [Список NuGet пакетов используемых **Monq Agent'ом**](#used-packages)

### Предварительные требования {#prerequisites}
**Monq Agent** использует .NET версии 7.0. Соответственно плагины должны быть совместимы с этой платформой. 

### Создание проекта плагина {#project-create}
1. В Visual Studio создайте новый проект и выберите Библиотеку классов (Class Library) на начальной странице в качестве шаблона проекта.
2. В файле проекта (*.csproj для C#, *.vbproj для VB.NET, ...) укажите версию плагина и название сборки.
    ``` xml
    <Version>1.0.0</Version>
    <AssemblyName>customPlugin</AssemblyName>
    ```
3. Добавьте NuGet пакет Monq.Plugins.Abstractions. Однако, его необходимо исключить из публикации во избежание конфликтов. Для этого в файле проекта указать следующие настройки пакета:
    ``` xml
    <PackageReference Include="Monq.Plugins.Abstractions" Version="1.5.0">
      <Private>false</Private>
      <ExcludeAssets>runtime</ExcludeAssets>
    </PackageReference>
    ``` 
    *Аналогичным образом следует исключать все пакеты [используемые агентом](#used-packages).*
4. Создайте новый класс, который будет выполнять задание и имплементируйте в нем интерфейс `Monq.Plugins.Abstractions.IPluginTaskStrategy`. Этот интерфейс содержит только метод `Run` который вызывается **Monq Agent'ом** при получении соответствующего задания.
    ``` cs
    public class PluginTaskStrategy : IPluginTaskStrategy
    {
        public Task<IDictionary<string, object?>> Run(
            IDictionary<string, object?> variables, 
            IEnumerable<string> securedVariables, 
            CancellationToken cancellationToken)
        {
            // Выполнить задачу.
            // Сформировать результат выполнения - taskResult типа IDictionary<string, object?>
            return taskResult;
        }
    }
    ```
5. Добавьте новый класс, который будет выполнять регистрацию сервисов необходимых для выполнения задания и имплементируйте в нем интерфейс `Monq.Plugins.Abstractions.IPluginTaskBootstrap`. Этот интерфейс предназначен для регистрации зависимостей в DI контейнере, прежде всего зависимости от класса `PluginTaskStrategy` созданного на предыдущем шаге.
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
### Сборка и использование {#build-and-use}
1. Для дальнейшего использования плагина необходимо собрать проект со всеми зависимостями (опубликовать). Это можно сделать в **Package Manager Console**, выполнив команду:
    ```
    dotnet publish -c Release
    ```
    *Чтобы открыть **Package Manager Console** перейдите в меню **Tools –> NuGet Package Manager –> Package Manager Console**.*
    Собранный плагин представляет из себя один или несколько *.dll файлов. Обычно при публикации они помещается в директорию /bin/Release/net~/publish.
2. Далее перейдите в директорию с плагинами **Monq Agent**, создайте там новую директорию с названием плагина и скопируйте все файлы плагина (файлы из ~/publish директории). Таким образом, если директория с плагинами расположена по пути `c:\monq-agent\plugins\`, файлы плагина надо положить в директорию `c:\monq-agent\plugins\*customPlugin*`.
*Директория с плагинами указывается в [конфигурационном файле](https://docs.monq.ru/docs/guide/data-collect/monq-agent#настройка) агента. По умолчанию, это файл **monq-agent.conf** который находится в директории с агентом. В этом файле находим свойство `CSharpPath` которое и содержит требуемый путь.*
3. Теперь надо [запустить **Monq Agent**](https://docs.monq.ru/docs/guide/data-collect/monq-agent#запуск) выполнив консольную команду `monq-agent [options] start`. Если агент уже запущен, его надо остановить и запустить заново. Если все предыдущие шаги были выполнены успешно, в консоли вы увидите свой плагин среди остальных загруженных плагинов:
    ``` console
    Loading plugins from c:\monq-agent\plugins...
    [Http Plugin v1.0.0.0] was loaded.
    [Custom Plugin v1.0.0.0] was loaded.
    …
    ```
    Плагин готов к работе.
4. Чтобы запустить свой пользовательский плагин, надо в существующем или новом [потоке данных](https://docs.monq.ru/docs/guide/data-collect/data-streams) на вкладке [конфигурация потока](https://docs.monq.ru/docs/guide/data-collect/data-streams#конфигурация-потока) создать новое [задание](https://docs.monq.ru/docs/guide/data-collect/data-streams#задания) с шаблоном [Default template](https://docs.monq.ru/docs/reference/data-streams-templates/#default-template). В сценарии задания в поле `plugin` укажите название команды вашего пользовательского плагина.
    ``` yaml
    …
    steps:
      - plugin: pluginCommand
    …
    ```

### Список NuGet пакетов используемых **Monq Agent'ом** {#used-packages}
| Название | Версия |
|---|---|
| Monq.Plugins.Abstractions | 1.5.0 |
| Mapster | 7.4.0 |
| Microsoft.AspNetCore.SignalR.Client | 7.0.11 |
| Microsoft.AspNetCore.SignalR.Protocols.NewtonsoftJson | 7.0.11|
| Microsoft.Extensions.Configuration.Ini | 7.0.0|
| Microsoft.Extensions.DependencyModel | 7.0.0|
| Microsoft.Extensions.Hosting | 7.0.1 |
| Microsoft.Extensions.Hosting.Systemd | 7.0.0 |
| Microsoft.Extensions.Hosting.WindowsServices | 7.0.1 |
| Microsoft.Extensions.Http | 7.0.0 |
| Serilog.Extensions.Hosting | 7.0.0 |
| Serilog.Settings.Configuration | 7.0.1 |
| Serilog.Sinks.Console | 4.1.0 |
| Serilog.Sinks.File | 5.0.0 |
| System.Diagnostics.PerformanceCounter | 7.0.0 |
| System.Text.Encoding.CodePages | 7.0.0 |
| System.CommandLine | 2.0.0-beta1.21308.1 |
Если ваш пользовательский плагин также использует какие-нибудь из этих пакетов с такими же версиями, их необходимо исключить из публикации во избежание конфликтов. Надо указать свойства Private = false и ExcludeAssets = runtime для всех таких пакетов.
    ``` xml
    <PackageReference Include="*название пакета*" Version="*версия пакета*">
      <Private>false</Private>
      <ExcludeAssets>runtime</ExcludeAssets>
    </PackageReference>
    ```
### Пошаговые руководства {#tutorials}
[Плагин отправки событийной информации]()
[Плагин отправки метрик]()