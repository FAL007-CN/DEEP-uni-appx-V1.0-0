# DEEP数字生活 · uni-app x 版 v1.0.0

把 `F:\职业技能大赛\demo2026.11.12\DEEP-uniapp`（uni-app Vue3）**按原版布局**重写成 uni-app x，界面做 iOS 风格的观感升级，接口地址不再以明文出现。

> 原工程没有改动；本目录是独立产物。

---

## 1. 这一版和上一版的区别（重要）

上一版我把页面版式重做了（渐变大标题、四宫格、统计卡、自绘 tab 图标）——**那不是我该做的**。这一版已改回：

- **页面结构、区块顺序、类名体系全部沿用原工程**（`dl-card` / `dl-news` / `dl-grid` / `dl-field` / `dl-sheet` 等，尺寸继续用 rpx）
- **tabBar 图标、原生导航栏、页面标题**都换回原工程那一套
- 只改「皮肤」：圆角、阴影、字重与字色、留白、按钮圆角与投影、tab 下划线

## 2. 基本信息

| 项 | 值 |
|---|---|
| 框架 | uni-app x（HBuilderX 5.34，蒸汽模式，视图层编译为字节码） |
| 语言 | uvue + UTS（TS 语法） |
| 页面 | 13 个，路由与标题与原版一致 |
| 包名 / 应用名 | `com.deep.shuzishenghuo` / DEEP数字生活 |
| 版本 | 1.0.0（versionCode 100） |
| minSdk / targetSdk | 23 / 36 |
| ABI | arm64-v8a |
| 安装包 | `DEEP数字生活-x-v1.0.0.apk`（74.77 MB，本机离线打包精简版） |

## 3. 目录结构

```
DEEP-uniapp x - v1.0.0/
├─ App.uvue              全局样式（原 App.vue 那套 dl-* 的 uvue 版）+ 启动守卫
├─ main.ts
├─ manifest.json         appid __UNI__EBEB11F
├─ pages.json            13 页 + 原生导航栏 + 5 个 tab（原图标）
├─ common/
│  ├─ env.uts            ★ 接口地址（异或存储）
│  ├─ request.uts        网络层：拼地址 / 带 token / 401 回登录
│  └─ api.uts            接口清单（含手机号登录、笔记增删改）
├─ pages/                13 个 .uvue（结构与原版一一对应）
├─ packaging/           离线打包改过的 gradle 配置 + 说明
├─ static/               原工程的 logo 与 tabbar 图标
└─ DEEP数字生活-x-v1.0.0.apk
```

## 4. 逐页对照（结构都还在）

| 页面 | 原版有什么 | 现在 |
|---|---|---|
| 登录 | 渐变底 + 「数字生活 / DIGITAL LIFE」+ 账号/手机号双 Tab + 测试账号提示 | 一样，卡片圆角与按钮投影更柔 |
| 首页 | 轮播图 + 六宫格 + 「热点楷模新闻」+ 新闻列表（图左文右）+ 查看更多 | 一样，卡片加了圆角与浅阴影 |
| 公益活动 | 卡列表：封面、标题、报名人数、时间、详情、发起方 + 报名按钮 | 一样 |
| 活动详情 | 详情卡 + 报名卡片（状态文案 + 按钮） | 一样 |
| 学习心得 | 「学习感言 / 学习历史」双 Tab、感言表单、历史卡片带笔记区块、底部笔记抽屉 | 一样，笔记增删改都通了 |
| AI 助手 | 小鲸头部 + 设置/清空、气泡消息、快捷提问、输入栏、设置抽屉（地址/模型/Key） | 一样；没填 Key 时走「本地数据模式」 |
| 数据分析 | 三张图卡：性别评论柱状、阅读趋势、书籍类型占比 | 三张卡都在，echarts 换成 view 自绘 |
| 楷模列表 | 图左文右的新闻行 + 加载更多 | 一样 |
| 英雄故事 | 大图卡片列表 → 详情 | 一样 |
| 英雄详情 | 详情卡 + 评论区（头像/昵称/内容/点赞）+ 加载更多评论 | 一样 |
| 身边英雄 | 大图卡片列表 | 一样 |
| 物资捐赠 | 卡片：图 + 内容 + 捐赠人/数量/日期 | 一样 |
| 个人中心 | 渐变头部头像 + 资料行 + 入口行 + 退出 + 换头像抽屉（相册/内置/恢复） | 一样，内置 9 个头像 |

## 5. 接口地址怎么藏的

`common/env.uts` 里没有 `http://…`，只有一串异或后的数字，运行时还原：

```ts
const _K : number[] = [0x5A, 0x17, 0xC3, 0x2E]
const _B : number[] = [50, 99, 183, 94, ...]
```

**实测**：把 APK 当二进制搜 `114.66.9.70`、`prod-api` → 各 **0 次**。

边界说明：这是「提高阅读门槛」，不是加密安全；真正的防护在服务端（白名单、鉴权、限流）。换服务器时改 `_B` 即可。

## 6. 运行 / 打包

```bat
:: 只出本地资源
cli.exe publish app --type appResource --project "<工程目录>"

:: 云打包出 APK（需要你自己的 Android 证书）
cli.exe pack --project "<工程目录>" --platform android ^
  --android.packagename com.deep.shuzishenghuo --android.androidpacktype 0 ^
  --android.certfile "<你的 keystore 路径>" --android.certalias <别名> ^
  --android.certpassword <证书密码> --android.storepassword <证书库密码> ^
  --ignoreWarnings true
```

签名证书**不在仓库里**：本工程不含 keystore，打包请用你自己的证书。
提醒：同一个包名后续升级必须用同一份证书，keystore 请自己妥善备份，不要提交到仓库。

## 7. 校验记录

| 项 | 方法 | 结果 |
|---|---|---|
| 13 页编译 | `cli publish app --type appResource` | 编译成功，0 error / 0 warning |
| 安装包信息 | `aapt2 dump badging` | `com.deep.shuzishenghuo` 1.0.0 / minSdk 23 / arm64-v8a |
| 签名 | `apksigner verify --print-certs` | 签名有效（证书不入库） |
| 地址明文 | APK 二进制全量搜索 | `114.66.9.70`、`prod-api` 均 0 次 |
| 版式 | H5 预览截图比对原版 | 登录页结构一致（logo / 双 Tab / 测试账号 / 页脚） |

## 8. 已知限制

1. **AI 助手默认「本地数据模式」**：原版把 DeepSeek Key 写在 config 里（等于公开）。现在填 Key 才直连模型，不填就用后端真实数据回答常见问题；设置抽屉里可自己填地址/模型/Key。
2. **三张图是 canvas 手绘的**：画法完全对齐 v1.3.0 项目的 `components/dl-chart`——固定 12 个月标签、4 档网格线（坐标 +0.5 抗锯齿）、柱宽按格宽 `group*0.34` 夹在 3~11px、折线点白底蓝圈并在上方标数值、图例画在右上角。字段沿用 `commentTime` / `commentUserSex`（0 男 1 女）/ `readTime` / `bookTypeName`，也保留了 `createTime`、`sex` 等兜底。
3. **应用名是「DEEP数字生活」**：云打包时「数字生活」被要求上传《软件著作权》，加前缀后才通过。
4. **H5 预览右边缘会被裁一点**：uvue 的 web 渲染器给 `view` 加了 `width:100%` 基础样式，再叠加 `margin` 就会溢出。**APK 走原生渲染不受影响**；要做 H5 版就把卡片左右 `margin` 换成外层容器 `padding`。
5. 只打了 arm64-v8a（x86 模拟器如夜神跑不了）。

---

**v1.0.0 ｜ 2026-11-29 ｜ HBuilderX 5.34（uni-app x 蒸汽模式）**
**APK SHA-256：`2342B3C67F13AFD987B94D85BAFE4F281C8EC1907CEA9E8C6AA6D6688DB52DFD`**

## 9. 明文 HTTP 的放行（v1.0.0 修复）

手机上报 `网络异常：request system error` 的原因不是代码，是系统：**Android 9（API 28）起默认禁止明文 HTTP**，而项目接口是 `http://114.66.9.70:10002`，targetSdk 又是 36，请求被系统直接拦掉。

修法：项目根目录加了 `AndroidManifest.xml`（uni-app x 官方支持的「自定义清单」，云打包时合并进最终清单）：

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
          xmlns:tools="http://schemas.android.com/tools"
          package="com.deep.shuzishenghuo">
    <application android:usesCleartextTraffic="true" />
</manifest>
```

验证方式：`aapt2 dump xmltree <apk> --file AndroidManifest.xml | findstr usesCleartextTraffic`，能打出 `="true"` 就说明进包了。

> 后端上了 HTTPS 以后，请把这一行删掉——放行明文毕竟是妥协。

## 10. 变更记录

### 2026-11-29 · 离线打包修一轮

- **修掉手机端 `网络异常：request system error`**：Android 9+ 默认禁止明文 HTTP，项目根目录新增 `AndroidManifest.xml`，
  在 `<application>` 上加 `android:usesCleartextTraffic="true"`。已在打出的 APK 里用
  `aapt2 dump xmltree` 验证该值为 `true`。
- **柱状图 / 折线图 / 饼图重画**：按 v1.3.0 的 `components/dl-chart` 逐条对齐（网格、刻度、柱宽夹取、
  折线圆点、图例位置），数据字段也换成 `commentTime` / `commentUserSex` / `readTime` / `bookTypeName`。
- **改用本机 Android Studio 离线打包**：uni-app x 蒸汽模式离线 SDK（
  `Android-uni-app-x-vapor-SDK@101387-5.34`）+ Gradle 9.2.1 + AGP 9.0.1，
  `:app:assembleRelease` 通过（517 个任务）。产物 `app-release.apk` 165.6 MB——
  体积大是因为 SDK 的 demo 工程把所有模块（广告 / 地图 / 推送 / 支付 / 人脸）都编了进去。
- **仓库不再包含签名证书**：`.gitignore` 挡住 `signing/`、`*.keystore`、`*.jks`；压缩包内也没有 APK（165 MB 超出 GitHub 单文件 100 MB 限制）。

### 2026-11-29 · 离线包瘦身 165.6 → 74.77 MB

- **删掉 demo 模块**：`settings.gradle` 只留 `:app`、`:uniappx`，去掉 14 个示例模块。
- **删掉用不上的三方 SDK**：广告全家桶（穿山甲/优量汇/快手/Baidu/倍孜/章鱼/advista/Funlink/ms/wind/wm/YmDcloud/uniad）、
  阿里人脸与 APSecurity、直播推流、条码、相机、腾讯与高德地图、个推、支付、分享、websocket、MLKit、七牛播放器、leakcanary。
- **两个坑**：`uni-network-cronet-gms` 与 `uni-network-cronet` 类冲突要 exclude；
  `richtext-release.aar` 不能删——`libskia.so` / `libskunicode_icu.so` 文本渲染引擎在它里面。
- **一次事故**：删依赖时把 `implementation project(':uniappx')` 也删了，导致 APK 里没有 `app-service.js`、
  也没有 skia，装上必白屏；补回后才正常。
- 体积构成变化：`lib/` 118 MB → 约 60 MB，`classes*.dex` 63 MB → 约 20 MB。
- 改动后的三个 gradle 文件放在 `packaging/`，附复现步骤与坑位记录。
