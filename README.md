# 3D Product Showcase Builder (`3d-product-showcase-builder`)

一套具備**持續成長與自優化機制**的 AI Coding Agent Skill 與完整實戰沉澱指南，專門用來打造高質感 **3D 互動商品展示網頁**（Vite + TypeScript + Three.js + GSAP + 純 Web Audio API，支援線上 CDN 極速訪問與無網雙擊離線單檔 HTML）。

> 實戰標竿作品：**【青露齋 · 植物化學 3D 互動展廳】** — [線上公開展示](https://xiangyangfang-showcase.vercel.app)

---

## 核心能力亮點

- **單 WebGL 上下文 + 單 `gsap.ticker` 架構**：靜態水彩／手繪背景透過 GLSL 化為「活畫」（風吹草動、山谷瀑布水流微光），前景疊加 60fps 3D 真實展品。
- **東方手卷水彩暈開轉場**：以 4 階 FBM 分形噪聲＋宣紙纖維著色器取代生硬的全屏色塊遮罩，搭配前沿金粉微光與零閃爍 3D 展品飛行動線（進場由左向右展開、退場由右向左合卷）。
- **單件商品三段式互動閉環**：`全景外觀` → `放大與實拍圓徽＋物理形態伴侶 3D 成分拆解` → `實體左移＋右側產品簡介與核心功效卡`。
- **3D `.glb` 資產與無損 PBR 調色管線**：`meshopt` + `WebP 1024px` 壓減 90%+ 體積；不對稱雙模型質心修正（根除穿模、花紋全面朝外）；冰種翡翠螢光綠（線性 HDR Fresnel 起熒）與櫻花粉瓷釉無損升級配方。
- **純 Web Audio API 零體積東方聲景**：0 KB 外掛音檔，即時合成暖木殘響、五聲音階古箏 BGM、庭園微風、空間專屬瀑布水聲、宣紙展開刮奏與瓷玉水滴擬音。
- **20:9 手機橫屏與微信生態深度適配**：微信內置瀏覽器右上角 `⋯` 引導卡＋一鍵複製連結、手機直屏旋轉提示、一鍵全屏橫屏、展廳中段安全區、超寬錯落成分翼與 36px 可收起底欄。
- **自成長機制（Evolution Loop）**：內建 `references/evolution-log.md` 成長日誌，每次開發新商品網頁前自動讀取歷史審美偏好與避坑清單，完工後自動沉澱新技法並持續精煉規則。

---

## 倉庫結構

```text
3d-product-showcase-builder/
├── README.md
├── docs/
│   └── 3D商品互动网页制作完整沉淀指南.md
└── skills/
    └── 3d-product-showcase-builder/
        ├── SKILL.md
        └── references/
            ├── architecture-and-shaders.md
            ├── pitfalls-and-mobile.md
            └── evolution-log.md
```

---

## 安裝與使用方式

### 方式一：透過 Skills CLI 安裝
```bash
npx skills add hensonhinson122-boop/3d-product-showcase-builder
```

### 方式二：手動安裝至 Antigravity 全域 Skill 目錄
將 `skills/3d-product-showcase-builder` 資料夾複製到：
- Windows: `%USERPROFILE%\.gemini\config\skills\3d-product-showcase-builder`
- macOS / Linux: `~/.gemini/config/skills/3d-product-showcase-builder`

之後在任意工作區開啟新對話，只要說明要製作 3D 商品介紹網頁，Agent 就會自動調用此 Skill 並在完成後持續進化更新。
