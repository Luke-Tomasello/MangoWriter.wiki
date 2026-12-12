# Download & Install

## Self-contained build (GitHub Releases)

The simplest way to get MangoWriter is the self-contained Windows (x64) build on the
[**Releases**](https://github.com/Luke-Tomasello/MangoWriter/releases/latest) page.
It includes everything it needs — **no .NET install required**. Download, unzip, and
run `MangoWriter.exe`.

> **Note:** the GitHub release build is **not code-signed**, so Windows SmartScreen
> may warn the first time you run it ("Windows protected your PC" → *More info* →
> *Run anyway*). The signed installer and portable builds from
> [mangowriter.net](https://mangowriter.net/) are the same binaries with an
> Organization Validation (OV) signature and timestamp, which Windows trusts without
> the warning.

## Signed installer (mangowriter.net)

For a signed installer and portable builds, see [mangowriter.net](https://mangowriter.net/).

## Build from source

You'll need Windows x64 with the **.NET 8 SDK** and the Windows Desktop runtime, or
Visual Studio with the **.NET desktop development** workload.

```powershell
git clone https://github.com/Luke-Tomasello/MangoWriter.git
cd MangoWriter
dotnet build MangoWriter.sln -c Release
dotnet run --project MangoWriter.csproj -c Release
```

The build has **no NuGet dependencies** — Argon2 (Isopoh) and SharpZipLib are
included as source. MangoWriter is free software under the **GNU GPL v3 or later**;
see [LICENSE.txt](https://github.com/Luke-Tomasello/MangoWriter/blob/main/LICENSE.txt).
