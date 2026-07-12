# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## What Goes Here

Things like:

- Camera names and locations
- SSH hosts and aliases
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Anything environment-specific

## Examples

```markdown
### Cameras

- living-room → Main area, 180° wide angle
- front-door → Entrance, motion-triggered

### SSH

- home-server → 192.168.1.100, user: admin

### TTS

- Preferred voice: "Nova" (warm, slightly British)
- Default speaker: Kitchen HomePod
```

## Why Separate?

Skills are shared. Your setup is yours. Keeping them apart means you can update skills without losing your notes, and share skills without leaking your infrastructure.

---

Add whatever helps you do your job. This is your cheat sheet.

## 已安装技能状态

| 技能 | 来源 | 状态 | 备注 |
|------|------|------|------|
| git-workflow | jezweb/claude-skills@git-workflow | ✅ 已安装 | `~/.agents/skills/git-workflow`，symlink 到 OpenClaw；标注 claude-code-only，按需调用 |
| browser-automation | 内置 | ✅ 已安装 | 浏览器自动化 |
| taskflow | 内置 | ✅ 已安装 | 定时任务编排 |
| healthcheck | 内置 | ✅ 已安装 | 服务器巡检 |
| weather | 内置 | ✅ 已安装 | 天气查询 |
| tmux | 内置 | ✅ 已安装 | 终端复用 |
| coding-agent | 内置 | ✅ 已安装 | 未启用 |
| douyin-auto-learn | 自建 | ✅ 已启用 | 抖音链接→下载→学习→删文件 |

## Related

- [Agent workspace](/concepts/agent-workspace)
