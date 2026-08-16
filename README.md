# 七夕邀约网页母版

一个完全独立的单文件网页。打开 `index.html` 即可运行，也可以直接部署到 GitHub Pages。

## 修改姓名、日期和地点

打开 `index.html`，搜索：

```js
const CONFIG = {
```

只修改这个配置对象里的内容即可：

- `fromName`：邀请人姓名
- `toName`：对方姓名
- `dateTime`：约会日期和时间
- `restaurant`：吃饭地点
- `meetingPlace`：见面地点
- `invitationText`：邀请正文
- `closingText`：同意后的结尾文案

其他 HTML、CSS 和 JavaScript 不需要修改。

## 发给豆包的修改指令

> 请读取这个 GitHub 项目里的 index.html。不要重写网页，不要改变页面结构、视觉风格、动画和交互。只修改 JavaScript 顶部的 CONFIG 配置对象：把邀请人改成“___”，邀请对象改成“___”，约会日期改成“___”，吃饭地点改成“___”，见面地点改成“___”。完成后输出修改后的完整 index.html。

## 主要功能

- 七夕信封开场动画
- 高级纸质邀请卡
- 电脑悬停、手机点击均可触发的逃跑按钮
- 拒绝按钮多阶段文案
- 七夕约会凭证
- 爱心和星光庆祝动画
- 响应式手机与电脑布局
- 无外部框架、图片和字体依赖
