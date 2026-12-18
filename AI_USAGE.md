# AI 協作紀錄 (AI Usage Log)

> NLP 自然語言處理 115-S1 · 整學期使用同一份檔案，**每週新增一段**，期末 (v1.0-final) 一併繳交。
> 填寫方式：把 `___` 與「（ ）」換成你自己的內容；刪除 `>` 開頭的說明文字。
> 只記錄**你自己做的部分**，老師提供的「程式限制卡」與「固定段落」不用貼。

- **學號 / 姓名**：U12627012/周詮彰

## 使用的 AI 工具

| 工具 (例：ChatGPT、Gemini、Claude、Copilot) | 版本 / 方案 (例：免費版) | 用在哪幾週 |
|---|---|---|
| | | |

---

## Week 04 / 08：PDF 資料輸入與前處理

### 任務 1-A：頁首頁尾溢出清除 (老師示範)

- AI 的白話解釋，我看懂了嗎？　[x] 看懂　[ ] 部分看懂　[ ] 看不懂
- 一句話說明 `_(.+)\.pdf` 這類正則在做什麼：找到底線 _，然後把底線後面、.pdf 前面的所有文字抓出來

### 任務 1-B：雙語標題合併

1. **我寫的部分 (第 4 格「不能發生的事」)**
   ```text
【1. 我想做什麼】
把中文標題和緊接在後面的英文標題合併成一行，中間用 " / " 隔開。

【2. 原始文字】
raw_topology_1bs = ["""
## 明志科技大學
   
## Ming Chi University of Technology
   
## Academic Regulations for Undergraduate Studies
   
制定部門：教務處
Formulated by: Office of Academic Affairs
"""]

【3. 期望結果】
expected_topology_1bs = ["""
## 明志科技大學 /  Ming Chi University of Technology /  Academic Regulations for Undergraduate Studies
   
制定部門：教務處
Formulated by: Office of Academic Affairs
"""]

【4. 不能發生的事】

 1. 不能合併一般內文，只有以 `##` 標記的 Markdown 標題才能被合併。
 2. 第一個標題必須包含中文字，第二個標題的文字必須以英文字母開頭。
 3. 不能把兩個純英文標題直接合併，避免誤改原本獨立的英文標題。
 4. 不能跨越一般文字段落合併標題，即使兩個標題中間有其他內容也不能合併。
 5. 不能刪除原本標題的內容，也不能遺失第一個標題的 `##`。
 6. 每次正則替換只能合併相鄰的兩個標題，不可以一次把三個以上的標題全部抓進同一組。
   ```
2. **AI 給的正則表示式**
   ```text
   r"(?m)^(##[ \t]*(?=[^\r\n]*[\u4e00-\u9fff])[^\r\n]*?)\r?\n(?:[ \t]*\r?\n)*[ \t]*##[ \t]*([A-Za-z][^\r\n]*)"
   ```
3. **第一次斷言結果**：[x] 通過　[ ] 失敗
4. **追問 (若第一次失敗)**：我貼回給 AI 的內容是 ___，AI 改了 ___
5. **AI 的解釋**
   - 我看懂的一個符號：`\r`，它的作用是 回到同一行的開頭
   - 我看不懂的地方：(?=[^\r\n]*[\u4e00-\u9fff])
6. **反例測試**：AI 舉的「不應該被改到」的例子是 

## English Course Information

## Academic Regulations for Undergraduate Studies
制定部門：教務處

   - [x] 我有實際測試，結果：正則表示式沒有修改原始文字，因為第一個標題不包含中文字，不符合正則的中文檢查條件，因此不會將兩個純英文標題合併。
   - [ ] 我沒有測試

### 任務 1-C：雙語條文合併

1. **我寫的部分 (第 1 格「我想做什麼」與第 4 格「不能發生的事」)**
   ```text
【1. 我想做什麼】
我正在使用Python的re正則表示式，處理 PDF轉換成Markdown後的雙語法規文件。
原始文件中，中文條文和對應的英文條文可能被拆成兩個獨立的清單項目，並且中文條文可能包含多個段落，中間有空白行。
我希望自動找到英文條文，將它開頭的 - 清單符號移除，再把英文條文的第一行接到前面最近的一行中文段落後面，中間使用 / 分隔。

【2. 原始文字】
raw_topology_1c = """
- 第十五條 學生每學期修習學分數不得多於廿七學分。

學生前學期學業平均成績在 A-以上 ...

- Article 15 Students shall not take more than 27 credits in each semester.

Students who have achieved an average of 80 points or Grade A- or above ...
"""

【3. 期望結果】
expected_topology_1c = """
- 第十五條 學生每學期修習學分數不得多於廿七學分。

學生前學期學業平均成績在 A-以上 ... /  Article 15 Students shall not take more than 27 credits in each semester.

Students who have achieved an average of 80 points or Grade A- or above ...
"""

【4. 不能發生的事】
 1. 不能把中文條文與中文條文合併。 例如 - 第十五條 後面接 - 第十六條 時，必須保留兩個獨立條文。
 2. 不能只依靠清單符號 - 判斷是否合併。 第二個清單項目的內容必須以英文字母 A-Z 或 a-z 開頭。
 3. 不能把特定條文名稱寫死。 正則必須適用於不同法規，不得直接寫入特定條號、中文法規名稱或英文條文。
 4. 不能刪除中文條文的其他段落。 即使中文條文有多個段落，中間存在空白行，也必須完整保留。
 5. 不能跨越一般內文尋找英文條文。 只能合併英文條文與它前面最近的中文文字行，兩者之間只允許空白行、空格或 Tab。
 6. 不能刪除英文條文內容。 只移除英文條文第一行開頭的 - ，後面的英文內容必須完整保留。
 7. 不能合併已經處理完成的條文。 如果中文與英文已在同一行，就不應再次修改。
 8. 不能更動沒有符合規則的段落。 不符合條件的文字必須保持原狀。
   ```
2. **AI 給的正則表示式**
   ```text
   r"(?m)^((?:-[ \t]*)?[\u4e00-\u9fff][^\r\n]*)\r?\n(?:[ \t]*\r?\n)*[ \t]*-[ \t]*([A-Za-z][^\r\n]*)"
   ```
3. **第一次斷言結果**：[x] 通過　[ ] 失敗
4. **追問 (若第一次失敗)**：我貼回給 AI 的內容是 ___，AI 改了 ___
5. **AI 的解釋**
   - 我看懂的一個符號：`\n`，它的作用是 換行
   - 我看不懂的地方：(?![^\r\n]* /[ \t]*[A-Za-z])
6. **反例測試**：AI 舉的「不應該被改到」的例子是

- 第十五條 學生每學期最多修習二十七學分。

- 第十六條 學生應依照規定完成選課。

   - [x] 我有實際測試，結果：正則表示式沒有修改原始文字，因為第二個清單項目的內容以中文字「第」開頭，不符合正則表示式中 [A-Za-z] 的英文開頭條件，因此不會將兩個獨立的中文條文錯誤合併。
   - [ ] 我沒有測試

### 本週反思

- AI 第一次給的答案錯在 _AI 一次就通過，我用 反例測試 確認它沒有改到不該改的地方_。(若都沒錯，寫「AI 一次就通過，我用 反例測試 確認它沒有改到不該改的地方」)
- 下次寫提示詞，我會多寫 不能發生的情況與具體反例，因為 這樣可以讓 AI 更清楚知道程式的限制，避免只通過正常測試，卻錯誤修改其他不符合條件的內容，提高程式的準確性與可靠性。

---

## Week 09：期中資料報告

- AI 對儀表板的解讀與我的查證，請見 [`DATA_REPORT.md`](DATA_REPORT.md) 第 3.2–3.3 節。
- 一句話：查證後，我發現 AI 的解讀 _查證後，我發現 AI 的解讀大致正確，但有些結論過於肯定，例如 chunk 長度增加不一定代表資訊更完整，仍可能存在錯誤合併或頁首頁尾殘留，因此需要透過原始檔案與程式碼進一步確認。_。

---

Week _10_：（本週主題）

- **我請 AI 幫忙做什麼**：_BM25的TODO1、2__
- **我寫的關鍵提示詞** (只貼你自己寫的部分)：
  ```text
  def search_tfidf(query, k=3):
    # 用 TF-IDF 檢索：回傳和問題最相似的 k 個 chunks，格式是 [(列號, 分數), ...]

    # 1. 問題也變成 TF-IDF 向量
    #    用 transform，不用 fit_transform：沿用 chunks 建立的詞彙表和 IDF，
    #    這樣問題的每一欄才會和 chunks 的每一欄對應到同一個詞。
    #    問題中出現、但詞彙表裡沒有的詞，會被忽略。
    #    [query] 要放在 list 裡，因為 transform 一次可以處理很多段文字。
    q = tfidf.transform([query])                    # 大小：(1, 詞彙數)

    # 2. 問題和每個 chunk 算相似度
    #    X_tfidf @ q.T 是矩陣乘法：(chunks 數, 詞彙數) × (詞彙數, 1) = (chunks 數, 1)
    #    每一列都是「一個 chunk 和問題的內積」；因為向量長度都是 1，內積就是 cosine 相似度。
    #    .toarray() 把稀疏矩陣轉成一般的 numpy 陣列，.ravel() 把它攤平成一排數字。
    scores = (X_tfidf @ q.T).toarray().ravel()      # 大小：(chunks 數,)

    # 3. 分數由高到低，取前 k 個
    #    np.argsort 回傳「由小到大排序後的位置」；加上負號 -scores，就變成由大到小。
    order = np.argsort(-scores)[:k]

    # 4. 回傳 (列號, 分數)；int() 和 float() 把 numpy 的數字轉成一般的 Python 數字
    return [(int(i), float(scores[i])) for i in order]


question = "每學期申請停修科目以幾科為限？"
print("TFIDF")
show(question, search_tfidf(question))

輸出結果:
TFIDF
問題：每學期申請停修科目以幾科為限？
  1. [0.515] Academic_Affairs｜A231060004_學生申請期中停修課程實施要點.pdf
       ## 第二條 適用範圍  每學期申請停修科目以2科為限只限於選修課，惟停修後之總 學分數不得少於當學期應修最低學分數；延長修業年限學生 停修…
  2. [0.305] Academic_Affairs｜A231060004_學生申請期中停修課程實施要點.pdf
       ## 第四條 申請流程  學生申請停修課程應向授課教師提出（表單：  A031060104），經系主任同意後送至教務處課務組辦理。  停修後…
  3. [0.293] Academic_Affairs｜A231060004_學生申請期中停修課程實施要點.pdf
       ## 第七條 學分費用  停修科目依規定應繳學分費（學分學雜費、電腦實習費、語 言實習費），停修後，已繳者不予退費，未繳者須先完成補 繳後方…

rank_bm25 套件的用法：
- BM25Okapi(斷好詞的 chunks)：建立 BM25 模型
- bm25.get_scores(斷好詞的問題)：回傳問題對每一個 chunk 的分數（numpy 陣列）

請模仿上面的 search_tfidf，完成 search_bm25 中的兩行 TODO。

from rank_bm25 import BM25Okapi

tokenized_chunks = [tokenize(t) for t in texts]
bm25 = BM25Okapi(tokenized_chunks)

def search_bm25(query, k=3):
    scores = ...   # TODO 1：用 bm25.get_scores(...) 算出問題對每個 chunk 的分數（記得問題也要先斷詞）
    order = ...    # TODO 2：分數由高到低，取前 k 個的列號（參考 search_tfidf）
    return [(int(i), float(scores[i])) for i in order]
  ```
- **AI 的答案第一次就能用嗎？** [x] 能　[ ] 不能，我改了 ___
- **我怎麼確認 AI 的答案是對的** (測試、斷言、看輸出、查文件)：_測試_
- **下次我會怎麼做**：_明確說明自己要做什麼給AI，再測試AI輸出結果。_

---
## Week _11_：（10_vector_similarity.ipynb的第2節）

- **我請 AI 幫忙做什麼**：_沒有_
- **我寫的關鍵提示詞** (只貼你自己寫的部分)：
  ```text
  （貼上）
  ```
- **AI 的答案第一次就能用嗎？** [ ] 能　[ ] 不能，我改了 ___
- **我怎麼確認 AI 的答案是對的** (測試、斷言、看輸出、查文件)：___
- **下次我會怎麼做**：___
---

## Week _12_：（12_vector_indexing.ipynb）

- **我請 AI 幫忙做什麼**：_fixed_chunks_
- **我寫的關鍵提示詞** (只貼你自己寫的部分)：
  ```text
  完成 `fixed_chunks(text, size, overlap)`：從第 0 個字開始，每次往後走 `size - overlap` 個字，每次取 `size` 個字。

提示：
- 每一塊是 `text[i : i + size]`
- `i` 從 0 開始，每次加 `size - overlap`：`range(0, len(text), size - overlap)`
- 一行就可以完成：`[... for i in range(...)]`

修改下面這個程式碼
def fixed_chunks(text, size=500, overlap=100):
    return ...   # TODO 1：每塊 size 個字，相鄰兩塊重疊 overlap 個字
  ```
- **AI 的答案第一次就能用嗎？** [x] 能　[ ] 不能，我改了 ___
- **我怎麼確認 AI 的答案是對的** (測試、斷言、看輸出、查文件)：_測試_
- **下次我會怎麼做**：_先了解題目的要求再把題目當提示詞貼給AI_

<!--
## 之後每週請複製這個區塊

## Week _13_：（api_check）

- **我請 AI 幫忙做什麼**：_沒有_
- **我寫的關鍵提示詞** (只貼你自己寫的部分)：
  ```text
  （貼上）
  ```
- **AI 的答案第一次就能用嗎？** [ ] 能　[ ] 不能，我改了 ___
- **我怎麼確認 AI 的答案是對的** (測試、斷言、看輸出、查文件)：___
- **下次我會怎麼做**：___
-->

<!--
## 之後每週請複製這個區塊

## Week _14_：（RAG）

- **我請 AI 幫忙做什麼**：_出題_
- **我寫的關鍵提示詞** (只貼你自己寫的部分)：
  ```text
  # TODO 4：填入你的 3 個問題
my_tests = [
    {"question": "學生申請停修課程應向誰提出？", "evidence": ""},     # 校規有答案
    {"question": "如果我辦理停修，這門課還會出現在成績單上嗎？", "evidence": ""},     # 校規有答案
    {"question": "", "evidence": None},   # 校規沒有答案（evidence 保持 None）
]

assert all(t["question"].strip() for t in my_tests), "TODO 4：請填入 3 個問題"
assert all(t["evidence"] and t["evidence"].strip() for t in my_tests[:2]), "前 2 題要填 evidence（從條文 text 原封不動複製）"
assert my_tests[2]["evidence"] is None, "第 3 題是校規沒有答案的問題，evidence 保持 None"
for t in my_tests:
    assert t["question"] not in [x[1] for x in TESTS], f"「{t['question']}」和測試題相同，請換一題"
for t in my_tests[:2]:
    assert any(norm(t["evidence"]) in norm(c["text"]) for c in chunks), \
        f"在 data/processed_v2/ 找不到「{t['evidence']}」：請從 JSON 的 text 原封不動複製"

my_answers = []
for t in my_tests:
    r = rag(t["question"])
    my_answers.append(r)
    auto = {**check(r, t["evidence"]), "答對": "（請你親自查證）"}   # 自己出的題目沒有標準答案可以比，由你查證
    print(f"═══ {t['question']}\n{r['answer']}\n   ↳ 程式列出的來源：{'、'.join(sources(r['contexts']))}\n   ↳ 自動檢查：{auto}\n")

幫我從我給你的檔案內找前兩題的evidence
不要看我給你的檔案幫我出第三題
有放"v2_A231060004_學生申請期中停修課程實施要點"給AI
  ```
- **AI 的答案第一次就能用嗎？** [x] 能　[ ] 不能，我改了 ___
- **我怎麼確認 AI 的答案是對的** (測試、斷言、看輸出、查文件)：_測試_
- **下次我會怎麼做**：_清楚描述題示詞_
-->

<!--
## 之後每週請複製這個區塊

## Week _15_：（fianl report）

- **我請 AI 幫忙做什麼**：_解釋15週notebook要做什麼_
- **我寫的關鍵提示詞** (只貼你自己寫的部分)：
  ```text
  貼上第15週.ipynb檔案
  請幫我解釋這份.ipynb檔案在講什麼，我需要做甚麼。
  ```
- **AI 的答案第一次就能用嗎？** [x] 能　[ ] 不能，我改了 ___
- **我怎麼確認 AI 的答案是對的** (測試、斷言、看輸出、查文件)：_測試_
- **下次我會怎麼做**：___
-->


<!--
## 之後每週請複製這個區塊

## Week __：（本週主題）

- **我請 AI 幫忙做什麼**：___
- **我寫的關鍵提示詞** (只貼你自己寫的部分)：
  ```text
  （貼上）
  ```
- **AI 的答案第一次就能用嗎？** [ ] 能　[ ] 不能，我改了 ___
- **我怎麼確認 AI 的答案是對的** (測試、斷言、看輸出、查文件)：___
- **下次我會怎麼做**：___
-->
