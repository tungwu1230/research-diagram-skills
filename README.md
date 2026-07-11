# Research Diagram Skills

一組給 AI agent 使用的 Agent Skills，用來把研究論文的方法內容轉換成高品質的圖表與繪圖。

## 收錄的 Skills

- [`research-diagram-prompting`](skills/research-diagram-prompting/SKILL.md) — 把方法段落或圖說（caption）轉換成圖像生成模型（Gemini / Nano Banana、gpt-image 等）可用的 prompt，透過 Plan → Style → Critique 三段式流程產出；若有可用的圖像生成工具，也能直接繪製圖片。

## 安裝方式

使用 [skills.sh](https://skills.sh/) 套件管理工具：

```bash
npx skills add tungwu1230/research-diagram-skills
```

加上 `-g` 可安裝為全域 skill（所有專案皆可使用），而不只是限定在目前專案：

```bash
npx skills add tungwu1230/research-diagram-skills -g
```

## 用途

研究論文投稿常需要一張「方法總覽圖」（method overview / architecture diagram），但把文字方法描述轉成清楚、風格統一的圖，通常要來回調整很多次。這個 skill 把這個過程拆成三個步驟：

1. **Plan（規劃語意）**：從方法描述中列出所有必要元件、輸入輸出與流程順序，決定一個組織隱喻（左到右流程、循環、分層堆疊等）。
2. **Style（風格化並組出 prompt）**：套用 `style-guide.md` 的配色、形狀、線條與字體規範，寫成一段連貫的「藝術總監簡報」式 prompt（而非條列式規格表），讓圖像模型能一次生成風格統一的畫面。
3. **Critique（檢查渲染結果）**：針對已渲染的圖，逐項檢查是否忠於方法內容、有無錯字、有沒有洩漏標題/圖說文字、範例是否正確、畫面是否雜亂，再對 prompt 做局部修補、重新渲染。

**目前最佳使用環境是 Antigravity**：Antigravity 具備原生繪圖工具，可以自動跑完整個「生成圖片 → Critique → 修正」的迴圈，最多迭代 3 輪。在 Claude Code 等不具備原生繪圖能力的環境中，skill 仍會產出完整的 prompt 文字，但需要你自己貼到 Gemini / Nano Banana 等工具產圖，再把結果貼回來讓 agent 做 Critique。

## Prompt 用法

最常見的用法是把論文檔案（PDF / markdown）放進工作目錄，再直接請 agent 畫圖，不需要自己貼方法段落：

```
幫我把這篇論文的方法畫成架構圖
```

```
根據 Figure 2 的圖說，幫我重新生成一張圖
```

需要指定風格時再補一句就好：

```
幫我畫這篇論文的架構圖，走 CV/3D 幾何風格，不要機器人插畫
```

agent 會自動讀取目錄下的論文內容，跑 Plan → Style；有繪圖工具（如 Antigravity）時會直接產圖並跑 Critique 迴圈，沒有的話則回傳 prompt 讓你貼去圖像模型。

## Credits

這個 skill 的方法論改寫自 [PaperBanana](https://github.com/dwzhu-pku/PaperBanana)（論文：[*PaperBanana: Automating Academic Illustration for AI Scientists*](https://huggingface.co/papers/2601.23265), Dawei Zhu et al.）。

PaperBanana 原始架構是 **Retriever → Planner → Stylist → Visualizer → Critic** 五個 agent 的參考驅動（reference-driven）流程：Retriever 從精選參考圖資料庫中檢索風格相近的範例、Planner 用 in-context learning 把方法內容轉成文字規劃、Stylist 套用自動合成的美學規範、Visualizer 產圖、Critic 針對產出做最多三輪的迭代修正。

由 Fable 依此改寫為 Agent Skill 格式，簡化為單一 agent 可執行的 **Plan → Style → Critique** 三段流程：省略了 Retriever 的參考圖資料庫檢索，Visualizer 也改為直接呼叫 harness 自帶的圖像生成工具，而非獨立 agent。
