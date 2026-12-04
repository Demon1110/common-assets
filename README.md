# common-assets

跨项目复用的公共静态资源仓库。文件通过 **GitHub Pages** 发布成直链，任何前端页面都能直接 `fetch` 或引用。

页面地址前缀：

```
https://assets.cary.fun/
```

Pages 响应带 `Access-Control-Allow-Origin: *`，所以跨域 `fetch` 是被允许的——这一点是它和 GitHub Release 附件最大的区别（Release 附件不发 CORS 头，浏览器拿不到）。

## 目录约定

| 目录 | 内容 | 引用示例 |
| --- | --- | --- |
| `glyph-fonts/` | 字体字形查看器（font-glyph）用到的 34 款字体：33 个 `.woff` + 1 个 `.ttf` | `https://assets.cary.fun/glyph-fonts/YaYuanGuYin-1.woff` |
| `glyph-fonts/ttf/` | 上面 34 款字体的原始文件备份：33 个 `.ttf` + 2 个 `.otf`，共 302.37 MB，只作源文件归档 | `https://assets.cary.fun/glyph-fonts/ttf/YaYuanGuYin-1.ttf` |
| `images/` | 预留：跨项目共用的插图、图标、示例图 | — |
| `data/` | 预留：公共示例数据、字典表 | — |

新增资源只要建一个自解释的子目录名，不要把文件直接堆在根目录。

## 新增一款资源的流程

```bash
git clone https://github.com/Demon1110/common-assets.git
cd common-assets
mkdir -p <子目录>
cp /path/to/file <子目录>/
git add <子目录>
git commit -m "add: <说明>"
git push origin main
```

推送后 Pages 会在 1 分钟内重建，随后 `<子目录>/<文件名>` 即可访问。判断发布是否完成：

```bash
gh api repos/Demon1110/common-assets/pages/builds/latest --jq '.status'
```

## 为什么会单独开这个仓库

- 主项目仓库只留代码，部署时不必每次上传几百 MB 的构建产物
- 同一批资源可以被多个项目共用，不必各存一份
- 资源更新与业务代码解耦，改字体不用动主仓库历史

## 体积与格式约定

- 单文件尽量控制在 **20 MB 以内**：超过这个尺寸就用不了 jsDelivr 这类国内 CDN 镜像，只能走 Pages 源站
- 字体优先给 `.woff`：体积约为 TTF 的 45%~55%，zlib 无损压缩，`opentype.js` / `fontkit` 都能直接解析，浏览器 `@font-face` 也认
- 不要提交 `.woff2` 给 `opentype.js` 用：它需要 brotli 解码，库本身不支持
- Pages 站点总容量上限 1 GB，单个文件上限 100 MB（GitHub 硬限制）

## 授权声明

`glyph-fonts/` 里的字体来自各家字库，仅用于字形结构研究与本地演示。其中带 `_trial`、`Non-Commercial Use` 标识的商业字体**不得再分发或商用**，若用于对外产品请替换为可商用字体（如思源、霞鹜系列）。本仓库公开可见不代表授权转移。
