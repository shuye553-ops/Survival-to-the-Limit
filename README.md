# Survival to the Limit / 极尽求生

Unity 6.3 (`6000.3.24f1`) 3D URP 双人协作游戏项目。

## Open the project

Open the repository root with:

`H:\Unity\Unity Hub\6000.3.24f1\Editor\Unity.exe`

Project root:

`F:\GameDev\Survival-to-the-Limit`

## Project layout

- `Assets/_Project/Scenes` — project scenes; `Main.unity` is the initial scene.
- `Assets/_Project/Scripts` — runtime and editor scripts when they are needed.
- `Assets/_Project/Prefabs` — reusable prefabs.
- `Assets/_Project/Art` — project art assets.
- `Assets/_Project/Audio` — project audio assets.
- `Assets/_Project/Materials` — project materials.
- `Assets/_Project/UI` — UI assets.
- `Assets/Settings` — URP settings from the official Unity template.

The initial `Main` scene contains only the template camera, directional light and global volume. Gameplay has not been added.

## Git and Unity version control

The project uses visible `.meta` files, Force Text serialization, LF text files and Unity YAML merge rules. Git LFS is reserved for common large binary source assets such as PSD, FBX, Blend, audio, video and EXR/TIFF files; PNG/JPG files are not tracked with LFS by default.

On a new machine, run from the repository root:

```powershell
git lfs install --local
git config --local merge.unityyamlmerge.name "Unity SmartMerge"
git config --local merge.unityyamlmerge.driver '"H:/Unity/Unity Hub/6000.3.24f1/Editor/Data/Tools/UnityYAMLMerge.exe" merge -p %O %B %A %A'
```

## Two-person AI workflow

- `main` is the only formal version.
- Use `feature/<short-name>` for new work and `fix/<short-name>` for repairs.
- Push the branch and merge through a Pull Request after Unity validation.
- Do not push directly to `main`.
- Codex and ZCode should state the changed scope and validation result in each PR.
- Git worktree is optional advanced tooling for future single-machine parallel work, not the default workflow.

See `AGENTS.md` for the shared Codex/ZCode rules.

## Machine setup notes

- ZCode machine (2026-09-12): Unity `6000.3.24f1` installed at `F:/ai/Unity/Editor/6000.6.0f1/6000.3.24f1/Editor`; UnityYAMLMerge driver configured with this local path. Connectivity test branch: `chore/zcode-collaboration-test`.
