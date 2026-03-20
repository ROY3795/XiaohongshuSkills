# 安装指南

本文档提供在新机器上安装和配置小红书自动化工具的完整步骤。

## 系统要求

- **操作系统**: Linux / macOS / Windows (WSL)
- **Python**: 3.10 或更高版本
- **浏览器**: Google Chrome 或 Chromium
- **网络**: 能够访问小红书网站

## 安装步骤

### 1. 克隆仓库

```bash
# 进入 OpenClaw skills 目录
cd ~/.openclaw/skills/

# 克隆仓库
git clone https://github.com/ROY3795/XiaohongshuSkills.git xiaohongshu

# 进入项目目录
cd xiaohongshu
```

### 2. 安装 Python 依赖

```bash
# 使用 pip 安装依赖
pip install -r requirements.txt
```

依赖包括：
- `requests>=2.28.0` - HTTP 请求库
- `websockets>=12.0` - WebSocket 通信库（用于 CDP）

### 3. 验证 Chrome 安装

确保系统已安装 Chrome 浏览器：

```bash
# Linux
which google-chrome || which chromium

# macOS
which "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"

# 检查版本
google-chrome --version
```

如果未安装，请访问 https://www.google.com/chrome/ 下载安装。

### 4. 首次登录

启动 Chrome 并登录小红书账号：

```bash
# 启动测试浏览器（有窗口模式）
python scripts/chrome_launcher.py

# 执行登录流程
python scripts/cdp_publish.py login
```

在弹出的浏览器窗口中：
1. 扫描二维码登录小红书
2. 登录成功后，Cookie 会自动保存到本地 Chrome Profile

### 5. 验证安装

检查登录状态：

```bash
python scripts/cdp_publish.py check-login
```

如果看到 `✓ 已登录` 或类似成功消息，说明安装完成。

## 配置说明

### Chrome 配置

- **CDP 端口**: 默认 `9222`
- **用户数据目录**: `~/Google/Chrome/XiaohongshuProfiles/default`
- **无头模式**: 可通过 `--headless` 参数启用

### 多账号配置

如需管理多个小红书账号：

```bash
# 添加新账号
python scripts/cdp_publish.py add-account work --alias "工作号"

# 使用不同端口登录新账号
python scripts/cdp_publish.py --port 9223 --account work login

# 列出所有账号
python scripts/cdp_publish.py list-accounts

# 设置默认账号
python scripts/cdp_publish.py set-default-account work
```

### 远程 CDP 配置

如果 Chrome 运行在远程机器上：

```bash
# 远程机器上启动 Chrome（开启远程调试）
google-chrome --remote-debugging-port=9222 --remote-debugging-address=0.0.0.0

# 本地机器连接远程 CDP
python scripts/cdp_publish.py --host 10.0.0.12 --port 9222 check-login
```

## 常见问题

### Chrome 启动失败

**问题**: `chrome_launcher.py` 无法启动 Chrome

**解决方案**:
1. 检查 Chrome 是否已安装
2. 检查端口 9222 是否被占用：`lsof -i :9222`
3. 手动关闭已有 Chrome 进程：`python scripts/chrome_launcher.py --kill`

### Linux 无头模式显示问题

**问题**: Linux 无头模式下 Chrome 无法启动

**解决方案**:
```bash
# 安装虚拟显示服务
sudo apt-get install xvfb

# 使用 xvfb-run 启动
xvfb-run python scripts/chrome_launcher.py --headless
```

或者使用脚本内置的 DISPLAY 设置（已自动配置为 `:1`）。

### 登录状态丢失

**问题**: 重启后需要重新登录

**解决方案**:
- 确保 Chrome Profile 目录有写入权限
- 不要删除 `~/Google/Chrome/XiaohongshuProfiles/` 目录
- 使用 `--account` 参数管理多账号，避免混淆

### WSL 路径问题

**问题**: WSL 环境下本地图片路径无法识别

**解决方案**:
```bash
# 使用 --skip-file-check 跳过本地文件检查
python scripts/publish_pipeline.py --headless \
  --title "标题" \
  --content "正文" \
  --images "\\\\wsl.localhost\\Ubuntu\\home\\user\\pic.jpg" \
  --skip-file-check
```

## 快速测试

安装完成后，运行快速测试：

```bash
# 1. 检查登录
python scripts/cdp_publish.py check-login

# 2. 获取首页推荐
python scripts/cdp_publish.py list-feeds

# 3. 搜索内容
python scripts/cdp_publish.py search-feeds --keyword "测试"

# 4. 预览发布（不实际发布）
python scripts/publish_pipeline.py --preview \
  --title "测试标题" \
  --content "测试正文 #测试" \
  --image-urls "https://via.placeholder.com/800x600"
```

## 下一步

- 阅读 [README.md](README.md) 了解完整功能
- 查看 [SKILL.md](SKILL.md) 了解 OpenClaw 集成
- 参考 [TOOLS.md](../../TOOLS.md) 查看快速命令参考

## 更新

拉取最新代码：

```bash
cd ~/.openclaw/skills/xiaohongshu
git pull origin main
pip install -r requirements.txt --upgrade
```

## 卸载

```bash
# 删除项目目录
rm -rf ~/.openclaw/skills/xiaohongshu

# 可选：删除 Chrome Profile（会清除登录状态）
rm -rf ~/Google/Chrome/XiaohongshuProfiles/
```

## 技术支持

- **GitHub Issues**: https://github.com/ROY3795/XiaohongshuSkills/issues
- **原项目**: https://github.com/white0dew/XiaohongshuSkills
