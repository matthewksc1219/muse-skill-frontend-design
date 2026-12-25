# 前端設計 Frontend Design

前端視覺設計：為新介面或改版定美術方向、字體、色彩與版面，避免千篇一律嘅模板感；適用於公共資訊網站、學習 App、內容網站同各程式介面設計與打磨。

## 用途
呢個係一個俾 AI 助手（例如 Muse）用嘅 Skill：將上面嘅工作流程寫成 `SKILL.md`，助手喺相關任務時按流程做，唔使每次重新交代規則。

## 適用場景
- 前端視覺設計：為新介面或改版定美術方向、字體、色彩與版面，避免千篇一律嘅模板感；適用於公共資訊網站、學習 App、內容網站同各程式介面設計與打磨。
- 需要可重複、可核實、講清限制嘅交付，而唔係即興估算。

## 點裝
1. 將呢個倉庫嘅 `SKILL.md`（同 `skill.yaml`，如有）複製到你助手嘅 custom-skills 目錄下一個新資料夾，例如 `custom-skills/frontend_design/`。
2. 重新載入／重啟助手，確認技能清單搵到呢個技能。
3. 唔需要額外 API Key；如流程涉及第三方服務，會先問你先用。

> 唔同助手平台嘅技能目錄位置可能唔同，請跟返你平台嘅文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「幫呢個 App 定美術方向：主色、字體、版面骨架同記憶點。」
- 「Critique this homepage screenshot for crowding, hierarchy and mobile overflow.」

## 限制同安全邊界
- 獨特美術方向唔可以犧牲易用、無障礙同移動端體驗；未驗真機要明示。
- 第三方字體、圖庫、CDN 只喺用戶明確選用時先用，留意授權；唔加廣告位同追蹤。

## 授權
MIT，見 [LICENSE](LICENSE)。內容為原創撰寫；如有借鑑概念來源，已喺 `SKILL.md` 致謝並註明授權，唔複製原文。

---

## English

Frontend visual design with a distinct art direction — typography, colour and layout — without sacrificing usability, accessibility or mobile experience.

**Install:** copy `SKILL.md` (and `skill.yaml` if present) into a new folder under your assistant's custom-skills directory, then reload the assistant. No extra API key is required; third-party services are only used with your explicit choice.

**Use:** ask in your own language, for example: “Critique this homepage screenshot for crowding, hierarchy and mobile overflow.”

**Limits:** see the Chinese section above — findings only cover what was actually checked, unverified items are labelled, and private data is not uploaded to third parties.

**License:** MIT. Original writing; any concept sources are credited in `SKILL.md`.
