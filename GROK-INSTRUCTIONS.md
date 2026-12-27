# VELENKA 角色卡 → Grok 取代指令

## 直接貼給 Grok

我提供的 `velenka-ui-concepts.html` 是最新角色卡本體。請用它取代 Grok 正式站現有全部角色卡頁面／組件，不要保留舊角色卡 UI，不要加入 Lobby，不要加入 Character Builder，不要加入角色 list 或創造角色流程。

### 取代範圍
- 取代角色卡七個分頁：角色／能力／裝備／術式／特性／關係／其他。
- 保留正式站既有登入、角色資料來源、路由參數（例如角色 id）和後端保存方式；只把角色卡前端換成新版，並把新版欄位接回正式資料。
- 新版原型內的示範角色資料不可覆蓋玩家真實資料。玩家原有 HP、壓力、能量、策略點、裝備、術式、特性、關係、現金、背包和進度必須保留並正確顯示。
- 不要用原型 localStorage 取代正式帳號保存；原型只作 UI／互動／規則參考。

### 必須保留的新版功能
- 手機左右貼邊；電腦／iPad 雙面板：左角色頁、右其餘六分頁。
- 18 套 theme，全部文字和按鍵清晰可讀；theme picker 3 列。
- 階層表在「特性」右邊按鍵打開，default 收起；階層名用「菁英」，香戶地區是舊城區，只寫香戶、不寫靠X。
- 壓力爆發、精神病、狀態待處理、幕間階段、劇情送、任務開始、神跡術、傷害／護甲／盾耐久、術式施展／熟練度、隊伍號碼、地圖、背景和特效，全部按新版原型實作，不可刪減或關閉功能。
- 衣櫃／更衣室按新版 UI；正式生成必須整圖生成、背景 job、底部 loading、完成自動換圖、保存所有造型。禁止分層貼圖。API key 只放後端。

### 資產注意
- HTML 已內嵌 173 個資產，但仍有少量動態路徑未解析：`assets/icon-*.webp`、`assets/spells/lesson/1-`、`assets/place-`。
- 這些資產請用 Grok 正式站原有資產補回並逐一驗證，不可留下破圖、emoji 代替實物圖標或空白地圖／術式教學圖。
- 不要把此 HTML 原封不動當正式站上線；要拆入正式專案結構，接回真實資料和保存。

### 驗收
- 手機和電腦逐頁實測七分頁、所有彈窗和按鍵；文字清晰、無橫向溢出、tabs 完整可點。
- 用一個既有玩家角色驗證資料無遺失，改 HP／裝備／術式／關係後 reload 仍保存。
- 確認沒有 Lobby、沒有 Builder、沒有角色 list、沒有創造角色入口。
- 完成後報告：取代了哪些檔案、接回了哪些資料欄位、補回了哪些資產、仍有哪些未完成項。不要只說完成。
# VELENKA 角色卡 → Grok 更衣室交接

## 給 Grok 的指令（直接貼上）

衣櫃／更衣室跟隨角色卡一併取代。現有 HTML 是 Muse 靜態原型，生成結果是預先配對圖片；正式版必須接真正的圖片生成 API。

### 目標流程
1. 角色卡按「衣櫃」進入衣櫃。
2. 衣櫃顯示已保存造型；不需要全身大圖預覽，只顯示造型名稱、部件、穿著狀態和頭肩縮圖。
3. 按「更衣室」後只選部件，不顯示全身 preview。
4. 七個男女通用類別：上衣、下身、鞋、飾物、髮型、表情、姿勢；每類 8 個選擇。
5. 部件預覽只顯示該部件：髮型只顯示頭髮、表情只顯示臉、姿勢只顯示全身剪影。
6. 底部固定顯示「已選」圖片列：上衣／下身／鞋／飾物／髮型／表情／姿勢／套裝，含圖片、類別、名稱；改選即時更新，點格跳回該行。
7. 選完按「確認生成」後立即返回角色卡，不要等 loading。
8. 生成在背景進行，角色卡底部顯示 loading bar；玩家可繼續使用角色卡。
9. 生成完成後自動換上新全身圖，並同步特寫裁切；所有生成圖保存到衣櫃，可隨時換回。
10. 衣櫃有 5 個造型槽；選 item 後不跳回頂部、不重置捲動位置。

### 生成方式（不可改）
- 必須整圖生成。禁止分層貼圖、禁止把衣服／鞋／髮型圖層疊到身體上；舊分層版已因接合不自然被放棄。
- 以角色原圖作身份參考，鎖定同一角色的臉、年齡、身形、膚色、瞳色和標誌特徵，只改所選部件。
- 畫風：Semi-realistic Japanese Noir，premium RPG key-art 精修度；參考圖只錨定畫風，不可複製參考角色的服裝、髮型、配色或剪影。
- 輸出透明背景全身立牌：完整人物、無背景、無文字、無陰影底座、無白邊；腳部完整，接合自然。
- 同時產出或裁出頭肩特寫，與全身圖同一造型、同一髮型表情，頭部大小和眼線位置一致。
- 髮型改變必須整圖重生成，不可只換頭髮圖層。

### Prompt 組裝模板
```text
Use the supplied character reference as the identity anchor. Generate the exact same character: same face, age, body proportions, skin tone, eye colour and signature features. Change only the selected parts below.
Outfit top: {top}; Bottom: {bottom}; Shoes: {shoes}; Accessory: {accessory}; Hairstyle: {hairstyle}; Expression: {expression}; Pose: {pose}.
Semi-realistic Japanese Noir, premium RPG key-art refinement, painterly shading, clean silhouette.
Full body, complete figure, feet fully visible, transparent background, no text, no watermark, no extra limbs, no white fringe, natural joints and garment joins.
```

### 後端要求
- 圖片生成 API key 只放 server/backend，不可寫入前端、不可交給瀏覽器。
- 建立背景 job：`POST /api/dressing-room/generate` 回傳 `jobId`；`GET /api/dressing-room/jobs/{jobId}` 回傳 `queued|running|done|failed`、進度和完成圖片 URL。
- 每個 job 保存：characterId、七類選擇、prompt、fullBodyUrl、closeUpUrl、createdAt、status。
- 失敗要顯示可重試，不要刪掉玩家原本造型；重試不可重複扣費。
- 設定每日／每帳號生成上限和成本上限；未設定前不要公開上線。
- 生成圖存入正式檔案儲存，不要只存 localStorage。

### 驗收
- 手機尺寸實測：選部件、底部已選列、確認生成、返回角色卡、底部 loading、完成自動換圖、衣櫃換回舊造型。
- 最差組合也要檢查：長裙＋長靴、短褲＋涼鞋、長髮＋飾物、不同姿勢；全身圖在手機大小看，頸、腰、腳踝、鞋口接合自然，無白邊、無多手多腳。
- 特寫與全身必須是同一造型；換造型後名牌、傷勢標記、虛線鎖定點、動作 transform 不可錯位。
- 不要把預生成配對圖冒充即時生成；API 未接通時要明確標示 prototype。

## 交接資料
- `velenka-ui-concepts.html`：目前角色卡靜態原型匯出檔，含衣櫃／更衣室 UI 和現有部件選擇，可供 Grok 對照版面與命名。
- 注意：匯出檔有少量未解析的動態資產路徑（圖標、術式教學、地圖），不是完美獨立封包；正式搬移時以 Grok 現有正式站資產為準，不要用此檔覆蓋正式站。
- 不要加入 Lobby、Character Builder、角色 list 或創造角色流程。
