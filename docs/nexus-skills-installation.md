# Nexus Skills 安装和部署指南

## 概述

本文档提供 Nexus Skills 的完整安装和部署指南。Nexus Skills 设计为"零配置安装"，提供多种安装方式以满足不同用户的需求。

## 系统要求

### 最低要求
- **操作系统**：Windows 10+ / macOS 10.15+ / Linux (Ubuntu 20.04+)
- **内存**：4GB RAM
- **磁盘空间**：2GB 可用空间
- **网络**：稳定的互联网连接

### 推荐配置
- **操作系统**：Windows 11 / macOS 13+ / Ubuntu 22.04+
- **内存**：8GB RAM 或更高
- **磁盘空间**：10GB 可用空间
- **网络**：高速互联网连接
- **GPU**：可选，用于加速 AI 生成任务

## 安装方式

### 方式一：一键安装脚本（推荐）

#### Windows
```powershell
# 使用 PowerShell
irm https://nexus-skills.dev/install.ps1 | iex

# 或者使用 CMD
curl -fsSL https://nexus-skills.dev/install.cmd -o install.cmd && install.cmd
```

#### macOS / Linux
```bash
# 使用 curl
curl -fsSL https://nexus-skills.dev/install.sh | bash

# 使用 wget
wget -qO- https://nexus-skills.dev/install.sh | bash
```

### 方式二：包管理器安装

#### Windows (Winget)
```powershell
# 安装 Nexus Skills
winget install nexus.nexus-skills

# 更新 Nexus Skills
winget upgrade nexus.nexus-skills
```

#### macOS (Homebrew)
```bash
# 添加仓库
brew tap nexus-skills/tap

# 安装 Nexus Skills
brew install nexus-skills

# 更新 Nexus Skills
brew upgrade nexus-skills
```

#### Linux (APT)
```bash
# 添加 GPG 密钥
curl -fsSL https://nexus-skills.dev/apt-key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/nexus-skills-archive-keyring.gpg

# 添加仓库
echo "deb [signed-by=/usr/share/keyrings/nexus-skills-archive-keyring.gpg] https://repo.nexus-skills.dev/apt stable main" | sudo tee /etc/apt/sources.list.d/nexus-skills.list

# 更新并安装
sudo apt update
sudo apt install nexus-skills
```

#### Linux (YUM/DNF)
```bash
# 添加仓库
sudo curl -fsSL https://nexus-skills.dev/yum.repo -o /etc/yum.repos.d/nexus-skills.repo

# 安装 Nexus Skills
sudo yum install nexus-skills
# 或
sudo dnf install nexus-skills
```

### 方式三：手动安装

#### 下载二进制文件
```bash
# 查看最新版本
curl -s https://api.github.com/repos/nexus-skills/core/releases/latest | grep tag_name

# 下载对应平台的二进制文件
# Linux x64
wget https://github.com/nexus-skills/core/releases/download/v1.0.0/nexus-skills-linux-x64.tar.gz

# macOS x64
wget https://github.com/nexus-skills/core/releases/download/v1.0.0/nexus-skills-macos-x64.tar.gz

# Windows x64
wget https://github.com/nexus-skills/core/releases/download/v1.0.0/nexus-skills-windows-x64.zip
```

#### 解压并安装
```bash
# Linux / macOS
tar -xzf nexus-skills-linux-x64.tar.gz
cd nexus-skills
sudo ./install.sh

# Windows
Expand-Archive nexus-skills-windows-x64.zip -DestinationPath C:\NexusSkills
cd C:\NexusSkills
.\install.ps1
```

### 方式四：Docker 安装

#### 拉取镜像
```bash
# 最新版本
docker pull nexusskills/core:latest

# 特定版本
docker pull nexusskills/core:v1.0.0
```

#### 运行容器
```bash
# 基本运行
docker run -d \
  --name nexus-skills \
  -p 8080:8080 \
  -v /path/to/config:/config \
  -v /path/to/data:/data \
  nexusskills/core:latest

# 开发模式
docker run -it \
  --name nexus-skills-dev \
  -p 8080:8080 \
  -p 9229:9229 \
  -v $(pwd):/app \
  -v /app/node_modules \
  nexusskills/core:dev
```

#### Docker Compose
```yaml
# docker-compose.yml
version: '3.8'
services:
  nexus-skills:
    image: nexusskills/core:latest
    container_name: nexus-skills
    ports:
      - "8080:8080"
      - "9229:9229"  # 调试端口
    volumes:
      - ./config:/config
      - ./data:/data
      - ./logs:/logs
    environment:
      - NODE_ENV=production
      - LOG_LEVEL=info
      - CACHE_ENABLED=true
    restart: unless-stopped
    networks:
      - nexus-network

networks:
  nexus-network:
    driver: bridge
```

## 安装后配置

### 1. 初始化配置
```bash
# 生成默认配置文件
nexus config init

# 编辑配置文件
nexus config edit

# 验证配置
nexus config validate
```

### 2. 配置示例
```yaml
# ~/.nexus/config.yaml
nexus:
  # 核心配置
  core:
    language: "zh-CN"
    timezone: "Asia/Shanghai"
    log_level: "info"
    
  # 技能配置
  skills:
    auto_update: true
    update_check_interval: 3600  # 1小时
    install_path: "~/.nexus/skills"
    
  # 缓存配置
  cache:
    enabled: true
    memory_size: "256MB"
    disk_size: "1GB"
    ttl: 3600  # 1小时
    
  # 网络配置
  network:
    proxy: null
    timeout: 30000  # 30秒
    retry_count: 3
    
  # AI 服务配置
  ai_services:
    openai:
      api_key: "${OPENAI_API_KEY}"
      model: "gpt-4"
      
    anthropic:
      api_key: "${ANTHROPIC_API_KEY}"
      model: "claude-3-opus"
      
    stability:
      api_key: "${STABILITY_API_KEY}"
      
  # 存储配置
  storage:
    local:
      path: "~/.nexus/data"
      
    cloud:
      enabled: false
      provider: "aws"  # aws, gcp, azure
      bucket: "nexus-skills-data"
```

### 3. 环境变量
```bash
# 设置环境变量
export NEXUS_API_KEY="your-api-key"
export OPENAI_API_KEY="sk-..."
export ANTHROPIC_API_KEY="sk-ant-..."

# Windows
set NEXUS_API_KEY=your-api-key
set OPENAI_API_KEY=sk-...
```

## 技能管理

### 1. 查看可用技能
```bash
# 列出所有可用技能
nexus skills list

# 搜索技能
nexus skills search "visual"

# 查看技能详情
nexus skills info nexus-visual-story
```

### 2. 安装技能
```bash
# 安装单个技能
nexus skills install nexus-visual-story

# 安装多个技能
nexus skills install nexus-visual-story nexus-infographics-pro

# 安装特定版本
nexus skills install nexus-visual-story@1.0.0

# 从文件安装
nexus skills install --from-file skills.txt
```

### 3. 更新技能
```bash
# 更新单个技能
nexus skills update nexus-visual-story

# 更新所有技能
nexus skills update --all

# 检查更新
nexus skills check-updates
```

### 4. 卸载技能
```bash
# 卸载技能
nexus skills uninstall nexus-visual-story

# 强制卸载
nexus skills uninstall nexus-visual-story --force

# 清理未使用的依赖
nexus skills cleanup
```

## 开发环境设置

### 1. 安装开发依赖
```bash
# 安装 Node.js 依赖
npm install

# 安装 Python 依赖
pip install -r requirements.txt

# 安装系统依赖
# Ubuntu/Debian
sudo apt-get install build-essential python3-dev

# macOS
brew install python3 nodejs

# Windows
# 安装 Visual Studio Build Tools
```

### 2. 开发工具
```bash
# 安装开发工具
npm install -g @nexus/dev-tools

# 初始化开发环境
nexus dev init

# 启动开发服务器
nexus dev start

# 运行测试
nexus test

# 构建技能包
nexus build
```

### 3. 调试配置
```json
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Nexus Skills Debug",
      "program": "${workspaceFolder}/src/index.js",
      "args": ["--debug", "--verbose"],
      "env": {
        "NODE_ENV": "development",
        "DEBUG": "nexus:*"
      }
    }
  ]
}
```

## 生产环境部署

### 1. 服务器要求
```yaml
# 生产服务器规格
server:
  cpu: "4 cores"
  memory: "8GB"
  storage: "50GB SSD"
  os: "Ubuntu 22.04 LTS"
  
  # 网络要求
  network:
    bandwidth: "100Mbps"
    ports:
      - 80   # HTTP
      - 443  # HTTPS
      - 8080 # API
      
  # 安全要求
  security:
    firewall: enabled
    ssl: required
    backup: enabled
```

### 2. 部署脚本
```bash
#!/bin/bash
# deploy.sh

set -e

# 变量配置
APP_NAME="nexus-skills"
APP_VERSION="1.0.0"
DEPLOY_DIR="/opt/nexus-skills"
BACKUP_DIR="/backup/nexus-skills"

# 创建目录
mkdir -p $DEPLOY_DIR
mkdir -p $BACKUP_DIR

# 备份现有版本
if [ -d "$DEPLOY_DIR" ]; then
  timestamp=$(date +%Y%m%d_%H%M%S)
  tar -czf "$BACKUP_DIR/backup_$timestamp.tar.gz" "$DEPLOY_DIR"
fi

# 下载新版本
wget "https://github.com/nexus-skills/core/releases/download/v$APP_VERSION/nexus-skills-linux-x64.tar.gz" -O /tmp/nexus-skills.tar.gz

# 解压
tar -xzf /tmp/nexus-skills.tar.gz -C $DEPLOY_DIR

# 设置权限
chmod +x $DEPLOY_DIR/nexus
chown -R nexus:nexus $DEPLOY_DIR

# 配置 systemd 服务
cat > /etc/systemd/system/nexus-skills.service << EOF
[Unit]
Description=Nexus Skills Service
After=network.target

[Service]
Type=simple
User=nexus
Group=nexus
WorkingDirectory=$DEPLOY_DIR
ExecStart=$DEPLOY_DIR/nexus start
Restart=always
RestartSec=10
Environment=NODE_ENV=production
Environment=LOG_LEVEL=info

[Install]
WantedBy=multi-user.target
EOF

# 启用服务
systemctl daemon-reload
systemctl enable nexus-skills
systemctl start nexus-skills

# 检查状态
systemctl status nexus-skills
```

### 3. 负载均衡配置
```nginx
# nginx.conf
upstream nexus_skills {
    server 127.0.0.1:8080;
    server 127.0.0.1:8081;
    server 127.0.0.1:8082;
}

server {
    listen 80;
    server_name nexus-skills.example.com;
    
    # 重定向到 HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name nexus-skills.example.com;
    
    # SSL 配置
    ssl_certificate /etc/ssl/certs/nexus-skills.crt;
    ssl_certificate_key /etc/ssl/private/nexus-skills.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    
    # 安全头
    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";
    
    # 代理配置
    location / {
        proxy_pass http://nexus_skills;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # 超时设置
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
    
    # 静态文件
    location /static/ {
        alias /opt/nexus-skills/static/;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
    
    # API 文档
    location /docs/ {
        proxy_pass http://nexus_skills/docs/;
    }
}
```

### 4. 监控配置
```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'nexus-skills'
    static_configs:
      - targets: ['localhost:9090']
    metrics_path: '/metrics'
    
  - job_name: 'node-exporter'
    static_configs:
      - targets: ['localhost:9100']
```

## 容器化部署

### 1. Kubernetes 部署
```yaml
# nexus-skills-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nexus-skills
  namespace: default
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nexus-skills
  template:
    metadata:
      labels:
        app: nexus-skills
    spec:
      containers:
      - name: nexus-skills
        image: nexusskills/core:latest
        ports:
        - containerPort: 8080
        env:
        - name: NODE_ENV
          value: "production"
        - name: LOG_LEVEL
          value: "info"
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
        volumeMounts:
        - name: config
          mountPath: /config
        - name: data
          mountPath: /data
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
      volumes:
      - name: config
        configMap:
          name: nexus-skills-config
      - name: data
        persistentVolumeClaim:
          claimName: nexus-skills-data
---
apiVersion: v1
kind: Service
metadata:
  name: nexus-skills-service
spec:
  selector:
    app: nexus-skills
  ports:
  - port: 80
    targetPort: 8080
  type: LoadBalancer
```

### 2. Helm Chart
```yaml
# values.yaml
replicaCount: 3

image:
  repository: nexusskills/core
  tag: latest
  pullPolicy: IfNotPresent

service:
  type: LoadBalancer
  port: 80
  targetPort: 8080

ingress:
  enabled: true
  className: nginx
  hosts:
    - host: nexus-skills.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: nexus-skills-tls
      hosts:
        - nexus-skills.example.com

resources:
  requests:
    memory: "512Mi"
    cpu: "250m"
  limits:
    memory: "1Gi"
    cpu: "500m"

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 80
  targetMemoryUtilizationPercentage: 80

config:
  logLevel: "info"
  cacheEnabled: true
  autoUpdate: true
```

## 安全配置

### 1. 防火墙配置
```bash
# Ubuntu/Debian
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw --force enable

# CentOS/RHEL
sudo firewall-cmd --permanent --add-port=22/tcp
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload
```

### 2. SSL 证书
```bash
# 使用 Let's Encrypt
sudo apt-get install certbot python3-certbot-nginx
sudo certbot --nginx -d nexus-skills.example.com

# 自动续期
sudo certbot renew --dry-run
```

### 3. 安全扫描
```bash
# 使用 Trivy 扫描镜像
trivy image nexusskills/core:latest

# 使用 Grype 扫描依赖
grype dir:.

# 使用 Snyk 扫描漏洞
snyk test
```

## 备份和恢复

### 1. 备份脚本
```bash
#!/bin/bash
# backup.sh

BACKUP_DIR="/backup/nexus-skills"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="$BACKUP_DIR/backup_$TIMESTAMP.tar.gz"

# 停止服务
systemctl stop nexus-skills

# 创建备份
tar -czf $BACKUP_FILE \
  /opt/nexus-skills/config \
  /opt/nexus-skills/data \
  /opt/nexus-skills/logs

# 启动服务
systemctl start nexus-skills

# 保留最近7天的备份
find $BACKUP_DIR -name "backup_*.tar.gz" -mtime +7 -delete

# 上传到云存储（可选）
aws s3 cp $BACKUP_FILE s3://nexus-skills-backup/
```

### 2. 恢复脚本
```bash
#!/bin/bash
# restore.sh

BACKUP_FILE="$1"

if [ -z "$BACKUP_FILE" ]; then
  echo "Usage: $0 <backup_file>"
  exit 1
fi

# 停止服务
systemctl stop nexus-skills

# 恢复备份
tar -xzf $BACKUP_FILE -C /

# 修复权限
chown -R nexus:nexus /opt/nexus-skills

# 启动服务
systemctl start nexus-skills
```

## 故障排除

### 1. 常见问题

#### 问题：安装失败
```bash
# 检查网络连接
ping nexus-skills.dev

# 检查系统依赖
node --version
npm --version

# 查看日志
tail -f /var/log/nexus-skills/install.log
```

#### 问题：服务启动失败
```bash
# 检查服务状态
systemctl status nexus-skills

# 查看日志
journalctl -u nexus-skills -f

# 检查端口占用
netstat -tlnp | grep :8080
```

#### 问题：技能无法安装
```bash
# 检查网络连接
nexus skills list

# 清理缓存
nexus cache clear

# 重新安装
nexus skills install --force nexus-visual-story
```

### 2. 调试命令
```bash
# 查看版本信息
nexus version

# 查看系统信息
nexus system info

# 查看技能状态
nexus skills status

# 查看缓存状态
nexus cache status

# 查看日志
nexus logs --tail=100
```

### 3. 获取帮助
```bash
# 查看帮助
nexus --help
nexus skills --help
nexus config --help

# 查看文档
nexus docs open

# 提交问题
nexus bug-report
```

## 更新和升级

### 1. 自动更新
```bash
# 启用自动更新
nexus config set auto_update true

# 手动检查更新
nexus update check

# 执行更新
nexus update apply
```

### 2. 版本迁移
```bash
# 备份当前版本
nexus backup create

# 查看迁移指南
nexus migration guide --from=1.0.0 --to=1.1.0

# 执行迁移
nexus migration execute --to=1.1.0
```

## 卸载

### 1. 完全卸载
```bash
# 停止服务
systemctl stop nexus-skills

# 卸载技能
nexus skills uninstall --all

# 卸载核心
# Ubuntu/Debian
sudo apt remove nexus-skills
sudo apt autoremove

# macOS
brew uninstall nexus-skills

# Windows
winget uninstall nexus.nexus-skills

# 删除数据
sudo rm -rf /opt/nexus-skills
sudo rm -rf ~/.nexus
```

### 2. 保留数据卸载
```bash
# 备份数据
nexus backup create --output=backup.tar.gz

# 卸载软件
# ...（同上）

# 恢复数据（重新安装后）
nexus backup restore backup.tar.gz
```

## 支持渠道

### 1. 官方支持
- **文档**：https://nexus-skills.dev/docs
- **社区**：https://community.nexus-skills.dev
- **GitHub**：https://github.com/nexus-skills
- **邮件**：support@nexus-skills.dev

### 2. 社区支持
- **Discord**：https://discord.gg/nexus-skills
- **Stack Overflow**：使用标签 [nexus-skills]
- **Reddit**：https://reddit.com/r/nexusskills

### 3. 商业支持
- **企业版**：https://nexus-skills.dev/enterprise
- **咨询服务**：consulting@nexus-skills.dev
- **培训服务**：training@nexus-skills.dev

---

**注意**：本文档会定期更新，请访问 https://nexus-skills.dev/docs/installation 获取最新版本。