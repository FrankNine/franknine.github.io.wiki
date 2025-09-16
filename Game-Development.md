# 演講錄影、投影片
* [GDC Vault](https://gdcvault.com/)
* [CEDEC 講演資料](https://cedil.cesa.or.jp/)


# 電子報
* [Yucchiy's Note](https://blog.yucchiy.com/)
  * Unity 技術週報


# 課程
* [GAMES-Webinar](https://space.bilibili.com/512313464/channel/series)
  * [计算机图形学与混合现实在线平台](https://games-cn.org/)

# Blog
* [Ask a Game Dev](https://askagamedev.tumblr.com/)


# 遊戲設計
## YouTube 頻道
### 通用設計
* [Game Maker's Toolkit](https://www.youtube.com/c/MarkBrownGMT)
* [Mental Checkpoint](https://www.youtube.com/c/MentalCheckpoint)
* [Extra Credits](https://www.youtube.com/extracredits)
### 格鬥遊戲設計
* [Core-A Gaming](https://www.youtube.com/c/CoreAGaming/)
* [完全理解Frame/幀數概念](https://www.youtube.com/watch?v=UnCXPu9mRyU)
  * [完全不理解Frame? 遊戲嘛玩就對了!! 懂Frame的價值是?](https://www.youtube.com/watch?v=z_7EpvVZsnA)
  * [格擋小知識 知道之後...就更能體會別人多強了](https://www.youtube.com/watch?v=F_6LmJZGlgY)
## 機制探討
* [Scroll Back: The Theory and Practice of Cameras in Side-Scrollers](https://docs.google.com/document/d/1iNSQIyNpVGHeak6isbP6AHdHD50gs8MNXF1GCf08efg/pub)
  * 2D Scroll 攝影機統整
  * GDC 演講：https://www.youtube.com/watch?v=pdvCO97jOQk
  * IGDSHARE 翻譯：https://igdshare.org/content/gdc2015-2d-scrolling-itay-keren
  * https://www.gamedeveloper.com/design/scroll-back-the-theory-and-practice-of-cameras-in-side-scrollers
* Assist
  * 2D Platformer 動作容錯
    * [Celeste 動作容錯系統](https://twitter.com/MaddyThorson/status/1238338574220546049)
      * Medium 版本：[Celeste & Forgiveness](https://maddythorson.medium.com/celeste-forgiveness-31e4a40399f1)
      * Source Code：https://github.com/NoelFB/Celeste/tree/master/Source/Player
    * [Rusted Moss 動作容錯系統](https://twitter.com/RustedMoss/status/1643637361828397056)
    * [The Misunderstood Genius of Super Mario Bros.](https://www.youtube.com/watch?v=flaEOp5cago)
  * 3D
    * [God of War Ragnarök Dodge](https://twitter.com/Strong_Badam/status/1646977395130523650)
* Shadow
  * https://twitter.com/walaber/status/1687876174125699072  
    Tony Hawk's Pro Skater 1 + 2 在玩家起跳的瞬間會關掉正常光源的影子，改打一個比較方便判斷落點的影子。
  * [Infinity Nikki: Mysterious Shadow Drop](https://simonschreibt.de/gat/infinity-nikki-shadow/)
* 視覺效果
  * [Game Feel Demo](https://deepnight.net/games/game-feel)
## 關卡設計
* [The Hows and Whys of Level Design](http://www.hourences.com/product/the-hows-and-whys-of-level-design-2/)
* [The Level Design Book](https://book.leveldesignbook.com/)


# 自動化測試
* [Automated Testing Roundtables](https://autotestingroundtable.com/)
* [Game Automated Testing Resource Hub](https://trello.com/b/nGE5yqZk/game-automated-testing-resource-hub)
* [Automated Testing and Profiling for Call of Duty](https://youtu.be/8d0wzyiikXM)
  * Python 撰寫的 Compass CI Server 監測 Build 健康度
  * 機器也是執行 Python Script
  * 另一場合演講：[Jan van Valburg - Automated testing for Call of Duty](https://youtu.be/6OVFbLnIFR4)  
* [Automated Testing of Gameplay Features in 'Sea of Thieves'](https://youtu.be/X673tOi8pU8)
  * 以 Unreal Actor 為單位的測試
* [Horizon Zero Dawn: A QA Open World Case Study](https://youtu.be/2VDlX3Dqm0w)
* ['Final Fantasy VII' Remake: Automating Quality Assurance and the Tools for the Future](https://youtu.be/L2bJ4E_4zN8)
* [クオリティエンジニアってどんな仕事？―ゲームの開発もQAも横断して自動化するプロジェクト専任エンジニア誕生の軌跡―](https://techblog.sega.jp/entry/sega_qe_work_202408)
  * [「龍が如く」も「スーパーモンキーボール」も自動化！](https://speakerdeck.com/segadevtech/long-garu-ku-mo-supamonkiboru-mozi-dong-hua-kuoriteienziniaringutimuniyorumarutigemuenzindui-ying-dejin-hua-sita-long-garu-kusutazio-notesutozi-dong-hua-huan-jing-nituite)
    * Unreal、Unity 和自製引擎的自動化測試
* [AIがテスト工数約53%削減。モバイルゲームに適したUnityプラグイン「Playable!Mobile」](https://gamemakers.jp/article/2024_08_22_77114/)
  * LLM 操作遊戲
* [Dodging Bullets: Lightweight Automated Testing in Rollerdrome](https://youtu.be/e9dsX_VEz28)
  * [Automated Testing Rollerdrome](https://trello.com/c/29lC43Wj/136-dodging-bullets-lightweight-automated-testing-in-rollerdrome-andrew-fray-develop-2023)
* [兼任でもコンバートから通しプレイまで自動化。Jenkinsを中心に構築した『Xenoblade3（ゼノブレイド3）』の自動化の取り組み](https://gamemakers.jp/article/2023_02_08_27985/)
  * Log 視覺化，Elasticsearch
  * Python MsgPack RPC 操作遊戲本體
* [リアルタイムリモートデバッグ環境によるゲーム開発イテレーションの高速化](https://www.slideshare.net/dena_tech/real-time-remote-debugging)
  * gRPC 控制安裝在手機上的 Build
  * Unity gRPC Build Patch: https://github.com/grpc/grpc/issues/22485#issuecomment-933666885
* [PlatinumGames Official Blog - Creating an Automated Bug Checker](https://www.platinumgames.com/official-blog/article/6968)


# 音效
* ['Unpacking': The Fun Behind the Foley](https://youtu.be/mA4nZQA2wrs)
  * [REAPER](https://www.reaper.fm/) 音效切分、Wwise 匯入
  * Google Sheet 標記、Unity 匯入 CSV、Editor 驗證
  * 家族事業
* [FMOD Celeste](https://www.fmod.com/docs/2.02/studio/appendix-a-celeste.html)
  * Celeste FMOD 專案檔可供下載
  * [Celeste FMOD Commentary](https://www.twitch.tv/videos/248998904)
* [The Witcher 3 REDkit & Wwise: A Setup Guide](https://www.audiokinetic.com/en/blog/the-witcher-3-redkit-tutorial/)
* [認識音檔](https://zonble.github.io/understanding_audio_files/)
* [《Carto》的音效和聲音工程](https://soymilkmusic.medium.com/carto-sfx-160c2c0b5a74)


# 美術
* ​[​美術名人堂](https://www.migemadesign.com/famousmen)
* [Overwatch Character Creation Pipeline](https://www.youtube.com/watch?v=FRZtVXpAokc)
* [胡灵运游戏动画](https://space.bilibili.com/391714050)
* [3D Game Shaders For Beginners](https://lettier.github.io/3d-game-shaders-for-beginners/index.html)
* [アークシステムワークスアカデミー](https://www.youtube.com/@Arc_Academy_0920)
## UI
* Re:Dive 制作事例 ～UIを高速かつ高品質に作るためのプロトタイプ開発のススメ！
  * https://tech.cygames.co.jp/archives/3141/
  * https://jp.gamesindustry.biz/article/1808/18082801/


# Pipeline
* [The Legends of Runeterra CI/CD Pipeline](https://technology.riotgames.com/news/legends-runeterra-cicd-pipeline)
  * [Artifactory](https://jfrog.com/artifactory/) LFS
* Dunia
  * [The Asset Build System of 'Far Cry 5'](https://www.gdcvault.com/play/1025264/The-Asset-Build-System-of)
    * Tool Engine decoupling
      * Engine as a Service: Engine + Build Tool(Backend) Expose API ，和 Tool(Frontend) 間 Process RPC
      * Engine 只用 Build Tool 產生的 Binary Format
    * Asset Build System
      * Dependency: Graph of Build Action，會決定 Build 的速度
        * Parallelization
        * Incrementality
  * [Fast Iteration for Far Cry 4 - Optimizing Key Parts of the Dunia Pipeline](https://www.youtube.com/watch?v=AhmlFG1u1wE)
    * Compilation Time: [FASTBuild](https://www.fastbuild.org/docs/home.html)
    * RTPAL : Manifest Syncing File System
* Decima
  * [Scaling Tools for Millions of Assets for 'Horizon Forbidden West'](https://gdcvault.com/play/1029305/Scaling-Tools-for-Millions-of)
    * Asset Database
      * Query `.CoreText` Metadata 的樹狀結構
      * 自製 Database 取代 SQLite 儲存 Serialize 成 Binary 的樹狀結構
    * Content Loading
      * Global Store: 高速全公司共用的 In-memory key-value store
      * Asset Partial Deterministic Build
    * 協同
      * Global Store Server 更新 Asset Database
      * Asset Streaming by Asset Database Index
    * [NTFS USN Journal](https://en.wikipedia.org/wiki/USN_Journal)
  * [UIPainter: Tile-Based Rendering in One Draw Call](https://youtu.be/U_MnhTuT_l8)
  * [Making Tools for Big Games](https://www.guerrilla-games.com/read/making-tools-for-big-games)
* Overwatch
  * [The Data Building Pipeline of 'Overwatch'](https://gdcvault.com/play/1024019/The-Data-Building-Pipeline-of)
    * Deterministic Build
    * > Today our average "get new build" is around 2.5 minutes, and our "full/everything build" is minimum 20m.
      https://twitter.com/DaytimeCoder/status/1185270427410583553
* Bungie
  * [Virtual Sync: Terabytes on Demand](https://gdcvault.com/play/1028081/Virtual-Sync-Terabytes-on)
    * [ProjFS](https://learn.microsoft.com/zh-tw/windows/win32/projfs/projected-file-system)
* DeNA
  * [大規模ゲーム開発における build 高速化と安定化](https://www.slideshare.net/dena_tech/build-87960933)
    * git 歷史推導 AssetBundle Rebuild 範圍
  * [Unity 2018-2019を見据えたDeNAのUnity開発のこれから](https://www.slideshare.net/dena_tech/unity-20182019denaunity-dena-techcon-2019)
    * https://youtu.be/gCFmNZiOv9A
  * [Deep-Dive into Scriptable Build Pipeline](https://youtu.be/iCrgOOFobng)
  * [PCにあるアセットを 実機からホットリロードする](https://speakerdeck.com/dena_tech/pcniaruasetutowo-shi-ji-karahotutorirodosuru)
    * Aladin / Abdool
  * [モバイルゲームを支えるリソース管理基盤のつくりかた](https://speakerdeck.com/dena_tech/techcon2021-10)


# Marketing
* [The Golden Rule of Game Promotion: No One Cares About Your Game](https://www.youtube.com/watch?v=-341jEXj-iI)
* [如何讓日本一線媒體報導你的遊戲？](https://medium.com/@sigono/%E5%A6%82%E4%BD%95%E8%AE%93%E6%97%A5%E6%9C%AC%E4%B8%80%E7%B7%9A%E5%AA%92%E9%AB%94%E5%A0%B1%E5%B0%8E%E4%BD%A0%E7%9A%84%E9%81%8A%E6%88%B2-b01f213d3954)
## Steam Wishlist
* [Indie Dev Marketing - Part 5 - How to get 10k Wishlists](https://twitter.com/sgs__games/status/1826703630969319602)
* https://twitter.com/davidwehle/status/1836085621741555771


# 行業入門
* [Make and release lots of small games before making a big one](https://tylerglaiel.substack.com/p/make-and-release-lots-of-small-games)
## Unity
* [Brackeys](https://www.youtube.com/brackeys)
* [Learn with Pathways](https://learn.unity.com/learn/pathways)


# Burnout
* [Occupational Burnout in Games: Causes, Impact, and Solutions](https://youtu.be/xvAS6Req0q8)
* [Occupational Burnout in Games 2024: Causes, Impact, and Solutions](https://gdcvault.com/play/1034252/Occupational-Burnout-in-Games-2024)


# 引擎
* [CUSTOM GAME ENGINES: A Small Study](https://gist.github.com/raysan5/909dc6cf33ed40223eb0dfe625c0de74)
* [From Assassin's Creed to Rainbow Six Siege: Anvil brings iconic games to life for 20 years](https://youtu.be/klKqvrKYKTs)
* [Showcasing new Northlight technology in Alan Wake 2](https://www.remedygames.com/article/how-northlight-makes-alan-wake-2-shine)
* [Tyler Glaiel - Open Source libraries I use in my game engine and really like a lot](https://twitter.com/TylerGlaiel/status/1642625030940131328)
* [flibit_unreal_unity](https://gist.github.com/flibitijibibo/035087d8736441786b10e8c3879d50dd)
* Casey Muratori: [Game Development Post-Unity](https://www.computerenhance.com/p/game-development-post-unity)
* Mike Acton: [Port a Unity Game to Your Own Engine](https://www.altdevarts.com/p/port-a-unity-game-to-your-own-engine)
* [On Evaluating Godot](https://caseyyano.com/on-evaluating-godot-b35ea86e8cf4)
* [Making Video Games in 2025 (without an engine)](https://noelberry.ca/posts/making_games_in_2025/)
* [Porting Terraria and Celeste to WebAssembly](https://velzie.rip/blog/celeste-wasm)
## Timestep
* [Fix Your Timestep!](https://gafferongames.com/post/fix_your_timestep/)
* [How to make your game run at 60fps](https://medium.com/@tglaiel/how-to-make-your-game-run-at-60fps-24c61210fe75)
* [DeltaTime is a frame behind](https://theorangeduck.com/page/delta-time-frame-behind)
* [Fixing Time.deltaTime in Unity 2020.2 for smoother gameplay: What did it take?](https://unity.com/blog/engine-platform/fixing-time-deltatime-in-unity-2020-2-for-smoother-gameplay)
* [The Elusive Frame Timing](https://medium.com/@alen.ladavac/the-elusive-frame-timing-168f899aec92)
  * [Myths and Misconceptions of Frame Pacing](https://www.youtube.com/watch?v=_zpS1p0_L_o)
  * [Advanced Graphics Techniques Tutorial: The Elusive Frame Timing: A Case Study for Smoothness Over Speed](https://gdcvault.com/play/1025031/Advanced-Graphics-Techniques-Tutorial-The)
* [Smash Ultimate Input Lag Analysis (Button2Pixel)](https://www.youtube.com/watch?v=FWqSODoookc)
### Unity 50Hz Fixed Update vs 60Hz Camera Update
* [The Unity Engine's 50Hz Physics Problem Strikes Again!](https://youtu.be/drDdNPogb9s)
* [Timesteps and Achieving Smooth Motion in Unity](https://kinematicsoup.com/news/2016/8/9/rrypp5tkubynjwxhxjzd42s3o034o8)
* [Rigidbody.interpolation](https://docs.unity3d.com/ScriptReference/Rigidbody-interpolation.html)
## Allocator
* [Memory Allocation Strategies](https://www.gingerbill.org/series/memory-allocation-strategies/)
* [glibc malloc原理简析](https://www.openeuler.org/zh/blog/wangshuo/Glibc%20Malloc%20Principle/Glibc_Malloc_Principle.html)
### Arena
* [Untangling Lifetimes: The Arena Allocator](https://www.rfleury.com/p/untangling-lifetimes-the-arena-allocator)
* [Enter The Arena (Talk)](https://www.rfleury.com/p/enter-the-arena-talk)
* [Memory Arenas, Explained Simply](https://youtu.be/hI9aN8ZG4vg)
* [John Lakos “Local ('Arena') Memory Allocators](https://youtu.be/nZNd5FjSquk)
## Data-Oriented
* [Building An Object System: Features, Tradeoffs, and Pitfalls](https://gdcvault.com/play/1022628/Building-An-Object-System-Features)
## ECS
* Sebastian Aaltonen https://twitter.com/sebaaltonen/status/1917457192027918356
* [Entity Component System FAQ](https://github.com/SanderMertens/ecs-faq)
## Unreal
* [Unreal Engine powers Marvel Rivals to create a new multiverse of Marvel Heroes](https://www.unrealengine.com/en-US/developer-interviews/unreal-engine-powers-marvel-rivals-to-create-a-new-multiverse-of-marvel-heroes)
* [On ABZÛ we ripped out multiplayer and lots of other cruft from AActor and UPrimitiveComponent](https://news.ycombinator.com/item?id=43618250)
## Source Available
* https://twitter.com/id_aa_carmack/status/1895507887658578403
## Console
* https://twitter.com/ID_AA_Carmack/status/1833942151165596122


# 語言
## Rust
* [Leaving Rust gamedev after 3 years](https://loglog.games/blog/leaving-rust-gamedev/)
  * https://news.ycombinator.com/item?id=40172033
## Lisp
* [Lisp based scripting in Unity 3D](https://docs.google.com/document/u/0/d/13kocjneV_tprPBXm6q63QQnCqmofRMBCJ8qjzHmxvgk/pub)
* [Making Crash Bandicoot – GOOL – part 9](https://all-things-andy-gavin.com/2011/03/12/making-crash-bandicoot-gool-part-9/)
  * [Crash Bandicoot Co-Creator Andy Gavin: Extended Interview | Ars Technica](https://youtu.be/pSHj5UKSylk?t=5892)
  * [Postmortem: Naughty Dog's Jak and Daxter: the Precursor Legacy](https://www.gamedeveloper.com/design/postmortem-naughty-dog-s-i-jak-and-daxter-the-precursor-legacy-i-)
  * [OpenGOAL](https://opengoal.dev/docs/reference/language_basics)
* [State-Based Scripting in Uncharted 2: Among Thieves](https://www.slideshare.net/slideshow/statebased-scripting-in-uncharted-2-among-thieves/7093984)
* [dc-disassemble.py](https://gist.github.com/aerosoul94/3a2da3cdbef11f4031f19b2a6feaeb5c)
* [Unsynced: The Last of Us Melee System](https://youtu.be/Ox2H3kUQByo?t=2126)
## Lua
* [What do I think about Lua after shipping a project with 60,000 lines of code?](https://blog.luden.io/what-do-i-think-about-lua-after-shipping-a-project-with-60-000-lines-of-code-bf72a1328733)


# Roundtable
* [【珍贵录音】上海游戏圈老板们密谋如何教大伟哥做人](https://www.bilibili.com/video/BV1sP4y1F7xa)
  * 新人在競技類遊戲初期勝率很影響留存，用 AI 堆上去也要他贏
    * 新人在社交遊戲裡沒有社交關係，只有贏跟退
  * 留存後期要靠社交固定，勝負都是社交話題，而勝率不再那麼主要
    * 在遊戲裡建立比現實生活更配對的戰友
  * 米哈遊：內容遊戲，不停更新內容如同美劇　https://www.bilibili.com/video/BV1sP4y1F7xa?t=2440
    * 玩法上相對保守
    * 美術、技術生產力
    * 工業化以至規模化有紅利出來
  * 中國以人力規模，走歐美日不想走的平台
  * 遊戲做成年輕人的麻將
  * 做玩法 vs 做內容 vs 做服務
  * 是真的做贏還是只是熟悉中國市場與用戶的紅利？
  * 騰訊也怕在手機上被傳統廠降維打擊
  * [手打·米哈游员工手册](https://www.bilibili.com/read/readlist/rl572345)
  * [特写 | 米哈游十二年：少年创造奇迹](https://mp.weixin.qq.com/s/pVbDYotB3hijKMQV3NIrDg)


# War story
* [Bioshock Infinite 麵包小孩](https://twitter.com/direGoldfish/status/1490719398138630149)
* [Kingdom Come: Deliverance II NPC 撿拾行為](https://twitter.com/BlueX_ow/status/1890444455028600836)
  * [玩家實驗《天國降臨：救贖2》NPC身份地位有行為差別，貴族不屑便宜貨，乞丐什麼都撿](https://www.4gamers.com.tw/news/detail/70232/-kingdom-come-deliverance-2-showing-npcs-scavenging-and-a-dev-explaining)


# Architecture
* [Alexey Merzlikin - Architecture Behind Our Most Popular Unity Games](https://www.youtube.com/watch?v=-TlQAm8IZp4)
  * 類似 Rayark 的 Generator Pattern
  * [gamedev.center](https://gamedev.center/)


# Wave Function Collapse
* [How Townscaper Works: A Story Four Games in the Making | AI and Games](https://youtu.be/_1fvJ5sHh6A)
  * 文字版：[How Townscaper Works: A Story Four Games in the Making](https://www.gamedeveloper.com/blogs/how-townscaper-works-a-story-four-games-in-the-making)
* [Oskar Stalberg - Wave Function Collapse in Bad North](https://youtu.be/0bcZb-SsnrA)


# UGC
## Dreams
* [This Game Did Everything. What Happened?](https://www.youtube.com/watch?v=AVaj_3134zU)
  * https://twitter.com/mmalex/status/1856743115278655952
* [Dreams PS4 Logic Tutorials](https://www.youtube.com/playlist?list=PL5bX-HrO4u4kqzlin012HRUrgSsgYgDBC)
## Little Big Planet
* [LittleBigInterview | Alex Evans](https://youtu.be/zQTZDnR9AbQ)


# Netcode
* Overwatch
  * [Overwatch Gameplay Architecture and Netcode](https://youtu.be/W3aieHjyNvw)
  * [Networking Scripted Weapons and Abilities in 'Overwatch'](https://gdcvault.com/play/1024041/Networking-Scripted-Weapons-and-Abilities)
  * [《鬥陣特攻》研發更新 — 網路程式碼第一集](https://youtu.be/J662NvyA6aI)
* [LawBreakers Dev Diary #7 | Netcode & Replication](https://youtu.be/G1-uq-gVQUs)
* [Jon Shiring Public Tech Talk at Rackspace](https://youtu.be/ayF8e8q_aA8)


# AI
## HFSMBTH
* [AI Arborist: Proper Cultivation and Care for Your Behavior Trees](https://youtu.be/Qq_xX1JCreI&t=1164s)
* [Practical application of the HFSMBTH in Alan Wake 2](https://youtu.be/NEKXGMLMjQE)
* [Flexible Behavior Trees: In search of the mythical HFSMBTH for Collaborative Autonomy in Robotics](https://arxiv.org/abs/2203.05389)

# 雜項
* [The Secret Behind Valve’s Flickering Lights](https://www.alanzucconi.com/2021/06/15/valve-flickering-lights/)
  * Source 引擎一直使用相同的燈光閃爍 Code