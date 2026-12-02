# 蜀香小馆 · GEO 演示站

一个纯静态站点，用于 GEO（生成式引擎优化）演示与验证：4 个 HTML 页面 + `robots.txt` + `sitemap.xml`，无构建步骤、无外部依赖，任何静态托管都能直接跑。

> 站内门店「蜀香小馆」为演示用虚构内容，不指向任何真实门店。

**演示入口**：[蜀香小馆 · GitHub Pages](https://jsksjosk199-lang.github.io/geo-demo-site/index.html)（地址与仓库内 `sitemap.xml` 一致）。本项目用于验证页面结构、站点地图及信息一致性，不代表真实客户案例、已被 AI 引用或能够保证搜索排名。

## 页面

| 文件 | 内容 |
| --- | --- |
| `index.html` | 首页：门店介绍、招牌菜与价格、门店信息、预订须知 |
| `menu.html` | 菜单与价格、人均与点菜建议 |
| `about.html` | 品牌故事、食材来源、口味理念、客群 |
| `contact.html` | 地址、电话、营业时间、停车与到店须知 |

## 本地预览

```bash
python -m http.server 8899
# 打开 http://127.0.0.1:8899/index.html
```

## 部署到 GitHub Pages

仓库是可直接托管的静态站点，不需要额外部署脚本或把访问令牌写入文件。仓库所有者可在 GitHub 的 **Settings → Pages** 中检查或设置：

1. **Source**：Deploy from a branch。
2. **Branch**：`main`，目录选择 `/(root)`，保存。
3. 在 Pages 设置与 Actions 中确认部署结果，打开上方演示入口并检查各页面。

若将站点部署到其他域名或仓库，请同步修改 `sitemap.xml` 内的四个绝对 URL。保留所有页面的虚构演示声明，不要提交真实商家信息、客户资料、API 密钥或 GitHub 访问令牌。

参见 [GitHub Pages 官方部署指南](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)。

## 演示验收

- 打开四个页面，检查导航、菜单和联系方式的演示信息是否一致。
- 检查 `robots.txt`、`sitemap.xml` 和站点地址是否能够访问。
- 将“页面可访问 / 搜索引擎已收录 / 生成式 AI 已引用”分别记录；前一项通过不代表后一项通过。

## 说明

- `.nojekyll` 已保留，避免 GitHub 走 Jekyll 预处理。
- 当前为公开静态演示仓库，部署不需要另建仓库；请勿把私有业务材料放入 Pages 发布目录。
