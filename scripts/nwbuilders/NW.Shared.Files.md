# NW.Shared.Files

`NW.Shared.Files` is a library that provides a collection of adapters to overcome the limits of *System.IO.File* and *System.IO.FileInfo*.

## Getting Started

If `/home/nw.shared.files` is the folder in which the `.nupkg` file is located, you can install it using this command:

```cmd
dotnet add package NW.Shared.Files --source /home/nw.shared.files
```

## This Library In Action

The following example demonstrates how to use `IFileManager` and `IFileInfoAdapter` to abstract file system operations within a generic JSON repository;

```csharp
using System;
using System.Text.Json;
using NW.Shared.Files;

public class JsonManager
{
    private readonly IFileManager _fileManager;

    public JsonManager(IFileManager fileManager)
    {
        _fileManager = fileManager;
    }

    public void Save<T>(T obj, IFileInfoAdapter jsonFile)
    {
        string content = JsonSerializer.Serialize(obj);

        _fileManager.WriteAllText(jsonFile, content);
    }

    public T? Load<T>(IFileInfoAdapter jsonFile)
    {
        string content = _fileManager.ReadAllText(jsonFile);

        return JsonSerializer.Deserialize<T>(content);
    }
}

// Usage
IFileManager fileManager = new FileManager();
IFileInfoAdapter jsonFile = fileManager.Create("settings.json");

JsonManager jsonManager = new JsonManager(fileManager);
jsonManager.Save(new { Theme = "Dark", Language = "English" }, jsonFile);
```

By relying on interfaces rather than concrete implementations, the repository remains loosely coupled, making file operations easier to mock, replace, and maintain.

## License
MIT