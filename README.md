# Gooh 旅行计划

用 React、Tailwind CSS 和 Vite 实现的手机端交互原型。桌面居中显示 375px 设计画板，窄屏按比例显示，长页面在画板内滚动。

## 本地运行

需要 Node.js 20.19+ 或 22.12+。

```bash
npm ci
npm run dev
```

生产构建使用 `npm run build`，静态产物位于 `dist/`。使用 `npm run preview` 预览产物。

## 页面入口

| 页面或状态 | 地址片段 |
| --- | --- |
| 初次打开首页 | `#/` |
| 行程列表和计划菜单 | `#/plans`、`#/plans/menu` |
| 新建行程和已填表单 | `#/new`、`#/new/details`（做出选择后进入） |
| 日期、人数、偏好 | `#/new/options/date`、`#/new/options/people`、`#/new/options/preferences` |
| 行程初始状态、添加地点、搜索结果 | `#/trip/draft`、`#/trip/add`、`#/trip/search` |
| 行程详情和总览 | `#/trip/route`、`#/trip/overview` |
| 地点模式和按天模式 | `#/trip/map/places`、`#/trip/map/days` |

## 设计与交互

地点查询、旅行建议和路线使用本地示例数据。行程、备注、账单、行李和相册存于浏览器。可以在「即将出发 → 全部」和「我的」中找到新建的行程。新建页面从空白草稿开始。语音输入依赖浏览器支持和麦克风授权。

可导出的 Figma 素材已存入本地。Figma Starter 方案的连接器读取额度耗尽，地图底图与长行程详情的部分图层依据浏览器中可见的原稿重建。这些区域仍有视觉差异。运行环境缺少 PingFang SC 时会回退到本地中文字体。

[Figma 设计原稿](https://www.figma.com/design/mXLImwu3uwj9m8QnnYnVm8/111?node-id=0-1)

天气雨云采用 Google Noto Emoji v2.051。Apache 2.0 许可证位于 `public/licenses/noto-emoji.txt`。[Noto Emoji](https://github.com/googlefonts/noto-emoji/tree/v2.051)

成都博物馆和望江楼公园使用 CC0 实景照片，作者分别为 EditQ 和 Daderot。[成都博物馆照片](https://commons.wikimedia.org/wiki/File:Chengdu_Museum_1.jpg) · [望江楼公园照片](https://commons.wikimedia.org/wiki/File:Wangjiang_Tower_-_Wangjianglou_Park_-_Chengdu,_China_-_DSC06101.jpg)
