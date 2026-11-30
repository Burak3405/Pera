[Türkçe](README.md) · **English**

# Pera

Pera is a drag-and-wheel file conversion and editing app for Windows. It is still in development.

Pera is derived from and inspired by Orkun Işıtmak's open-source [Nashi](https://github.com/orkunisitmak/nashi-app) project. It has no official connection to Nashi.

## What it does

27 tools and 46 input formats: image, video, audio, PDF, Office document, archive and subtitle conversion; cropping, markup, redaction, QR reading, PDF editing and media downloads from the web. Conversion and editing run on your computer; your original files are never changed, Pera saves a new copy.

Media and office tools (FFmpeg, yt-dlp, Deno, LibreOffice) are downloaded from their official sources and verified on first launch via **Finish setup → Download missing tools**. Details: [tools, versions and licenses](docs/dependencies.md) (in Turkish).

The interface is available in English and Turkish. English is the default; you can switch in **Settings → General → Language**.

## Download and install

1. Download the latest `Pera-Windows-x64.zip` from the [Releases](https://github.com/Burak3405/Pera/releases) page.
2. Extract the ZIP to any folder and run `Pera.exe`. No installation is needed.
3. Because Pera is unsigned, Windows may show a "Windows protected your PC" warning on first launch. Click **More info → Run anyway** to open it.

Pera does not update itself. When a new version comes out, download the new ZIP from the Releases page and replace the old folder; your settings and library live in `%LOCALAPPDATA%\Pera`, so they are kept. To hear about new versions, choose **Watch → Custom → Releases** on GitHub.

## Shortcuts

- **While dragging:** While dragging a file in any app, **Ctrl** opens the tools wheel, **Shift** the convert wheel and **Alt** the file actions wheel. The keys can be changed in Settings → General. Every option is explained in the app under **Tools & shortcuts → Wheel guide**.
- **Inside Pera:** **Ctrl+O** choose files, **Ctrl+V** paste files/text/images/links, **Ctrl+Space** open the wheel for the selected files, **Ctrl+1 / Ctrl+2** Home / Library, **Ctrl+F** search, **Ctrl+Shift+D** download a copied link. In the list on the Home page, **Delete** removes the selected files from the list without deleting the originals.
- **In the media editor:** **Space** play/pause, **Left/Right** one second, **Shift+Left/Right** one frame, **I/O** range start/end, **Shift+Space** play the selected range.
- **When cropping:** Drag to select, **Shift** locks the aspect ratio, **Enter** saves.

In Settings → General you can list, separated by commas, the apps in which the wheel and shortcuts should pause (e.g. `Photoshop, CalculatorApp`). Pera can keep running in the system tray.

## Your data

Settings, the library and downloaded tools are kept in `%LOCALAPPDATA%\Pera`, outside the app folder. The library stores the last 50 jobs and pasted files. Pera does not watch the clipboard in the background and sends no analytics.

## Building

Requirements: Windows 10/11 x64 and the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0).

```powershell
dotnet publish windows/Pera.Windows -c Release -o build/windows/Pera
```

The output is a self-contained folder; open it with `build/windows/Pera/Pera.exe`. No separate .NET install is needed.

Engine and safety checks:

```powershell
dotnet run --project windows/Pera.Verify -c Release
```

## Folders

- `windows/` — the app (`Pera.Windows`), shared engine (`Pera.Core`) and checks (`Pera.Verify`)
- `Resources/` — icons, sounds, format catalog, Turkish UI strings (`Localization/`), the Pages converter script and licenses
- `Reference/` — archive and document samples for testing
- `docs/` — tool and license information

## License

The source code is licensed under [MIT](LICENSE). Original copyright belongs to Orkun Işıtmak and the Nashi contributors. Third-party component licenses are in `Resources/licenses/`, `windows/licenses/` and `windows/THIRD-PARTY-NOTICES.txt`.
