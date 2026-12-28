# 10 · 隐私政策静态站点部署说明 · 专注锁

> 目录：`上架材料包/10-隐私政策站点/`
> 用途：将本目录下的静态页面托管为 HTTPS 可访问的隐私政策站点，供各应用商店后台填写隐私政策 URL，并把真实地址回填到工程配置。
> 性质：纯静态 HTML + 内联 CSS，**无 CDN、无外部字体、无外部图片、无 JavaScript、无任何外部依赖与网络请求**；所有页面均为 UTF-8、`<html lang="zh-CN">`、移动端自适应（viewport、正文字号 ≥16px、行高 1.7）。
> 口径依据：`docs/04-隐私政策与权限说明.md`、`android/app/src/main/res/raw/privacy_policy.txt`、`user_agreement.txt`、`上架材料包/01-五店配置对照表.md`、`05-权限与隐私URL清单.md`、`06-会员与退款说明.md`、`android/app/build.gradle.kts`。

---

## 一、目录内容

| 文件 | 页面 | 互链 |
| --- | --- | --- |
| `index.html` | 目录页：四个页面入口 + 一句话产品说明 + 联系方式占位 | 可进入其余四页 |
| `privacy.html` | 隐私政策全文（对齐 `docs/04` 与应用内 `privacy_policy.txt` 口径） | 顶部导航 + 文内链接 |
| `terms.html` | 用户服务协议（对齐应用内 `user_agreement.txt`） | 顶部导航 + 文内链接 |
| `children.html` | 儿童及未成年人个人信息保护说明 | 顶部导航 + 文内链接 |
| `refund.html` | 会员与退款说明（6 元一次性买断、非订阅不自动续费、退款按商店规则、不引导站外支付） | 顶部导航 + 文内链接 |
| `README.md` | 本部署说明（不需要上传到托管站点） | — |

四个子页面顶部导航、页内相关页面链接与 `index.html` 入口互相可达；底部统一显示「生效日期：2026-12-25 ｜ 版本 V1.0 ｜ 2026-12-25」与联系邮箱占位。

## 二、部署前必须替换的占位

本目录页面中所有 `【】` 占位在部署前必须替换为真实信息，否则不得提交商店审核：

| 占位 | 出现位置 | 替换为 |
| --- | --- | --- |
| `【联系邮箱待填】` | 全部 5 个 HTML 页面的联系方式与页脚 | 可正常收信的真实联系邮箱 |
| `【开发者名称待填】` | `index.html`、`privacy.html`、`children.html` | 个人开发者姓名或单位主体全称（与商店后台主体、软著著作权人一致） |
| `【应用备案号待填】` | `privacy.html`、`children.html` | 按商店/备案实际要求填写；如当前无备案号，按商店后台要求处理（待后台核实） |

替换后建议全局搜索 `【` 确认页面中无残留占位（`README.md` 中的占位说明无需上传）。

## 三、三种静态托管方式的最小步骤

> 通用要求：托管后必须为 **HTTPS**、**无需登录即可直接访问**、地址稳定，审核期间与上架后均可正常打开。以下步骤为最小操作路径，控制台菜单名称可能随平台更新而变化，以实际控制台为准。

### 方式 A：GitHub Pages

1. 在 GitHub 新建一个 public 仓库（例如 `focuslock-legal`）。
2. 将本目录下 5 个 HTML 文件（`index.html`、`privacy.html`、`terms.html`、`children.html`、`refund.html`）上传/推送到仓库**根目录**（不要把中文父目录一起带进 URL 路径，避免路径编码问题；如放子目录，访问地址需带对应子目录路径）。
3. 进入仓库 `Settings` → `Pages` → `Build and deployment`：`Source` 选 `Deploy from a branch`，`Branch` 选 `main`（或 `master`）的 `/ (root)`，保存。
4. 等待约 1—2 分钟构建完成，访问：
   - `https://<你的GitHub用户名>.github.io/<仓库名>/privacy.html`
   - 逐页打开 `index.html`、`terms.html`、`children.html`、`refund.html` 验证。
5. 可选自定义域名：`Settings` → `Pages` → `Custom domain` 填入自有域名 → 在 DNS 服务商添加 `CNAME` 记录指向 `<你的GitHub用户名>.github.io` → 保存后勾选 `Enforce HTTPS` → 等待证书签发后使用 `https://<你的域名>/privacy.html`。
6. 注意：GitHub Pages 在部分网络环境下可能访问较慢或不稳定；如审核期间无法稳定打开，请改用方式 B 或方式 C。是否满足各商店对隐私政策页访问的要求：待后台核实。

### 方式 B：对象存储静态托管（阿里云 OSS / 腾讯云 COS 等具备静态网站托管能力的对象存储）

1. 在对应云厂商控制台创建存储桶（Bucket），按控制台说明开启「静态网站托管」，将默认首页设为 `index.html`，默认 404 页可按需设置（可选）。
2. 将 5 个 HTML 文件上传到存储桶**根目录**，保持文件名不变（全小写，勿改扩展名）。
3. 按云厂商要求配置访问权限（允许匿名只读访问静态页面），并绑定自有域名、完成 CNAME 解析与 HTTPS 证书配置（具体权限名称、默认域名能否直接访问、HTTPS 配置方式、是否需要 ICP 备案等以云厂商控制台及商店要求为准，待后台核实）。
4. 验证：浏览器访问 `https://<绑定域名>/privacy.html`，逐页检查 5 个页面与互链。
5. 如暂不绑定域名，需确认对象存储默认域名支持 HTTPS 直接访问且符合商店对隐私政策 URL 的要求；否则建议绑定自有域名。

### 方式 C：自有域名 / 自有服务器静态托管

1. 将 5 个 HTML 文件上传到站点目录（例如 `/var/www/focuslock-legal/`），保持文件名不变。
2. 在 Nginx 配置站点（示例，证书路径按实际替换）：

   ```nginx
   server {
       listen 443 ssl;
       server_name legal.example.com;
       root /var/www/focuslock-legal;
       index index.html;

       ssl_certificate     /path/to/fullchain.pem;
       ssl_certificate_key /path/to/privkey.pem;

       location / {
           try_files $uri $uri/ =404;
       }
   }

   server {
       listen 80;
       server_name legal.example.com;
       return 301 https://$host$request_uri;
   }
   ```

3. 配置 DNS 解析将域名指向服务器，使用有效 HTTPS 证书（如 Let's Encrypt 或云厂商证书），确保 HTTPS 可直接访问且无混合内容。
4. 验证：访问 `https://<你的域名>/privacy.html`、`https://<你的域名>/index.html` 等 5 个页面，确认无需登录、无跳转、互链正常。
5. 域名是否需要 ICP 备案、各商店是否要求特定域名资质：待后台核实。

## 四、每个渠道 PRIVACY_URL 回填对照表

> 当前仓库 `android/app/build.gradle.kts` 中五渠道 `PRIVACY_URL` 均为占位地址，**尚未回填**；本任务只新增文档/HTML，未修改 `build.gradle.kts`，需由开发/提交人在部署完成后按表回填，并重新构建对应渠道包核对 `BuildConfig.PRIVACY_URL`。

| 渠道 | flavor | 当前占位 URL | 部署后应回填的 URL | 回填位置（`android/app/build.gradle.kts`） |
| --- | --- | --- | --- | --- |
| 小米 | `xiaomi` | `https://example.com/privacy/xiaomi` | `https://<你的域名>/privacy.html` | 第 30 行，`create("xiaomi")` 内 `buildConfigField("String", "PRIVACY_URL", "\"https://example.com/privacy/xiaomi\"")` |
| OPPO | `oppo` | `https://example.com/privacy/oppo` | `https://<你的域名>/privacy.html` | 第 38 行，`create("oppo")` 内 `buildConfigField("String", "PRIVACY_URL", "\"https://example.com/privacy/oppo\"")` |
| vivo | `vivo` | `https://example.com/privacy/vivo` | `https://<你的域名>/privacy.html` | 第 46 行，`create("vivo")` 内 `buildConfigField("String", "PRIVACY_URL", "\"https://example.com/privacy/vivo\"")` |
| 华为安卓版 | `huawei` | `https://example.com/privacy/huawei` | `https://<你的域名>/privacy.html` | 第 54 行，`create("huawei")` 内 `buildConfigField("String", "PRIVACY_URL", "\"https://example.com/privacy/huawei\"")` |
| 应用宝 | `tencent` | `https://example.com/privacy/tencent` | `https://<你的域名>/privacy.html` | 第 62 行，`create("tencent")` 内 `buildConfigField("String", "PRIVACY_URL", "\"https://example.com/privacy/tencent\"")` |

回填说明：

1. 五个渠道可以填写同一个隐私政策地址（推荐统一指向 `https://<你的域名>/privacy.html`），也可以按渠道分别填写不同地址；如分别填写，需保证每个地址均直接可访问、无需登录、HTTPS 有效；
2. 文件名区分大小写，路径以实际部署为准（例如部署在子目录时为 `https://<你的域名>/<子目录>/privacy.html`）；
3. 回填后重新构建对应渠道包，核对生成的 `BuildConfig.PRIVACY_URL` 实际值（示例路径：`android/app/build/generated/source/buildConfig/<flavor>/<buildType>/com/focusLock/android/BuildConfig.java`），不得以 `example.com` 占位地址提交；
4. 同时在各应用商店后台的「隐私政策 URL / 隐私政策网址」栏目填写同一个真实可访问地址；
5. 各商店后台是否允许五店共用同一 URL、是否要求 URL 与包名/应用名一一对应：待后台核实。

### 鸿蒙侧说明

- 经核查 `focuslock-harmony/AppScope/app.json5` 与 `focuslock-harmony/entry/src/main/module.json5`：**未发现** `PRIVACY_URL` 或隐私政策网址相关配置字段（`module.json5` 中 `requestPermissions` 为空数组 `[]`）；`docs/04-隐私政策与权限说明.md` 第三节中「鸿蒙版（华为应用市场）」隐私政策 URL 为 `【待填写】`。
- 因此鸿蒙版无需回填 `build.gradle.kts`；请将部署后的 `https://<你的域名>/privacy.html` 直接填写到华为应用市场（AppGallery Connect）后台对应的「隐私政策网址」栏目，并核对是否还有鸿蒙包内其他配置或资质栏目需要填写：待后台核实。
- 如需在鸿蒙工程中新增隐私政策 URL 配置，属于代码变更，本次未做、也不在本任务范围内。

## 五、上线自检清单

- [ ] **占位已替换**：5 个 HTML 中 `【联系邮箱待填】`、`【开发者名称待填】`、`【应用备案号待填】` 已全部替换为真实信息，页面中无残留 `【`；
- [ ] **HTTPS**：所有页面通过 `https://` 直接访问，证书有效，无证书警告、无混合内容；
- [ ] **可直接访问、无需登录**：未登录/无痕窗口打开 `privacy.html` 等页面可直接显示，无登录墙、无弹窗、无多余跳转；
- [ ] **无死链**：逐一点击顶部导航、页内相关页面链接、`index.html` 四个入口，全部可达（`privacy.html`、`terms.html`、`children.html`、`refund.html`、`index.html` 五页互通）；可访问 `/privacy.html` 等完整路径，不依赖目录默认页之外的隐藏路由；
- [ ] **手机端可读**：手机浏览器打开检查 viewport 生效、正文字号不小于 16px、行高 1.7、表格可横向滚动而不撑破页面、无需缩放即可阅读；
- [ ] **无外部请求**：浏览器开发者工具 Network 面板确认仅加载当前 HTML 文档，无 CDN、无外部字体、无图片、无脚本请求；
- [ ] **页脚信息正确**：每页底部显示「生效日期：2026-12-25 ｜ 版本 V1.0 ｜ 2026-12-25」与联系邮箱；
- [ ] **口径一致**：页面内容与 `docs/04-隐私政策与权限说明.md`、应用内 `privacy_policy.txt` / `user_agreement.txt`、`上架材料包/06-会员与退款说明.md` 一致，未新增应用不具备的能力；
- [ ] **五渠道已回填**：`android/app/build.gradle.kts` 五处 `PRIVACY_URL` 已替换为真实地址并重新构建核对 `BuildConfig.PRIVACY_URL`；
- [ ] **商店后台已填写**：小米 / OPPO / vivo / 华为安卓版 / 应用宝后台及华为鸿蒙版后台的隐私政策 URL 栏均填写真实地址；
- [ ] **文案复检**：对站点 HTML 与 `09-单机应用说明与承诺函模板.md` 做一次文案检查，无与产品事实不符的夸大表述，无占位页。

## 六、维护注意

1. 本目录为纯静态页面，**不要**在页面中加入统计脚本、广告代码、外部字体或任何第三方资源；
2. 隐私政策如有实质变更，须同步更新：本目录 HTML 的版本号/生效日期、`docs/04-隐私政策与权限说明.md`、应用内 `res/raw/privacy_policy.txt`（及鸿蒙端协议页面），保持一致后再部署；
3. 站点更新后重新按第五节勾选自检，并确认旧地址仍可访问或按商店要求同步更新后台 URL；
4. 本目录不存放任何真实证件、密钥或未脱敏个人信息。

---

*（本文件完，2026-12-28 新增；对应上架材料包 09 与 10，未修改任何既有文件）*
