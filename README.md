# CT-EUS APP

基于 uni-app x (Vue 3) 和 Three.js 开发的 Android 原生应用，支持 3D GLB 模型展示和交互。

## 技术栈

- **框架**: uni-app x (Vue 3)
- **3D 引擎**: Three.js
- **开发工具**: HBuilderX
- **目标平台**: Android

## 项目结构

```
CT-EUS_APP/
├── App.uvue                      # 应用入口
├── main.uts                      # 主入口脚本
├── manifest.json                 # 应用配置
├── pages.json                    # 页面路由配置
├── package.json                  # NPM 依赖
│
├── pages/                        # 页面目录
│   ├── home/home.uvue           # 首页
│   ├── about/about.uvue         # 关于页
│   └── models/models.uvue      # 3D 模型展示页
│
├── static/                       # 静态资源
│   └── web/
│       └── model-viewer.html   # 3D 模型展示页面
│
└── components/                   # 组件目录
```

## 快速开始

### 环境要求

- HBuilderX 4.87 或更高版本
- Node.js (可选，用于安装依赖)
- Android Studio (可选，用于本地打包)

### 安装步骤

1. **克隆项目**
   ```bash
   git clone <repository-url>
   cd CT-EUS_APP
   ```

2. **安装依赖**
   ```bash
   npm install
   ```

3. **配置模型接口**
   
   打开 `static/web/model-viewer.html`，修改第 219 行的接口地址：
   ```javascript
   const MODEL_PATH = 'https://your-api.com/models/ct-eus.glb';
   ```

4. **运行项目**
   
   在 HBuilderX 中：
   - **运行到浏览器**: 运行 → 运行到浏览器 → Chrome
   - **运行到模拟器**: 运行 → 运行到手机或模拟器 → 运行到 Android App 基座

## 配置说明

### AppID 配置

`manifest.json` 中的 `appid` 字段：
```json
{
  "appid": "__UNI__72C3014"
}
```

如需修改，可在 HBuilderX 中：发行 → 原生 App - 云打包 → 获取 AppID

### TabBar 配置

`pages.json` 中的 `tabBar` 字段配置底部导航，包含三个页面：
- 首页
- 关于
- 3D 模型

### 3D 模型接口要求

| 参数 | 说明 |
|------|------|
| 请求方法 | GET |
| 响应类型 | `model/gltf-binary` 或 `application/octet-stream` |
| 返回内容 | GLB 模型文件二进制数据 |

## 打包 APK

### 方式一：云打包（推荐）

1. HBuilderX 中：发行 → 原生 App - 云打包
2. 填写应用信息（应用名称、版本号等）
3. 点击打包
4. 等待完成后，点击下载链接获取 APK

### 方式二：本地打包

1. 发行 → 原生 App - 本地打包
2. 等待编译完成，生成资源到 `unpackage/resources/app-android`
3. 用 Android Studio 打开该目录
4. Build → Build Bundle(s) / APK(s) → Build APK(s)
5. 生成的 APK 在 `app/build/outputs/apk/debug/` 目录

## 功能特性

### 3D 模型展示

- 支持加载 GLB 格式 3D 模型
- 三点布光系统（主光 + 补光 + 轮廓光）
- 实时阴影渲染
- 手势交互：
  - 单指拖动旋转
  - 双指捏合缩放
  - 双指拖动平移
- 底部工具栏：
  - 重置视角
  - 自动旋转开关

### 页面导航

底部 TabBar 导航，包含三个页面：
- **首页**: 应用欢迎页
- **关于**: 应用信息展示
- **3D 模型**: 3D 模型查看器

## 开发指南

### 添加新页面

1. 在 `pages/` 目录创建新文件夹和 `.uvue` 文件
2. 在 `pages.json` 的 `pages` 数组中注册路由
3. 如需添加到 TabBar，在 `tabBar.list` 中配置

### 修改 3D 模型展示

编辑 `static/web/model-viewer.html`：
- 修改场景配置（灯光、相机等）
- 调整模型缩放和位置
- 自定义交互逻辑

## 常见问题

### Q: 模型加载失败？
A: 检查接口地址是否正确，确保后端返回 GLB 格式文件。

### Q: 打包时提示 AppID 为空？
A: 在 `manifest.json` 中配置 `appid` 字段，或使用 HBuilderX 获取官方 AppID。

### Q: 云打包版本不匹配？
A: 确保运行基座 SDK 版本与 HBuilderX 版本一致（4.87）。

## 版本历史

- **v1.0.0** - 初始版本
  - 基础项目框架
  - 3D 模型展示功能
  - 底部 TabBar 导航

## 许可证

MIT

## 联系方式

如有问题，请联系开发团队。
