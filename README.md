# 知网 Zotero 转换器兼容性修复

这是基于 Zotero 中文社区 `CNKI.js` 的个人维护版，用于通过 Zotero Connector 保存知网文献题录及可获取的全文附件。当前版本适配知网官网和湖北省图书馆的知网代理入口。

## 致谢

感谢 Zotero 中文社区、`l0o0/translators_CN` 项目的维护者和所有参与反馈、测试、修复的朋友。中文转换器得以持续使用，离不开大家的共同维护。特别感谢 Aurimas Vinckevicius、Xingzhong Lin 和 jiaojiaodubai 对知网转换器的贡献。本版基于他们和社区贡献者维护的代码进行修改。

- [上游项目 l0o0/translators_CN](https://github.com/l0o0/translators_CN)
- [上游 CNKI.js](https://github.com/l0o0/translators_CN/blob/master/CNKI.js)

## 本次更新

- `v2026.12.2.1` 修复知网官网和湖北省图书馆入口的检索页多条目识别。检索结果延迟加载时，转换器会在结果出现后重新检查页面。
- 适配新版知网期刊详情页。页面缺少旧数据库代码时，可依据题名和刊源标记识别期刊论文，包括正式刊发和网络首发的条目。
- 兼容新版和旧版 PDF、CAJ 下载按钮。有下载入口时，转换器把页面提供的地址交给 Zotero；下载结果取决于当前会话具备的全文访问权限。
- 适配湖北省图书馆的知网代理页面。识别检索结果和支持的期刊详情页，保留页面提供的代理跳转和附件地址。
- 在部分详情页加载较慢时，监听页面内容更新并触发重新识别。

> **批量抓取使用提示**
>
> 批量抓取受知网风控和当前会话的访问权限影响。即使检索页显示了文件夹图标，批量保存题录或下载 PDF 也可能中途受限或仅部分成功。**建议尽量不要使用 Zotero 批量抓取。** 如需批量导入题录，优先在知网勾选文献，使用「导出与分析 → 导出文献 → RefWorks」，再通过 Zotero 的「文件 → 导入」导入。遇到访问频繁、验证码或访问限制提示时，请停止批量请求。

## 下载

1. 打开 [GitHub Releases](https://github.com/WANGZFOF/cnki-zotero-translator/releases/latest)，在最新版本的 **Assets** 下下载 ZIP。当前修复版的文件名为 `CNKI-Zotero-v2026.12.2.1.zip`。
2. 解压后找到 `CNKI.js`。也可在仓库中打开 [CNKI.js](./CNKI.js)，使用文件右上方的 **Download raw file** 直接下载。文件名应为 `CNKI.js`。

## 安装与验证

安装前请确认电脑已安装 Zotero 桌面端，常用浏览器也已安装 [Zotero Connector](https://www.zotero.org/download/)。Mac 和 Windows 使用同一个 `CNKI.js`，每台电脑分别安装一次。

1. **找到正在使用的数据目录。** 在 Zotero 桌面端打开「设置 → 高级 → 文件和文件夹」，点击「打开数据目录」或 **Show Data Directory**。在 macOS 上可从 **Zotero → 设置** 进入，在 Windows 上可从 **编辑 → 设置** 进入。以软件打开的路径为准。
2. **退出 Zotero，备份原文件。** 保留访达或资源管理器窗口，完全退出 Zotero 桌面端。打开数据目录中的 `translators` 文件夹，把原来的 `CNKI.js` 备份到另一个文件夹，以便回退。
3. **替换转换器。** 将下载的 `CNKI.js` 复制到 `translators` 文件夹并选择替换。确认文件名没有变成 `CNKI (1).js` 或 `CNKI.js.txt`。安装仅需这一个 JavaScript 文件。
4. **刷新浏览器缓存。** 重新打开 Zotero 桌面端并保持运行。在 Edge、Chrome 或 Firefox 中打开 Zotero Connector 的「选项」或「首选项」，进入 **Advanced → Reset Translators**。使用 Safari 时，在网页空白处右键打开 **Zotero Preferences**，再进入相同的高级选项。这里使用的是浏览器扩展的按钮。
5. **用单篇论文验证。** 重新加载知网官网或从湖北省图书馆进入的论文详情页。将鼠标停在浏览器保存按钮上，看到「保存到 Zotero（CNKI）」或 **Save to Zotero (CNKI)** 后点击保存。在 Zotero 中核对题名、作者和期刊信息。若详情页提供 PDF 下载入口，Zotero 会尝试在同一次保存中添加 **Full Text PDF**。

### 默认数据目录

| 系统 | Zotero 默认数据目录 |
| --- | --- |
| macOS | `~/Zotero` |
| Windows | `C:\Users\<用户名>\Zotero` |

### 常见问题与回退

- **仍然显示网页图标。** 确认替换的是 Zotero 设置打开的数据目录，桌面端正在运行，浏览器扩展已刷新。等论文详情页加载完整后再试。
- **题录已保存，PDF 显示红叉或未下载。** 在 Zotero 桌面端「设置 → 常规」检查自动附加相关 PDF 的选项，再确认当前知网或图书馆会话具备该篇的下载权限。若知网要求登录或验证，按页面提示完成后刷新详情页再试。已经下载的 PDF 可拖到 Zotero 中对应文献条目上。
- **需要回退。** 完全退出 Zotero，用第 2 步备份的原 `CNKI.js` 恢复，再重新打开 Zotero 并刷新浏览器扩展的转换器缓存。

参考 [Zotero 数据目录说明](https://www.zotero.org/support/zotero_data)及 [Zotero 中文社区转换器更新指南](https://zotero-chinese.com/user-guide/faqs/update-translators)。

## 许可证

`CNKI.js` 保留上游版权声明与作者信息。修改版随 [GNU Affero General Public License v3.0 文本](./LICENSE) 一起发布，适用版本以源文件头部的许可声明为准。

## 联系维护者

使用 Zotero 遇到问题时，可以联系维护者寻求远程协助。可提供的服务见[服务与支持](https://github.com/WANGZFOF/GB-T-7714-2025-Helper/blob/main/SERVICES.md)。

- 维护者：Zotero 金牌讲师
- 微信：`ZoteroGL`

<img src="https://raw.githubusercontent.com/WANGZFOF/GB-T-7714-2025-Helper/main/content/assets/wechat-contact.png" alt="Zotero 金牌讲师微信联系二维码" width="220">
