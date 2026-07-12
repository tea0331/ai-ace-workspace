# Douyin Auto-Learn Skill

当用户发来抖音分享链接时，自动执行以下流程。

## 触发条件
用户发送以 `https://v.douyin.com/` 或 `https://www.douyin.com/` 开头的链接

## 执行流程

### 1. 检查环境
```bash
CHROME_PATH=$(ls /root/.cache/ms-playwright/chromium-*/chrome-linux64/chrome 2>/dev/null | tail -1)
```
如果不存在则提示。

### 2. 解析 + 下载
```bash
cd ~/.agents/skills/douyin
python3 scripts/download.py "<url>" --output /tmp/
```
脚本路径: `~/.agents/skills/douyin/scripts/download.py`
失败时：用 nodriver 手动拦截网络请求获取真实视频地址（`v11-weba.douyinvod.com` CDN URL），带 `Referer: https://www.douyin.com/` 头下载。

### 3. 总结核心内容
提取标题、作者、核心观点，输出结构化摘要。

### 4. 清理
```bash
rm -f /tmp/douyin_*.mp4
```

## 铁律
- 不传视频给用户（用户能发链接就代表能看）
- 看完了立即删文件
- 下载临时文件放 `/tmp/douyin_<video_id>.mp4`
