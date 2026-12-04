# GitHub 仓库清理清单（2026-12-04 更新）

待授权 `delete_repo` scope 后，执行下方脚本即可将 **30 个纯收藏型 Fork** 转为给上游仓库点 Star 并删除 Fork。

授权命令：
```bash
gh auth refresh -h github.com -s delete_repo
```

---

## 一、待删除：纯收藏型 Fork（30 个，0 领先提交）

> 全部为 0 个人提交、0 Star 的收藏型 Fork，建议先给上游仓库点 Star 再删除 Fork。

| 仓库名 | 上游仓库 | 最后推送 |
|---|---|---|
| `bannatienet` | `eddiehe99/bannatienet` | 2026-08-05 |
| `ant-design-pro` | `ant-design/ant-design-pro` | 2026-05-04 |
| `tdesign-vue-next` | `Tencent/tdesign-vue-next` | 2026-03-18 |
| `tdesign-miniprogram` | `Tencent/tdesign-miniprogram` | 2026-03-12 |
| `pro-components` | `ant-design/pro-components` | 2026-03-07 |
| `v2ex-playground` | `chaselen/v2ex-playground` | 2026-03-03 |
| `telegram-bot-gateway` | `KexiChanProjectProxy/telegram-bot-gateway` | 2026-02-25 |
| `nuxt3-pc-mobile-template` | `CHitenK/nuxt3-pc-mobile-template` | 2025-12-05 |
| `react-vite-ts-starter` | `Kiranism/tanstack-start-dashboard` | 2025-11-04 |
| `eslint-config` | `antfu/eslint-config` | 2025-11-01 |
| `unocss` | `unocss/unocss` | 2025-10-31 |
| `uCharts-v3` | `junbin-yang/uCharts-v3` | 2025-07-16 |
| `unibest` | `codercup/unibest` | 2025-07-12 |
| `zebra-swiper` | `zebra-ui/zebra-swiper` | 2025-06-19 |
| `wot-demo` | `wot-ui/wot-starter` | 2025-05-08 |
| `lwu-request` | `kviewui/lwu-request` | 2025-02-12 |
| `vitepress-blog-pure` | `airene/vitepress-blog-pure` | 2025-02-12 |
| `hugo-theme-stack` | `CaiJimmy/hugo-theme-stack` | 2025-01-23 |
| `WarrenBuffettLetter` | `fenwii/WarrenBuffettLetter` | 2025-01-06 |
| `vuepress-theme-reco` | `vuepress-reco/vuepress-theme-reco` | 2025-01-01 |
| `unocss-preset` | `kortin99/unocss-preset` | 2024-12-30 |
| `naive-ui-admin` | `jekip/naive-ui-admin` | 2024-12-06 |
| `revili` | `revilijs/revili` | 2024-12-04 |
| `cool-admin-midway` | `cool-team-official/cool-admin-midway` | 2024-08-06 |
| `revili-kit-vuepress-reco` | `vuepress-reco/revili-kit-vuepress-reco` | 2024-06-10 |
| `celeris-web` | `kirklin/celeris-web` | 2024-01-08 |
| `lowdb` | `typicode/lowdb` | 2023-07-19 |
| `vue-drag-resize` | `kirillmurashov/vue-drag-resize` | 2023-02-11 |
| `vue-mapbox` | `soal/vue-mapbox` | 2022-02-26 |
| `cl-admin-crud` | `cool-team-official/cl-admin-crud` | 2022-01-22 |

### 一键 Star 上游 + 删除脚本

```bash
set -euo pipefail

TARGETS=(
  "bannatienet|eddiehe99/bannatienet"
  "ant-design-pro|ant-design/ant-design-pro"
  "tdesign-vue-next|Tencent/tdesign-vue-next"
  "tdesign-miniprogram|Tencent/tdesign-miniprogram"
  "pro-components|ant-design/pro-components"
  "v2ex-playground|chaselen/v2ex-playground"
  "telegram-bot-gateway|KexiChanProjectProxy/telegram-bot-gateway"
  "nuxt3-pc-mobile-template|CHitenK/nuxt3-pc-mobile-template"
  "react-vite-ts-starter|Kiranism/tanstack-start-dashboard"
  "eslint-config|antfu/eslint-config"
  "unocss|unocss/unocss"
  "uCharts-v3|junbin-yang/uCharts-v3"
  "unibest|codercup/unibest"
  "zebra-swiper|zebra-ui/zebra-swiper"
  "wot-demo|wot-ui/wot-starter"
  "lwu-request|kviewui/lwu-request"
  "vitepress-blog-pure|airene/vitepress-blog-pure"
  "hugo-theme-stack|CaiJimmy/hugo-theme-stack"
  "WarrenBuffettLetter|fenwii/WarrenBuffettLetter"
  "vuepress-theme-reco|vuepress-reco/vuepress-theme-reco"
  "unocss-preset|kortin99/unocss-preset"
  "naive-ui-admin|jekip/naive-ui-admin"
  "revili|revilijs/revili"
  "cool-admin-midway|cool-team-official/cool-admin-midway"
  "revili-kit-vuepress-reco|vuepress-reco/revili-kit-vuepress-reco"
  "celeris-web|kirklin/celeris-web"
  "lowdb|typicode/lowdb"
  "vue-drag-resize|kirillmurashov/vue-drag-resize"
  "vue-mapbox|soal/vue-mapbox"
  "cl-admin-crud|cool-team-official/cl-admin-crud"
)

for item in "${TARGETS[@]}"; do
  repo="${item%%|*}"
  upstream="${item##*|}"
  echo "Starring $upstream & deleting InsHomePgup/$repo ..."
  gh api -X PUT "/user/starred/$upstream" >/dev/null || echo "  warn: failed to star $upstream"
  gh repo delete "InsHomePgup/$repo" --yes
done
```

---

## 二、暂保留：有领先提交的 Fork（17 个）

| 仓库名 | 上游仓库 | 领先上游提交数 | 最后推送 |
|---|---|---:|---|
| `ZrmTigerGo` | `osfans/trime` | 34 | 2026-12-03 |
| `tdesign-vue-next-starter-newer` | `Tencent/tdesign-vue-next-starter` | 5 | 2026-03-11 |
| `zhihu-fisher-vscode` | `crispyChicken999/zhihu-fisher-vscode` | 5 | 2026-02-27 |
| `gitPractice` | `chiyingxiaobai/gitPractice` | 134 | 2025-11-06 |
| `koishi-forward` | `ZhiShengYuan/koishi-forward` | 1 | 2025-06-02 |
| `every-chatgpt-gui` | `billmei/every-chatgpt-gui` | 1 | 2025-03-25 |
| `vitesse` | `antfu-collective/vitesse` | 2 | 2025-03-21 |
| `starter-ts` | `antfu/starter-ts` | 6 | 2025-02-21 |
| `unocss-preset-starter` | `unocss-community/unocss-preset-starter` | 1 | 2024-12-31 |
| `vue-leaflet` | `vue-leaflet/vue-leaflet` | 4 | 2024-08-07 |
| `easy-backend` | `vue-zone/backend` | 1 | 2024-05-14 |
| `vue3-vant-mobile` | `vue-zone/vue3-vant-mobile` | 1 | 2024-02-06 |
| `ColorUI` | `weilanwl/coloruicss` | 22 | 2023-06-14 |
| `v-mapbox` | `vinayakkulkarni/v-mapbox` | 52 | 2022-03-15 |
| `cool-admin-vue` | `cool-team-official/cool-admin-vue` | 88 | 2022-03-15 |
| `x2interface` | `JerryYuanJ/x2interface` | 8 | 2022-04-09 |
| `min-request` | `134355/min-request` | 4 | 2021-07-17 |

---

## 三、已完成：转 Private 并关闭 GitHub Actions（23 个，2026-12-04）

以下原公开实验/练手/重复模板及旧邮箱仓库均已清洗提交历史、转为 `PRIVATE` 并关闭 Actions：

- 实验 / Demo（15）：`vite-demo`、`Rollup-Demo`、`Front-End-Demo`、`Nuxt-Demo-Simple`、`react-starter-demo`、`electron-vue3-demo`、`pnpm-workspace-test`、`rust-starter`、`nextjs-dashboard`、`Svelte-Starter`、`test-vue3-ui-comp`、`vue-ts-router-app`、`vue3-ts`、`pure-hugo-theme-demo`、`blog-reco`
- 过期 / 重复模板（5）：`ant-design-pro-temp`、`ant-design-pro-simple`、`uni-best-template`、`vue3-tdesign-orval-template`、`vue3-ts-tdesign`
- 历史 QQ 邮箱旧仓（3）：`base-uni-app`、`inshomepgup-blog`、`uni-app-vue-cli`
