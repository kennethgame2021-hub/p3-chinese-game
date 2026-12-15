# 小三中文科學習遊戲 (P3 Chinese Learning Game)

A single-file browser game for Primary 3 Chinese exam revision. It runs offline
by opening `index.html`; no build step, no frameworks, no CDN.

## What it teaches

- 詞語運用：供詞填充、不供詞填充、詞義和配詞
- 句子運用：重組句子、改寫句子、擴張句子、關聯詞
- 標點符號與排句成段
- 閱讀理解：記敘文（六要素、順敘/倒敘/插敘、修辭、人物性格）和實用文（海報/告示）
- 修辭：比喻、擬人、排比、誇張

## Summary Enhancement

Every lesson (and the 模擬小測) finishes with a **學習報告**:

- which skills were tested and her score for each;
- the weak skills, a tip for each, and the matching 溫習小錦囊;
- a review of the questions she got wrong (her answer, the correct answer and the explanation);
- a **「立即加強練習」** button that immediately replays the missed questions and serves related 補習題 from the 中閱 workbook, then compares before/after by skill.

Reports are shown after the lesson; only stars are saved between sessions.

## Units

1. 詞語補給站
2. 詞語挑戰站
3. 句子重組站
4. 句子改寫站
5. 擴張句子與修辭站
6. 段落與標點站
7. 閱讀理解：記敘文
8. 閱讀理解：實用文

**中閱特訓** (adapted from the 中閱 workbooks):

9. 篇章閱讀與語文運用（一）— 海洋公園、瑪利亞、邀請卡（46 題題庫）
10. 篇章閱讀與語文運用（二）— 校工林伯、大力象、雀鳥劇場（56 題題庫）
11. 篇章閱讀與語文運用（三）— 小蔚生病、明澤作弊 + 考場特訓（75 題題庫）
12. 第四單元：雙胞胎、小松鼠開學、太平山親子遊（67 題題庫）
13. 第五單元：爺爺的農作物、全校運動會、帶小狗散步（62 題題庫）
14. 第六單元：受傷的足球隊員、志偉下棋、北京書信（89 題題庫）
15. 第七單元：台灣士林夜市、小蝸牛、舊曲新詞創作比賽（78 題題庫）
16. 第八單元：水仙花、新鄰居的日記（27 題題庫）

The 中閱特訓 banks have been expanded from all three workbooks (第一本 27 張
照片：第一至第三單元；第二本 `中文閱讀理解 三年級（二）` 及第三本
`中文閱讀理解 三年級（三）` 各 28 張照片：涵蓋第三單元考場特訓後半及第四至
第八單元): reading questions, vocabulary and idioms, measure words, punctuation,
sentence reordering, expansion, rewriting, rhetoric, radicals, sentence
ordering, continuation and sentence writing, with 500 questions across z1–z8
(46/56/75/67/62/89/78/27). Each 中閱特訓 round draws **10 random questions**
(`draw:10`) so repeated plays show different questions; the report still
tracks every skill in the round. The Summary Enhancement practice bank has
also been expanded with the same workbook drills (313 questions). Total stars
are now **34** (16 units + quiz + 5 papers: A, B, C, D, E).

There is also a mixed **模擬小測** across all sixteen units.

## Exam mock papers

- **Paper C — 第二段考模擬卷 C** (100 marks): adapted from the 2024-25
  second-term Chinese revision paper. Includes all eight parts: 供詞填充、
  不供詞填充、重組句子、改寫句子、擴張句子、排句成段、標點符號、閱讀理解.
- **Paper D — 第二段考中閱特訓卷 D** (100 marks): adapted from the 中閱
  補習題，涵蓋供詞填充、詞語成語、重組、改寫擴寫、排句、標點及兩篇閱讀理解.
- **Paper E — 第二段考預測卷 E** (100 marks): a 2025-26 prediction modelled on
  the first-exam format (供詞填充、不供詞填充、重組、改寫、擴張、排句、標點
  各佔相同比重；閱讀理解 50 分)，reading passages and language items drawn from
  the three 中閱 workbooks (units 4–8), including 士林夜市、水仙花 and
  舊曲新詞創作比賽. Use it as the main second-exam practice paper; Paper C is
  kept as the 2024-25 revision-paper replay.
- **Paper A/B — 第一段考模擬卷 A/B** (100 marks each): adapted from the two
  2024-25 first-term papers, kept under the collapsible 「第一段考重溫」 section.

All answers are tap-only. Children do not need to type Chinese:

- 供詞/不供詞填充 use word banks or multiple choice.
- 重組句子 uses tap-to-order word chips.
- 改寫/擴張句子 use choose-the-best-sentence multiple choice.
- 標點符號 uses a punctuation bank and numbered blanks.
- 閱讀理解 passages are shown in a collapsible reading card; “choose two”
  questions use multi-select; event order uses tap-to-order.

## How to play

1. Open `index.html` in any modern browser, or visit
   <https://kennethgame2021-hub.github.io/p3-chinese-game/>.
2. Enter the password (ask a parent).
3. Pick a unit or a mock paper. Read the review cards, then answer.
4. After a unit, read the 學習報告, then press 「立即加強練習」 to practise
   the weak skills straight away.
5. Stars are saved in the browser with `localStorage`.

## Notes

- Exam content is adapted for private revision; student names, classes and
  scores were removed.
- Open-ended questions are converted to tap-only options; model answers and
  explanations are shown after answering.
- Multiple-choice options are shuffled on every attempt, so the correct answer
  is not always A.
- The first-term papers are blank in the source photos; some answer keys were
  derived from the passages. Please review any uncertain item with the child.
- Paper C《京都遊記》事件排序：文章以「看照片回憶」開頭；遊戲按真實事情時序
  （先遊覽清水寺、祇園、下午茶、金閣寺，最後看照片）設定答案，家長可與孩子討論。
- The source papers do not include a composition section, so the game focuses
  on language knowledge, sentence work, punctuation and reading comprehension.
- 中閱特訓內容改編自中閱補習題：第一本 27 張照片（第一至第三單元）；第二本
  `中文閱讀理解 三年級（二）` 28 張（第三單元考場特訓後半及第四至第六單元）；
  第三本 `中文閱讀理解 三年級（三）` 28 張（第六單元後半、第七及第八單元）。
  部分習作原為書寫題，遊戲已改成點選題；造句、看圖、續寫和串寫題改成「選出
  最通順的句子」，閱讀以短文回答的題目改成選擇題。答案以導師批改的版本為準，
  如發現個別答案有疑問，請家長與孩子討論後再作答。
- The game stores progress only in the current browser; 「重設全部進度」 clears it.

## 第二段考預測分析（2025-26）

- 第一段考格式（old1/old3 兩份卷一致）：50 分鐘、100 分；供詞填充 10、
  不供詞填充 10、重組句子 3、改寫句子 6、擴張句子 6、排句成段 6、標點符號 9，
  閱讀理解 50（甲 20、乙 20、丙 10）。閱讀題型包括從文中找詞語、段意、內容
  判斷、多選、事件排序和綜合理解；丙部多為實用文（通告/海報）。
- 三本中閱作業合共 83 張照片（第一本 27、第二本 28、第三本 28），覆蓋第一至
  第八單元；第二段考重點放在第四至第八單元（三年級下學期的後半課程），題型
  與第一段考高度重複：供詞/不供詞填充、成語、標點、重組、擴寫、改寫、修辭、
  排句、續寫和閱讀理解。
- **Paper E — 第二段考預測卷 E**：完全參照第一段考的分數分佈與題型，語言部分
  選用第八單元前後的詞語和句式（茂盛、別緻、鞭策、逃避、小心翼翼等），閱讀
  選用第三本作業的《士林夜市》（記敘/遊記，20 分）、《水仙花》（描寫文，
  20 分）和《舊曲新詞創作比賽》（實用文，10 分）。適合考前 1–2 週作完整
  計時練習。
- 建議練習次序：先做 **Paper E**（預測卷）→ **Paper C**（2024-25 溫習卷）→
  **Paper D**（中閱特訓）；每次完成後看學習報告，按弱項按「立即加強練習」，
  再回 z4–z8 中閱特訓抽題鞏固。Paper E 的答案以中閱導師批改版本及文章內容為
  依據，個別推論題可與孩子討論。
