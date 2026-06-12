# Element 使用说明静态页

Matrix / Element 连接指南，部署后可作为根域名首页展示。

## 文件说明

| 文件 | 用途 |
|------|------|
| `index.html` | 主页面 |
| `element-logo.svg` | 页头 Logo 与 favicon |
| `appstore-ElementX.jpg` | iPhone 安装步骤截图 |
| `element-login.jpg` | 手动登录步骤截图 |
| `changprovider.jpg` | 更改账户提供方步骤截图 |
| `inputdomain.jpg` | 输入服务器地址步骤截图 |
| `chat-layout.png` | 消息布局（消息气泡）设置截图 |
| `space-group.png` | Space 分组 / 添加房间截图 |

`README.md` 仅供仓库阅读，**无需**上传到服务器。

## 部署目标路径

将所有网页资源（不含 `README.md`）放到 Matrix 服务器上的：

```
/matrix/static-files/public/
```

部署后目录结构示例：

```
/matrix/static-files/public/
├── .well-known/          # playbook 自动生成，勿删
│   └── matrix/
├── index.html            # 本指南（覆盖默认首页）
├── element-logo.svg
├── appstore-ElementX.jpg
├── element-login.jpg
├── changprovider.jpg
├── inputdomain.jpg
├── chat-layout.png
└── space-group.png
```

> `.well-known/` 由 [matrix-docker-ansible-deploy](https://github.com/spantaleev/matrix-docker-ansible-deploy) 管理，用于 Matrix 联邦与客户端发现。自定义 `index.html` 与其共存，互不影响。

## 1. 开启根域名托管

编辑 `inventory/host_vars/matrix.<你的域名>/vars.yml`，加入：

```yaml
# 开启根域名（如 yyyy.im）静态文件托管
matrix_static_files_container_labels_base_domain_enabled: true

# 禁止 playbook 覆盖自定义 index.html
matrix_static_files_file_index_html_enabled: false

# 禁止根域名自动跳转到 matrix.yyyy.im
matrix_static_files_container_labels_base_domain_root_path_redirection_enabled: false
```

说明见官方文档：[Serving the base domain](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-base-domain-serving.md)。

应用配置：

```bash
cd matrix-docker-ansible-deploy
ansible-playbook -i inventory/hosts setup.yml --tags=install-matrix-static-files,start
```

## 2. 上传文件

在本地项目目录执行（将 `user@your-server` 换成你的 SSH 地址）：

```bash
rsync -av \
  index.html \
  element-logo.svg \
  appstore-ElementX.jpg \
  element-login.jpg \
  changprovider.jpg \
  inputdomain.jpg \
  chat-layout.png \
  space-group.png \
  user@your-server:/matrix/static-files/public/
```

或使用 `scp`：

```bash
scp index.html element-logo.svg *.jpg *.png user@your-server:/matrix/static-files/public/
```

## 3. 验证

浏览器访问根域名，例如：

```
https://yyyy.im/
```

应显示 Element X 使用说明页。若仍是默认的 “Hello from …” 页面，检查 `matrix_static_files_file_index_html_enabled: false` 是否已生效，并确认 `index.html` 已正确上传。

## 修改页面内容

编辑 `index.html` 底部 `CONFIG` 对象：

```javascript
const CONFIG = {
  serverInput: "yyyy.im",              // App 里填写的服务器地址
  serverName: "yyyy.im",               // 用户 ID 后缀 @user:yyyy.im
  elementWebUrl: "https://element.yyyy.im",  // Element Web 地址
  communityName: "我们的聊天服务"
};
```

改完后重新 `rsync` / `scp` 上传即可，无需重新跑 playbook。

## 注意事项

- 图片路径在 `index.html` 中为相对路径，**所有文件必须放在同一目录**（`public/`）。
- 若使用外部 Nginx 反代而非 playbook 内置 Traefik，需确保 Web 服务器用户能读取 `/matrix/static-files`（通常将 `nginx` 加入 `matrix` 组）。详见 [configuring-playbook-own-webserver](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-own-webserver.md)。
- 重新运行 playbook 时，只要保持 `matrix_static_files_file_index_html_enabled: false`，就不会覆盖你的自定义 `index.html`；但 `.well-known` 等由 playbook 管理的文件仍会被更新。
