Skill Hub Sync (scripts/skill-sync.sh / scripts/skill-sync.ps1):
Hub-Only Policy: Never manually push/sync to other clients. LAN hosts sync Local <-> NAS only; remote/WAN hosts sync Local <-> Google Drive only.
Hub: NAS \\<NAS_HOST>\<SMB_SHARE>\<SKILLS_PATH> (LAN) <-> <GDRIVE_REMOTE>:<SKILLS_PATH> (WAN, periodically mirrored by server-side sync job).
Auto mode detection: LAN mount (<NAS_MOUNT>) -> LAN; Linux without mount -> LAN-SMB (rclone :smb); Windows UNC without rclone -> LAN-UNC (robocopy /MIR); WAN (<NAS_HOST> unreachable) with rclone -> REMOTE (gdrive:); Linux without rclone but with gdrive CLI + jq -> REMOTE-GDRIVE (GDRIVE_SKILLS_FOLDER_ID, staged pull + rate-limit retry).
