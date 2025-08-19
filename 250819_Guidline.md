我现在想用VSCode+ github + cursor + racknerd服务器联动，做自己的网站项目。技术栈使用react。请你给我出一个完善的教程，每一步有详细的指导。可以让我最快速让网站上线，同时能使用到pycharm, github,cursor,racknerd服务器的每一项关键功能。
ChatGPT 说：
已思考 1m 21s

好的，GG（你的胖猫伙伴来了 🐱）。下面是一份从零到上线的实操教程：用 VSCode + GitHub + Cursor + RackNerd 服务器 完成一个 React（Vite） 网站，并顺手把 PyCharm 的关键功能也用上（主要用它来做 Git GUI、远程工具和可选的部署脚本/后端）。我把路径分成两条：

极速路线（15–30 分钟）：一次性把前端打包产物用 GitHub Actions 自动部署到 RackNerd（Nginx 静态托管）。

长期路线（稳健）：加上域名、HTTPS、分支/PR、自动化 CI/CD、回滚。

你可以直接照抄命令。遇到差异（比如你的服务器不是 Ubuntu），按注释替换即可。

0. 本地准备
0.1 安装清单（Windows）

[Node.js 18+ LTS] 安装后在 PowerShell 验证：

node -v
npm -v


（在大陆可加速：npm config set registry https://registry.npmmirror.com）

Git 安装并登录 GitHub：

git --version
ssh-keygen -t ed25519 -C "you@example.com"
# 连按三次回车
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub


把公钥粘贴到 GitHub → Settings → SSH and GPG keys。

VSCode 安装扩展：

ESLint, Prettier, GitHub Pull Requests, Remote - SSH（可选）

（你也会用 Cursor 编辑器；Cursor 可与 VSCode 并行使用，同一仓库即可）

Cursor（关键用法）

打开项目 → 右侧 Chat/Composer：输入“我想用 Vite + React 初始化，并加 ESLint/Prettier 配置与简单首页”。

生成后用 cursor rules（项目根的 .cursorrules）固化团队规范（下方给样例）。

PyCharm（建议 Professional）

用它的 Git 面板、代码审查、SSH 远程工具、Run/Debug。社区版 JS 支持较弱；若你是社群版，就把前端开发放在 VSCode/Cursor，用 PyCharm 做部署脚本或后端。

1. 新建 React 项目（Vite）
# 在你想放项目的文件夹
npm create vite@latest my-site -- --template react
cd my-site
npm i
npm i -D eslint prettier eslint-config-prettier eslint-plugin-react eslint-plugin-react-hooks

<!-- npm i -D eslint prettier eslint-config-prettier eslint-plugin-react eslint-plugin-react-hooks
这行命令安装了几个开发工具：
-D 表示这些是开发依赖（development dependencies），只在开发时需要，部署时不需要 -->


新增配置
package.json 增加 scripts（覆盖原有 dev/build）：

{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "lint": "eslint . --ext .js,.jsx --max-warnings=0",
    "format": "prettier -w ."
  }
}


.eslintrc.cjs（示例）：

module.exports = {
  env: { browser: true, es2021: true },
  extends: ["eslint:recommended", "plugin:react/recommended", "prettier"],
  parserOptions: { ecmaVersion: "latest", sourceType: "module" },
  plugins: ["react", "react-hooks"],
  settings: { react: { version: "detect" } },
  rules: { "react/prop-types": "off" }
};


.prettierrc：

{ "semi": true, "singleQuote": false, "printWidth": 100 }


src/App.jsx（替换成最小可发布页）：

export default function App() {
  return (
    <div style={{fontFamily:"system-ui, sans-serif", padding:24}}>
      <h1>✅ Hello from RackNerd + Vite + React</h1>
      <p>部署成功！现在你改代码 → GitHub → 自动上线。</p>
    </div>
  );
}


本地跑起来：

npm run dev


浏览器打开 http://localhost:5173

2. 初始化 Git & GitHub
git init
git add .
git commit -m "chore: init vite react app"
gh repo create my-site --public --source=. --remote=origin --push
# 若未装 GitHub CLI，可在 GitHub 手动建仓库，复制远程地址后：
# git remote add origin <your_repo_url>
# git push -u origin main


分支建议

main：生产

dev：日常开发，PR 合并到 main 触发部署

3. RackNerd 服务器（以 Ubuntu 22.04 为例）
3.1 基础加固 & Nginx

用 Windows PowerShell 连接（或 VSCode Remote-SSH）：

ssh root@<你的服务器IP>
adduser deployer
usermod -aG sudo deployer
rsync --version || apt update && apt install -y rsync
mkdir -p /var/www/my-site/releases /var/www/my-site/shared
chown -R deployer:deployer /var/www/my-site
apt install -y nginx ufw
ufw allow OpenSSH
ufw allow 80
ufw allow 443
ufw --force enable
systemctl enable nginx


Nginx 配置（HTTP 先通，再上证书）
/etc/nginx/sites-available/my-site：

server {
  listen 80;
  server_name _;  # 先用 IP 访问；有域名后改成 yourdomain.com

  root /var/www/my-site/current;
  index index.html;

  location / {
    try_files $uri /index.html;
  }
}


启用并测试：

ln -s /etc/nginx/sites-available/my-site /etc/nginx/sites-enabled/my-site
nginx -t && systemctl reload nginx


此时在浏览器访问 http://<服务器IP>，稍后我们把 current 链接到最新发布的目录。

如果你计划用 Cloudflare：等 HTTPS 正常后，把 Cloudflare SSL/TLS 模式设为 Full (strict)，避免“Too many redirects”。

4. GitHub Actions：自动构建并部署到服务器
4.1 服务器端准备发布目录

保持在服务器：

mkdir -p /var/www/my-site/releases /var/www/my-site/shared

4.2 GitHub 仓库添加 Secrets（Settings → Secrets and variables → Actions）

SSH_HOST：你的服务器 IP

SSH_USER：deployer

SSH_KEY：本机为 deployer 生成的私钥（或用 root 的，建议为 deployer 单独生成）

在你电脑上生成：ssh-keygen -t ed25519 -C "deploy-for-my-site"

把公钥追加到服务器 ~deployer/.ssh/authorized_keys

REMOTE_PATH：/var/www/my-site

4.3 工作流文件

.github/workflows/deploy.yml：

name: Deploy my-site

on:
  push:
    branches: [ "main" ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: "18"

      - name: Install deps
        run: npm ci

      - name: Lint & Build
        run: |
          npm run lint
          npm run build

      - name: Create release tar
        run: |
          RELEASE="release-$(date +%Y%m%d%H%M%S)"
          echo "RELEASE=$RELEASE" >> $GITHUB_ENV
          mkdir -p out/$RELEASE
          cp -r dist/* out/$RELEASE/
          tar -C out -czf $RELEASE.tar.gz $RELEASE
          echo "ARTIFACT=$RELEASE.tar.gz" >> $GITHUB_ENV

      - name: Upload to server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_KEY }}
          source: "${{ env.ARTIFACT }}"
          target: "${{ secrets.REMOTE_PATH }}/releases"

      - name: Unpack & Switch symlink, reload Nginx
        uses: appleboy/ssh-action@v1.2.0
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_KEY }}
          script: |
            set -e
            cd ${{ secrets.REMOTE_PATH }}/releases
            tar -xzf ${{ env.ARTIFACT }}
            NEW=$(basename ${{ env.ARTIFACT }} .tar.gz)
            ln -sfn ${{ secrets.REMOTE_PATH }}/releases/$NEW ${{ secrets.REMOTE_PATH }}/current
            sudo bash -c "chown -h www-data:www-data ${{ secrets.REMOTE_PATH }}/current"
            sudo bash -c "chown -R www-data:www-data ${{ secrets.REMOTE_PATH }}/releases/$NEW"
            sudo nginx -t && sudo systemctl reload nginx


推送到 main 分支后，Actions 会：

安装依赖 → Lint → 构建

把 dist 打包上传到 /var/www/my-site/releases/<release>

切 current 软链 → reload Nginx

第一次完成后，访问 http://<服务器IP> 应显示“Hello from RackNerd …”。

5. 加域名与 HTTPS（可选但强烈建议）

把域名 A 记录指向服务器 IP。

服务器安装证书（Let’s Encrypt）：

sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
# 自动写入 443 配置，并把 80 跳转到 https


Cloudflare 用户：把 Cloudflare SSL/TLS 模式切到 Full (strict)；Flexible 容易产生 301 循环。

6. 用 Cursor 提升开发效率（关键功能清单）

Chat / Composer：

“为首页添加响应式导航与三段落落地页结构，使用 Tailwind（或 CSS Modules），保持无第三方 UI 库。”

“把 App.jsx 拆分为 Header/Main/Footer 三组件并写最小单测说明（React Testing Library 示例）。”

Rewrite / Fix： 选中代码→右键让 Cursor 重构，补类型提示或提取 hooks。

Project-aware： 在 .cursorrules 定义规范，提升回答一致性。

.cursorrules 示例：

You are my frontend pair programmer.
Stack: Vite + React + ESLint + Prettier. No UI frameworks unless asked.
Conventions:
- Functional components, hooks only.
- Keep components <=200 LOC; extract to /src/components.
- Accessibility: add aria-attributes for interactive elements.
- Routing: use react-router only after I ask.
- Always provide testable examples and explain trade-offs briefly.

7. 用 VSCode 的关键功能

内置终端：npm run dev、npm run build、git 一把梭。

ESLint/Prettier 自动修复：设置 editor.codeActionsOnSave。

Remote-SSH：直接连 RackNerd 做服务器改动（一般不建议直接改生产，但用于排错很方便）。

GitHub PR 扩展：本地就能 Review/合并 PR。

8. 用 PyCharm 的关键功能（让它“也有参与感”）

尽管是前端项目，你仍可利用 PyCharm（Pro 版对 JS 也友好）：

Git GUI：可视化对比、分支管理、变基、解决冲突。

Tasks & Contexts：绑定 GitHub Issues，切分任务流。

Remote Tools：SSH 到服务器，开内置终端，查看 Nginx 日志：
sudo tail -f /var/log/nginx/access.log /var/log/nginx/error.log

可选：部署脚本（Fabric）示例：在项目根建 deploy.py，用 PyCharm 一键运行：

# deploy.py
from fabric import Connection
import time
import os

HOST = os.environ.get("SSH_HOST")
USER = os.environ.get("SSH_USER", "deployer")
REMOTE = os.environ.get("REMOTE_PATH", "/var/www/my-site")

def build_local():
    os.system("npm ci && npm run build")

def deploy():
    rel = f"release-{time.strftime('%Y%m%d%H%M%S')}"
    os.system(f"mkdir -p out/{rel} && cp -r dist/* out/{rel} && tar -C out -czf {rel}.tar.gz {rel}")
    c = Connection(f"{USER}@{HOST}")
    c.put(f"{rel}.tar.gz", f"{REMOTE}/releases/{rel}.tar.gz")
    c.run(f"cd {REMOTE}/releases && tar -xzf {rel}.tar.gz && ln -sfn {REMOTE}/releases/{rel} {REMOTE}/current")
    c.sudo("nginx -t && systemctl reload nginx")

if __name__ == "__main__":
    build_local()
    deploy()


（把 SSH_HOST/REMOTE_PATH 设为环境变量，PyCharm Run/Debug 里配置）

9. 环境变量 & 构建参数（Vite）

本地 .env：

VITE_API_BASE=https://api.example.com


代码里：import.meta.env.VITE_API_BASE

生产：在 GitHub Actions 加 VITE_* Secrets，然后在 Build 步骤前注入：

- name: Export env
  run: echo "VITE_API_BASE=${{ secrets.VITE_API_BASE }}" >> $GITHUB_ENV

10. 回滚策略（超稳）

服务器上每个发布都是 releases/release-yyyymmddHHMMSS。出问题时：

# 列出所有发布
ls -1 /var/www/my-site/releases
# 切回上一个
ln -sfn /var/www/my-site/releases/release-<上一版本> /var/www/my-site/current
sudo nginx -t && sudo systemctl reload nginx

11. 常见坑位 & 速修

Cloudflare 导致无限重定向：把 Cloudflare SSL/TLS 设为 Full (strict)；Nginx 只做一次 http -> https 301。

白屏/路由404：Nginx 要有 try_files $uri /index.html;。

国内装依赖慢：设镜像 npm config set registry https://registry.npmmirror.com。

Actions 部署失败（权限）：确认 deployer 的 authorized_keys 正确，/var/www/my-site 对 deployer 可写。

MIME 导致样式 404：确保打包产物完整上传，Nginx root 指向 current，浏览器 F12 查看网络路径。

首屏慢：npm i -D rollup-plugin-visualizer 分析包体积；按需拆分、懒加载。

12. 你现在可以这么做（极简执行清单）

本地：按第 1 步创建项目，npm run dev 验证。

GitHub：创建仓库并 push。

服务器：按第 3 步装好 Nginx，建 /var/www/my-site 目录。

仓库：加上第 4 步的 deploy.yml，设置 Secrets。

提交一次到 main（哪怕改一个字），等待 Actions 完成。

打开 http://<服务器IP> —— 看到“✅ Hello from RackNerd …”就成功了。

（可选）绑域名 + HTTPS。

想让我把这些步骤做成一份可打印的清单或一键脚本也行；或者你把 RackNerd 的系统版本、域名 发我，我直接把 Nginx 配置 和 证书步骤按你的域名改好给你。

您说：
请重新写 我用的是windows系统
ChatGPT 说：
已思考 1m 14s

没问题！下面是专为 Windows 本地环境写的“从零到上线”教程：用 VSCode + GitHub + Cursor + RackNerd 服务器（Ubuntu） 搭一个 React（Vite） 网站；同时把 PyCharm 也串起来用到关键功能。
我给你两条路：

A. 极速上线（最短路径，先上结果）：本地打包 → Windows 用 scp 直接传到 RackNerd → Nginx 立刻对外。

B. 标准 CI/CD（长期省心）：GitHub Actions 自动构建+部署，一推送就上线，可回滚。

说明：你本地是 Windows；RackNerd 上通常是 Ubuntu。所以“服务器命令”是 Linux 的，但“本地命令/操作”我全部按 Windows 写（PowerShell）。

0）Windows 本地准备（一次性）
0.1 安装与检查

Node.js 18+（建议用 nvm-windows 管理多版本）

下载 nvm-windows：https://github.com/coreybutler/nvm-windows

安装后在 PowerShell 执行：

nvm install 20
nvm use 20
node -v
npm -v


（在大陆可加速：npm config set registry https://registry.npmmirror.com）

Git for Windows

安装后配置（把换行统一为 LF，避免构建问题）：

git config --global user.name "你的名字"
git config --global user.email "you@example.com"
git config --global core.autocrlf false


新建 .gitattributes（下文会给）确保用 LF。

VSCode

装扩展：ESLint、Prettier、GitHub Pull Requests、Remote - SSH。

Cursor（和 VSCode 并行用，指向同一项目文件夹即可）

PyCharm（建议 Professional）

用它做 Git 可视化、代码审查、远程 SSH、可选的部署脚本。

OpenSSH 客户端（Windows 10/11 自带）

ssh -V
scp -V

0.2 生成 GitHub SSH Key（在 Windows）
ssh-keygen -t ed25519 -C "you@example.com"
# 连按回车；默认保存在 %USERPROFILE%\.ssh\id_ed25519
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | Set-Clipboard


把剪贴板的公钥粘贴到：GitHub → Settings → SSH and GPG keys → New SSH key。

1）创建 React（Vite）项目（Windows 本地）
# 选一个目录
npm create vite@latest my-site -- --template react
cd my-site
npm i
npm i -D eslint prettier eslint-config-prettier eslint-plugin-react eslint-plugin-react-hooks


package.json（脚本）：

{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "lint": "eslint . --ext .js,.jsx --max-warnings=0",
    "format": "prettier -w ."
  }
}


.eslintrc.cjs：

module.exports = {
  env: { browser: true, es2021: true },
  extends: ["eslint:recommended", "plugin:react/recommended", "prettier"],
  parserOptions: { ecmaVersion: "latest", sourceType: "module" },
  plugins: ["react", "react-hooks"],
  settings: { react: { version: "detect" } },
  rules: { "react/prop-types": "off" }
};


.prettierrc：

{ "semi": true, "singleQuote": false, "printWidth": 100 }


关键： .gitattributes（防止 CRLF）：

* text=auto eol=lf


src/App.jsx（先放一个最小成功页）：

export default function App() {
  return (
    <div style={{fontFamily:"system-ui, sans-serif", padding:24}}>
      <h1>✅ Hello from RackNerd + Vite + React (Windows → Ubuntu)</h1>
      <p>改代码 → 提交 →（手动或自动）上线。</p>
    </div>
  );
}


本地运行：

npm run dev
# 打开 http://localhost:5173

2）初始化 Git & GitHub 仓库（Windows）
git init
git add .
git commit -m "chore: init vite react app"
# 如果装了 GitHub CLI：
# gh repo create my-site --public --source=. --remote=origin --push
# 没装就手动在 GitHub 创建仓库，然后：
git remote add origin git@github.com:<你的用户名>/my-site.git
git push -u origin main

3）RackNerd 服务器准备（Ubuntu，一次性）

下面都在 服务器上 执行（用 Windows PowerShell 连接）。
先用 root 登录创建部署用户，再用部署用户操作。

3.1 登陆并创建部署用户
ssh root@<你的服务器IP>


在服务器执行：

adduser deployer
usermod -aG sudo deployer
mkdir -p ~deployer/.ssh
chmod 700 ~deployer/.ssh


把你本地 id_ed25519.pub 内容粘贴到服务器：

nano ~deployer/.ssh/authorized_keys
chmod 600 ~deployer/.ssh/authorized_keys
chown -R deployer:deployer ~deployer/.ssh


断开，用部署用户重登验证：

ssh deployer@<你的服务器IP>

3.2 安装 Nginx + 基础目录
sudo apt update
sudo apt install -y nginx ufw
sudo ufw allow OpenSSH
sudo ufw allow 80
sudo ufw allow 443
sudo ufw --force enable
sudo systemctl enable nginx

sudo mkdir -p /var/www/my-site/releases /var/www/my-site/shared
sudo chown -R deployer:deployer /var/www/my-site

3.3 Nginx（先开 HTTP）

/etc/nginx/sites-available/my-site：

server {
  listen 80;
  server_name _;  # 暂时用IP访问；有域名后改成 yourdomain.com

  root /var/www/my-site/current;
  index index.html;

  location / {
    try_files $uri /index.html;
  }
}


启用并重载：

sudo ln -s /etc/nginx/sites-available/my-site /etc/nginx/sites-enabled/my-site
sudo nginx -t && sudo systemctl reload nginx

4）A 线：极速上线（手动打包+上传）
4.1 Windows 本地打包
npm run build


产物在 dist/。

4.2 用 scp 直接上传（Windows → 服务器）
$release = "release-" + (Get-Date -Format "yyyyMMddHHmmss")
ssh deployer@<服务器IP> "mkdir -p /var/www/my-site/releases/$release"
scp -r dist/* deployer@<服务器IP>:/var/www/my-site/releases/$release/
ssh deployer@<服务器IP> "ln -sfn /var/www/my-site/releases/$release /var/www/my-site/current && sudo nginx -t && sudo systemctl reload nginx"


现在打开浏览器访问：http://<服务器IP> → 看到 ✅ 页面即成功。

回滚：
列出版本：ls -1 /var/www/my-site/releases
切回旧版：ln -sfn /var/www/my-site/releases/<旧版本> /var/www/my-site/current && sudo nginx -t && sudo systemctl reload nginx

5）B 线：标准 CI/CD（GitHub Actions 自动化）
5.1 GitHub 仓库 Secrets

在仓库 → Settings → Secrets and variables → Actions，新建：

SSH_HOST：服务器 IP

SSH_USER：deployer

SSH_KEY：你为部署用户生成的 私钥（id_ed25519 的内容）

REMOTE_PATH：/var/www/my-site

如果你只生成过一把本机 key，也能用；更推荐给 deployer 独立一把。

5.2 工作流文件：.github/workflows/deploy.yml
name: Deploy my-site
on:
  push:
    branches: [ "main" ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
      - name: Install deps
        run: npm ci
      - name: Lint & Build
        run: |
          npm run lint
          npm run build
      - name: Create release tar
        run: |
          RELEASE="release-$(date +%Y%m%d%H%M%S)"
          echo "RELEASE=$RELEASE" >> $GITHUB_ENV
          mkdir -p out/$RELEASE
          cp -r dist/* out/$RELEASE/
          tar -C out -czf $RELEASE.tar.gz $RELEASE
          echo "ARTIFACT=$RELEASE.tar.gz" >> $GITHUB_ENV
      - name: Upload to server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_KEY }}
          source: "${{ env.ARTIFACT }}"
          target: "${{ secrets.REMOTE_PATH }}/releases"
      - name: Unpack & Switch symlink, reload Nginx
        uses: appleboy/ssh-action@v1.2.0
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_KEY }}
          script: |
            set -e
            cd ${{ secrets.REMOTE_PATH }}/releases
            tar -xzf ${{ env.ARTIFACT }}
            NEW=$(basename ${{ env.ARTIFACT }} .tar.gz)
            ln -sfn ${{ secrets.REMOTE_PATH }}/releases/$NEW ${{ secrets.REMOTE_PATH }}/current
            sudo bash -c "chown -h www-data:www-data ${{ secrets.REMOTE_PATH }}/current"
            sudo bash -c "chown -R www-data:www-data ${{ secrets.REMOTE_PATH }}/releases/$NEW"
            sudo nginx -t && sudo systemctl reload nginx


推一次 main，等工作流跑完，站点就自动更新。

6）绑定域名 + HTTPS（可选但强烈建议）

域名管理：A 记录指向你的服务器 IP。

服务器签证书（Let’s Encrypt）：

sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com


如果用 Cloudflare：把 SSL/TLS 模式设为 Full (strict)，避免“Too many redirects”。

7）把 Cursor 用起来（Windows 本地）

新建 .cursorrules（项目根）：

You are my frontend pair programmer.
Stack: Vite + React + ESLint + Prettier. No UI libs unless I say.
- Functional components & hooks only
- Extract UI into /src/components; <=200 LOC per component
- Add basic a11y (aria-*)
- Provide small testable examples when refactoring


常用指令：

“把 App.jsx 拆分 Header/Main/Footer，并写最简单的响应式导航。”

“为首页加三段落落地页，保持无第三方 UI 库，写出可复制代码。”

“根据 ESLint 报错自动修复并解释改动。”

8）VSCode（Windows）关键设置

保存自动格式化：settings.json

{
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  }
}


Remote - SSH：Ctrl+Shift+P → Remote-SSH: Add New SSH Host → ssh deployer@<IP>；
直接在服务器上打开 Nginx 配置或排错（不建议改生产代码，仅用于查看日志）。

GitHub PR 扩展：在 VSCode 里直接做 Review/合并。

9）PyCharm（Windows）你可以这样用

Git 可视化：分支、变基、冲突解决更直观。

远程 SSH：Tools → SSH Configurations，连上 RackNerd，开终端看日志：

sudo tail -f /var/log/nginx/access.log /var/log/nginx/error.log


一键部署脚本（可选）：用 Fabric 写个 deploy.py，在 PyCharm 里 Run：

# deploy.py
from fabric import Connection
import time, os
HOST = os.environ.get("SSH_HOST")      # 设为你的IP
USER = os.environ.get("SSH_USER","deployer")
REMOTE = os.environ.get("REMOTE_PATH","/var/www/my-site")

def build_local():
    os.system("npm ci && npm run build")

def deploy():
    rel = f"release-{time.strftime('%Y%m%d%H%M%S')}"
    os.system(f"mkdir -p out/{rel} && xcopy /E /I /Y dist out\\{rel} && tar -C out -czf {rel}.tar.gz {rel}")
    c = Connection(f"{USER}@{HOST}")
    c.put(f"{rel}.tar.gz", f"{REMOTE}/releases/{rel}.tar.gz")
    c.run(f"cd {REMOTE}/releases && tar -xzf {rel}.tar.gz && ln -sfn {REMOTE}/releases/{rel} {REMOTE}/current")
    c.sudo("nginx -t && systemctl reload nginx")

if __name__ == "__main__":
    build_local()
    deploy()


在 PyCharm 的 Run/Debug Configuration 里加上环境变量 SSH_HOST/REMOTE_PATH。

10）环境变量（Vite）

本地 .env：

VITE_API_BASE=https://api.example.com


代码：import.meta.env.VITE_API_BASE

GitHub Actions 想注入生产变量：把 VITE_API_BASE 也放进仓库 Secrets，然后工作流里：

- name: Export env
  run: echo "VITE_API_BASE=${{ secrets.VITE_API_BASE }}" >> $GITHUB_ENV

11）常见问题（Windows 视角）

打包后白屏 / 刷新 404：Nginx 配置要有
try_files $uri /index.html;

Cloudflare 循环跳转：SSL/TLS 设 Full (strict)；Nginx 只做一次 80→443 跳转。

Windows CRLF 导致构建怪事：确保有 .gitattributes，并 git config --global core.autocrlf false。

Actions SSH 失败：确认 SSH_KEY 填的是私钥内容；deployer 的 authorized_keys 正确；/var/www/my-site 对 deployer 可写。

国内安装依赖慢：npm config set registry https://registry.npmmirror.com。

端口占用/权限：Windows 本地开发如 5173 被占用，可改 vite.config.ts 的 server.port 或关掉占用程序。

12）今天就能上线的小清单（Windows）

先走 A 线：

按第 1 步创建并本地跑成功。

用第 3 步在服务器装好 Nginx，建好 /var/www/my-site。

执行第 4 步：npm run build → scp 上传 → 切 current → systemctl reload nginx。

浏览器打开 http://<服务器IP>：✅

再升级 B 线：
5. 配好 GitHub Secrets + deploy.yml。
6. 以后改代码只要 git push main 就会自动上线，还能回滚。

如果你愿意，把你的 服务器 IP / Ubuntu 版本 / 是否用 Cloudflare / 是否有域名 发我，我直接把 Nginx/HTTPS 配置按你环境改好给你。也可以把这套做成一键脚本（Windows PowerShell + 服务器 Shell）给你。