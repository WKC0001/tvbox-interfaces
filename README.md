# TVBox 第三方接口聚合源 —— 国内直连说明

> 更新时间：2026-12-19

## 背景

20 个第三方接口中，有 **8 个托管在境外代码平台**（GitLab / JiHuLab / Bitbucket / GitHub），家用宽带直连这些域名会被墙或 DNS 污染，导致「不用 VPN 无法正常使用」。

本说明给出两个版本的订阅，以及各自的适用场景。

---

## 一、两个版本

| 版本 | 文件 | 说明 |
| --- | --- | --- |
| **国内可用版** | `国内可用版聚合源.json` | 2 个 GitHub 源已换成 jsDelivr 镜像；6 个 GitLab/JiHuLab/Bitbucket 源因无国内镜像，保留原始地址 |
| **完整版** | `第三方接口聚合源.json` | 原始 20 个地址，未做任何改动 |

---

## 二、20 个接口的国内直连情况

### ✅ 国内直连可用（12 个，无需处理）

| 接口 | 地址域名 |
| --- | --- |
| 欧歌接口 | play.iptv365.org |
| TH接口(GYCK) | ztha.top |
| TH接口(thdjk) | ztha.top |
| 饭太硬接口 | 饭太硬.net |
| 王二小接口 | 9280.kstore.vip |
| 菜妮丝接口 | 0.wudaozhe.net |
| 俊哥接口 | home.jundie.top |
| 小盒接口 | xhztv.top |
| 茄子库接口 | 700sjro44343.vicp.fun |
| 摸魚接口 | y456y.com |
| OK接口 | raw.liucn.cc |
| 五月天接口 | cccimg.com |

### 🔶 GitHub 系（2 个，已换 jsDelivr 镜像，国内可用）

| 接口 | 原始地址 | 镜像地址（国内版使用） |
| --- | --- | --- |
| 南风接口 | raw.githubusercontent.com/yoursmile66 | cdn.jsdelivr.net/gh/yoursmile66/TVBox@main/XC.json |
| 香雅情接口 | raw.githubusercontent.com/xyq254245 | cdn.jsdelivr.net/gh/xyq254245/xyqonlinerule@main/XYQTVBox.json |

### ❌ GitLab / JiHuLab / Bitbucket 系（6 个，无国内镜像，需 VPN）

| 接口 | 平台 | 说明 |
| --- | --- | --- |
| 家用接口 | gitlab.com | 国内无公共镜像 |
| 多多接口 | gitlab.com | 国内无公共镜像 |
| 坤哥接口 | jihulab.com | 国内无公共镜像 |
| 可乐接口 | jihulab.com | 国内无公共镜像 |
| 凯弟接口 | jihulab.com | 国内无公共镜像 |
| 码点接口 | bitbucket.org | 国内无公共镜像 |

> ⚠️ 这 6 个源在「国内可用版」中仍保留原始地址——因为它们没有稳定的国内镜像。**不用 VPN 时这 6 个源依然会加载失败**，但其余 14 个源可正常使用。

---

## 三、结论与建议

1. **不用 VPN 时**：建议用「国内可用版」，其中 14 个源（12 国内直连 + 2 jsDelivr 镜像）可正常使用；6 个境外平台源会失效。

2. **用 VPN 时**：建议用「完整版」，20 个源全部可用。

3. **为什么不能全部镜像**：国内镜像加速站（gh-proxy、jsDelivr 等）**只代理 GitHub**，不代理 GitLab/JiHuLab/Bitbucket。这 6 个平台没有稳定可用的公共国内镜像。

4. **根治办法**：如果你希望「不用 VPN 也能用满 20 个源」，唯一可靠的办法是——把 GitLab/JiHuLab/Bitbucket 上的这些源，**逐一迁移/镜像到 Gitee 或你自己的 GitHub 仓库**，然后用 jsDelivr 或 Gitee 直链。这需要你有这些源仓库的访问权限（或手动 fork）。

---

## 四、订阅地址

两个版本都可以发布到 GitHub + jsDelivr 使用（你现有仓库 `WKC0001/tvbox-interfaces`）。

如需我帮你把「国内可用版」也发布成一条订阅链接，或帮你把 6 个境外源迁移到 Gitee，告诉我即可。
