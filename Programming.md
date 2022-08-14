# 講者推薦
* 根基: SICP 1986
* OO: Sandi Metz
* Test: Ian Cooper
* Functional (業界): Kevlin Henney
  * [Refactoring to Immutability - Kevlin Henney](https://youtu.be/APUCMSPiNh4)
* Functiona (學界): James Koppel
* DDD (Functional), Monad: Scott Wlaschin
* Optimization: Casey Muratori
  * [Simple Code, High Performance](https://youtu.be/Ge3aKEmZcqY)
    * Witness 的 Ray Cast 案例：以對問題的知識限縮問題的 Domain，尋求以簡單解替代通用解（ex 往下透影取代可以任方向射線的 Ray Cast Library）
    * ["Simple Code" Follow-up Part 1: A (Very) Simplified CPU Diagram](https://youtu.be/8VakkEFOiJc)
    * ["Simple Code" Follow-up Part 2: Analysis with Compiler Explorer and UICA](https://youtu.be/1tEqsQ55-8I)
  * [Where Does Bad Code Come From?](https://youtu.be/7YpFGkG-u1w)
    * ["Where Does Bad Code Come From?" - Q&A](https://youtu.be/cOcaj_cRBvE)
  * [The Only Unbreakable Law](https://youtu.be/5IUj1EZwpJY)
    * Conway's Law
    * 軟體架構會長得像公司人事組織架構，加上 Leagcy Code 帶進來的過往人事架構
  * [Twenty Minutes of Reasons to Use the RemedyBG Debugger](https://youtu.be/r9eQth4Q5jg)
  * [Video Game Programming From Scratch With Casey Muratori](https://corecursive.com/062-game-programming/)
* Design Pattern: Bob Nystrom (另有 What color is your function)

# 語言

[Monad transformers down to earth by Gabriele Petronella](https://www.youtube.com/watch?v=jd5e71nFEZM)
* 層套的 Monad 無法像 Functor Generically 拆開
* 但是可以寫特製的 Monad Transformer 拆開內層，外層能繼續 Generically Compose
* 推友回覆: https://twitter.com/viktor_lin/status/1548248515838877696

[From dependency injection to dependency rejection](https://blog.ploeh.dk/2017/01/27/from-dependency-injection-to-dependency-rejection/)
* 依賴可以注入，但是不應該注入
* 因為很多時候你是想用依賴在裡面打 Side-effect，但應該是做出 Impure(Read)-Pure-Impure(Write) 三明治結構，將 Side-effect 隔絕在頭尾
* 隔絕在頭尾就不需要注入
* Haskell 的 IO Type 可以凸顯你將 Side-effect 送進內層的行為

[On rebooting: the unreasonable effectiveness of turning computers off and on again](https://keunwoo.com/notes/rebooting/)
* 當程式進入 "不預期" 的錯誤狀態，程式設計師沒有準備相應的錯誤處理程序時，唯一合理的行為就是洗掉狀態重來
* "不預期" 與 "Jazz" 的類比，Jazz 有指定要即興發揮的橋段  
  "Play whatever you want" from [Genesis Noir: Bringing Jazz Improvisation To Gaming](https://www.youtube.com/watch?v=enccMn3LObU)  
  [[https://user-images.githubusercontent.com/1787738/180506016-1b147779-9143-4be6-8596-6bf61128c041.png|width=500px]]
* 但是即興是不合理的行為（例如 Unity 吃到 Managed Exception 還會繼續跑）
* 重啟有粒度之分，當 Function local state 爛掉重新呼叫即可、Global state 爛掉重啟程式就好、OS 狀態壞掉要重開機、傷到開機區就要重灌了，有這種粒度之分
* 控制重啟粒度的系統 [Erlang supervisor](https://www.erlang.org/doc/man/supervisor.html)
* 能自動重啟還是要蒐集鑑識資訊抓現在未知，以後該已知的錯

[C Isn't A Programming Language Anymore](https://gankra.github.io/blah/c-isnt-a-language)
* 作業系統都用 C 或是 C++ 當操作介面，使得它們定位在其他語言之上

[Composition over Inheritance](https://youtu.be/wfMtDGfHWpA)
* Composition > Inheritance 範例

[Object-Oriented Programming, lecture by Daniel Ingalls](https://youtu.be/Ao9W93OxQ7U)


## Lisp
### SICP
* [SICP 中文字幕](https://www.youtube.com/watch?v=IcZSFewqr9k&list=PLkEwH_Z2WOlppy8oUfrGwFVlOuKyo3RO_)
* [《计算机程序的结构和解释》公开课 翻译项目](https://github.com/DeathKing/Learning-SICP)
* [SICP Language](https://docs.racket-lang.org/sicp-manual/SICP_Language.html)
* [Structure and Interpretation of Computer Programs](https://web.mit.edu/6.001/6.037/sicp.pdf)
* [SICP JS](https://sourceacademy.org/sicpjs/foreword02)
### Scheme
* [A Scheme Primer](https://spritely.institute/static/papers/scheme-primer.html)
* [Yet Another Scheme Tutorial](http://deathking.github.io/yast-cn/)

### 遊戲應用
* [Dan Liebgold - Racket on the Playstation 3? It's Not What you Think!](https://youtu.be/oSmqbnhHp1c)
* [Crash Bandicoot Co-Creator Andy Gavin: Extended Interview: G.O.O.L.](https://youtu.be/pSHj5UKSylk?t=5892)


## Objective-C
[KKBOX iOS/Mac OS X 基礎開發教材](https://zonble.gitbooks.io/kkbox-ios-dev/content/)

# Monad
* [I would complement it with](https://news.ycombinator.com/item?id=28941127)

# 測試
[Automated testing for Call of Duty](https://www.youtube.com/watch?v=6OVFbLnIFR4)
* Per-commit build 約 30 分，會平行建置，真的塞車會 skip
* 自己用 Python 撰寫，Build script 是 Python 直接在目標機器執行
* 問題做 ID 分 Bucket，有些問題 Auto-retry、有些重開測試機或是禁用，避免 Error 太多  
  什麼能 Auto-retry 很看情況
* 控制使用者安裝軟體：[Puppet](https://puppet.com/)
* 主機比 PC 穩定適合截圖或比較數據

# 技術
[Choose Boring Technology](https://boringtechnology.club/)
* 未知有分 **已知的未知** 跟 **未知的未知**，使用新技術容易在 **未知的未知** 上被 Gank
* 將採用新技術當作消費代幣，限制你專案的創新代幣用量
* 總成本 = 維護成本 - 加速的效益，一切還是求 Z > B

[一窩蜂驅動開發](https://franknine.github.io/posts/hype-driven-development/)
* 潮流未必可信
* 投資報酬率，還是求 Z > B
* 短時間低成本試毒