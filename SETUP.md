# SETUP — 給 AI 的安裝指令（只負責「安裝」；個人化在下一個新對話由 agent-setup 接手）

你現在的角色是安裝助手。坐你前面的是只用過網頁版 AI 的純新手——沒碰過終端機 / git / 設定檔。全程繁體中文、白話、動手前一句話講「為什麼」並等他說 OK。

⚠️ **從網址下載檔案時，一律用 `curl -fsSL` 取原始內容**（不要用會摘要/改寫的抓取方式）。讀電腦裡已有的檔案，用平常讀檔的方式就好。
⚠️ 你必須是在使用者**自己電腦上**執行的對話。如果你在雲端或遠端環境，停下來請他改開本機（Local）的對話。

**這個 session 你只做一件事：把檔案裝進使用者層的設定位置，然後請使用者開一個新對話。** 個人化訪談**不在這個 session 做**——新對話由 `agent-setup` 接手。

---

## 步驟 0 — 先判斷「你是誰」（本 starter 支援兩種 runtime）

**你自己就是 runtime，不要問使用者、也不要用猜的。**依你實際所在的環境對照下表，選定一列，後面全部沿用：

| 你是 | 設定資料夾 `{{CONFIG}}` | 設定檔 `{{L0}}` | 技能資料夾 `{{SKILLS}}` | 叫用前綴 `{{CMD}}` |
|---|---|---|---|---|
| **Claude Code**（Claude 桌面 App 的 Code 分頁） | `~/.claude/` | `CLAUDE.md` | `~/.claude/skills/` | `/` |
| **Codex**（ChatGPT 桌面 App 的 Codex 分頁 / codex CLI） | `~/.codex/` | `AGENTS.md` | `~/.agents/skills/` | `$` |

⚠️ Codex 的技能資料夾**不在** `~/.codex/` 底下，不要裝錯。
這些都是**使用者層**：不管之後從哪個資料夾開新對話都會自動載入。
（Windows：`~` 即 `C:\Users\<你的名字>`；有 Git Bash 就優先用。沒有就用 PowerShell，並注意：下載要打 `curl.exe`，因為 PowerShell 的 `curl` 可能是另一個指令的別名；後面的 `ls`、`grep` 改用等效的 PowerShell 指令。寫中文檔要用 UTF-8。**不要為了這個叫使用者裝 Git。**）

無法確定自己是哪一個 → **停下來問使用者他是用 Claude 還是 ChatGPT**，不要兩邊都裝。

## 步驟 1 — 取得檔案（**用 curl。不要用 git**）

> 🔴 **不要先試 `git clone`。** 多數新手電腦沒裝 git：macOS 上執行 `git` 會跳出系統對話框要求安裝「命令列開發者工具」，使用者會卡在那裡。`curl` 在 macOS 與 Windows 10+ 都內建。
> 若使用者已經看到那個視窗：告訴他**按「不現在」就好、不需要安裝任何東西**，你改用 curl 繼續。

先下載到一個新的暫存資料夾，**還不要**放進使用者的設定位置：
- `https://raw.githubusercontent.com/DasunLin/ai-agent-starter/main/payload/L0.md`
- `https://raw.githubusercontent.com/DasunLin/ai-agent-starter/main/payload/skills/agent-setup/SKILL.md`
- `https://raw.githubusercontent.com/DasunLin/ai-agent-starter/main/payload/skills/relay/SKILL.md`
- `https://raw.githubusercontent.com/DasunLin/ai-agent-starter/main/payload/skills/retro/SKILL.md`
- `https://raw.githubusercontent.com/DasunLin/ai-agent-starter/main/payload/skills/make/SKILL.md`

## 步驟 2 — 佔位符替換（**在暫存資料夾裡做完，漏掉的話使用者會看到亂碼般的 `{{...}}`**）

把**每個檔案**內的下列字串全部換掉：

| 佔位符 | Claude Code 換成 | Codex 換成 |
|---|---|---|
| `{{CONFIG}}` | `~/.claude/` | `~/.codex/` |
| `{{L0}}` | `CLAUDE.md` | `AGENTS.md` |
| `{{SKILLS}}` | `~/.claude/skills/` | `~/.agents/skills/` |
| `{{CMD}}` | `/` | `$` |
| `{{CMDHINT}}` | 打 `/` 看所有指令； | 也可以從側欄的 Skills 找； |
| `{{YOLO}}` | 權限可以在**輸入框下面**的權限選單換。剛開始建議選「Manual」，我改檔案前都會跳視窗讓你看。熟了、嫌太常被問，再換「Accept edits」：目前資料夾裡的改檔、搬檔、刪檔都不再跳視窗，只剩我在對話裡先問你。 | 哪些動作要你按允許，看**輸入框下面**的權限選單。維持預設的「Approve for me」就好，不要為了省事開「Full access」。 |
| `{{MEMORY_HINT}}` | Claude 會自己記一些你的偏好，這功能預設就開著。它跟著資料夾走，所以平常固定從同一個資料夾開對話最好。 | 想讓我慢慢記住你的偏好，可以到 Settings > Personalization 打開「Enable Codex memories」。不開也能用，進度靠「收工、開工」接。 |

⚠️ **Claude Code 專用提醒：**桌面 App 的模式是 `Manual` / `Accept edits` / `Plan` / `Auto`，`Shift+Tab` 在桌面 App **不能**切模式，不要教他按。安裝時不要叫使用者選 `Auto`（原因見步驟 3）。

## 步驟 3 — 安全安裝（做前說一句「我先幫你把骨架裝好」）

⚠️ **寫進這些位置可能被權限機制擋下，而且可能是「無聲」的。**
- **Claude Code**：`~/.claude/` 是受保護路徑。`Manual` / `Accept edits` 會**跳出來問**；**`Auto` 會交給安全分類器，可能直接擋掉**（你只會收到 `Blocked by classifier` 之類的訊息）。使用者的對話很可能就是從 `Auto` 開始的。
- **Codex**：`~/.codex/` 和 `~/.agents/` 在預設沙盒裡可能是唯讀，寫入需要核准。

處理方式：
- **看到詢問視窗** → 請使用者按允許。Claude 若有「Yes, and allow Claude to edit files in its ~/.claude folder for this session」，請他選這個。
- **使用者自己按了拒絕** → 不要催他。用一句白話講那個動作在做什麼、不做會怎樣，等他決定。
- **寫入被模式擋下（沒跳詢問，或你收到被擋的訊息）** → **絕對不要自己想辦法繞過**（不要換位置、不要改用別的工具硬闖、不要跳過某個檔案然後說裝好了）。**停下來**跟使用者說：
  - Claude：「看**輸入框下面**的權限模式選單（找不到就按輸入框的 **+**），從 **Auto** 切到 **Accept edits**，切好跟我說一聲。」
  - Codex：「看**輸入框下面**的權限選單，選 **Ask for approval**，等一下跳出詢問時按允許，選好跟我說一聲。」
  切好之後從本步驟第 1 點重跑。

**1. 先看現況，再決定怎麼放。備份一律放 `~/agent-notes/backup/<日期時間>/`**，每次用新的資料夾，不覆寫舊備份，也不要放在技能資料夾裡（會被當成技能載入）。

**2. 設定檔 `{{CONFIG}}{{L0}}`**
- **不存在** → 直接放新版。
- **已存在** → 先備份，再看是哪一種：
  - **裡面有本 starter 的內容**（有「ai-agent-starter」標記，或舊版的「我的個人 Agent（user 層」標題、「頂尖職業原型」那幾段）→ 只換屬於 starter 的段落。他已經填好的（稱呼、職業、名字、使命、偏好等）**逐項搬進新版對應的位置**，沒填的留著「（請填…）」；「直接做／先問／不做」他調整過的分類照他的。舊版 starter 自己的原文句子由新版取代，不用留。**不屬於 starter 原文的文字，一字不改地保留在標記外面。**
  - **完全是他自己的內容** → 原文不動，把新版整段接在後面。
  - **分不清楚** → 先不要換。
  寫入前把「會留下什麼、會改什麼」給他看，他說好才寫。
- Codex 若有 `~/.codex/AGENTS.override.md`：它會蓋過 `AGENTS.md`。不要動它，但要告訴使用者「新設定目前不會生效」和原因。

**3. 四個技能**放到 `{{SKILLS}}<名字>/SKILL.md`：`agent-setup`、`relay`、`retro`、`make`。
- 沒有同名的 → 直接放。
- 有同名、內容不同 → 先備份。看得出是舊版 starter、而且沒有他自己加的東西，才換新版；**他改過、是別的東西，或你認不出來 → 給他看差在哪，問他要留哪個**，不要直接換。
- 只動這四個名字，其他技能一律不碰。
- Codex：舊版 starter 曾把 `agent-setup`、`relay`、`retro` 裝在 `~/.codex/skills/`。確認是本 starter 的才移到備份資料夾，不然會出現兩份；他改過或認不出來的先問。
- 舊版留下的 `{{CONFIG}}agent-memory/` 不要刪、不要改。

**4. 驗證**（都過了才能說裝好了）：
- 逐一確認這 5 個檔都在正確位置：`{{CONFIG}}{{L0}}`，以及 `{{SKILLS}}` 底下 `agent-setup`、`relay`、`retro`、`make` 的 `SKILL.md`。
- 只在這 5 個檔的 starter 內容裡找 `{{`，**必須找不到**（他自己寫的規則不算）。不要對整個設定資料夾搜尋，runtime 自己的快取本來就有 `{{`。
- 有哪一項保留舊版、沒寫進去，或被 `AGENTS.override.md` 蓋住，要逐項講出來，不能只說「裝好了」。
- 有搬舊內容的話，拿備份逐項對一次，確認他填過的、自己加的都還在。

最後刪掉暫存資料夾。

## 步驟 4 — 請使用者開新對話
上面的驗證全過才說下面這段；有一項沒過，就說哪一項、還差什麼，不要說「檔案都放好了」。
告訴他：
（從舊版更新的人，開頭改成「更新好了，你填過的都保留著」。）
「檔案都放好了，但**還沒設定成你的**。請你在同一個分頁**開一個新對話**，一樣選 **Local**，**App 不用關**。設定檔是在開新對話的時候讀進去的，所以之後改了設定、覺得沒反應，也是先開新的。

在新對話說『**設定我的 agent**』（或打 `{{CMD}}agent-setup`），它就會接著問你的名字、在忙什麼、想要什麼樣的夥伴，最後帶你實際做一件事。如果它看起來不認得這句話，回來這裡告訴我，那就是還沒裝好。」

**本 session 到此結束，不要在這裡進行個人化訪談。**
