# 🧭 Rui's Trip · 个人旅行计划与攻略库

存放个人及同行人的旅行路线、景点距离、美食洗浴推荐与预算清单，基于 GitHub Pages 托管。

🌐 **在线访问地址**：https://huangrui816.github.io/rui-trip/

---

## 📁 目录结构

```text
rui-trip/
├── index.html                    # 旅行合集首页（卡片目录、状态筛选、关键词搜索）
├── README.md                     # 仓库说明
└── trips/
    ├── 2026-09-japan/
    │   └── index.html            # 2026.09 日本亚运行程（名古屋 / 京都 / 大阪 8天7晚）
    └── 2026-12-jilin/
        └── index.html            # 2026.12 广州 → 吉林松花湖滑雪 & 长白山 7天6晚攻略
```

## ✈️ 行程索引

| 日期 | 目的地 | 天数 | 在线链接 |
| :--- | :--- | :---: | :--- |
| 2026.09.24 – 10.01 | 日本 · 名古屋 / 京都 / 大阪 | 8天7晚 | [查看攻略](https://huangrui816.github.io/rui-trip/trips/2026-09-japan/) |
| 2026.12.20 – 12.26 | 吉林 · 松花湖 & 长白山 | 7天6晚 | [查看攻略](https://huangrui816.github.io/rui-trip/trips/2026-12-jilin/) |

---

## ➕ 以后如何新增一次旅行？

1. 在 `trips/` 下按 `YYYY-MM-目的地` 新建文件夹（例如 `trips/2027-04-japan/`），放入对应的 `index.html`。
2. 打开根目录 `index.html`，在 `const TRIPS = [...]` 数组顶部追加一条新记录。
3. 提交推送到 `main` 分支，等待 1 分钟 GitHub Pages 自动更新上线！
