# SUI Group

## 访问地址

后端管理系统: http://127.0.0.1:8081/vue

前端门户(需要启用): http://127.0.0.1:8080

## 安装脚本

### sui-agent 安装
```bash
bash <(curl -Ls https://raw.githubusercontent.com/mcqwyhud/sui-group/main/agent_linux_install_v1.0.sh)
```

**自动构建与发布：**

- 日常代码提交不会触发构建或发布。
- 只有将 `pom.xml` 中的版本号修改为新的正式版本（格式：`MAJOR.MINOR.PATCH`，例如 `1.0.1`）并推送到 `sui-agent` 的 `master` 分支，才会触发构建。
- 构建成功后自动创建对应的 `v版本号` Tag 和 GitHub Release，并上传可运行 JAR；可在 [sui-agent Releases](https://github.com/mcqwyhud/sui-agent/releases) 查看已发布版本，具体规则见 [自动发布工作流](https://github.com/mcqwyhud/sui-agent/blob/master/.github/workflows/maven-build.yml)。
- 已存在的 Tag 不会被覆盖；构建失败不会创建 Tag 或 Release。
- **sui-agent 只自动构建和发布，不会自动部署或重启服务器。** 服务器安装/更新仍由上面的一键安装脚本执行；脚本从私有仓库的 Latest Release 下载版本，需要提供具有该仓库读取权限的 GitHub Token。

### sui-external 安装
```bash
bash <(curl -Ls https://raw.githubusercontent.com/mcqwyhud/sui-group/main/external_linux_install.sh)
```

### sui-master 安装
```bash
bash <(curl -Ls https://raw.githubusercontent.com/mcqwyhud/sui-group/main/master_linux_install.sh)
```

### sui-mcp 安装

**Linux（在运行 AI 客户端的主机上安装；若使用远程 HTTP 模式，则安装在 MCP 服务所在主机）：**

```bash
curl -fsSL https://raw.githubusercontent.com/mcqwyhud/sui-mcp/main/scripts/deploy.sh | bash -s -- install
```

**Windows PowerShell：**

```powershell
irm https://raw.githubusercontent.com/mcqwyhud/sui-mcp/main/scripts/deploy.ps1 | iex
```

安装后需要配置 Master 管理员连接及 AI 客户端 MCP 配置。完整安装、更新、配置和接入说明：
[ Sui MCP 使用说明 ](https://github.com/mcqwyhud/sui-mcp#一键安装与更新-github-release) · [AI 客户端接入教程](https://github.com/mcqwyhud/sui-mcp/blob/main/docs/CLIENT_SETUP.md)。

### UST 安装

**Linux：**

```bash
curl -fsSL https://raw.githubusercontent.com/mcqwyhud/unified-service-tool/main/install.sh | sh
```

**Windows PowerShell：**

```powershell
irm https://raw.githubusercontent.com/mcqwyhud/unified-service-tool/main/install.ps1 | iex
```

默认安装到执行命令时当前目录下的 `ust/` 目录。若 MCP 需要调用 UST，UST 必须安装在 MCP 进程能够访问到的同一台主机上；MCP 可通过配置指定 UST 可执行文件路径。首次使用还需初始化运行配置并配置供应商凭证。

完整命令、配置和供应商说明：[UST 使用说明](https://github.com/mcqwyhud/unified-service-tool#安装) · [UST 配置与 CLI 文档](https://github.com/mcqwyhud/unified-service-tool#cli)。

### 下载到指定目录 
```bash
sudo wget -O /opt/sui-external/config/static/portal/android_arm64.apk https://github.com/mcqwyhud/sui-group/releases/download/v1.0.0/android_arm64.apk
```
```bash
sudo wget -O /opt/download/android_arm64.apk https://github.com/mcqwyhud/sui-group/releases/download/v1.0.0/android_arm64.apk
```
```bash
sudo wget -O /opt/download/win10.zip https://github.com/mcqwyhud/sui-group/releases/download/v1.0.0/win10.zip
```

### 备份MySql一键安装

```bash
# 一行命令安装（全程交互式，Token 输入时不显示）
read -rsp "请输入 GitHub Token: " TOKEN && echo && bash <(curl -fsSL -H "Authorization: token $TOKEN"   -H "Accept: application/vnd.github.v3.raw"   "https://api.github.com/repos/mcqwyhud/sui-master/contents/db-backup/install.sh?ref=master")
```
### vps融合怪测试(3-1)
```bash
bash <(wget -qO- --no-check-certificate https://github.com/spiritLHLS/ecs/raw/main/ecs.sh)
```

### 安装nginx,默认80端口
服务器文件存放目录/opt/download
下载地址：
```bash
http://ip/文件全名
```
#### 无限速版安装
```bash
sudo apt update && sudo apt install nginx -y && sudo mkdir -p /opt/download && echo 'server { listen 80; server_name _; root /opt/download; location / { autoindex on; autoindex_exact_size off; autoindex_localtime on; if ($request_filename ~* ^.*?\.(apk|zip)$) { add_header Content-Disposition "attachment;"; } } }' | sudo tee /etc/nginx/sites-available/default && sudo systemctl restart nginx && echo -e "\n\033[32m【配置成功】Nginx 已就绪！下载目录已更改为: /opt/download\033[0m\n"
```

#### 改时区
```bash
sudo timedatectl set-timezone Asia/Shanghai
```

#### 限速版安装
```bash
sudo tee /etc/nginx/nginx.conf << 'EOF'
user www-data;
worker_processes auto;
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;
events { worker_connections 768; }
http {
    sendfile on;
    tcp_nopush on;
    types_hash_max_size 2048;
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;
    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;
    gzip on;
    
    # 【1. 下载间隔】每分钟最多2次请求，即平均每 30 秒才能点击下载一次
    limit_req_zone $binary_remote_addr zone=download_limit:10m rate=2r/m;
}
EOF

sudo tee /etc/nginx/sites-available/default << 'EOF'
server {
    listen 80;
    server_name _;
    root /opt/download; # 指定你的 /opt/download 目录

    location / {
        autoindex on;
        autoindex_exact_size off;
        autoindex_localtime on;
        
        # 【2. 启用间隔与限速】
        limit_req zone=download_limit nodelay; # 30秒内重复点击直接拦截 (返回503错误)
        limit_rate 500k;                       # 限制每个用户的下载速度最大为 500 KB/s
        
        if ($request_filename ~* ^.*?\.(apk|zip)$) {
            add_header Content-Disposition "attachment;";
        }
    }
}
EOF

sudo systemctl restart nginx && echo -e "\n\033[32m【限速配置成功】已对 /opt/download 目录启用 500KB/s 限速与 30秒间隔！\033[0m\n"
```


## 其他组件的版本发布与部署

| 项目 | 正式版本触发方式 | 自动构建/发布 | 自动部署 |
| --- | --- | --- | --- |
| [sui-master](https://github.com/mcqwyhud/sui-master) | master 分支修改 pom.xml 版本号 | 是，创建版本 Tag 和 GitHub Release | 配置 SSH 部署信息后自动部署并重启 |
| [sui-external](https://github.com/mcqwyhud/sui-external) | master 分支修改 pom.xml 版本号（当前工作流文件仍在 feature/mobile-portal-checkout） | 工作流合并到 master 后生效 | 配置 SSH 部署信息后自动部署并重启 |
| [sui-agent](https://github.com/mcqwyhud/sui-agent) | master 分支修改 pom.xml 版本号 | 是，创建版本 Tag 和 GitHub Release | 否，需通过安装/更新脚本手动部署 |
| [sui-mcp](https://github.com/mcqwyhud/sui-mcp) | main 分支更新 VERSION 文件 | 是，发布多平台安装包 | 否，安装脚本在目标主机执行安装/更新 |
| [unified-service-tool](https://github.com/mcqwyhud/unified-service-tool) | main 分支更新 VERSION 文件 | 是，发布多平台安装包 | 否，安装脚本在目标主机执行安装/更新 |

所有项目均以正式版本号 MAJOR.MINOR.PATCH 发布。普通代码提交不会因为工作流文件存在而自动触发正式版本构建；只有上述指定版本文件发生符合规则的变更才发布。详细规则以各仓库工作流和 README 为准。

- [sui-master Releases](https://github.com/mcqwyhud/sui-master/releases) · [发布工作流](https://github.com/mcqwyhud/sui-master/blob/master/.github/workflows/maven-build.yml)
- [sui-external Releases](https://github.com/mcqwyhud/sui-external/releases) · [当前分支发布工作流](https://github.com/mcqwyhud/sui-external/blob/feature/mobile-portal-checkout/.github/workflows/maven-build.yml)
- [sui-agent README](https://github.com/mcqwyhud/sui-agent#readme) · [发布工作流](https://github.com/mcqwyhud/sui-agent/blob/master/.github/workflows/maven-build.yml)
- [sui-mcp Releases](https://github.com/mcqwyhud/sui-mcp/releases) · [UST Releases](https://github.com/mcqwyhud/unified-service-tool/releases)
