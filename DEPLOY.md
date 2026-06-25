# MatClaw 部署指南

> AI 驱动的自主材料科学计算 Agent — 从零到运行

## 架构

```
用户 ──飞书/钉钉/Telegram──> 宿主机编排器 (npm run dev)
                                │
                                ├── 消息路由 + 会话管理
                                ├── 飞书 WebSocket 长连接
                                └── 启动 Docker 容器 ──> Claude Agent SDK
                                                            │
                                                            ├── QE 7.5 (DFT)
                                                            ├── LAMMPS (MD)
                                                            ├── RASPA3 (MC)
                                                            ├── MACE/CHGNet (MLIP)
                                                            ├── pymatgen / ASE
                                                            └── Python 科学计算栈
```

## 环境要求

| 组件 | 要求 |
|------|------|
| 操作系统 | Linux (Ubuntu 24.04+) / macOS / Windows 11 + WSL2 |
| Docker | Docker Desktop 或 Docker Engine |
| Node.js | >= 20 |
| API | Anthropic 兼容 API (Claude / DeepSeek) |

## 快速开始 (Windows 11)

### 1. 安装 WSL2 + Docker Desktop

```powershell
# 管理员 PowerShell
wsl --install
# 重启电脑

# 下载安装 Docker Desktop
# https://docs.docker.com/desktop/setup/install/windows-install/
```

### 2. 安装 VS BuildTools (如需编译原生模块)

```powershell
winget install Microsoft.VisualStudio.2022.BuildTools --silent --override "--wait --quiet --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
```

### 3. 克隆并安装

```bash
git clone https://github.com/huihuihio/matclaw-deploy.git
cd matclaw-deploy
npm install
npm run build
```

### 4. 拉取 Docker 镜像

```bash
docker pull ghcr.io/dingyanglyu/matclaw-agent:latest
docker tag ghcr.io/dingyanglyu/matclaw-agent:latest matclaw-agent:latest
```

镜像 ~9GB，包含 QE 7.5、LAMMPS、RASPA3、MACE、pymatgen、ASE、PyTorch。

### 5. 配置 API 密钥

```bash
# 创建 .env 文件
cat > .env << 'EOF'
ANTHROPIC_API_KEY=your-api-key
ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
EOF
```

支持的提供商：

| 提供商 | Base URL |
|--------|----------|
| Anthropic | `https://api.anthropic.com` |
| DeepSeek | `https://api.deepseek.com/anthropic` |
| 其他 44 家 | 见 `npm run setup:api` |

### 6. 配置飞书通道

#### 6a. 创建飞书应用

1. 打开 [飞书开放平台](https://open.feishu.cn/app)
2. 创建自建应用 → 添加「机器人」能力
3. **事件订阅** → 长连接 (WebSocket) → 添加 `im.message.receive_v1`
4. **权限管理** → 添加：
   - `im:message` — 接收消息
   - `im:message:send_as_bot` — 发送消息
   - `im:chat:readonly` — 读取群组信息
   - `contact:contact.base:readonly` — 读取用户信息
   - `im:resource` — 上传图片（可选）
5. **版本管理** → 创建并发布版本

#### 6b. 保存凭据

```bash
mkdir -p store
cat > store/feishu-credentials.json << 'EOF'
{
  "appId": "cli_xxxxxxxxxxxxx",
  "appSecret": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
EOF
chmod 600 store/feishu-credentials.json
```

#### 6c. 验证连接

```bash
npx tsx src/feishu-auth.ts
```

### 7. 冒烟测试

```bash
docker run --rm --entrypoint bash \
  -v ./container/smoke-test.py:/tmp/smoke-test.py \
  matclaw-agent:latest \
  -c "python3 /tmp/smoke-test.py"
```

预期：9+ 项 PASS。

### 8. 启动服务

```bash
npm run dev
```

启动后：
- 飞书 Bot 自动上线
- Web 面板：`http://localhost:3210`

### 9. 发送第一条任务

在飞书找到你的 Bot，发送：

> `@MatClaw 用 MACE-MP-0 计算体硅的能量`

## 聊天命令

| 命令 | 说明 |
|------|------|
| `/watch` | 查看 Agent 当前操作 |
| `/status` | 查看运行状态 |
| `/stop` | 强制停止 |
| `/sessions` | 列出历史会话 |
| `/new` | 新对话 |
| `/resume [id]` | 恢复会话 |
| `/compact [保留重点]` | 压缩记忆 |
| `/help` | 所有命令 |

## 其他通道

```bash
# 钉钉
npm run auth:dingtalk
# Telegram
npm run auth:telegram
# Discord
npm run auth:discord
# Slack
npm run auth:slack
# Gmail
# 见 docs/ 目录下对应配置指南
```

## Linux 服务器部署

如果要在 Linux 服务器上运行（推荐用于重计算）：

```bash
# 安装 Docker
sudo yum install -y docker-ce docker-ce-cli containerd.io  # RHEL/CentOS
# 或
sudo apt install -y docker-ce docker-ce-cli containerd.io  # Ubuntu/Debian

sudo systemctl enable --now docker
sudo usermod -aG docker $USER

# 然后按步骤 3-8 操作
# 飞书通道不需要公网 URL，WebSocket 长连接直接穿透
```

## 配置 GPU 加速

```bash
# 构建 CUDA 容器
./container/build.sh --cuda

# 或拉取预构建
docker pull ghcr.io/dingyanglyu/matclaw-agent:cuda
docker tag ghcr.io/dingyanglyu/matclaw-agent:cuda matclaw-agent:cuda
```

## 更新上游

```bash
git fetch upstream
git merge upstream/main
# 解决冲突后
git push github main
```

## 目录结构

```
matclaw-deploy/
├── src/                    # 宿主机编排器
│   ├── index.ts            # 主循环
│   ├── container-runner.ts # Docker 容器管理
│   ├── channels/           # 消息通道 (飞书/钉钉/Telegram...)
│   └── ...
├── container/
│   ├── Dockerfile          # 计算容器构建
│   ├── agent-runner/       # Claude Agent SDK 运行器
│   ├── skills/             # 240 个计算技能 (47 组)
│   └── build.sh            # 容器构建脚本
├── docs/                   # 各通道配置文档
├── store/                  # 凭据存储 (gitignore)
└── .env                    # API 密钥 (gitignore)
```

## 安全提醒

- `store/` 和 `.env` 已在 `.gitignore`，不会被推送
- 不要在公开场合分享 API Key 和 App Secret
- 每次计算在独立的一次性 Docker 容器中运行
