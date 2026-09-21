# 补环境框架工具（xl_cheerio_v2）

基于 **Node.js + vm2 + cheerio + node-canvas** 的 JavaScript 逆向补环境框架，用于在 Node 沙箱中模拟浏览器环境，直接运行目标网站的混淆 JS（瑞数、同花顺等），提取加密参数 / token。

---

## 一、它能做什么

把目标网站的混淆 JS（如瑞数 5 代、同花顺 Chameleon）丢进 `run/` 目录，框架自动拼接一套完整的浏览器环境（`window` / `document` / `navigator` / `location` / `canvas` / `XMLHttpRequest` / `localStorage` …）在 `vm2` 沙箱里运行，从而：

- 直接调用加密函数拿到 token（如 `window.aaa()` 的返回值）
- 避免每次手动补 `navigator`、`document` 等缺失属性
- 通过 Proxy 打印所有属性访问日志，定位"卡在哪一步"

## 二、目录结构

```
xl_cheerio_v2/
├── main.js                  # 入口：拼接环境代码 + 目标 JS，在 vm2 中运行
├── package.json
├── config/                  # 框架配置
│   ├── config.js            # 全局开关（debug / 瑞数模式 / 日志 / 代理等）
│   ├── tools.config.js      # 加载 tools/ 下的功能插件
│   ├── env.config.js        # 按顺序加载 env/ 下的浏览器环境文件
│   ├── changeDom.js         # 运行时把 location/document 注入沙盒
│   └── json.txt             # 示例：某瑞数站点的首页 HTML 样本
├── env/                     # 浏览器 API 环境模拟（100+ 文件）
│   ├── Window.js / Document.js / Navigator.js / Location.js
│   ├── HTMLDocument.js / Element.js / HTMLElement.js
│   ├── HTMLCollection.js / NodeList.js / Node.js
│   ├── Event.js / MouseEvent.js / XMLHttpRequest.js / WebSocket.js
│   ├── CanvasRenderingContext2D.js / WebGLRenderingContext.js
│   ├── Storage.js / CookieStore.js / History.js / Screen.js
│   └── htmlElements/        # 各类 HTML 元素（div/a/img/form/script…）
├── tools/                   # 框架核心工具函数
│   ├── envFunc.js           # 各环境对象的具体实现（最大文件）
│   ├── globalInit.js        # 沙盒初始化
│   ├── userInit.js          # 用户自定义初始化
│   ├── globalThis.js       # 全局对象挂载
│   ├── proxyObj.js         # Proxy 代理对象（打印属性访问日志）
│   ├── toolsFunc.js         # defineProperty / 事件绑定等通用函数
│   ├── toolsParseHtml.js    # cheerio 解析 HTML
│   ├── toolsPlugin.js       # Plugin 相关
│   ├── printLog.js          # 日志打印
│   ├── async.js             # 异步代码拼接
│   └── tuodom.js
└── run/                     # 目标脚本与示例
    ├── tonghuasun.js        # 示例：同花顺混淆 JS（Chameleon）
    ├── run.html             # 示例：同花顺首页 HTML
    └── lastDeal.js          # 运行结束后的收尾调用（如 get_ths()）
```

## 三、快速开始

### 1. 安装依赖

```bash
npm install
```

> 依赖里的 `canvas` 是原生模块（gypfile），如果安装失败先安装 windows 构建工具：
> ```bash
> npm install -g node-gyp
> npm install canvas
> ```

### 2. 替换目标 JS

把你要逆向的混淆 JS 放到 `run/` 下，然后修改 `main.js` 里的一行：

```js
const jscode = fs.readFileSync(`${run_path}/tonghuasun.js`)
//                                  ↑ 换成你的目标文件名
```

如果目标网站 HTML 需要解析，把 HTML 放到 `run/run.html`（框架会用 cheerio 加载它）。

### 3. 运行

```bash
node main.js
```

运行结束后：
- `run/lastDeal.js` 里的 `get_ths()` 会被调用，返回 `window.aaa()` 的结果（即加密 token）
- 所有属性访问日志打印在控制台
- `run/output.js` 会输出拼接后的完整代码，方便在浏览器里调试

## 四、常用配置（config/config.js）

| 配置项 | 作用 |
|--------|------|
| `bodavm.config.isdebug` | 是否开启 debugger 断点 |
| `bodavm.config.isrs` | 当前站点是否是瑞数（true=瑞数模式） |
| `bodavm.config.proxy` | 是否开启代理打印 |
| `bodavm.config.randomhook` | 是否 hook 随机数和时间（反检测） |
| `bodavm.config.printLog` | 是否打印属性访问日志 |

## 五、工作流程

```
main.js
  ├─ 读取 config/config.js            （全局配置）
  ├─ 拼接 tools/*.js                  （功能插件）
  ├─ 拼接 env/*.js                    （浏览器环境模拟）
  ├─ 拼接 run/tonghuasun.js           （目标混淆 JS）
  ├─ 拼接 run/lastDeal.js             （收尾调用）
  └─ 全部塞进 vm2 沙盒运行
```

## 六、示例：同花顺

`run/tonghuasun.js` 是同花顺 Chameleon 混淆后的 JS。运行 `node main.js` 后，`get_ths()` 会返回该站点的加密 token（Base64URL 字符串，每次运行随时间/随机数变化）。

## 七、注意事项

- `vm2` 有安全历史问题，**只用于运行你自己分析的代码**，不要跑不可信的外部脚本。
- 新加环境属性：在 `env/` 下按现有文件格式新增，再到 `config/env.config.js` 的 `getCode()` 里按顺序 `getFile(...)`。
- `node_modules/`、`run/output.js`、`run/log.txt` 均为运行产物，已在 `.gitignore` 中排除。
