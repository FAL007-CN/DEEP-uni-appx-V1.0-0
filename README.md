<div align="center">

# DEEP · 数字生活

**基于 uni-app x 重写的「数字生活」实训 App —— 保留原版页面布局，观感升级，接口地址不落明文**

[![uni-app x](https://img.shields.io/badge/uni--app%20x-vapor%20mode-2B7FFF?style=flat-square)](https://doc.dcloud.net.cn/uni-app-x/)
[![Platform](https://img.shields.io/badge/platform-Android%207.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#)
[![HBuilderX](https://img.shields.io/badge/HBuilderX-5.34-4B8BF5?style=flat-square)](https://www.dcloud.io/hbuilderx.html)
[![Version](https://img.shields.io/badge/version-1.0.9-informational?style=flat-square)](#更新日志)
[![APK](https://img.shields.io/badge/APK-74.80%20MB-orange?style=flat-square)](#构建与打包)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)

</div>

---

## 📖 项目简介

「数字生活」是一个面向**时代楷模 / 英雄故事 / 公益活动 / 学习心得 / 数据分析**的移动应用，原版基于 uni-app（Vue 3 + WebView 渲染）。

本项目把它重写为 **uni-app x（蒸汽模式，视图层编译为字节码，原生渲染）**：

- **页面结构完全沿用原版**——13 个页面、区块顺序、`dl-*` 类名体系、rpx 尺寸都保留，只重做视觉；
- **接口地址不以明文出现**——源码和安装包里都搜不到；
- **图表不依赖 ECharts**——用 `uni.createCanvasContext` 手绘柱状图 / 折线图 / 饼图；
- **可本地离线打包**——配好 Android Studio 工程后不需联网、不用排队。

## ✨ 功能特性

| 模块 | 说明 |
| :--- | :--- |
| 🔐 登录 | 账号 / 手机号双 Tab 登录，自动保存 token，401 自动回登录页 |
| 🏠 首页 | 轮播图、六宫格入口、热点楷模新闻流、下拉刷新 + 加载更多 |
| 🔄 滚动 / 下拉刷新 | **13 个页面全部原生滚动**；除登录页外 **12 个页面下拉即刷新**，数据回来才收动画 |
| 🎖️ 英雄故事 | 卡片列表 → 详情页（正文 + 评论分页） |
| 🏅 楷模列表 | 图左文右的新闻行，支持分页 |
| 🤝 公益活动 | 活动列表 → **详情页**（确认框报名）→ 报名成功后人数 +1、显示报名时间；退回列表人数同步刷新 |
| ✨ 滑到底加载 | 8 个列表页 `onReachBottom` **自动加载下一页**，不用再点「加载更多」 |
| ✍️ 学习心得 | 「学习感言 / 学习历史」双 Tab，发布、删除、给历史加笔记（增删改）；笔记按 noteId 倒序，新笔记自动跳到最上面 |
| 📊 数据分析 | canvas 手绘：评论分性别柱状图、阅读趋势折线图、书籍类型占比饼图 |
| 🐳 AI 助手 | **流式输出**（打字机效果）+ **12 个工具调用**（查公益、查评论、查学习记录…）；支持 Qwen / DeepSeek / GLM / ChatGPT；没填 Key 走本地数据模式，照样查真数据；右上角「重新开始」清空对话 |
| 👤 个人中心 | 头像（相册 / 9 个内置 / 恢复默认）、资料、入口、退出登录 |
| 💝 物资捐赠 | 捐赠记录卡片列表 |

## 🧱 技术栈

| 层 | 选型 |
| :--- | :--- |
| 框架 | uni-app x（蒸汽模式，`vapor-render-target: bytecode`） |
| 语言 | uvue + UTS（TypeScript 语法） |
| 构建 | HBuilderX 5.34 编译器 / Gradle 9.2.1 + AGP 9.0.1（离线打包） |
| 图表 | 原生 `canvas` + `uni.createCanvasContextAsync`（零第三方依赖） |
| 网络 | `uni.request` 封装：统一拼地址、带 token、401 拦截、统一抛错 |

## 📂 目录结构

```text
.
├─ App.uvue                 应用入口 + 全局样式（dl-* 设计体系）
├─ main.ts
├─ manifest.json            uni-app x 配置（appid __UNI__EBEB11F）
├─ pages.json               13 个页面 + 原生导航栏 + 5 个 tabBar
├─ AndroidManifest.xml      自定义清单（放行明文 HTTP，见「接口地址」一节）
├─ common/
│  ├─ env.uts               ★ 接口地址（异或存储，运行时还原）
│  ├─ request.uts           网络层：拼地址 / 带 token / 401 回登录
│  ├─ api.uts               接口清单，一个接口一个函数
│  └─ ai.uts                AI 引擎：流式 + 12 个工具调用 + 本地兜底
├─ pages/                   13 个 .uvue 页面
├─ static/                  原工程 logo 与 tabbar 图标
├─ packaging/               离线打包改过的 gradle 配置 + 复现步骤
└─ README.md
```

## 🚀 快速开始

### 开发运行

```bash
# 1. 用 HBuilderX 5.34+ 导入本目录
#    文件 → 导入 → 从本地目录导入

# 2. 手机开启 USB 调试，连接电脑

# 3. 运行
#    运行 → 运行到手机或模拟器 → 运行到 Android App 基座
```

> 首次运行会提示下载「标准基座」，装到手机上即可热更新调试。

## 📦 构建与打包

### 方式一：云打包（最省事）

```bash
cli.exe pack --project "<本工程目录>" --platform android ^
  --android.packagename com.deep.shuzishenghuo --android.androidpacktype 0 ^
  --android.certfile "<你的 keystore>" --android.certalias <别名> ^
  --android.certpassword <密码> --android.storepassword <密码> ^
  --ignoreWarnings true
```

### 方式二：本地离线打包（不用排队）

详见 [`packaging/README.md`](packaging/README.md)，关键步骤：

1. 下载 **uni-app x 蒸汽模式离线 SDK**（版本必须与 HBuilderX 一致）；
2. **把 SDK 放到纯英文路径**（中文路径会被 Gradle 拒绝）；
3. 用 `packaging/` 里的三个 gradle 文件替换 demo 工程配置；
4. 导出 App 资源 → 拷入 `uniappx/src/main/assets/apps/`；
5. `gradlew.bat :app:assembleRelease`。

| 产物对比 | 体积 |
| :--- | :--- |
| demo 工程全量 | 165.6 MB |
| **精简后（本项目）** | **74.77 MB** |

## 🛡️ 接口地址为什么不写明文

`common/env.uts` 里没有 `http://…`，只有一串异或后的字节，运行时还原：

```ts
const _K : number[] = [0x5A, 0x17, 0xC3, 0x2E]
const _B : number[] = [50, 99, 183, 94, /* ... */]

function _restore() : string {
  let out = ''
  for (let i = 0; i < _B.length; i++) {
    out += String.fromCharCode(_B[i] ^ _K[i % _K.length])
  }
  return out
}
export const API_BASE : string = _restore()
```

**实测**：把 APK 当二进制全文搜索 `114.66.9.70`、`prod-api`，各命中 **0 次**。

> ⚠️ 这是提高阅读门槛，不是加密安全。真正的防护在服务端（域名白名单、请求签名、限流）。
> 另外后端目前只有 HTTP，项目根目录的 `AndroidManifest.xml` 里开了
> `android:usesCleartextTraffic="true"`；**升级到 HTTPS 后请删掉这一行**。

## 🔁 页面滚动与下拉刷新

### 滚动：真正的坑在根节点那句 `flex: 1`

蒸汽模式下 App 页面**默认就能滚**（[官方说明](https://doc.dcloud.net.cn/uni-app-x/page.html#disablescroll)），
前提是「滚动区的内容比屏幕高」。项目里每个页面根节点都叫 `.page`，原来写的是：

```css
.page { flex: 1; }
```

`flex: 1` 等于 `flex-grow:1; flex-shrink:1; flex-basis:0%`，页面高度会被**钉成屏幕高**，
里面的内容再长也撑不出滚动区 → 页面滑不动。官方文档里正好点了这个坑：

> 只有滚动区的子内容高度大于滚动容器，才能发生滚动。写如下代码，页面实际上无法滚动，
> 因为这个 view 占据所有剩余空间，导致滚动区内容的高度永远无法超过滚动容器的高度。
> `<view style="flex:1"></view>`

所以全部页面统一改成：

```css
.page {
  flex-grow: 1;    /* 内容不足一屏时撑满，背景不会缺一块 */
  flex-shrink: 0;  /* 内容超过一屏时不许被压回去 */
}
```

`flex-basis` 保持默认的 `auto`，高度就跟着内容走：**内容高 → 页面能滚；内容矮 → 铺满屏幕**。

> 数据分析页是特例：三块 canvas 会吃掉滑动手势，所以画布上面还盖了一层透明挡板
> `.chart-cover`（见 v1.0.2 的更新日志）。

### 下拉刷新：开关 + 处理函数，两步缺一不可

第一步，`pages.json` 里给页面开开关（少了这句，`onPullDownRefresh` 永远不会触发）：

```json
{
  "path": "pages/model/model",
  "style": { "navigationBarTitleText": "楷模列表", "enablePullDownRefresh": true }
}
```

第二步，页面里写处理函数，**等数据真的回来再收动画**（不要用 `setTimeout` 假装好了）：

```ts
onPullDownRefresh(() : void => {
  load(true).then(() : void => {
    uni.stopPullDownRefresh()
  }).catch((e : Error) : void => {
    uni.stopPullDownRefresh()   // 出错也要收，不然转圈转到底
  })
})
```

| 页面 | 下拉刷新做什么 |
| :--- | :--- |
| 首页 / 公益 / 心得 | 重新拉第一页（心得按当前 Tab 刷） |
| 楷模 / 英雄故事 / 身边英雄 / 物资捐赠 | 重新拉第一页 |
| 英雄详情 / 活动详情 | 重拉详情 + 评论 / 报名状态 |
| 个人中心 | 重拉用户资料（头像不动） |
| 数据分析 | 三路数据同时重拉，最后一路回来才收动画；画布没建好会补建 |
| AI 助手 | 只重读「设置」，**不清空对话**（要清空点右上角「清空」） |
| 登录页 | 不开下拉（没有可刷的数据），但内容超一屏时也能滚，弹键盘后登录按钮够得着 |

## 🐳 AI 助手：流式输出 + 工具调用

整个引擎在 `common/ai.uts`，能力照搬老工程 `utils/ai.js`；页面只剩对话和设置，保持简洁。

### 两种模式

| 模式 | 什么时候 | 怎么答 |
| :--- | :--- | :--- |
| 大模型模式 | 设置里填了 API Key | 按 OpenAI 协议直连。Qwen / DeepSeek / GLM / ChatGPT 换 `baseUrl` + `model` 就行，设置里点了名字自动填 |
| 本地数据模式 | 没填 Key，或模型连不上 | 关键词命中后**直接调本项目后端接口**，用真数据拼回答；查不到就直说查不到 |

### 两段式对话（function calling）

1. **第一段**带 `tools`（12 个）发出去。模型觉得要数据，就回一堆 `tool_calls`；
2. App 按工具名**真去调后端**，结果以 `role: "tool"` + `tool_call_id` 回传给模型；
3. 最多来回 3 轮（防止模型一直「再查一次」烧 token），然后**第二段**不带工具、`stream: true` 流式出最终答案。

界面上能看到一排小标签：`● 查询公益活动`（橙点=调用中，绿点=完成）——这是「它真的查了」的凭证。

| 工具名 | 干什么 | 打的后端接口 |
| :--- | :--- | :--- |
| `get_banner_list` | 首页轮播标题 | `/api/building/banner/list` |
| `search_model_news` | 楷模新闻（可按关键词筛） | `/api/model/list`（拉 50 条自己筛） |
| `search_hero_story` | 英雄故事 | `/api/hero/list` |
| `get_activity_list` | 公益活动列表 | `/api/activity/list` |
| `get_my_applications` | 我报了哪些活动 | `/api/activity/apply/list` |
| `get_study_summary` | 学习记录 + 笔记数 | `/api/history/list` |
| `get_comment_stats` | 2022 评论分月/分性别统计 | `/api/data/comment/list`（全量翻页） |
| `get_reading_stats` | 2022 阅读分月 + 书籍类型占比 | `/api/read/book/list`、`/api/read/book/list/type` |
| `get_donation_list` | 物资捐赠记录 | `/api/donation/list` |
| `get_user_profile` | 我的昵称/账号/余额 | `/api/common/user/getInfo` |
| `get_app_help` | 这个 App 有哪些功能、点哪里 | 本地常量表 |
| `get_around_hero` | 身边英雄 | `/api/around/list` |

### 流式是怎么做的

uni-app x 的 `uni.request` 支持 `enableChunked`，`RequestTask.onChunkReceived` 会一块块丢 `ArrayBuffer` 过来：

```ts
const task = uni.request({
  url: chatUrl, method: 'POST', data: payload,
  enableChunked: true, responseType: 'arraybuffer', timeout: 60000,
  success: (res) => { /* 整包回来时的兜底 */ },
  fail: (err) => { /* 退到非流式再试一次 */ }
})
task.onChunkReceived((res) => {
  feed(decodeUtf8(new Uint8Array(res.data)))
})
```

两件事必须自己做，不能指望库：

- **中文会被切成两半**：一个汉字 3 字节，网络分包不管字符边界 → 自己写 UTF-8 状态机，
  末尾不完整的字节留到下一块再拼（`utf8Pending`）；
- **SSE 事件也会被切开**：留一个字符串 buffer，按空行（`\n\n`，也认 `\r\n\r\n`）切事件，
  半截 JSON 直接跳过——这是正常现象，不是错误。

再加三层兜底：① 有的代理不看 `chunked`，`success` 里整包回来时把整包当 SSE / 普通 JSON 再解一遍；
② 流式请求直接失败，就退回一次非流式请求；③ 模型整个连不上，退到本地数据模式，并在回答前面说明原因。

### system prompt

```
你是「数字生活」App 内置的智能助手，名字叫小鲸。
回答要求：
1. 用简体中文，大白话，别端着，别用 markdown 标题；
2. 能简短就简短，一般不超过 150 字，除非用户要求详细；
3. 需要真实数据时，先调用工具查接口，再根据返回结果回答，不要编造数字；
4. 必须如实回答：查不到就老老实实说「这个我查不到」，不得数据造假，不许把猜测说成事实；
5. 用户问「怎么用某个功能」时，告诉他点哪里。
```

## ✅ 已做的校验

| 检查项 | 方法 | 结果 |
| :--- | :--- | :--- |
| 13 个页面编译 | `cli publish app --type appResource` | 通过，0 error / 0 warning |
| 安装包信息 | `aapt2 dump badging` | `com.deep.shuzishenghuo` / 1.0.9 / arm64-v8a |
| 用户信息取值 | 后端直连 + 模拟器实跑 | `/api/common/user/getInfo` 的 `data.userId = 1`；个人中心显示真实昵称/手机/余额，学习历史 24 条 |
| 笔记删除 | 模拟器实跑 + 后端复查 | 删除后 `wstudyNote` 变 `null`；添加/编辑/删除全链路通过，感言删除无回归 |
| AI 输入框字号 | 模拟器截图量字形墨高 | 34rpx；占位文字字形高 34px → 45px（+32%），发送按钮/设置面板同步放大 |
| 下拉刷新配置 | 解包读 `assets/.../app-config.js` | 12 个页面 `enablePullDownRefresh: true` |
| 明文放行 | `aapt2 dump xmltree` | `usesCleartextTraffic = true` |
| 签名 | `apksigner verify --print-certs` | 与自建 keystore 一致 |
| 地址泄露 | APK 二进制全文搜索 | `114.66.9.70` / `prod-api` 均 0 次 |
| 资源完整性 | 解包检查 | 含 `app-service.js`、`libskia.so`、框架快照 |

## ⚠️ 已知限制

1. **AI 助手默认「本地数据模式」**：不填 API Key 时用后端真实数据回答常见问题；填了才直连模型。切勿把 Key 写进客户端。
2. **图表是 canvas 手绘**：uni-app x 跑不了 ECharts，三张图按 v1.3.0 的 `dl-chart` 逐条对齐（固定 12 月标签、4 档网格、柱宽夹取 3~11px、折线白点蓝圈）。
3. **应用名为「DEEP数字生活」**：云打包时纯「数字生活」需上传软件著作权证书。
4. **只打 arm64-v8a**：x86 模拟器（如夜神）需在 `abiFilters` 里补上。
5. **精简版未做真机回归**：体积裁剪后结构核对通过，但本机无 arm64 设备验证运行。如出现白屏/闪退，多为某个 `uni-*` 模块被裁掉，按 `packaging/README.md` 加回即可。

## 🗓️ 更新日志

### v1.0.9 · 2026-11-30

- 🐞 **修「学习历史笔记删不掉」**：`DELETE /api/history/note` 的两个参数原来交给 `uni.request` 的 `data`，
  而 Android 端 DELETE 会把 `data` 当**请求体**发出去；后端用 `@RequestParam` 只从 URL 取，
  于是回 `500 Required Long parameter 'noteId' is not present`，界面上连个说得清的提示都没有。
  现在参数直接拼进 URL（`?noteId=…&studyHistoryId=…`），`request.uts` 的 `del()` 也不再收 `data`
- 🐞 **失败有话说**：删除成功提示「已删除」并刷新列表；失败提示「删除失败，请重试」，
  英文原始错误只写进 `console.log`；`noteId <= 0` 的脏数据不再提交
- 🛡️ **同一条链路的回归**：添加笔记（whaletest/hello）、编辑保存（PUT）、删除学习感言（路径参数）全部实测通过
- ✅ 后端复查：删除后 `/api/history/list` 里对应 `wstudyNote` 为 `null`（真删，不是只隐藏）
- 🧹 测试时删掉的演示笔记（qqq / 1001）已用 `addNote` 接口恢复，数据与测试前一致

### v1.0.8 · 2026-11-30

- 🐞 **修「AI 助手输入框文字太小」**：聊天输入框原来是 `font-size: 27rpx`（1080×2424 屏上约 15sp），
  占位文字又是浅灰，客户一眼就觉得像蚂蚁字。改成 **34rpx（约 19sp）**，高度 76 → 84rpx、行高 1.4、
  文字色固定 `#16181C`；「发送」按钮同步 27 → 30rpx、高度对齐 84rpx，位置和布局一点没动
- 🐞 **占位文字一起放大**：`placeholder-class` 换成专用的 `.ph-ai`（34rpx），再补一条
  `placeholder-style="font-size:34rpx;color:#B4B9C2"` 兜底——未输入时看到的那行提示不再是全页最小字号
- 🐞 **设置面板三个输入框一并放大**：全局 `.dl-input` 是 28rpx，这里单独加 `.ai-field` 提到 32rpx
  （接口地址 / 模型名 / API Key 都得一个字一个字核对，小字最容易抄错）
- ✅ 量过再交付：截图里「问点什么…」的字形墨高 34px → 45px（+32%），输入 `hello whale` 点发送，
  模型回「本地数据模式」答案，logcat 无 JS 报错

### v1.0.7 · 2026-11-30

- 🐞 **修「学习历史」永远显示「暂无学习历史」**：`/api/common/user/getInfo` 返回的是
  `{ code, msg, data: { userId, nickName, … } }`，用户对象在 `data` 里，代码却一直读 `body.getJSON('user')`
  → 拿到 `null`、`userId` 停在 0，历史接口按 `userId=0` 查永远 0 条。
  现在统一走 `request.uts` 的 `currentUser()` / `currentUserId()`（`data` 优先、`user` 兜底，并缓存 userId）
  实测：同一账号历史从 0 条变成 **24 条**，笔记（标题/内容/编辑/删除）全部正常显示
- 🐞 **连带修「个人中心」全项「未填写」**：昵称、性别、手机、邮箱、证件号、余额（700）、头像都取不到；
  登录后写入本地的昵称/头像也是空。同一处键名错误，这次一并对齐
- 🐞 **AI 助手的 `get_user_profile` 工具**：同样读 `user` 键，永远返回「没拿到用户信息」，改走 `currentUser()`
- 🛡️ **公益活动页不再「白一下」**：旧逻辑先 `list = []` 再发请求，一旦请求失败就只剩空白 +「暂无活动」；
  改成「请求成功才换数据」，失败时保留旧内容，并在空态给出具体原因 + 「点这里重试」按钮
- 🛡️ 三个列表（公益 / 感言 / 历史）的翻页改成「请求成功后才前进页码」，避免失败一次跳掉一页
- ✅ 模拟器实跑：公益活动列表 21 条、详情页报名人数 1206、学习历史 24 条、个人中心资料齐全，logcat 无 JS 报错

### v1.0.6 · 2026-11-30

- 🐞 **修「公益活动详情」打不开**（真机上显示「查询失败」或整页空白）：蒸汽模式里 `onLoad` 拿到的
  `options` 不是 `UTSJSONObject`，`options.getString('id')` 直接抛 `TypeError`，页面第一行就死了 →
  改成列表页跳转前把 id 存进 `common/route.uts` 的中转变量，详情页 `onLoad` 直接取（`options` 只留兜底）
- 🐞 **点卡片取到的 id 变成 0**：模板事件里读列表项的 `a.id`，拿到的是渲染层代理的默认值 0，
  改成传数组下标、在函数里读 `list.value[i].id`
- 🛡️ 详情页三层兜底：id 拿不到给明确提示（不再白屏）、详情接口报错时用列表接口兜底渲染、
  id 无效时报名按钮不提交（不再往后台塞 `activityId=0` 的脏报名）
- 🔍 **英雄故事详情**同款坑一起修好（标题、正文、评论、点击量都能出来）
- ✅ 这次在 Android 16 / x86_64 模拟器上真跑过：公益列表 → 详情 → 下拉刷新、英雄列表 → 详情 → 评论，
  logcat 里没有 `JSConsole` 报错

### v1.0.5 · 2026-11-30

- 🐳 **AI 助手补齐流式输出**：`uni.request` 开 `enableChunked`，`onChunkReceived` 里自己解 SSE，
  界面上是打字机效果 + 闪烁光标；中文跨包被切、事件被切、代理不 chunked 三种情况都做了处理
- 🛠️ **12 个工具调用（function calling）**：照着老工程 `utils/ai.js` 搬的，模型要数据时真去调后端，
  界面上冒小标签（橙点调用中 / 绿点完成），结果以 `role: "tool"` 回传；最多 3 轮，防止一直查
- 🔌 **四种服务一键填**：DeepSeek / 通义千问 / 智谱 GLM / ChatGPT，设置里点名字自动填 `baseUrl` + `model`
- 🧠 本地模式扩成 10 条真实数据问答（公益、评论、阅读、楷模、英雄、身边英雄、捐赠、学习、我的资料、功能说明）
- 🛡️ 三层兜底：整包非流式 → 流式失败退回非流式 → 模型连不上退回本地数据模式
- 🐞 流式滚动做了 150ms 节流，输出长回答时界面不抖

### v1.0.4 · 2026-11-30

- ✨ **公益活动详情**按原工程补齐：报名前弹确认框、报名成功后**重拉详情（人数 +1）**和报名状态、
  状态栏显示**报名时间**、正文保留换行（`white-space: pre-wrap`）；退回列表页 `onShow` 同步刷新人数
- ✨ **列表滑到底自动加载**：首页 / 公益 / 心得（双 Tab）/ 楷模 / 英雄 / 身边英雄 / 捐赠 / 英雄详情评论，
  共 8 处改成 `onReachBottom`；底部那行改成状态提示（加载中 / 上拉加载更多 / 没有更多了），原来的点按仍然可用
- 🐞 自动加载的连带问题：`onReachBottom` 会连着触发，正在加载时再翻页会**跳页** →
  `loadMore()` 里先判 `loading` 再 `pageNum + 1`
- ✍️ 学习历史按原工程**按笔记时间倒序**：有笔记的排前面（noteId 大的靠前），其余按发布时间倒序，新加的笔记直接跳到最上面
- 🐳 AI 助手：右上角「清空」改为**「重新开始」**（带确认框）；系统提示词加上
  「必须如实回答，查不到就老老实实说，不得编造数据」；本地模式新增两条真实数据回答（公益活动场次、我的学习记录条数）
- 👤 个人中心：头像支持**点开放大**、没选照片时用**服务器头像**兜底；相册选图读成 base64 存本机，重启不丢

### v1.0.3 · 2026-11-30

- 🐞 修复**其余页面滑不动**：根节点 `.page` 的 `flex: 1` 把页面高度钉成屏幕高，
  内容撑不出滚动区 → 全部改成 `flex-grow: 1; flex-shrink: 0;`（分析页同步统一）
- ✨ 12 个页面支持**下拉刷新**：首页 / 公益 / 心得 / 楷模 / 英雄 / 身边英雄 / 捐赠 /
  两个详情页 / 个人中心 / 数据分析 / AI 助手
- ⏱️ 下拉动画改成**数据回来才收**：`load(...).then(stopPullDownRefresh)`，不再用 `setTimeout` 假装
- 🎨 登录页同样去掉 `flex: 1`：小屏或弹出键盘时内容超一屏也能滚，登录按钮够得着

### v1.0.2 · 2026-11-30

- 🐞 修复数据分析页**滑不动**：安卓的 canvas 会吃掉滑动手势，页面几乎全被画布盖住 →
  在每块画布上盖一层透明挡板（`.chart-cover`），手势回到页面；同时去掉 `.page` 的 `flex: 1`（它会把页面高度钉成屏幕高）
- 🐞 修复第三张饼图「看不到」：它本来是滚下去才看得到的，滚不动就永远看不见
- 🛡️ 量宽拿到 0 时自动重试 3 次；画布上下文拿不到时隔 700ms 重来一轮（最多 2 次）

### v1.0.1 · 2026-11-30

- 🐞 修复数据分析三张图**画不出来**：uni-app x 已废弃 `uni.createCanvasContext` 那套旧 API，
  改用 `uni.createCanvasContextAsync` + W3C `CanvasRenderingContext2D`（详见 `packaging/README.md` 第七节）
- 🐞 修复统计数字错：三个分析接口必须真翻页（原来 `pageNum` 写死 1，同一页被算两遍）
- 🐞 修复性别统计恒为 0：后端 `commentUserSex` 是**数字** `0/1`，改成 `getNumber` 读取
- 🎨 画布宽高改为先量容器再写像素宽，高清屏按 `devicePixelRatio` 放大，线条不再发虚
- ⏱️ 分析接口超时放宽到 45 秒（一页 5000 条、单次响应约 1.7 MB）

### v1.0.0 · 2026-11-29

- ✨ 从 uni-app（Vue 3）重写为 **uni-app x 蒸汽模式**，13 个页面结构保持不变
- 🎨 视觉重做：iOS 风格卡片、圆角、阴影、字重层级；tabBar 与导航栏沿用原工程资源
- 📊 数据分析三张图改为 **canvas 手绘**，画法对齐 v1.3.0 的 `dl-chart`
- 🔒 接口地址改为异或存储，APK 内无明文
- 🩹 修复手机端 `网络异常：request system error`（Android 9+ 默认禁止明文 HTTP）
- 📦 打通本地离线打包，APK 从 165.6 MB 精简到 **74.77 MB**
- 🧹 仓库不含任何签名材料（`.gitignore` 已挡住 `signing/`、`*.keystore`、`*.jks`）

## 🤝 贡献

欢迎提 Issue / PR。提交前请确认：

- 不要在代码或资源里硬编码接口地址、密钥、keystore；
- 页面改动请保持原版结构，视觉升级走 `App.uvue` 的全局样式；
- 新增依赖请说明用途，避免把 demo 工程的大体积 SDK 带进来。

## 📄 许可证

本项目采用 [MIT License](LICENSE)。

## 📮 联系

- 作者：FAL007-CN
- Issue：[github.com/FAL007-CN/DEEP-uni-appx-V1.0-0/issues](https://github.com/FAL007-CN/DEEP-uni-appx-V1.0-0/issues)

---

<div align="center">

**如果这个项目对你有帮助，点个 ⭐ Star 支持一下吧**

</div>
