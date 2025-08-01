Основным пакетом необходимым для создания плагина является `Monq.Plugins.Abstractions`. Его можно установить следующим образом:

* [Установка NuGet пакетов в Visual Studio](https://learn.microsoft.com/ru-ru/nuget/consume-packages/install-use-packages-visual-studio).
* [Установка NuGet пакетов в Visual Studio Code](https://bobbyhadz.com/blog/vscode-install-nuget-package).

После того, как вы установили пакет `Monq.Plugins.Abstractions`, его надо исключить из публикации. Для этого откройте файл проекта *.csproj и укажите свойства `Private = false` и `ExcludeAssets = runtime` для этого пакета.
``` xml
    <PackageReference Include="Monq.Plugins.Abstractions" Version="3.0.0">
      <Private>false</Private>
      <ExcludeAssets>runtime</ExcludeAssets>
    </PackageReference>
```
> [!IMPORTANT]
> Если ваш пользовательский плагин использует какие-нибудь из пакетов .NET и при подключении плагина возникает ошибка несовместимости версий, то их также необходимо исключить из публикации. Укажите свойства Private = false и ExcludeAssets = runtime для всех таких пакетов. При этом версию конфликтных пакетов в плагине лучше указывать без минорного и патч-компонента: ✅8.0.0 ❌8.1.1

``` xml
<PackageReference Include="*название пакета*" Version="*версия пакета*">
  <Private>false</Private>
  <ExcludeAssets>runtime</ExcludeAssets>
</PackageReference>
```