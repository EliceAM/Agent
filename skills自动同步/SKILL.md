### Skill Sync Safety
- **PowerShell/SSH Safety**: Never use PowerShell double-quoted here-strings (`@"..."@`) with bash `$var` or `rm -rf`; use single-quoted `@'...'@` or `-EncodedCommand` / `scp` + LF normalization.
- **Protect `antigravity-cli` State**: Only write under `~/.gemini/config/skills/` (and `~/.gemini/config/.secrets.key`). Never touch `~/.gemini/antigravity-cli/` (`installation_id`, OAuth tokens).
- **Hub-Only Sync (No Peer Client Sync)**: **Never** manually sync skills to any other `agy` client (e.g. Win11 VM or other hosts). LAN devices sync **only** Local <-> NAS; remote/WAN devices sync **only** Local <-> `gdrive:` via Section 4 (`skill-sync.sh` / `skill-sync.ps1`). Verify `agy remote-control status` stays `active` on CT 102.

## 4. Skill 自动同步与回写规则（内外网自适应）

- **同步原则（严禁客户端互推）**：更新 Skill 后**不再手动同步到任何其他 `agy` 客户端**；内网设备仅做 **本地 <-> NAS** 同步，外网/Remote 设备仅做 **本地 <-> `gdrive:`** 同步（由 Unraid `rclone` 容器每 300s 负责 NAS <-> `gdrive:` 双向汇总，其他客户端在下次加载时自动 `pull`）。
- **同步源**：内网 NAS `\\192.168.10.18\positive\backup\rclone\Agent\agy\skills`（Linux 未挂载 `/mnt/nas` 时自动走 `rclone :smb` 以 `eliceam` `1000:100` 读写）；外网 Remote `gdrive:rclone/Agent/agy/skills`（Linux 未装 `rclone` 但有 `gdrive` CLI + `jq` 时自动回退为 `REMOTE-GDRIVE`，默认目录 ID `1l00ypEaY1fR5BdfNe8q5uDeoektaXMU8`，支持 `GDRIVE_SKILLS_FOLDER_ID` 覆盖与限流退避重试）。
- **本地目录**：`~/.gemini/config/skills`（可通过环境变量 `LOCAL_SKILLS_DIR` 覆盖）。
- **调用脚本**：
  - **Linux/macOS**：`~/.gemini/config/skills/homelab-network/scripts/skill-sync.sh <pull|push> <skill_dir>`
  - **Windows**：`powershell -NoProfile -ExecutionPolicy Bypass -File "$env:USERPROFILE\.gemini\config\skills\homelab-network\scripts\skill-sync.ps1" <pull|push> <skill_dir>`

1. **加载 Skill 前的更新检测（每轮对话最多执行一次）**：
   - 运行 `pull <skill_dir>`（自动排除 `__pycache__`/`*.pyc`，远端无 `SKILL.md` 时中止防误删，Linux 自动恢复 `scripts/` 可执行位）。
   - 输出 `NO_CHANGE (<MODE>)` -> 直接沿用当前内容，无需重读；输出 `UPDATED (<MODE>)` -> 立即重读最新 `SKILL.md`（严格以新内容为准），且本轮不再重复检测。
2. **Learn / 新建或修改 Skill 后的自动回写**：
   - 保存修改后立刻执行定向推送 `push <skill_dir>`（**仅同步发生变动的单个目录**，避免误覆盖其他 Skill；内网只写 NAS，外网写 Google Drive）。
   - 仅当退出码为 `0` 且输出 `PUSHED (<MODE>)` 后再向用户汇报已同步；若失败，明确提示网络、`rclone` 或 `gdrive` 报错信息。
