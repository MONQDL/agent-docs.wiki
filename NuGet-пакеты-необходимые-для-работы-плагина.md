> [!NOTE] 
> Страница в разработке.

## Список NuGet пакетов используемых **Monq Agent'ом**.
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

Если ваш пользовательский плагин использует какие-нибудь из этих пакетов с такими же версиями, их необходимо исключить из публикации во избежание конфликтов. Надо указать свойства Private = false и ExcludeAssets = runtime для всех таких пакетов.
``` xml
<PackageReference Include="*название пакета*" Version="*версия пакета*">
  <Private>false</Private>
  <ExcludeAssets>runtime</ExcludeAssets>
</PackageReference>
```