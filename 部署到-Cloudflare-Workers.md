<!--toc:start-->

- [Fork 该项目](#fork-该项目)
- [设置自定义域名 / 路由](#设置自定义域名-路由)
  - [对于使用 Cloudflare 管理 DNS 的域名](#对于使用-cloudflare-管理-dns-的域名)
  - [对于未使用 Cloudflare 管理 DNS 的域名](#对于未使用-cloudflare-管理-dns-的域名)
- [设置要部署到的 Cloudflare Worker 的名称](#设置要部署到的-cloudflare-worker-的名称)
- [设置 Cloudflare API 令牌](#设置-cloudflare-api-令牌)
- [配置虚空订阅器](#配置虚空订阅器)
- [开启 Github Actions](#开启-github-actions)
- [部署到 Cloudflaer Worker](#部署到-cloudflaer-worker)
<!--toc:end-->

## Fork 该项目

1. 在 `Code` 界面点击 <kbd>Star</kbd> 再点击 <kbd>Fork</kbd>，到达 `Create a new fork` 界面
2. 点击绿色的 <kbd>Create fork</kbd>，等待几秒钟，自动跳转到你 Fork 的仓库

## 设置自定义域名 / 路由

点击 <kbd>wrangler.toml</kbd>，再点击铅笔图标的按钮，删掉下面这一行

```toml
routes = [{ pattern = "www.nahida.im/*", zone_name = "nahida.im" }]
```

### 对于使用 Cloudflare 管理 DNS 的域名

在 `wrangler.toml` 文件中添加如下内容：

```toml
routes = [{ pattern = "example.example.com", custom_domain = true }]
```

### 对于未使用 Cloudflare 管理 DNS 的域名

请使用 Worker 的路由功能，如下：

```toml
routes = [{ pattern = "example.example.com/*", zone_name = "example.com" }]
```

然后打开你的域名 DNS 管理面板，添加 `A` / `AAAA` / `CNAME` 记录，域名填路由的域名，这里为 `example.example.com`，内容填任意的 Cloudflare CDN 服务器，这里推荐使用 cmliu 大佬的优选域名 `cf.090227.xyz`

## 设置要部署到的 Cloudflare Worker 的名称

1. 点击 <kbd>Settings</kbd> > <kbd>Secrets and variables</kbd> > <kbd>Actions</kbd>
2. 点击 `New repository secret`，`Name` 为 `NAME`，内容填你想部署到的 Cloudflare Worker 名称（确保无重名 Worker / Page 即可）

## 设置 Cloudflare API 令牌

1. 新开一个标签页，登录 [Cloudflare 仪表板](https://dash.cloudflare.com)：
2. 点击右上角的用户图标，点击 <kbd>我的个人资料</kbd>
3. 在左侧菜单中，点击 `API 令牌`
4. 点击 <kbd>Create Token</kbd> 按钮
5. 选择 `API 令牌模板` 下的 `编辑 Cloudflare Workers` 模板
6. 账户资源选择 `所有账户`，区域资源选择 `所有区域`
7. 点击 <kbd>继续以显示摘要</kbd> 然后点击 <kbd>创建令牌</kbd>
8. 复制生成的令牌（重要：这是唯一一次显示完整令牌的机会）
9. 回到 Github 标签页，用同样的方式添加名为 `CLOUDFLARE_API_TOKEN` 的机密变量，内容为你复制的令牌

## 配置虚空订阅器

虚空订阅器读取 YAML 格式的配置文件，你可以在 [配置订阅器](./配置订阅器) 中找到示例配置文件和所有配置项的解释，根据自己的需求编写配置文件

## 开启 Github Actions

1. 转到 <kbd>Actions</kbd>，点击绿色的 <kbd>I understand my workflows, go ahead and enable them</kbd> 按钮
2. 点击侧边栏 `All workflows` 下的 <kbd>Deploy</kbd>，点击黄色条旁边的 <kbd>Enable workflow</kbd>

## 部署到 Cloudflaer Worker

点击 <kbd>Run workflow</kbd>，再点击弹出菜单中的绿色的 <kbd>Run workflow</kbd>，等待一会，就部署成功了
