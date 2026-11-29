# DEEP 数字生活 · uni-app x v1.0.0

「数字生活」App 的 uni-app x 重写版：保留原工程页面版式，只做观感升级（iOS 风格）；接口地址不以明文出现在源码与安装包里。

## 文件

| 文件 | 说明 |
|---|---|
| `DEEP-uniapp-x-v1.0.0.7z` | 完整工程 + 已签名 APK（解压即用） |

## 包内包含

- 13 个 `.uvue` 页面：首页 / 公益活动 / 学习心得 / AI 助手 / 数据分析 / 楷模 / 英雄 / 身边英雄 / 物资捐赠 / 个人中心 / 登录 / 两个详情页
- `common/env.uts`：接口地址异或存储，运行时还原
- `pages/analysis/analysis.uvue`：三张图用 **canvas 手绘**（柱状 / 折线 / 饼图），画法参考 v1.3.0 的 `dl-chart`
- `DEEP数字生活-x-v1.0.0.apk`：20.64 MB，`com.deep.shuzishenghuo` v1.0.0，minSdk 23，arm64-v8a

## 技术栈

uni-app x（HBuilderX 5.34 蒸汽模式，视图层字节码）+ uvue / UTS。

## 说明

- **不包含签名证书**：仓库与压缩包内都没有 keystore，打包请使用你自己的证书
- 应用名取「DEEP数字生活」：云打包时「数字生活」需上传软件著作权证书
- 图表不用 echarts（uni-app x 跑不了），改用 `uni.createCanvasContext` 手绘
- AI 助手默认「本地数据模式」，填 API Key 才直连模型