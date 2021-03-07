# Как работает официальный лаунчер

## Кратко о работе
Сперва лаунчер [работает со списком версий](#Работа-со-списком-версий), доступных к загрузке с сервера. Если список отсутствует или [не соответствует по ключевым параметрам списку на сервере](#Проверка-актуальности-списка-версий), то происходит загрузка или [создание нового](#Создание-нового-списка-версий) с последующим [сохранением в файл](#Сохранение-списка-профилей).  
Далее лаунчер [работает со списком профилей](#Работа-со-списком-профилей). Происходит [считывание списка](#Считывание-списка-профилей) из файла со списком профилей, и если файл отсутствует или повреждён, то происходит [создание нового списка](#Создание-списка-профилей) с одним базовым профилем с последующим [сохранением в файл](#Сохранение-списка-профилей). Пользователь может добавлять, [редактировать](#Получение-профиля-из-списка), и [удалять](#Удаление-профиля-из-списка) профили из списка.   
 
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