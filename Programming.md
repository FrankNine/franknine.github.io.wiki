# 講者推薦
## Structure and Interpretation of Computer Programs
* [SICP 中文字幕（1986）](https://www.youtube.com/watch?v=IcZSFewqr9k&list=PLkEwH_Z2WOlppy8oUfrGwFVlOuKyo3RO_)
  * [《计算机程序的结构和解释》公开课 翻译项目](https://github.com/DeathKing/Learning-SICP)
* [Structure and Interpretation of Computer Programs](https://web.mit.edu/6.001/6.037/sicp.pdf)
  * 第一版課本 Lisp（1985）
* [Structure and Interpretation of Computer Programs - JavaScript Edition](https://sourceacademy.org/sicpjs/foreword02)
  * 第二版課本 JavaScript（2022）
* [SICP Language](https://docs.racket-lang.org/sicp-manual/SICP_Language.html)
* [Structure and Interpretation of Computer Programs Interactive Version](https://xuanji.appspot.com/isicp/)
* [Solving SICP](https://lockywolf.wordpress.com/2021/02/08/solving-sicp/)

### 筆記
* 大型軟體系統工程不像其他工程受材料物理特性限制，僅受人類心智處理複雜度能力限制
  * 人類心智能力有限才需要分層與抽象，機器自己不需要整理程式，Program Counter 一直跳就能執行  
    （甚至切分對機器還是累贅所以才有 Compiler Inlining）
* 三個抑制複雜度的方法
  * 黑箱抽象
    * 將人承受的資訊量減少，隔絕下層資訊對人心智造成的負擔
    * 要素
      * 基礎元素（Primitive Elements）
      * 合成的方法（Means of Combination）
      * 抽象的方法（Means of Abstraction）
        * 把複雜的東西裝進黑箱
        * 加以命名使其像是基礎元素
        * 繼續往上構建（使用者應該要無法區分基礎元素跟抽象過的合成元素）
  * 通用介面
  * Metalinguistic Abstraction
    * 建立一門語言，解決一類問題。這們語言在上層需求改變時能承接住變化，使變化不繼續往別層擴散  
      （重見於 [Patterns of Enterprise Application Architecture](https://martinfowler.com/books/eaa.html) 的 Layering 跟 [Gorking Simplicity](https://grokkingsimplicity.com/) 的 [Stratified Design](https://livebook.manning.com/book/grokking-simplicity/chapter-8/)）
    * Lisp 的能力可以改造文法，甚至是改到不同範式（Paradigm）（想像以這個能力做 DDD）  
      （John Carmack 的 [反對使用](https://youtu.be/I845O57ZSy4?t=993) 這種可塑性，覺得 Scale Up 後會有一塊難以理解的語言核心不方便交給不夠資深的人。可能範例：[Continuations: The Swiss Army Knife of Flow Control](https://youtu.be/Ju3KKu_mthg) 你要懂 call/cc 才能知道為什麼要檢查 call/cc 的回傳是不是 `procedure?`）
* Wishful thinking
  * 想像還沒動工的下層，已經做成上層最想要的介面
    * （Top-down Approach，重見於 Programing to Interface、TDD）
* 從沒有狀態的 Lisp 進到有狀態的 Lisp，感受狀態有多難實作跟處理
  * 狀態在硬體是自然，在計算理論是難以維護。什麼地方要給機器自然取硬體的[力量](#optimizationcasey-muratori)，什麼地方要給人推論自然？

## OO：Sandi Metz
* [Nothing is Something](https://youtu.be/OMPfEXIlTVE)
  * `if` 關鍵字可以以對物件送 `if_true` Message 替代
    ```ruby
    if ( 1==1 )
      puts 'true'
    end
    ```
    ```ruby
    class TrueClass
      define if_true
        yield
        self
      end
    end
    (1==1).if_true { puts 'true' }
    ```
  * `if` 對 Procedure 自然，對 OO 不自然（重構：以多型取代條件表示式）
  * Null Object Pattern
    * Active Nothing
    * if null then do something => 在 null 的位置放一個收到共通 Message 會跟 null 一樣 do something 的物件
  * Inheritance is for specialization, not for sharing code
  * 將繼承到卡在多重繼承的程式，觀察出有演算法跟 "沒做事演算法" 兩種行為，抽出這兩者改成可 Composition 物件替代繼承  
    Object plays as the thing that varies  
    ![](https://user-images.githubusercontent.com/1787738/185480678-10086215-3942-402d-aa67-60835d3416ff.png)
  * 0 的概念類似於這裡的 Nothing
* [99 Bottles of OOP](https://sandimetz.com/99bottles)
  * 以小歌唱遊戲逐步加入規則示範 TDD 跟 Refactor 應對需求改變
* [Duplication is far cheaper than the wrong abstraction](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction)

## Test：Ian Cooper
* [TDD, Where Did It All Go Wrong](https://youtu.be/EZ05e7EMOLM)
  * 有寫測試的人就是比 Move Fast and Break Things 的人慢交付商業價值
    * Duct Tape Programmer 短期更受青睞，非技術人員就是愛 Shipping，不管 Code 好不好
  * 以 Developer Test 代稱 Unit Test。Unit 的定義已經混砸，原本是指 Test 不是指一個 Class
  * 用到 Mock 就是測到實作細節，Refactor 定義上只改實作細節不改行為，理不應造成測試需要修改
  * 沒有非技術客戶願意跟你一起讀 Fitness、Gherkin、SpecFlow
    * 在整個 Feature 開發週期 ATDD 都是紅的，沒有在過程提供任何幫助
    * 開發者也不想寫，他們只想建構程式，ATDD 沒有可見的好處
  * 回到 Kent Beck 的 TDD，移除後來加的違建
  * 原初 TDD：**避免測試實作細節，測試行為（Avoid testing implementation details, test behaviours）**
    * 以加入一個 Method 開始 TDD 循環是錯的，TDD 觸發條件應該是實作一個 **需求** （我想要軟體做到的事、Use Case、Stroy）（客戶沒有給你希望某個內部實作 Utility 方法執行結果正確的需求）
    * 測 Public（Exported）API （API 非 HTTP 或是 ATDD）
    * 測試單位不是一個 Class（Class 不是 Unit，太在意要單獨測 Class 導致 Mock 過度），是整個模組向外的 Export
  * BDD 名詞不應該存在，一開始 TDD 就該測 Behaviour，而不是測錯成實作再喊 Test Behaviours 繞回來。BDD 名詞本身只是重造 Kent 的輪子
  * Test First 等於是預先設想還不存在的 API 該怎麼樣才好互動（SICP 的 [Wishful Thinking](#筆記)）
  * 隔絕的單位（Unit of Isolation）是測試，測試間隔絕影響，不是把單位當成一個 Class 把它 Mock 到出來（也不要把非 API 的欄位弄成 Public 或是使用 [`InternalsVisibleTo`](https://docs.microsoft.com/zh-tw/dotnet/api/system.runtime.compilerservices.internalsvisibletoattribute)，測試就是只到 **API**）
  * Red-Green-Refactor
    * Red：證明沒有實作測試會失敗，寫的測試有鑑別力
    * Green：求測試通過，手段多髒都可以，速度要比美上面討人厭的 Duct Tape Programmer。過程中學習該如何實作（Speed Trumps Design）
    * Refactor：把 Duct Tape 在有測試保障的情況下理成好 Code，速度完不要留垃圾禍害人
      * 不能寫任何新測試，Refactor 照定義沒有改並沒有改變行為，沒有新行為就不應該有新測試
      * Refactor to Pattern，知道怎麼做到功能（Green），才能 Apply Pattern
    * 你很難同時寫對跟跟寫好，改求分開兩次：一次寫對/探索理解問題的答案（Green），一次寫好（Refactor）
  * 在 Port and Adaptor 的 Port Unit 測試（以測試夾住 [Impure-Pure-Impure](dependency-injection-的替代mark-seemann) 的 Pure）
    * 往外以 Integration Test 處理 Impure
    * 最後使用者最外層 End-to-End System Test
    * 不應該測試時使用 IoC Container，有需要代表結構不對沒有做到 Dependency Rejection
  * 檔位，高檔位程式太簡單直接寫，低檔位問題困難要寫額外測試輔助（**寫實作的輔助測試，完成後要刪除，不能留下**，理由同上沒有新行為不應追加測試）
* [TDD Revisited](https://youtu.be/vOO3hulIcsY)

## Functional (業界)：Kevlin Henney
* [Refactoring to Immutability - Kevlin Henney](https://youtu.be/APUCMSPiNh4)
* [Structure and Interpretation of Test Cases](https://youtu.be/tWn8RA_DEic)
  * 如同 SICP 的引言，測試應該為了想要理解程式的人寫，剛好能被機器執行跟驗證
    * 測試如同文件，SOLID Refactor 測試過頭會妨礙文件的功能，測試跟 Production Code 不一樣
  * Unit Test 執行成功與否應該只取決於 Unit Test 本身跟 Unit under Test 的正確性
    * 才對測試有功效有信心，才能加速開發
    * 引入 Side Effect（檔案讀寫、網路...）後就無法滿足這個定義，系統一定有 Side Effect 所以一定有無法 Unit Test 部分 
  * 如何用程式傳達觀念？
  * 反對 Test Case 三段命名，改以類似說故事方式撰寫

## Dependency Injection 的替代：Mark Seemann
* [From Dependency injection to dependency rejection](https://youtu.be/cxs7oLGrxQ4)
  * **Impure - Pure - Impure** 三明治
    * 又稱 Clean Architecture、Hexagonal Architecture、Port and Adapters... 但重點一直是識別 Pure / Impure
    * 很多時候你想做 Dependency Injection 只是因為你想在三明治內層 Pure 的部位打 Side-effect，往兩頭外層推就不需要注入了（Dependency Rejection）
    * Haskell IO type 明確標示 Side-effect 就不像 F# 能在 Pure 裡面混雜 Impure（IO Type mismatch），用 Haskell 寫會自然產生 Impure - Pure - Impure
    * [From dependency injection to dependency rejection](https://blog.ploeh.dk/2017/01/27/from-dependency-injection-to-dependency-rejection/)
* [Favor real dependencies for unit testing](https://stackoverflow.blog/2022/01/03/favor-real-dependencies-for-unit-testing/)
* [Worse is better](https://blog.ploeh.dk/2026/06/29/worse-is-better/)

## Functional (學界)：James Koppel
* [Abstraction: Not What You Think It Is](https://www.pathsensitive.com/2022/03/abstraction-not-what-you-think-it-is.html)

## Functional DDD：Scott Wlaschin
* [Domain Modeling Made Functional](https://youtu.be/Up7LcbGZFuo)
  * 使用 Sum Type 做 DDD 效過遠好過沒有的語言使用繼承
  * [Domain Modeling Made Functional](https://pragprog.com/titles/swdddf/domain-modeling-made-functional/)
* [Railway Oriented Programming](https://fsharpforfunandprofit.com/rop/)
  * > [Twitter](https://twitter.com/aaefiikmnnnr/status/1451826450441531393)：Monad 不難，但是他沒有現實中的比方。看到在打比方的教學就直接關掉，像是盒子、馬桶塞甚麼的。唯一可以看的比方是 Scott Wlaschin 的 Railway Oriented Programming[0]，但是鐵路比方的是 Maybe Monad 不是 Monad。Monad 就是這麼 Meta，但是不難。

## Casey Muratori
* [Simple Code, High Performance](https://youtu.be/Ge3aKEmZcqY)
  * Witness 的 Ray Cast 案例：以對問題的知識限縮問題的 Domain，尋求以簡單解替代通用解（ex 往下透影取代可以任方向射線的 Ray Cast Library）
  * > [Twitter](https://twitter.com/aaefiikmnnnr/status/1449646746154377218)：最佳化之神終於做了比較入門的教學 (大部分聽得懂)。用第一原則分析硬體能做多少 ops，會發現現在很多程式都比理論速度慢三個數量級以上。不過這也大概是業界不同的關係，遊戲界效能就是真金白銀的競爭優勢，早期大家都是比誰能從機器榨出比較多的效能來畫面輾壓對方。
  * ["Simple Code" Follow-up Part 1: A (Very) Simplified CPU Diagram](https://youtu.be/8VakkEFOiJc)
  * ["Simple Code" Follow-up Part 2: Analysis with Compiler Explorer and UICA](https://youtu.be/1tEqsQ55-8I)
* [Where Does Bad Code Come From?](https://youtu.be/7YpFGkG-u1w)
  * > [Twitter](https://twitter.com/aaefiikmnnnr/status/1458140125632688129)：SOLID 沒有被用實際的數據量測（有遵循跟沒遵循相比，使用人月的增減、產出的品質、新進人員閱讀上手所需要的時間），不像演算法 Big O 一翻兩瞪眼。變成不確定有沒有用的東西一直流傳（我自己覺得 Scrum 的爛帳也是）  
務實就是數據說話，Clean Code 像是宗教儀式
  * ["Where Does Bad Code Come From?" - Q&A](https://youtu.be/cOcaj_cRBvE)
    > [Twitter](https://twitter.com/aaefiikmnnnr/status/1458148932127629313)：
    > * 沒有人能預先設計出所有實作細節，如果能就等於你已經有程式了
    > * 決定實作細節是探索的過程，有 35 年經驗還是不會跟你說這不用試
    > * 預寫設計文件因為不完整無法執行量測，只會把探索鎖死在不知好壞的位置
    > * 文件記錄做過的事，而非訂死要做的事
* [The Only Unbreakable Law](https://youtu.be/5IUj1EZwpJY)
  * Conway's Law
  * 軟體架構會長得像公司人事組織架構，加上 Legacy Code 帶進來的過往人事架構
  * You ship your org chart to user
* ["Clean" Code, Horrible Performance](https://youtu.be/tD5NrevFtbU)
  * [Response to a Reporter Regarding "Clean Code, Horrible Performance"](https://www.computerenhance.com/p/response-to-a-reporter-regarding)
* [Performance Excuses Debunked](https://youtu.be/watch?v=x2EOOJg8FkA)
  * 以 Facebook 為例
  * 雖然 Facebook 持續 Rewrite 求效能，但是不是也是低效能的東西先讓他們出 Feature 活下來才有後面的求效能？
* [Twenty Minutes of Reasons to Use the RemedyBG Debugger](https://youtu.be/r9eQth4Q5jg)
* [Video Game Programming From Scratch With Casey Muratori](https://corecursive.com/062-game-programming/)
* [The Big OOPs: Anatomy of a Thirty-five-year Mistake](https://youtu.be/wo84LFzx5nI)
  * 編譯期架構不應該總是跟 Domain 形狀綁定
  * 直覺的解釋有可能阻礙更好的 Insight 浮現
  * [Game Entities in Thief: The Dark Project](https://youtu.be/5di7jmHKAQs)
  * [Citation](https://www.computerenhance.com/p/the-big-oops-anatomy-of-a-thirty)
* [Casey Muratori – The Root of The Root of All Evil – BSC 2026](https://youtu.be/hpj6r6CjJf8)
  * Root of all evil 帶的數字並不準確
* [Why Programmers adopt Bad Ideas](https://youtu.be/Z8B4BSi35CI)

## Rich Hickey
* Clojure 創造者
* [Simple Made Easy](https://youtu.be/SxdOUGdseq4?)
  * 簡單和容易有所不同，容易可能是熟悉複雜東西後的結果。而簡單是客觀的，通常會導致容易的
  * [simple is not small](https://jyn.dev/simple-is-not-the-same-as-small/)
    * Simple 與否跟程式大小無關
* [Open Source is Not About You](https://gist.github.com/richhickey/1563cddea1002958f96e7ba9519972d9)
  * 在 Open Source license 的指引下，使用者甚至也不保證有貢獻的權利

## Design Pattern：Bob Nystrom
* [Game Programming Patterns](https://gameprogrammingpatterns.com/)
* [Crafting Interpreters](https://craftinginterpreters.com/)
* [What Color is Your Function?](https://journal.stuffwithstuff.com/2015/02/01/what-color-is-your-function/)
* [Iteration Inside and Out](https://journal.stuffwithstuff.com/2013/01/13/iteration-inside-and-out/)

## Kent Beck
* [TDD, AI agents and coding with Kent Beck](https://youtu.be/aSXaxOdVtAQ)
  * XP 不一定需要 Pair Programming，但要持續改善
  * TDD 對 Kent 來說比較是心理方面安定要素
  * Agile Manifesto 他參與不多，比較想命名為 Collaborative Manifesto
* [How Kent Beck shapes the software engineering industry](https://youtu.be/ddHQQtjIOpw)
  * [HotDraw](https://dl.acm.org/doi/abs/10.1145/157710.157803) -> Design Pattern -> UML
  * Pattern 即 限制，來自 The Timeless Way of Building
  * Design Pattern 與 音樂記號，有音樂記號後音樂複雜度上升
* [How Kent Beck shapes the software engineering industry](https://youtu.be/ddHQQtjIOpw)
  * 失落的十年
  * 臉書不使用測試，使用 Swiss Cheese Model
  * 3X: Explore/Expand/Extract

## Martin Fowler
* [How AI will change software engineering](https://youtu.be/CQmI4XKTa0U)
  * AI 是組合語言到高階語言等級的改變，寫程式從 Deterministic 變成 Non-deterministic
  * Vibe coding，不看產出結果地用 AI，移除了循環中的學習
  * Refactor 應該小步到個別不值得做，Compose 起來有價值
  * 工程師的價值還是在理解人並實作，AI 不會取代這點

## Bryan Cantrill
* [The history of servers, the cloud, and what’s next](https://youtu.be/Kn_P9nG0zsA)
* [The peril of laziness lost](https://bcantrill.dtrace.org/2026/04/12/the-peril-of-laziness-lost/)

# 名人對談（戰）
* [Is TDD Dead? - DHH vs Kent Beck - TDD or not](https://martinfowler.com/articles/is-tdd-dead/)
* ["Clean" Code, Horrible Performance - Casey Muratori vs Uncle Bob - Is clean code bad](https://github.com/cmuratori/misc/blob/main/cleancodeqa.md)
* [Uncle Bob vs Casey](https://github.com/unclebob/cmuratori-discussion/tree/main)

# 語言
* [On rebooting: the unreasonable effectiveness of turning computers off and on again](https://keunwoo.com/notes/rebooting/)
  * 當程式進入 "不預期" 的錯誤狀態，程式設計師沒有準備相應的錯誤處理程序時，唯一合理的行為就是洗掉狀態重來
  * "不預期" 與 "Jazz" 的類比，Jazz 有指定要即興發揮的橋段  
    "Play whatever you want" from [Genesis Noir: Bringing Jazz Improvisation To Gaming](https://youtu.be/enccMn3LObU)  
    [[https://user-images.githubusercontent.com/1787738/180506016-1b147779-9143-4be6-8596-6bf61128c041.png|width=500px]]
  * 但是即興是不合理的行為（例如 Unity 吃到 Managed Exception 還會繼續跑）
  * 重啟有粒度之分，當 Function local state 爛掉重新呼叫即可、Global state 爛掉重啟程式就好、OS 狀態壞掉要重開機、傷到開機區就要重灌了，有這種粒度之分
  * 控制重啟粒度的系統 [Erlang supervisor](https://www.erlang.org/doc/man/supervisor.html)
  * 能自動重啟還是要蒐集鑑識資訊抓現在未知，以後該已知的錯
* [C Isn't A Programming Language Anymore](https://gankra.github.io/blah/c-isnt-a-language)
  * 作業系統都用 C 或是 C++ 當操作介面，使得它們定位在其他語言之上
* [Composition over Inheritance](https://youtu.be/wfMtDGfHWpA)
  * Composition > Inheritance 範例
* [A list of programming playgrounds](https://jvns.ca/blog/2023/04/17/a-list-of-programming-playgrounds/)
* [10 Most(ly dead) Influential Programming Languages](https://www.hillelwayne.com/post/influential-dead-languages/)

## Lisp
### Scheme
* [A Scheme Primer](https://spritely.institute/static/papers/scheme-primer.html)
* [Yet Another Scheme Tutorial](http://deathking.github.io/yast-cn/)
* [How to Design Programs](https://htdp.org/)
### 遊戲應用
* [Dan Liebgold - Racket on the Playstation 3? It's Not What you Think!](https://youtu.be/oSmqbnhHp1c)
* [Crash Bandicoot Co-Creator Andy Gavin: Extended Interview: G.O.O.L.](https://youtu.be/pSHj5UKSylk?t=5892)

## Haskell
* [Graham Hutton](https://www.youtube.com/@haskellhutt/playlists)
* Free Monad
  * [Monads for Free](https://skillsmatter.com/skillscasts/4430-monads-for-free#video)
* Effect System
  * [Polysemy is fun!](https://haskell-explained.gitlab.io/blog/posts/2019/07/28/polysemy-is-cool-part-1/)
* [Co-Creator of Haskell: Useless vs Useful Languages, Rust vs C, Functional Programming | Simon Jones](https://youtu.be/xcB_LF3cdqw)
  * Type System cut down 可接受的程式，弱的 cut down 太多，強化像是 Parametric Polymorphism 減少 Cut down
  * Type System 為了可維護性
  * Core Program / System F -> C--

## Objective-C
* [KKBOX iOS/Mac OS X 基礎開發教材](https://zonble.gitbooks.io/kkbox-ios-dev/content/)
* [WWDC Archive](https://gist.github.com/IsaacXen/874c59aec92a13f30728aecdabb9ea80)

## JavaScript
* [React.js: The Documentary](https://www.youtube.com/watch?v=8pDqJVdNa44)
* [react.gg](https://react.gg/visualized)
* [Jake Archibald on the web browser event loop, setTimeout, micro tasks, requestAnimationFrame, ...](https://www.youtube.com/watch?v=cCOL7MC4Pl0)

## Python
* [Python Tutor code visualizer](https://pythontutor.com/visualize.html)
* [What the f*ck Python!](https://colab.research.google.com/github/satwikkansal/wtfpython/blob/master/irrelevant/wtf.ipynb)
* [Using Python for Scripting](https://news.ycombinator.com/item?id=46189962)

## Kotlin
* [Kotlin DSL: A smart way to describe](https://engineering.linecorp.com/zh-hant/blog/kotlin-dsl-at-jcconf-2022)
* [Type-safe builders﻿](https://kotlinlang.org/docs/type-safe-builders.html)
* [The programming language after Kotlin – with the creator of Kotlin](https://youtu.be/ZggUn2mNqMU)

## C
* [How I program C](https://youtu.be/443UNeGrFoM)
* [comp.lang.c Frequently Asked Questions](https://c-faq.com/)
* [I've been writing ring buffers wrong all these years](https://www.snellman.net/blog/archive/2016-12-13-ring-buffers/)
  * Power of 2
  * Int overflow

## C#
* [Deep .NET: Writing async/await from scratch in C# with Stephen Toub and Scott Hanselman](https://youtu.be/R-z2Hv-7nxk)

## C++
* [EASTL -- Electronic Arts Standard Template Library](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2271.html)
* [ThinLTO: Scalable and Incremental Link-Time Optimization](https://youtu.be/p9nH2vZ2mNo)
  * Link Time Optimization
  * Profile Guided Optimization data 引導 inline

## LLVM
* [From Swift to Mojo and high-performance AI Engineering with Chris Lattner](https://youtu.be/Fxp3131i1yE)

## Erlang
* [Learn you some Erlang for great good](https://learnyousomeerlang.com/content)

## OCaml
* [Real World OCaml](https://dev.realworldocaml.org/toc.html)
* [Why I chose OCaml as my primary language](https://xvw.lol/en/articles/why-ocaml.html)

## Go
* [Lies we tell ourselves to keep using Golang](https://fasterthanli.me/articles/lies-we-tell-ourselves-to-keep-using-golang)

## Prolog
* [Prolog Basics Explained with Pokémon](https://unplannedobsolescence.com/blog/prolog-basics-pokemon/)

## UML
* [Evolution of software architecture with the co-creator of UML (Grady Booch)](https://www.youtube.com/watch?v=u7WaC429YcU)

## RPC
[Mythbusting Remote Procedure Calls](https://www.youtube.com/watch?v=so6fNXLFixg)

## Unicode
* [UTF-8, Explained Simply](https://youtu.be/vpSkBV5vydg)
  * Unicode 定義 Code point，UTF(Unicode Transformation Format) 定義 Binary format
  * U+200D Zero Width Joiner (ZWJ) 與 Emoji
  * 韓文字 Code point 可以用 Consonant 與 Vowel 推算
* [The Absolute Minimum Every Software Developer Must Know About Unicode in 2023](https://tonsky.me/blog/unicode/)
* [I Can Text You A Pile of Poo, But I Can’t Write My Name](https://modelviewculture.com/pieces/i-can-text-you-a-pile-of-poo-but-i-cant-write-my-name)
* [How AI Stole the ✨ Sparkles ✨ Emoji](https://www.youtube.com/watch?v=g-pG79LOtMw)
  * ✨ 是日文的 キラキラ
* [Smuggling arbitrary data through an emoji](https://paulbutler.org/2025/smuggling-arbitrary-data-through-an-emoji/)
* [It’s Not Wrong that "🤦🏼‍♂️".length == 7](https://hsivonen.fi/string-length/)

# Turing Machine
* [CS4510 L08B Church-Turing Thesis](https://youtu.be/D552RSlaLLw)

# Category Theory
* [Category Theory by Bartosz Milewski](https://www.youtube.com/watch?v=I8LbkfSSR58&list=PLbgaMIhjbmEnaH_LTkxLI7FMa2HsnawM_)
  * [Category Theory for Programmers](https://bartoszmilewski.com/2014/10/28/category-theory-for-programmers-the-preface/)
* [27 Unhelpful Facts About Category Theory](https://youtu.be/H0Ek86IH-3Y)
  * [A Sensible Introduction to Category Theory](https://youtu.be/yAi3XWCBkDo)
* [What is category theory?](https://www.youtube.com/watch?v=eXBwU9ieLL0)
* [The Mathematician's Weapon](https://www.youtube.com/watch?v=FQYOpD7tv30)
* [Pragmatic Category Theory](https://dev.to/chshersh/pragmatic-category-theory-part-1-semigroup-intro-1ign)
* [Category Theory Illustrated](https://abuseofnotation.github.io/category-theory-illustrated/)

# Optimization
* [Practical Optimizations - Jason Booth](https://www.youtube.com/watch?v=NAVbI1HIzCE)

# Fold
* [Folds and Infinite Lists](https://argumatronic.com/posts/2016-09-17-infinite-folds.html)

# Monad
* [I would complement it with](https://news.ycombinator.com/item?id=28941127)
* [Monad transformers down to earth by Gabriele Petronella](https://www.youtube.com/watch?v=jd5e71nFEZM)
  * 層套的 Monad 無法像 Functor Generically 拆開
  * 但是可以寫特製的 Monad Transformer 拆開內層，外層能繼續 Generically Compose
  * 推友回覆: https://twitter.com/viktor_lin/status/1548248515838877696

## Free Monad
* [如何理解 Free Monad？](https://www.zhihu.com/question/30642659)
* [Monad for Free](https://skillsmatter.com/skillscasts/4430-monads-for-free#video)
* [如何评价Freer Monads, More Extensible Effects？](https://www.zhihu.com/question/277815383/answer/396229187)
* [What are freer monads?](https://stackoverflow.com/questions/57758951/what-are-freer-monads)
* [Play with free monad](https://javran.github.io/posts/2014-03-03-play-with-free-monad.html)

# Effect
* [A Series of Unfortunate Effects](https://youtu.be/y5jZnMImbMY)

# 依賴
[Inversion of Control Containers and the Dependency Injection pattern](https://www.martinfowler.com/articles/injection.html)

# 測試
* [Automated testing for Call of Duty](https://www.youtube.com/watch?v=6OVFbLnIFR4)
  * Per-commit build 約 30 分，會平行建置，真的塞車會 skip
  * 自己用 Python 撰寫，Build script 是 Python 直接在目標機器執行
  * 問題做 ID 分 Bucket，有些問題 Auto-retry、有些重開測試機或是禁用，避免 Error 太多  
    什麼能 Auto-retry 很看情況
  * 控制使用者安裝軟體：[Puppet](https://puppet.com/)
  * 主機比 PC 穩定適合截圖或比較數據
* [Introducing BDD](https://dannorth.net/blog/introducing-bdd/)

# 技術
* [Choose Boring Technology](https://boringtechnology.club/)
  * 未知有分 **已知的未知** 跟 **未知的未知**，使用新技術容易在 **未知的未知** 上出意外
  * 將採用新技術當作消費創新代幣，限制你專案的代幣用量
  * 總成本 = 維護成本 - 加速的效益，一切還是求利大於弊
  * [Boring tech is mature, not old](https://rubenerd.com/boring-tech-is-mature-not-old/)
* [一窩蜂驅動開發](https://franknine.github.io/posts/hype-driven-development/)
  * 潮流未必可信
  * 投資報酬率，還是求 Z > B
  * 短時間低成本試毒
* [The compiler will optimize that away](https://blog.royalsloth.eu/posts/the-compiler-will-optimize-that-away/)
  * 現在流傳的語言設計在 Memory Latency 跟 CPU Latency 差不多的年代
  * 新的語言應該處理降低 Random Access 次數
  * 語言等級的 Array of Structure to Structure of Array 轉換 (JAI)
  * > [Twitter](https://twitter.com/aaefiikmnnnr/status/1451920480139575299)：處理器跟記憶體的速度落差越來越大，已經是以前的 400 倍差距。當初覺得 Random Access Object 造成 Cache miss 是可接受的妥協，現在是無比的浪費。後面也拋出由語言做 AoS 變 SoA 的可能
* [Legacy • Chad Fowler](https://youtu.be/YruzQgWdv48)

# 計算機結構
* [Why do CPUs have multiple cache levels?](https://fgiesen.wordpress.com/2016/08/07/why-do-cpus-have-multiple-cache-levels/)
* [Memory access is O(N^[1/3])](https://vitalik.eth.limo/general/2025/10/05/memory13.html)
* [Why We Need SIMD (The Real Reason)](https://parallelprogrammer.substack.com/p/why-we-need-simd-the-real-reason)
* [Memory Management, Explained Simply (Part 1)](https://youtu.be/3rez2rDYHHA)

# Functional
* [What is functional programming](https://github.com/enricopolanski/functional-programming)
* [John Carmack on Functional Programming in C++](http://www.sevangelatos.com/john-carmack-on/)
* [Write code that is easy to delete, not easy to extend.](https://programmingisterrible.com/post/139222674273/write-code-that-is-easy-to-delete-not-easy-to)
* [Higher Kinds in C# with language-ext](https://paullouth.com/higher-kinds-in-csharp-with-language-ext-part-8-monads-continued/)
* [What Functional Programmers Get Wrong About Systems](https://www.iankduncan.com/engineering/2026-02-09-what-functional-programmers-get-wrong-about-systems/)

# OAuth
* [OAuth from First Principles](https://stack-auth.com/blog/oauth-from-first-principles)

# Handle over Pointer
* [Handles are the better pointers](https://floooh.github.io/2018/06/17/handles-vs-pointers.html)

# Async
* [async/await is just the do-notation of the Promise monad](https://web.archive.org/web/20210803021408/https://gist.github.com/MaiaVictor/bc0c02b6d1fbc7e3dbae838fb1376c80)

# Package Management
* [Package Managers are Evil](https://www.gingerbill.org/article/2025/09/08/package-managers-are-evil/)

# Backend API
* [Problem Details (RFC 9457): Doing API Errors Well](https://swagger.io/blog/problem-details-rfc9457-doing-api-errors-well)
* [Problem Details (RFC 9457): Getting Hands-On with API Error Handling](https://swagger.io/blog/problem-details-rfc9457-api-error-handling/)
* [REST is the new SOAP](https://www.freecodecamp.org/news/rest-is-the-new-soap-97ff6c09896d/)
  * [REST is the new SOAP: let’s talk about the Original REST](https://medium.com/free-code-camp/follow-up-to-rest-is-the-new-soap-the-origins-of-rest-21c59d243438)

# 演算法
* [Big O myths busted! (Time complexity is complicated)](https://www.youtube.com/watch?v=7VHG6Y2QmtM)
  * Time complexity != time
    * Slope
    * Constant
  * O of line count or file size are different
* https://web.archive.org/web/20210924101740/https://twitter.com/BruceDawson0xB/status/1120381406700429312
  * > O(n^2) is the sweet spot of badly scaling algorithms: fast enough to make it into production, but slow enough to make things fall down once it gets there
    * [How I cut GTA Online loading times by 70%](https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/)
      * JSON parser 時間複雜度隨著遊戲營運，物品增加開始非線性成長

# 紀錄片
* [React.js: The Documentary](https://youtu.be/8pDqJVdNa44)
  * https://twitter.com/aaefiikmnnnr/status/1644345389204795398  
    React 的訪談紀錄片，算是蠻完整記錄一個新的 Library 如何在公司體系存活下來、由少量的先行者說服公司投資人力、在 Library 之外完善 Documentation 以求 Buy-in、撐過公司使用既有技術的人的阻力、開源（不太順利）、最後到慢慢改變與外界互動方式建立起社群的過程。
* [Kubernetes: The Documentary](https://youtu.be/BE77h7dmoQU) [Part 2](https://youtu.be/318elIq37PE)
  * 最接近使用者的 Orchestration 介面最有價值
  * 成立 Cloud Native 基金會避免原來條款寫要給 Google Re-license 權利造成 Contributor 遲疑

# Visual Programming
* [We need visual programming. No, not like that.](https://blog.sbensu.com/posts/demand-for-visual-programming/)
* [Where Should Visual Programming Go?](https://tonsky.me/blog/diagrams/)

# 下雲
* [AWS to Bare Metal Two Years Later: Answering Your Toughest Questions About](https://oneuptime.com/blog/post/2025-10-29-aws-to-bare-metal-two-years-later/view)
## 下美國雲
* [How I Moved My Digital Stack to Europe](https://monokai.com/articles/how-i-moved-my-digital-stack-to-europe/)

## Database
* [Databases Should Do More | Tyler Cloutier](https://youtu.be/NVronLNGl-U)
  * Process ID 不一定要侷限在一台機器上，可以 Globally addressable (Plan 9)
  * Stored procedure
  * [Transaction Isolation](https://medium.com/@abhi18632/transaction-isolation-updated-eef62fb2c5bf)
  * [Two-phase Commit](https://zh.wikipedia.org/zh-tw/%E4%BA%8C%E9%98%B6%E6%AE%B5%E6%8F%90%E4%BA%A4)
  * [Little's law](https://en.wikipedia.org/wiki/Little%27s_law)

# 歷史
* [The Art of Code - Dylan Beattie](https://www.youtube.com/watch?v=6avJHaC3C2U)
  * [From ACK to ZOI](https://www.youtube.com/playlist?list=PLw0jj21rhfkMizvCNeY3YOHZwGSEPeMZy)
* [The Plan 9 operating system](https://en.wikipedia.org/wiki/Plan_9_from_Bell_Labs)
* [Ask HN: Abandoned/dead projects you think died before their time and why?](https://news.ycombinator.com/item?id=45553132)

# 工程
* [Programming as Theory Building](https://gist.github.com/onlurking/fc5c81d18cfce9ff81bc968a7f342fb1)
  * [Programming as Theory Building by Peter Naur](https://futureofcoding.org/episodes/061.html)
  * 程式周遭的知識為 Theory
  * Theory 難以言傳或是用文件交辦，損失當初生產的團隊就損失 Theory 使得程式難以維護、擴充
* [The West Forgot How to Make Things. Now It’s Forgetting How to Code](https://techtrenches.dev/p/the-west-forgot-how-to-make-things)
* [Developer Experience at Uber with Gautam Korlam](https://www.youtube.com/watch?v=BSrx9y7npyg)
  * Monorepo
    * 對 Main 頻繁 Merge 的解法：[Submit Queue](https://www.uber.com/en-TW/blog/bypassing-large-diffs-in-submitqueue/)（Gitlab [Merge trains](https://docs.gitlab.com/ci/pipelines/merge_trains/)）
  * 對內部使用者像外部用戶 Analytics，分析檔案編輯模式，檔案 bug 密度，開發者等待 Task 的時間長度等
  * Survey 內部工程師量化分數
  * Dev Pod，開發環境放入容器
    * 開發機 Setup 腳本難以維護
    * 容器內有 Code index cache/warmup
  * 開 Office hour 給其他開發者，On-call 輪值
  * 當自己 Vender for Company，把內部工具當 Product 維護
* [Scaling Uber with Thuan Pham (Uber’s first CTO)](https://youtu.be/3jjRNVfm3V4)
  * 有時高速成長下 Run-way 長度不足以建構完美的方案，像是 Uber
  * Junior 有動力、體力盡量學習，Serior 找能製造 Big Impact 的位置，之後是回饋周遭與社會
* [The Ingredients of a Productive Monorepo](https://blog.swgillespie.me/posts/monorepo-ingredients/)
  * O(repo) 的 Source Control (市面上所有的 Source Control) 都不適合管理 Monorepo，要是 O(change)
  * Target Determinator
  * 減少語言數量
  * [Merge Queue](https://github.blog/news-insights/product-news/github-merge-queue-is-generally-available/)
* [4x Code Performance with SIMD](https://youtu.be/Imj4ROIiMw0)
  * `-march`
  *  Array of Structure vs Structure of Array
* GTA 開發沒有 Code Review https://twitter.com/bmcnett/status/1904519591633584168
* [Nobody Gets Promoted for Simplicity](https://terriblesoftware.org/2026/03/03/nobody-gets-promoted-for-simplicity/)
## 做預防性措施能見度不高
* [Nobody ever gets credit for fixing problems that never happened](https://web.mit.edu/nelsonr/www/Repenning=Sterman_CMR_su01_.pdf)
* [Doing nothing at work](https://www.seangoedecke.com/doing-nothing-at-work/)
* [The primary purpose of code review is to find code that will be _hard to maintain_](https://mathstodon.xyz/@mjd/115096720350507897)
* [Parse, don’t validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/)
  * Parse 是將較低結構性的資料提到較高結構化的行為
  * Parse 完的結果不捨棄，放入 Type 資訊
* [The Unreasonable Effectiveness of Constructive Data Modeling - Alexis King | SSW 2026](https://youtu.be/0BXuYlNrUmE)
  * 2010 年代 Java 太過保守、C++ 太過 Unsound 可能是原因人們厭惡 Static Typing
  * 不要用限制（Dependent type）去定義資料結構，嘗試用搭建的方法去表達資料結構
  * 資料解釋（介面）跟實現要脫鉤
  * 用類別逼迫寫出 Total Function
  * 將責任移到最適合處理錯誤的地方
  * [Typestate pattern](https://cliffle.com/blog/rust-typestate/)
  * Dependent type 跟 code reuse 衝突，Type 會越來越細越來越多
  * [GADT](https://en.wikipedia.org/wiki/Generalized_algebraic_data_type) / [Structural type system](https://en.wikipedia.org/wiki/Structural_type_system)
* [How to write the perfect function](https://youtu.be/2OMRWPOSw9s)

# IDE
* [A History of IDEs at Google](https://laurent.le-brun.eu/blog/a-history-of-ides-at-google)

# 雜項
* [left-pad](https://azerkoculu.com/posts/left-pad)
  * left-pad 作者的回憶
* [A Brief, Incomplete, and Mostly Wrong History of Programming Languages](https://james-iry.blogspot.com/2009/05/brief-incomplete-and-mostly-wrong.html)
* [Programming Sucks](https://www.stilldrinking.org/programming-sucks)
  * [Programming Still Sucks.](https://www.stvn.sh/writing/programming-still-sucks-fqffhyp)
* [The third hard problem](https://mmapped.blog/posts/48-the-third-hard-problem)
  * Naming, Cache Invalidation 之後的 Tree mapping
  * 知識是網狀 (Web) 的，寫下來（寫成書）或表達出來是樹狀的
  * 序列化過程中犧牲了那些鏈結？
* [Crafting QR Codes](https://kylezhe.ng/writes/crafting-qr-codes)
* [UNIX 痛恨者手册](https://book.bsdcn.org/hater)
## API
* [Jokes and Humour in the public Android API](https://voxelmanip.se/2025/06/14/jokes-and-humour-in-the-public-android-api/)
* [CNLabelContactRelationYoungerCousinMothersSiblingsDaughterOrFathersSistersDaughter](https://developer.apple.com/documentation/contacts/cnlabelcontactrelationyoungercousinmotherssiblingsdaughterorfatherssistersdaughter)
