# Survival to the Limit 协作规则

## 项目基线

- Unity 版本固定为 `6000.3.24f1`。
- 项目根目录是当前仓库根目录，不创建重复嵌套目录。
- `main` 是唯一正式版本；本地验证通过后通过 Pull Request 合入。
- 当前阶段不创建玩法、联网、正式游戏系统或未经任务要求的依赖。

## Git 流程

- 常规任务使用 `feature/<short-name>`；修复任务使用 `fix/<short-name>`。
- 禁止直接向 `main` 提交或推送。
- 开始任务前同步 `main`，每个任务只修改自己的分支。
- 提交 Unity 资源时必须同时提交对应的 `.meta` 文件。
- 不提交 `Library`、`Temp`、`Logs`、`obj`、`Build`、`Builds`、`UserSettings`、`.utmp` 或本地 IDE 缓存。
- Git worktree 不是默认流程；只有单台电脑需要同时并行多个任务时才按需使用。

## Unity 协作规则

- 不要在外部文件管理器中单独移动或重命名 Unity 资源；如必须这样做，要同步移动 `.meta`。
- 同一时间避免让两个人修改同一个场景或 Prefab。
- 场景、Prefab 和材质使用文本序列化，并通过仓库中的 Unity YAML 合并规则处理冲突。
- 未经任务明确要求，不修改 `ProjectSettings`、包版本或渲染管线配置。

## Codex / ZCode 约定

- Codex 与 ZCode 使用同一套规则、同一远端仓库和同一 Unity 版本。
- PR 描述必须说明修改范围、验证命令和是否涉及场景/Prefab。
- 发现工作区有不属于当前任务的修改时，先保留并报告，不擅自覆盖或清理。
