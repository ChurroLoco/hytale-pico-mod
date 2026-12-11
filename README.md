# Pico - Hytale Mod

A minimal Hytale asset-pack scaffold. It contains no gameplay changes yet.

## Repository layout

```text
mod/                     Package-ready Hytale asset pack
  manifest.json          Pack identity and metadata
  Common/
    Items/               Exported models and textures
    Icons/               Exported icons
  Server/
    Item/
      Items/             Item definitions
      Recipes/           Recipe definitions
src/                     Placeholder for future plugin source code
docs/                    Development documentation (not packaged)
source-art/              Editable art projects and originals (not packaged)
dist/                    Generated release archives (ignored by Git)
```

Empty content folders contain `.gitkeep` placeholders so Git preserves them.
Remove these placeholders as you add real content.

## Develop

- Edit `mod/manifest.json` to change the pack name, version, or description.
- Put exported, game-ready visuals in `mod/Common` and gameplay JSON in
  `mod/Server`, following Hytale's asset folder structure.
- Keep editable originals (for example, Blockbench or layered image projects)
  in `source-art`, and development notes in `docs`.
- `src` is reserved for future code. This scaffold is an asset pack, not a
  compiled Java plugin; it intentionally has no `Main` entry point or Java
  build setup. Code in `src` is not currently built or packaged.

## Git LFS

Install [Git LFS](https://git-lfs.com/) before adding assets or cloning this
repository. For each local clone, run:

```powershell
git lfs install --local
git lfs pull
```

The root `.gitattributes` tracks these formats through LFS anywhere in the
repository, including uppercase file extensions:

- Images/textures: PNG, JPG/JPEG, GIF, WebP, BMP, TGA, TIF/TIFF, DDS, KTX/KTX2,
  HDR, EXR, and ICO.
- Audio: WAV, OGG, MP3, FLAC, AIF/AIFF, Opus, and M4A.
- Video: MP4, WebM, MOV, and AVI.
- Fonts: TTF, OTF, WOFF, and WOFF2.
- Source art/models: Photoshop PSD/PSB, Blender BLEND and numbered BLEND
  backups, Blockbench BBMODEL, FBX, and GLB.
- Asset archives: ZIP and 7Z. Generated archives under `dist` remain ignored.

Blockbench `.bbmodel` projects use LFS even though their format is JSON,
since they can embed textures. Hytale `.blockymodel` and `.blockyanim`,
gameplay JSON, SVG, code, and documentation remain ordinary Git text files.

Add and commit assets normally; Git LFS handles the content automatically.
Commit `.gitattributes` alongside assets so other clones use the same rules.
Use `git lfs ls-files` to inspect added assets. These rules do not migrate
existing Git history; any later history migration should be coordinated
with collaborators. Before packaging, use `git lfs pull` to ensure the
working tree contains actual assets rather than LFS pointers.

## Test locally

Copy the contents of `mod` into a `Pico` folder inside
`%APPDATA%\Hytale\UserData\Mods`, then enable the pack in your world's mod
options. The copied folder must have `manifest.json` directly at its root.
Restart/reload the world after making changes; the repository is not
automatically synchronized with the installed copy.

The manifest follows Hytale's documented standalone asset-pack example,
including `IncludesAssetPack: false`; that flag is not needed to turn this
folder into a pack. The pack is empty until you add assets.

## Package

Run from the repository root in PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path .\dist | Out-Null
Compress-Archive -Path .\mod\manifest.json, .\mod\Common, .\mod\Server `
  -DestinationPath .\dist\Pico.zip -Force
```

This puts the manifest, `Common`, and `Server` at the archive root. It does
not include `src`, `docs`, `source-art`, or repository configuration.
The initial archive may contain `.gitkeep` files; remove those placeholders
before publishing a release.

## References

- [Hytale: creating and installing asset packs](https://pre-release.docs.hytale.com/creating-content/asset-packs/)
- [Community asset-system folder reference](https://hytale-docs-mcp.craftserve.com/assets/)
