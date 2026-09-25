Основной пакет для пользовательского плагина — `Monq.Plugins.Abstractions`. Версия пакета должна совпадать с контрактом установленной версии агента. Для текущего API 4.0 используется:

Инструкции по установке пакетов: [Visual Studio](https://learn.microsoft.com/ru-ru/nuget/consume-packages/install-use-packages-visual-studio) и [Visual Studio Code](https://bobbyhadz.com/blog/vscode-install-nuget-package).

```xml
<PackageReference Include="Monq.Plugins.Abstractions" Version="4.0.0-rev-36038457687">
  <Private>false</Private>
  <ExcludeAssets>runtime</ExcludeAssets>
</PackageReference>
```

`Private=false` и `ExcludeAssets=runtime` не позволяют публиковать рядом с плагином собственную копию контракта, который уже загружен агентом.

Если дополнительный пакет также поставляется вместе с агентом и возникает конфликт версий, исключите его runtime-assets тем же способом:

```xml
<PackageReference Include="Package.Name" Version="10.0.0">
  <Private>false</Private>
  <ExcludeAssets>runtime</ExcludeAssets>
</PackageReference>
```

Обычные прикладные зависимости плагина исключать из публикации не нужно.
