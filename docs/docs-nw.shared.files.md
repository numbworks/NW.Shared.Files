# NW.Shared.Files
Contact: numbworks@gmail.com

## Revision History

| Date | Author | Description |
|---|---|---|
| 2024-02-11 | numbworks | Created. |
| 2026-12-22 | numbworks | Last update (v1.0.1). |

## Introduction

`NW.Shared.Files` is a library that provides a collection of adapters to overcome the limits of *System.IO.File* and *System.IO.FileInfo*.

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

## See Also: `contributionguide`

If you would like to contribute to this project, please take a look at the following document first:

- [docs-contributionguide-csharp.md](SeeAlso-contributionguide/docs-contributionguide-csharp.md)

## See Also: `developerguide`

To get started with this project as a developer, please give a look to the following document:

- [docs-developerguide-csharp.md](SeeAlso-developerguide/docs-developerguide-csharp.md)

## See Also: `frameworkfreeze`

To learn more about the "framework freeze" strategy adopted by this project, please have a look at the following document:

- [docs-frameworkfreeze-csharp.md](SeeAlso-frameworkfreeze/docs-frameworkfreeze-csharp.md)

## See Also: `knownissues`

To learn more about some known issues that might have required a workaround to make this project work, please have a look at the following document:

- [docs-knownissues-csharp.md](SeeAlso-knownissues/docs-knownissues-csharp.md)

## See Also: `nwbuilders`

This project includes portions of the `nwbuilders` project, which is documented here:

- [docs-nwbuilders-csharp.md](SeeAlso-nwbuilders/docs-nwbuilders-csharp.md)

## See Also: `nwlaunchers`

This project includes portions of the `nwlaunchers` project, which is documented here:

- [docs-nwlaunchers-csharp.md](SeeAlso-nwlaunchers/docs-nwlaunchers-csharp.md)

## See Also: `nwmakefiles`

This project includes portions of the `nwmakefiles` project, which is documented here:

- [docs-nwmakefiles-csharp.md](SeeAlso-nwmakefiles/docs-nwmakefiles-csharp.md)

## See Also: `responsibleai`

To understand the AI-related guidelines adopted by this project, please give a look to the following document:

- [docs-responsibleai](SeeAlso-responsibleai/docs-responsibleai.md)

## See Also: `userguide`

To get started with this project as a user, please give a look to the following document:

- [docs-userguide-csharp.md](SeeAlso-userguide/docs-userguide-csharp.md)

## Markdown Toolset

Suggested toolset to view and edit this Markdown file:

- [Visual Studio Code](https://code.visualstudio.com/)
- [Markdown Preview Enhanced](https://marketplace.visualstudio.com/items?itemName=shd101wyy.markdown-preview-enhanced)
- [Markdown PDF](https://marketplace.visualstudio.com/items?itemName=yzane.markdown-pdf)