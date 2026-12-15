# Duo Screen Preview 隐私政策

更新日期 2026 年 12 月 15 日

Duo Screen Preview 是一款帮助开发者预览和调试移动端网页的 Chrome 扩展。本文说明扩展处理的数据、用途和分享对象。

## 网页预览和截图

当你主动启动预览时，扩展使用 Chrome 的调试接口连接它创建的预览标签页，设置屏幕尺寸、触控、安全区与所选 User-Agent。你输入的网页地址保存在浏览器的临时会话存储中，结束预览时删除。你也可以主动选择读取当前标签页地址填入预览框。

当你请求截图时，扩展获取预览页面图像，并由浏览器将截图导出到本地。截图内容可能包含网页上的个人信息。扩展不会将预览网址、页面内容或截图上传给开发者。目标网站及其资源提供方会收到为加载页面而发出的正常网络请求和所选 User-Agent，并按其各自的隐私政策处理数据。

## 配置和授权

你保存的自定义 User-Agent 及设备配置存储在本机的 Chrome 扩展存储中。你可以在扩展中删除或导出自定义 UA，导出的文件可能包含你填写的内容。

试用、购买和恢复功能由 ExtensionPay 提供。ExtensionPay 处理试用或恢复邮箱及授权信息，扩展通过 ExtensionPay 服务校验试用或购买状态。ExtensionPay SDK 会在 Chrome 同步存储或本地存储中保存安装标识和授权相关数据。Stripe 处理付款信息。扩展不读取或保存银行卡资料。

ExtensionPay 与 Stripe 各自处理其服务所需的数据。请参阅 [ExtensionPay 隐私常见问题](https://extensionpay.com/) 和 [Stripe 隐私政策](https://stripe.com/privacy)。

## 数据使用

扩展使用数据来提供用户请求的预览、截图、设置保存及授权校验。开发者不出售用户数据，也不会为与扩展用途无关的目的使用或转移用户数据。扩展对通过 Google API 获取的信息的使用遵守 Chrome 应用商店用户数据政策，包括有限使用要求。

## 联系方式

如对本政策或扩展有疑问，可通过 [项目支持页面](https://github.com/djmaxwowgemini/duo-screen-preview-privacy/issues) 联系开发者。请勿在公开页面发送证件、银行卡或其他敏感信息。
