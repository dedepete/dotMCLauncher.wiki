# Как работает официальный лаунчер

## Кратко о работе
Сперва лаунчер [работает со списком версий](#Работа-со-списком-версий), доступных к загрузке с сервера. Если список отсутствует или [не соответствует по ключевым параметрам списку на сервере](#Проверка-актуальности-списка-версий), то происходит загрузка или [создание нового](#Создание-нового-списка-версий) с последующим [сохранением в файл](#Сохранение-списка-профилей).  
Далее лаунчер [работает со списком профилей](#Работа-со-списком-профилей). Происходит [считывание списка](#Считывание-списка-профилей) из файла со списком профилей, и если файл отсутствует или повреждён, то происходит [создание нового списка](#Создание-списка-профилей) с одним базовым профилем с последующим [сохранением в файл](#Сохранение-списка-профилей). Пользователь может добавлять, [редактировать](#Получение-профиля-из-списка), и [удалять](#Удаление-профиля-из-списка) профили из списка.  
В профиле [хранится конфигурация](#Работа-с-профилем) запуска игры, в том числе и сведения о выбранной версии игры. Можно сказать, что лаунчер запускает определённый профиль игры.  
Пользователь решает запустить игру с указанной версией игры и конфигурацией. Лаунчер [проверяет наличие и целостность файлов](#Проверка-файлов-версии-игры) версии игры, библиотек, ресурсов игры и при необходимости производит скачивание необходимых файлов. Происходит [формирование строки запуска](#Построение-командной-строки) из исполняемого файла среды Java и аргументов.  
 
## Оглавление

* [Работа со списком версий](#Работа-со-списком-версий)  
    * [Считывание списка версий](#Считывание-списка-версий)  
    * [Проверка актуальности списка версий](#Проверка-актуальности-списка-версий)  
    * [Создание нового списка](#Создание-нового-списка-версий)  
    * [Сохранение списка версий](#Сохранение-списка-версий)  
* [Работа со списком профилей](#Работа-со-списком-профилей)  
    * [Важные примечания](#Важные-примечания)  
    * [Считывание списка профилей](#Считывание-списка-профилей)  
    * [Создание списка профилей](#Создание-списка-профилей)  
    * [Добавление нового профиля в список](#Добавление-нового-профиля-в-список)  
    * [Получение профиля из списка](#Получение-профиля-из-списка)  
    * [Удаление профиля из списка](#Удаление-профиля-из-списка)  
    * [Сохранение списка профилей](#Сохранение-списка-профилей)
* [Работа с профилем](#Работа-с-профилем)
* [Запуск игры](#Запуск-игры)  
    * [Получение, хранение и работа манифеста версии](#Получение,-хранение-и-работа-манифеста-версии)  
    * [Проверка файлов версии игры](#Проверка-файлов-версии-игры)
    * [Построение командной строки](#Построение-командной-строки)

## Работа со списком версий

### Считывание списка версий

```csharp
dotMCLauncher.Versioning.RawVersionListManifest versionList = 
                                            dotMCLauncher.Versioning.RawVersionListManifest.ParseList(fileContents);
```
`string fileContents` - содержимое файла или ответа сервера со списком доступных к загрузке версий.

### Проверка актуальности списка версий

При запуске лаунчера происходит считывание файла с сервера и сравнение некоторых параметров (последних снапшота, релиза и количества версий в списке) с существующим:

```csharp
if (remoteManifest.Versions.Count == localManifest.Versions.Count &&
    remoteManifest.LatestVersions.Release == localManifest.LatestVersions.Release &&
    remoteManifest.LatestVersions.Snapshot == localManifest.LatestVersions.Snapshot) {
    //...
}
```
`dotMCLauncher.Versioning.RawVersionListManifest remoteManifest` - список версий с сервера;  
`dotMCLauncher.Versioning.RawVersionListManifest localManifest` - список версий с сервера.

Далее происходит сохранение более "свежего" списка.

### Создание нового списка версий
Если список создаётся с нуля, то необходимо создать новое представление `RawVersionListManifest` и в его `public List<RawVersionListManifestEntry> Versions` задать свой список. Информация о последних версиях хранится в `public RawVersionListManifestLatest LatestVersions` и задаётся вручную через `public string Snapshot` и `public string Release`.

### Сохранение списка версий
Для удобства преобразования `RawVersionListManifest` в текст реализован `public override string ToString()`, результат которого сохраняется в JSON-файл.

## Работа со списком профилей

### Важные примечания
Список профилей представляет собой словарь, в котором ключ – это уникальный идентификатор конкретного профиля, а значение – профиль.
После считывания списка профиля происходит ассоциация ключей словаря с идентификаторами профилей.  
Для корректной работы в словаре должен быть хотя бы один профиль!

### Считывание списка профилей

```csharp
dotMCLauncher.Profiling.ProfileManager profileManager = 
                                               dotMCLauncher.Profiling.ProfileManager.Parse(fileContents);
```

`string fileContents` - содержимое файла со списком профилей.

### Создание списка профилей

Можно использовать метод ниже или инициализировать новый `ProfileManager` и [добавить новый профиль](#Добавление-нового-профиля-в-список).

```csharp
dotMCLauncher.Profiling.ProfileManager profileManager = new ProfileManager {
    new dotMCLauncher.Profiling.LauncherProfile {
        Name = profileName,
        Created = dateTime,
        Type = profileType
    }
};
```

`string profileName` - название базового профиля, можно не задавать, если задан `profileType` в состоянии `RELEASE` или `SNAPSHOT`, но тогда лаунчер должен будет подставить шаблонное название;  
`System.DateTime dateTime` - временная отметка о времени создания профиля, обычно имеет значение `System.DateTime.Now`;  
`dotMCLauncher.Profiling.LauncherProfileType profileType` - влияет на то, как будет отображаться профиль.

### Добавление нового профиля в список

Добавить профиль можно одним из способов ниже. От сложного к простому.

1. `profileManager.Add(id, profile)` - добавляет новый профиль с указанным идентификатором. Если идентификатор присутствует в словаре, то будет выдана ошибка;
2. `profileManager.Add(profile, out id)` - добавляет новый профиль и возвращает присвоенный ему уникальный идентификатор в `id`;
3. `profileManager.Add(profile)` - добавляет новый профиль. Уникальный идентификатор присваивается автоматически.

`dotMCLauncher.Profiling.ProfileManager profileManager` - заранее инициализированный список;  
`dotMCLauncher.Profiling.LauncherProfile profile` - новый профиль;  
`string id` - идентификатор профиля, по которому его впоследствии можно будет получить из библиотеки.

### Получение профиля из списка

Так как `dotMCLauncher.Profiling.ProfileManager` представляет собой словарь, то работать с нужным профилем можно по ключу:

```csharp
dotMCLauncher.Profiling.LauncherProfile profile = profileManager[id];
```

Кроме того, существует "безопасный" способ получить ключ: 

```csharp
dotMCLauncher.Profiling.LauncherProfile profile;
if (profileManager.TryGetValue(id, out profile)) {
    // профиль с указанным идентификатором есть в словаре
} else {
    // профиль с указанным идентификатором отсутствует в словаре
}
```

`dotMCLauncher.Profiling.ProfileManager profileManager` - заранее инициализированный список;  
`dotMCLauncher.Profiling.LauncherProfile profile` - профиль, с которым мы хотим работать;  
`string id` - идентификатор профиля, под которым он хранится в словаре.

### Удаление профиля из списка

Удалить профиль можно одним из способов ниже. От сложного к простому.

1. `profileManager.Remove(id, profile)` - удаляет профиль по его идентификатору и сущности;
2. `profileManager.Remove(profile)` - аналогично предыдущему, идентификатор берётся из профиля, поэтому очень важно, чтобы он соответствовал ключу в словаре;
3. `profileManager.Remove(keyValuePair)` - удаляет профиль из списка по его идентификатору, который берётся из ключа;
4. `profileManager.Remove(id)` - удаляет профиль по его идентификатору.

`dotMCLauncher.Profiling.ProfileManager profileManager` - заранее инициализированный список;  
`dotMCLauncher.Profiling.LauncherProfile profile` - профиль под удаление;  
`string id` - идентификатор профиля, под которым он хранится в словаре.

### Сохранение списка профилей

Для удобства преобразования `ProfileManager` в текст реализованы `public string ToJson()`, `public string ToJson(Newtonsoft.Json.Formatting formatting)` и `public string ToJson(Newtonsoft.Json.Formatting formatting, Newtonsoft.Json.JsonSerializerSettings settings)`.

Для вопросам по работе с компонентами Newtonsoft.Json см. [соответствующую документацию](https://www.newtonsoft.com/json/help/html/Introduction.htm).

## Работа с профилем

Профили используются для хранения конфигурации запуска игры. Это упрощает создание отдельных клиентов, тестирование версий и т.п.  

| Свойство                | Тип                         | Описание |
|-------------------------|-----------------------------|----------| 
| `Id`                    | `string`                    | Идентификатор профиля. *Только для чтения* <br><br> Можно изменить при помощи `profileManager.ChangeProfileId(oldId, newId)` | 
| `Name`                  | `string`                    | Название профиля <br><br> Может быть пустым, тогда для названия профиля используется либо заранее заготовленный текст в зависимости от выбранного `Type`, либо `Id` | 
| `Icon`                  | `LauncherProfileIcon.Icon`  | Иконка, отображаемая в официальном лаунчере | 
| `Type`                  | `LauncherProfileType`       | Тип профиля. Используется для визуального представления профиля и сокращении количества применяемых настроек <br> `RELEASE` - профиль предназначен для запуска последней релизной версии <br> `SNAPSHOT` - профиль предназначен для запуска последней предварительной (snapshot) версии <br> `CUSTOM` - профиль использует свою конфигурацию запуска | 
| `LastVersionId`         | `string`                    | Идентификатор последней запущенной (выбранной) версии <br><br> Может быть пустым, если для `Type` установлено значение отличное от `CUSTOM` | 
| `Resolution`            | `LauncherProfileResolution` | Информация о предпочитаемом размере окна | 
| `Created`               | `DateTime`                  | Отметка о создании профиля |
| `LastUsed`              | `DateTime`                  | Отметка о последнем выборе этого профиля  <br><br> Используется для определения лаунчером последнего выбранного профиля |
| `GameDirectory`         | `string`                    | Рабочая папка игры <br><br> Если `null` или `string.Empty`, используется значение по-умолчанию лаунчера | 
| `JavaDirectory`         | `string`                    | Вопреки названию, путь до исполняемого файла среды Java (`\bin\java.exe`) <br><br> Если `null` или `string.Empty`, используется значение по-умолчанию лаунчера | 
| `JavaArguments`         | `string`                    | Аргументы, передаваемые исполняемому файлу Java <br><br> Если `null` или `string.Empty`, используется значение по-умолчанию лаунчера | 
| `LogConfiguration`      | `string`                    | _Реализован для совместимости. Назначение неизвестно_ |
| `IsLogConfigurationXml` | `bool`                      | _Реализован для совместимости. Назначение неизвестно_ |

## Запуск игры

Сведения о файлах игры, таких как JAR-файл версии, библиотеки и ресурсы хранятся в так называемом манифесте версии, который необходимо загрузить в первую очередь.

### Получение, хранение и работа манифеста версии

Ссылку на загрузку манифеста версии можно получить из списка версий.

```csharp
dotMCLauncher.Versioning.RawVersionListManifestEntry manifest = versionList.GetVersion(id);
```

`dotMCLauncher.Versioning.RawVersionListManifest versionList` - список версий, полученный с сервера;
`string id` - идентификатор версии, манифест который необходимо получить.

`dotMCLauncher.Versioning.RawVersionListManifestEntry` содержит в себе переменную `string ManifestUrl`, которая является ссылкой на загрузку манифеста версии, содержащегося в JSON-файле.  

Под одну версию выделяется одна директория. Таким образом, это должно выглядеть следующим образом

```
- versions
 \- version1
   \- version1.json
 \- version2
   \- version2.json
 ...
```

Содержимого этого файла необходимо десериализировать в манифест.

```csharp
dotMCLauncher.Versioning.VersionManifest versionManifest = dotMCLauncher.Versioning.VersionManifest.ParseFromDirectory(directoryInfo);
```

`System.IO.DirectoryInfo directoryInfo` - `DirectoryInfo` директории версии игры.

### Проверка файлов версии игры

Версии могут наследовать некоторые свойства других версий (например, Minecraft Forge наследует библиотеки версии, под которую создавался), поэтому в первую очередь необходимо убедиться в том, что родительская версия доступна к работе. Выполнять проверку необходимо до тех пор, пока `InheritsFrom` не станет `null`. Это будет означать, что мы добрались до основной версии.

```
if (versionManifest.InheritsFrom != null) {
    // Версия нуждается в загрузке свойств своего родителя
    versionManifest = dotMCLauncher.Versioning.VersionManifest.ParseFromDirectory(directoryInfo, parseParent);
} else {
    // Версия является самостоятельной
}
```

`dotMCLauncher.Versioning.VersionManifest versionManifest` - манифест, в котором свойства родителя ещё не наследуются;
`System.IO.DirectoryInfo directoryInfo` - `DirectoryInfo` директории версии игры;
`bool parseParent` - `true` включает наследование свойств, избавляя от ручной работы по их комбинированию. В наследуемых версиях родитель становится доступен через `VersionManifest InheritableVersionManifest`.

Как правило, необходимо загружать только один JAR-файл версии, который находится в последнем родителе.

Получить ссылку на загрузку можно так:

```csharp
string url = lastParentVersionManifest.GetClientDownloadUrl();
```

Получить информацию о библиотеках можно следующим образом:

```csharp
StringBuilder librariesToUse = new StringBuilder();

RuleConditions conditions = new RuleConditions {
    OsConditions = new OsConditions {
        Name = "windows",
        Version = "^10\\."
    }
};

foreach (Library library in selectedVersionManifest.Libraries.Where(lib =>
                    lib.IsAllowed(conditions) ||
                    lib.IsAllowed(conditions) && lib.IsNativesFor("windows"))) {
    librariesToUse.Append(pathToLibrariesDirectory +
                    @"\" +
                    library.Path.Replace('/', '\\') + ";");
}

// JAR-файл версии является библиотекой тоже
librariesToUse.Append(string.Format(@"{0}\{1}\{1}.jar",
                pathToVersionDirectory,
                selectedVersionManifest.VersionId));
```

_TODO: Дописать про загрузку ресурсов_

### Построение командной строки

```csharp
Dictionary<string, string> gameArgumentDictionary, jvmArgumentDictionary;

try {
    javaArguments =
                    (selectedProfile.JavaArguments ?? launcherDefaultJvmArguments) + " ";

    JObject properties = new JObject {
        new JProperty("dotMCLauncher", new JArray("dotMCLauncher"))
    };

    selectedVersionManifest = VersionManifest.ParseFromDirectory(new DirectoryInfo(versionDirectoryPath)));

    gameArgumentDictionary = new Dictionary<string, string> {
        {
            "auth_player_name", playerName
        }, {
            "version_name", selectedVersionManifest.VersionId
        }, {
            "game_directory", workingDirectory
        }, {
            "assets_root", assetsRoot
        }, {
            "game_assets", legacyAssetsDirectory
        }, {
            "assets_index_name", selectedVersionManifest.GetBaseAssetsId()
        }, {
            "version_type", selectedVersionManifest.ReleaseType
        }, {
            "auth_session", authSession
        }, {
            "auth_access_token", authAccessToken
        }, {
            "auth_uuid", authUuid
        }, {
            "user_properties",
            properties.ToString(Formatting.None)
        }, {
            "user_type", "offline"
        }
    };
    jvmArgumentDictionary = new Dictionary<string, string> {
        {
            "natives_directory", nativesDirectory)
        }, {
            "launcher_name", "dotMCLauncher"
        }, {
            "launcher_version", "dotMCLauncher"
        }, {
            "classpath", librariesToUse.ToString()
        }
    };

} catch (Exception exception) {
    if (exception is VersionManifestNotFoundException || exception is VersionManifestCorruptedException ||
        exception is IOException) {
        throw;
    }

    throw new Exception("Caught an unhandled exception during arguments initialization.", exception);
}

string gameArguments, jvmArguments;

try {
    if (selectedVersionManifest.Type == VersionManifestType.V2) {
        RuleConditions requiredRule = new RuleConditions {
            OsConditions = new OsConditions {
                Name = "windows",
                Version = "^10\\."
            }
        };

        try {
            if (selectedProfile.Resolution != null &&
                (selectedProfile.Resolution.Width != 854 || selectedProfile.Resolution.Height != 480)) {
                requiredRule.FeatureConditions = new FeatureConditions {
                    IsForCustomResolution = true
                };
                gameArgumentDictionary.Add("resolution_width",
                    selectedProfile.Resolution.Width.ToString());
                gameArgumentDictionary.Add("resolution_height",
                    selectedProfile.Resolution.Height.ToString());
            }
        } catch (Exception exception) {
            throw new Exception("Caught an exception while checking for resolution arguments.", exception);
        }

        try {
            gameArguments =
                selectedVersionManifest.BuildArgumentsByGroup(ArgumentsGroupType.GAME,
                    gameArgumentDictionary,
                    requiredRule);
            jvmArguments = javaArguments + selectedVersionManifest.BuildArgumentsByGroup(
                               ArgumentsGroupType.JVM,
                               jvmArgumentDictionary,
                               requiredRule);
        } catch (Exception exception) {
            throw new Exception("Caught an exception while adding V2 arguments.", exception);
        }
    } else {
        try {
            string nativesPath =
                Path.Combine(
                    DirectoryProvider.GetSpecialMcDirectory(
                        DirectoryProvider.SpecialClientDirectory.MC_SPECIFIC_VERSION,
                        selectedVersion),
                    "natives");
            nativesPath = nativesPath.Contains(' ') ? $@"""{nativesPath}""" : nativesPath;
            gameArguments = selectedVersionManifest.ArgumentsCollection.ToString(gameArgumentDictionary);
            jvmArguments = javaArguments +
                           $"-Djava.library.path={nativesPath} -cp {(librariesToUse.ToString().Contains(' ') ? $@"""{librariesToUse}""" : librariesToUse.ToString())}";
        } catch (Exception exception) {
            throw new Exception("Caught an exception while adding V1 arguments.", exception);
        }
    }

} catch (Exception exception) {
    throw new Exception("Caught an exception during argument line building.", exception);
}

Console.WriteLine($"Command line to execute: \"{selectedProfile.JavaDirectory ?? launcherDefaultJavaExecutable}\" {jvmArguments} {selectedVersionManifest.MainClass} {gameArguments}");
```