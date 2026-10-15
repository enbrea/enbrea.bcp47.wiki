## Introduction

**Enbrea.Bcp47** is a .NET implementation of [IETF BCP 47](https://www.rfc-editor.org/info/bcp47) for parsing, validating, inspecting, normalizing, building, and matching language tags and language ranges.

The repository contains two packages:

+ `Enbrea.Bcp47` provides registry-independent BCP 47 support based on [RFC 5646](https://www.rfc-editor.org/rfc/rfc5646) and [RFC 4647](https://www.rfc-editor.org/rfc/rfc4647)
+ `Enbrea.Bcp47.Iana` adds validation and metadata based on a bundled snapshot of the [IANA Language Subtag Registry](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry)

Both packages support `.NET 10`, `.NET 9` and `.NET 8`.

## Installation

Install the core package from [NuGet](https://www.nuget.org/packages/Enbrea.Bcp47) using the .NET CLI:

```bash
dotnet add package Enbrea.Bcp47
```

Or using the Package Manager Console in Visual Studio:

```powershell
Install-Package Enbrea.Bcp47
```

Or add the package reference directly to your project file:

```xml
<ItemGroup>
  <PackageReference Include="Enbrea.Bcp47" Version="x.y.z" />
</ItemGroup>
```

Replace `x.y.z` with the desired package version.

For registry-aware validation and registry metadata, install the [IANA package](https://www.nuget.org/packages/Enbrea.Bcp47.Iana) instead:

```bash
dotnet add package Enbrea.Bcp47.Iana
```

`Enbrea.Bcp47.Iana` depends on `Enbrea.Bcp47`, so installing it automatically includes the core package.

## Quick start

Types from the core package are located in the `Enbrea.Bcp47` namespace:

```csharp
using Enbrea.Bcp47;
```

Parse a language tag:

```csharp
var tag = LanguageTag.Parse("zh-Hans-CN");

Console.WriteLine(tag.Language); // zh
Console.WriteLine(tag.Script);   // Hans
Console.WriteLine(tag.Region);   // CN
Console.WriteLine(tag);          // zh-Hans-CN
```

`Value` preserves the original input, while `ToString()` returns the normalized representation:

```csharp
var tag = LanguageTag.Parse("ZH-hans-cn");

Console.WriteLine(tag.Value);      // ZH-hans-cn
Console.WriteLine(tag.ToString()); // zh-Hans-CN
```

A language tag can also be constructed using the fluent builder:

```csharp
var tag = new LanguageTagBuilder()
    .Language("de")
    .Region("DE")
    .Variant("1901")
    .Build();

Console.WriteLine(tag); // de-DE-1901
```

Language ranges are parsed separately because RFC 4647 ranges are not the same thing as language tags:

```csharp
var range = LanguageRangeParser.Parse("de-*-DE");
```

They can be used for filtering and lookup:

```csharp
var tags = new[]
{
    LanguageTag.Parse("de-DE"),
    LanguageTag.Parse("de-Latn-DE"),
    LanguageTag.Parse("en-US")
};

var matches = range.ExtendedFilter(tags);
```

For IANA-aware validation, add the companion namespace:

```csharp
using Enbrea.Bcp47.Iana;

var tag = LanguageTag.Parse("de-DE");

if (tag.IsValidAgainstIanaRegistry())
{
    // All applicable registry-controlled subtags are registered or reserved.
}
```

## Using Enbrea.Bcp47

+ [[Parsing and Validation]]
+ [[Building Language Tags]]
+ [[Language Ranges]]
+ [[Language Tag Matching]]
+ [[IANA Validation]]

## Advanced Topics

+ [[IANA Registry]]
+ [[Normalization and Equality]]
+ [[API Overview]]

## Standards and registries

+ [BCP 47](https://www.rfc-editor.org/info/bcp47) > Tags for Identifying Languages
+ [RFC 5646](https://www.rfc-editor.org/rfc/rfc5646) > Tags for Identifying Languages
+ [RFC 4647](https://www.rfc-editor.org/rfc/rfc4647) > Matching of Language Tags
+ [IANA Language Subtag Registry](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry)

## Releases

+ [Enbrea.Bcp47 on NuGet](https://www.nuget.org/packages/Enbrea.Bcp47/)
+ [Enbrea.Bcp47.Iana on NuGet](https://www.nuget.org/packages/Enbrea.Bcp47.Iana/)
+ [Changelog](https://github.com/enbrea/enbrea.bcp47/blob/develop/CHANGELOG.md)
