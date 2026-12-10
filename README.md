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

**中閱特訓** (adapted from the 中閱 workbook):

9. 篇章閱讀與語文運用（一）— 海洋公園、瑪利亞、邀請卡
10. 篇章閱讀與語文運用（二）— 校工林伯、大力象、雀鳥劇場
11. 篇章閱讀與語文運用（三）— 小蔚生病、明澤作弊

There is also a mixed **模擬小測** across all eleven units.

## Exam mock papers

- **Paper C — 第二段考模擬卷 C** (100 marks): adapted from the 2024-25
  second-term Chinese revision paper. Includes all eight parts: 供詞填充、
  不供詞填充、重組句子、改寫句子、擴張句子、排句成段、標點符號、閱讀理解.
- **Paper D — 第二段考中閱特訓卷 D** (100 marks): adapted from the 中閱
  補習題，涵蓋供詞填充、詞語成語、重組、改寫擴寫、排句、標點及兩篇閱讀理解.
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
- 中閱特訓內容改編自中閱補習題（27 張課本照片，第一至第三單元）。部分習作
  原為書寫題，遊戲已改成點選題；答案以導師批改的版本為準，如發現個別答案
  有疑問，請家長與孩子討論後再作答。
- The game stores progress only in the current browser; 「重設全部進度」 clears it.
