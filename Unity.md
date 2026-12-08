# 電子報
* [Yucchiy's Note](https://blog.yucchiy.com/)
  * Unity 技術週報，週一出刊
  * 作者：[ゆっち〜 (Yuichiro MUKAI)](https://twitter.com/yucchiy_)


# Blog
* [aras-p](https://aras-p.info/tags/unity/)
  * 前 Unity 主程式，目前是 Blender contributor，依舊有很多 Unity 深層資料
* [Catlike Coding](https://catlikecoding.com/unity/tutorials/)
  * 詳盡的 Unity 教學，尤其是持續有更新的 Rendering Pipeline 底層教學
  * 中文翻譯：[[教程汇总+持续更新]Unity从入门到入坟——收藏这一篇就够了](https://zhuanlan.zhihu.com/p/151238164)
* [Ben Golus](https://bgolus.medium.com/)
  * Unity 論壇上的圖學之神
* [Sebastian Lague](https://www.youtube.com/@SebastianLague)
  * Coding Adventure 系列紀錄很多在 Unity 內實做高階繪圖的頻道
* [Sebastian Schöner](https://blog.s-schoener.com/blog/)
  * 前 Unity 工程師，有很多 IL2CPP 底層跟 C++ 的資料
* [Seba's Lab](https://www.sebaslab.com/)
  * Sebastiano Mandalà，開始 Unity Dependency Injection 的人，Zenject 是他的 IoC Container 的 Fork  
    現在轉投入自己的 Svelto.ECS 框架
* [Cyanilux](https://www.cyanilux.com/contents/)
  * 特效方面的部落客
* [Alan Zucconi](https://www.alanzucconi.com/category/unity/)
  * 多產的 Unity 教學作家
* [UWA4D](https://blog.uwa4d.com/)
  * UWA 最佳化服務公司的官網，有很多資料
* [錢康來](https://web.archive.org/web/20250406071504/http://qiankanglai.me/)
* [逝水追风](https://blog.csdn.net/ZhangDi2017)
  * 兩位涉獵廣泛的中國工程師
* [Game Torrahod](https://gametorrahod.com/tag/unity/) / [5argon](https://medium.com/@5argon)
  * 泰國的開發者，偏向音樂遊戲，會作曲，[Native Audio](https://exceed7.com/native-audio/) 的作者
* [Jason Booth](https://www.youtube.com/@slipster216)
  * [MicroSplat](https://assetstore.unity.com/packages/tools/terrain/microsplat-ultimate-bundle-180948)、[MicroVerse](https://assetstore.unity.com/packages/tools/terrain/microverse-core-collection-232976) 與 [Better Shader](https://assetstore.unity.com/packages/tools/visual-scripting/better-shaders-2021-standard-urp-hdrp-205770) 作者，Terrain 跟 Shader 專家

## Unity 員工離職感言
* [Random thoughts about Unity](https://aras-p.info/blog/2024/08/11/Random-thoughts-about-Unity/)
* [My Work at Unity](https://runevision.com/tech/unitywork/)
* [[2024 TGDF] 我在 Unity 的最後 Q&A (達哥)](https://youtu.be/zdd_znH1ka4)


# 入門教學
* [Brackeys](https://www.youtube.com/brackeys)
  * YouTube 最大教學頻道
* [git-amend](https://www.youtube.com/@git-amend)
  * 稍進階議題教學
* [Learn with Pathways](https://learn.unity.com/learn/pathways)
  * 官方網路課程


# 架構
# Architecture
* [Alexey Merzlikin - Architecture Behind Our Most Popular Unity Games](https://www.youtube.com/watch?v=-TlQAm8IZp4)
  * 類似 Rayark 的 Generator Pattern
  * 作者：[gamedev.center](https://gamedev.center/)
## Dependency Injection
* [Inversion of Control with Unity](https://www.sebaslab.com/ioc-container-unity-part-1/)
  * Sebastiano Mandalà 最初的 Dependency Injection 論文，與最早的 Unity IoC Container 實做
* [VContainer](https://vcontainer.hadashikick.jp/)
  * 由日本人開發的 IoC Container，目前慣用替代大又前景不明的 Zenject 系列
* [Unite 2016 - Unity Architecture in Pokémon Go](https://youtu.be/8hru629dkRY)
  * Pokémon Go 使用 Zenject 做 DI 的演講，算是有歷史意義
* [【Unity】シンプルなDIコンテナを自作してみた](https://qiita.com/ogix/items/0e6e98a058a608cf712c)
  * 自製 Container 教學

## DI 不使用 Container 注入 ScriptableObject 流派
* 不使用 Container Resolve 依賴，而是手動用 ScriptableObject 連接依賴
  * Unity 保證 Loading 時依賴會存在
  * 可以露出傳遞的 值 或是 事件 給設計師觸發或是修改
* [獨立遊戲開發者分享會191201 Part1 - 健全碼農工作坊「拆解耦合」](https://youtu.be/nTpYyQOeuXk)
  * [為何拆解耦合（decoupling）](https://github.com/lumpn/gamedev-workshop/blob/master/Decoupling/README-zh-TW.md)
* [Create modular game architecture in Unity with ScriptableObjects](https://unity.com/resources/create-modular-game-architecture-with-scriptable-objects-ebook)
  * 官方 ebook
* [Unite Austin 2017 - Game Architecture with Scriptable Objects](https://youtu.be/raQ3iHhE_Kk)
  * 早期代表性的演講
* [Overthrowing the MonoBehaviour Tyranny in a Glorious ScriptableObject Revolution](https://youtu.be/6vmRwLYWNRo)
* [Improve your Game Architecture with Scriptable Objects](https://youtu.be/bO8WOHCxPq8)
### 反 ScriptableObject 組裝
* [Could This Asset Be Code?](https://youtu.be/s1ZQnS_tOg0)


## ECS
* 實在沒在用也被改版搞到昏頭沒有多少涉獵的資料
* [Introduction to the Data-Oriented Technology Stack for advanced Unity developers](https://unity.com/resources/introduction-to-dots-ebook)
  * 新的官方 ebook
* [Unity 6 + ECS 1.3 で Boids シミュレーションを書き直してみた](https://tips.hecomi.com/entry/2025/01/30/235143)
  * 蠻新的教學，我有 Follow 過還蠻不錯的
* [ECSを使ってTextMesh Proの文字を大量に描画する](https://edom18.hateblo.jp/entry/2024/04/13/105655)


## DOTS
* [DOTS Samples](https://github.com/Unity-Technologies/EntityComponentSystemSamples)
  * [Misconceptions about DOTS and Entities](https://docs.google.com/document/d/18hFIQipNxTsKsWk9eRroRwkGgswWs6m40X8N4Kkjhy4)
  * [Performance checklist](https://docs.google.com/document/d/1QQZz6xzmWpe6NMdL3t2o7RXmya6UFyl_Xgo3KPfGxzQ)
* [Using DOTS to optimize GameObject gameplay: A case study from Survival Kids](https://youtu.be/ZkvK0mX-id4)
  * Manually call update function, Sort Update type
  * 在 Worker 上計算 Transform 量，Main thread Apply
  * Worker 上維護 KD-Tree

# C#
* [Custom == operator, should we keep it?](https://unity.com/blog/engine-platform/custom-operator-should-we-keep-it)
  * UnityEngine.Object == 有 Overload 會多檢查物件生命週期，造成比較時比預期中貴
  * ?? operator 無法 overload，會退回一般 C# null 檢查，是一個坑
* [Conditional compilation in Unity](https://docs.unity3d.com/Manual/platform-dependent-compilation.html)
  * [Unity scripting symbol reference](https://docs.unity3d.com/Manual/scripting-symbol-reference.html)
  * 條件編譯 Code 的資料，C# 原有 Conditional attribute 可使用
* [Understanding C# Struct All Things](https://learning.unity3d.jp/3305/)
  * [【Unite Tokyo 2019】Understanding C# Struct All Things](https://www.slideshare.net/slideshow/unite-tokyo-2019understanding-c-struct-all-things/176223456)
## Mono
* [Unity's Mono problem: Why your C# code runs slower than it should](https://marekfiser.com/blog/mono-vs-dot-net-in-unity/)
  * 最新的 Mono 跟 Unity Mono 效能有數倍差距
  * [HackerNews](https://news.ycombinator.com/item?id=46418711)


# IL2CPP
* [An introduction to IL2CPP internals](https://unity.com/blog/engine-platform/an-introduction-to-ilcpp-internals)
* [IL2CPP internals: Method calls](https://unity.com/blog/engine-platform/il2cpp-internals-method-calls)
  * 官方掀蓋頭介紹，平常人不用看
  * 不正常人想像我會去讀 IL2CPP 產出的 C++ Code 的人，這是不錯入門
* [Instantly Boost Unity Game Performance With IL2CPP_USE_SPARSEHASH](https://gamedev.center/instantly-boost-unity-game-performance-with-il2cpp_use_sparsehash/)
  * `IL2CPP_USE_SPARSEHASH` 改變 IL2CPP 行為
* [MethodImplOptions（インライン展開など）によるIL2CPPのふるまい](https://qiita.com/up-hash/items/c7d776bb028eb357a318)
* [IL2CPP, but better](https://blog.s-schoener.com/2025-04-07-cpp2better/)
  * 改善 IL2CPP 輸出後再編譯


# IL
* 不會讀 IL 收藏好玩的
* [ILの暗黒の魔術　第２章「Unity反撃！●された静的委譲！」](https://qiita.com/pCYSl5EDgo/items/4a5cc446553f4d99a7f3)
* [ILの暗黒の魔術　第３章「動的生成！そしてBurst挽歌へ」](https://qiita.com/pCYSl5EDgo/items/9af7f5f1efaf8cd4ccdc)


# Burst
* [Unity Burst - Interacting with managed code](https://blog.s-schoener.com/2024-10-28-burst-managed-code/)
* [Burstでポータブルかつ確実にSIMD化を行うにはどうすればいいのか](https://qiita.com/Trapezoid/items/461c058a0feadb7ccefe)
  * Intrinsics
    * [Burst Intrinsics Common class](https://docs.unity3d.com/Packages/com.unity.burst@1.8/manual/csharp-burst-intrinsics-common.html)
    * Arm Neon
      * [Supercharging Mobile Performance with Arm Neon and Unity Burst Compiler](https://youtu.be/8KCq9iRbwUE)
      * [Optimizing Collisions with Burst and Neon Intrinsics](https://assetstore.unity.com/packages/essentials/tutorial-projects/optimizing-collisions-with-burst-and-neon-intrinsics-196303)


# Multi-Thread
* [Simple Multithreading for Unity](https://richardmeredith.net/2017/07/simple-multithreading-for-unity/)


# Incremental Source Generator
* 編譯期程式生成
* [【Unity】【Rider】Unity向けのIncremental Source GeneratorをイチからつくってUnityで動かすまでの手順まとめ](https://light11.hatenadiary.com/entry/2025/06/16/195338)

# CySharp
## [UniTask](https://github.com/Cysharp/UniTask)
* 現在 Async 操作的預設工具
* 比起來 UniRx 跟 R3 太過複雜（Stream 是 Hot? Cold? 搞不清楚），所以就沒用也沒有蒐集資料了
* [Unity - CancellationTokenの生成・使い方完全ガイド](https://yotiky.hatenablog.com/entry/unity_cancellationtoke-guide#-CancellationToken-%E3%81%AE%E7%94%9F%E6%88%90%E5%8F%96%E5%BE%97%E6%89%8B%E6%AE%B5%E5%AE%8C%E5%85%A8%E3%83%AA%E3%82%B9%E3%83%88)
  * Async 出去 CancellationToken 很重要的 
* [Async FSM using UniTask](https://www.jussituomi.com/posts/async-fsm-unitask/)

## [UniRx](https://github.com/neuecc/UniRx) / R3
* 雖然沒用 UniRx (Hot/Cold 太複雜) 但是看到文章很可愛還是書籤了
* [街づくりゲームの住民管理システムを設計した話](https://qiita.com/john95206/items/968bfeefccb469a682f1)

## [MessagePipe](https://github.com/Cysharp/MessagePipe)
* CySharp 的 Message Bus
* [【Unity】MessagePipeを触ってみる1 ~概要・導入編~](https://qiita.com/toRisouP/items/4775f15a6612ab765892)

## [MasterMemory](https://github.com/Cysharp/MasterMemory)
* [MasterMemory v3 - Source Generator化したC#用の高速な読み込み専用インメモリデータベース](https://neue.cc/2024/12/20_mastermemory_v3.html)


# 熱更新
## 更新邏輯
### Lua
* [腾讯开源手游热更新方案，Unity3D 下的 Lua 编程](https://www.infoq.cn/news/2017/01/C-NET-Lua-Unity3D/)
* [用好Lua+Unity，让性能飞起来——Lua与C#交互篇](https://blog.uwa4d.com/archives/USparkle_Lua.html)
* [【Unity】Lua-CSharpを使ってアドベンチャーゲームの会話機能を作ってみた](https://qiita.com/amenone_games/items/7fd5ff97df22988cc955)
* [Lua性能优化—Lua内存优化](https://blog.uwa4d.com/archives/usparkle_luaperformance.html)
### InjectFix
* [InjectFix](https://github.com/Tencent/InjectFix)
### 其他
* [UnityAndroidIl2cppPatchDemo](https://github.com/noodle1983/UnityAndroidIl2cppPatchDemo)

## 更新資源
* [Unity手游开发札记——基于累积差异的Patch系统实现](https://zhuanlan.zhihu.com/p/38863442)
* [YooAsset](https://www.yooasset.com/)


# Networking
* [帧同步优化难点及解决方案](https://blog.uwa4d.com/archives/USparkle_frame-alignment.html)


# Unity Endpoint
* [Unity Services Web APIs](https://services.docs.unity.com/)
  * [Release API (1.0)](https://services.docs.unity.com/release/v1/)
    * 查詢 Unity Release


# 替代 C# 語言
* [Arcadia](https://arcadia-unity.github.io/)
  * Clojure
* [Lisp based scripting in Unity 3D](https://docs.google.com/document/d/13kocjneV_tprPBXm6q63QQnCqmofRMBCJ8qjzHmxvgk/pub)


# Unity Hub
## Deep Linking
* [UnityエディタやUnity Hubに対するディープリンク(Deeplinking)【Unity】](https://kan-kikuchi.hatenablog.com/entry/Unity_Hub_Deeplinking)
## 外部設定
* [services-config.json で使えるカラム情報のお話](https://zenn.dev/kazu0617/articles/be682e8c1a204c)


# Editor 工具
* [Unity エディター拡張入門](https://web.archive.org/web/20190224083502/http://anchan828.github.io/editor-manual/web/)
  * 蠻早蠻詳盡的書，雖然因為舊了被作者下架，但是還是很有參考價值
  * [Unity5.3で知識が止まっている人向けのUnity2017.2に合わせたエディター拡張アップデート](https://www.slideshare.net/slideshow/lt2017-79377287/79377287)
* [Going deep with IMGUI and Editor Customization](https://unity.com/blog/engine-platform/imgui-and-editor-customization)

## 特定功能
### 搜尋
* [Unity 引用查找](https://github.com/blueberryzzz/ReferenceFinder)
  * 穩定且超高速的 Reference 尋找工具
* [Unity Searchを拡張する(QueryEngine編)](https://qiita.com/Trapezoid/items/609a86ddf8c1b50426b7)
  * 使用 `UnityEditor.Search.QueryEngine`
### 其他
* [Toolbar Overlays in Unity](https://web.archive.org/web/20220818111528/https://www.carbidefunction.co.uk/post/toolbar-overlays-in-unity)
* [Unity ParticleSystem Preview 粒子系统预览工具](https://github.com/akof1314/UnityParticleSystemPreview)
* [Unityのエディタ拡張で使える「Tree View」が超絶便利なので実装方法を紹介したい！](https://qiita.com/yuyu0127/items/f6e1299e1fcb443d9d8b)
* [How can I modify Project Settings via scripting?](https://support.unity.com/hc/en-us/articles/115000177803-How-can-I-modify-Project-Settings-via-scripting)
* [Editor拡張を使ってAnimationCurveをプリセット化する](https://qiita.com/haw2fregel/items/765fa7046111f3b76c09)


# UI
* [Unity Won't Fix Their UI - So I Will.](https://youtu.be/cA_wyf6kjHs)
* [Unity UGUI —— 鼠标穿透UI问题（Unity官方的解决方法）](https://www.cnblogs.com/fly-100/p/4570366.html)
* [Unity uGUI アドバンスド・リファレンス](https://github.com/heppoko/Unity_uGUI_Advance_Reference)
* [UnityのuGUIのレイアウト調整機能について解説してみる（RectTransform入門）](https://tsubakit1.hateblo.jp/entry/2014/12/19/033946)
* [Unity项目中UI同学需知的程序相关要点](https://www.jianshu.com/p/5a11073e2b77)
* [Unity UI Best Practices](https://discussions.unity.com/t/unity-ui-best-practices/573484)
* [【Unity】TextMeshProのアウトラインを理解する](https://myudon.hatenablog.com/entry/2022/04/24/201020)
* [【Unity】FontEngineで軽量テキスト描画](https://zenn.dev/ruccho/articles/f6413a1a71e2b4)


# Input System
* [【Unity】Input Systemでキー割り当ての重複を調べる](https://nekojara.city/unity-input-system-binding-overlap)
* [【Unity】Input Systemを旧Inputのように扱う方法と注意点](https://nekojara.city/unity-input-system-legacy-like)
* [【Unity】Input SystemのInteractionの仕組みと使い方](https://nekojara.city/unity-input-system-interaction)
* [【Unity】Input Systemでローカルマルチを実装する](https://nekojara.city/unity-input-system-local-multiplayer)
* [【Unity】Input Systemからマウスカーソルを操作する](https://nekojara.city/unity-input-system-virtual-mouse)
* [【Unity】Input SystemのAxis／Vector系Compositeのモードによる挙動の違い](https://nekojara.city/unity-input-system-axis-vector-composite)
* [【Unity】Input Systemでキーコンフィグを実装する](https://nekojara.city/unity-input-system-rebinding)
* [【Unity】Input Systemのボタンがデジタル入力か否かを調べる](https://nekojara.city/unity-input-system-control-format)


# Character Controller
## 2D
* [Platformer Game Kit](https://kybernetik.com.au/platformer)
* [Platformer Toolkit](https://gmtk.itch.io/platformer-toolkit)
* [How to Create a 2D Character Controller in Unity](https://hackernoon.com/how-to-create-a-2d-character-controller-in-unity-part-1)

## 3D
* [Kinematic Character Controller](https://assetstore.unity.com/packages/tools/physics/kinematic-character-controller-99131)
  * [Character Controller package](https://docs.unity3d.com/Packages/com.unity.charactercontroller@1.0/manual/index.html)
    * ECS 版本
* [【問題】3D人物控制, 各位的心得是?!](https://forum.gamer.com.tw/C.php?bsn=60602&snA=2141&tnum=6)
* [How to make the Best Player Controller in Unity](https://youtu.be/z3dequX5g_E)


# Animation
* [Unityではしごの昇り降りを実装する](https://qiita.com/mo-cover/items/17dbd5f301d145fc6614)


# Playable
* [Extending Timeline: A practical guide](https://unity.com/blog/engine-platform/extending-timeline-practical-guide)
* [Animation C Jobs](https://web.archive.org/web/20190208201047/https://blogs.unity3d.com/2018/08/27/animation-c-jobs/)


# Localization
* [如何精简Unity中使用的字体文件](https://blog.uwa4d.com/archives/Sparkle_Font.html)
* [Unity開発の新常識!? Localizationパッケージでアプリ内テキストを管理する](https://light11.hatenadiary.com/entry/2022/04/26/193017)


# Plugin 開發
## Android
* [Android Studio を利用して C++ のスタティックライブラリ（.a）をUnity（C#）向けに作成する](https://zenn.dev/meson_tech_blog/articles/make-library-for-unity-for-android)
* [Unity Android平台下插件/SDK开发通用流程](https://blog.csdn.net/zhangdi2017/article/details/65629589)
* [Unity Androidのネイティブプラグイン（C++）でOpenGLのテクスチャデータをNativeArrayにコピーする](https://edom18.hateblo.jp/entry/2021/11/06/200037)

## iOS
* [Swift だけで Unity の iOS の Native Plugin を作る](https://qiita.com/fuziki/items/955c2b35514bcfc37969)
* [【Unity】iOSネイティブプラグイン開発を完全に理解する - サンプルコードをSwiftだけで完結出来るように置き換える](https://qiita.com/mao_/items/07466e169d08cbeff221)

## PC
* [DesktopSamples](https://github.com/Unity-Technologies/DesktopSamples)
* [How to Write Native Plugins for Unity](https://www.alanzucconi.com/2015/10/11/how-to-write-native-plugins-for-unity/)

## Rust
* [Unityで使うマルチプラットフォーム対応のPluginをRustで作る](https://zenn.dev/izm/articles/f900ba5671d722)
* [Unityで使うマルチプラットフォーム対応PluginをRustで作るMacOSとiOS編](https://zenn.dev/izm/articles/5ea081e916156b)


# Serialization
## 原理
* [Asset、Object 與序列化](https://www.chunfuchao.com/posts/assets-resources-and-assetbundles/)
* [Unity文件、文件引用、Meta详解](https://blog.uwa4d.com/archives/USparkle_inf_UnityEngine.html)
* [Unity插件开发基础 - 浅谈序列化系统](https://github.com/jintiao/SerializationTest/blob/master/README.md)
* [Unite Europe 2017 - How Unity's Serialization system works](https://youtu.be/N-HJvfVuKRw)

## 非 Unity 的 Serialization
### [MessagePack](https://github.com/MessagePack-CSharp/MessagePack-CSharp)
* [MacのUnityでMessagePack-CSharpのAOT Code Generationが動かない場合の対処](https://qiita.com/nekomimi-daimao/items/cd1e59c71b78bf5afda8)
### FlexBuffers
* [FlexBuffers for Unity3D](https://mzaks.medium.com/flexbuffers-for-unity3d-4d1ab5c53fbe)

# UnityEngine.Object
* [Unity Object Fundamentals | U/Day Tokyo 2025](https://youtu.be/wtp0zHe-Opc)

# AssetDatabase
* [Changes to Assetdatabase APIs](https://discussions.unity.com/t/changes-to-assetdatabase-apis-when-called-during-import/1689358)
* [AssetDatabase.Refresh() refresher - Unite Copenhagen](https://youtu.be/S2P9n5U9xVw)

# AssetBundle
* [AssetBundle fundamentals](https://learn.unity.com/tutorial/assets-resources-and-assetbundles#5c7f8528edbc2a002053b5a8)
* [Unity3D asset bundle 格式简析](https://blog.codingnow.com/2014/08/unity3d_asset_bundle.html)
* [你应该知道的AssetBundle管理机制](https://blog.uwa4d.com/archives/ABTheory.html)
* [Unity Asset Bundles tips and pitfalls](https://unity.com/blog/engine-platform/unity-asset-bundles-tips-pitfalls)
* [How can I check which Assets are included in an Asset bundle?](https://support.unity.com/hc/en-us/articles/115000355246-How-can-I-check-which-Assets-are-included-in-an-Asset-bundle)
* [Learn to save memory usage by improving the way you use AssetBundles](https://unity.com/blog/engine-platform/learn-to-save-memory-usage-by-improving-the-way-you-use-assetbundles)
* [【Unity】AssetBundleのManifestファイルに書かれている内容について](https://tsubakit1.hateblo.jp/entry/2016/07/20/235900#ClassID%E3%81%8C114%E3%81%A7InstanceID%E3%81%8C0%E3%81%98%E3%82%83%E3%81%AA%E3%81%84%E5%A5%B4%E3%81%AF%E8%A6%81%E6%B3%A8%E6%84%8F)
* [Unity道場スペシャル 2017京都】いまのAssetbundle、次のassetbundle](https://www.slideshare.net/slideshow/unity-2017assetbundleassetbundle/82436978)
* [勉強会レポ : Unity AssetBundle 完全に理解した](https://raspberly.hateblo.jp/entry/AssetBundleComplete)

## AssetBundle 不穩定
* [The assetbundle build is different each time if I remove the Library folder](https://discussions.unity.com/t/the-assetbundle-build-is-different-each-time-if-i-remove-the-library-folder/676798)

## AssetBundle 打包工具
* [AssetGraph](https://docs.unity3d.com/Packages/com.unity.assetgraph@1.6/manual/index.html)

## AssetBundle 瀏覽工具
* [Perfare/AssetStudio](https://github.com/Perfare/AssetStudio)
  * [RazTools/Studio](https://github.com/RazTools/Studio) [Studio](https://gitlab.com/RazTools/Studio)
    * [Escartem/AnimeStudio](https://github.com/Escartem/AnimeStudio)
    * [Modder4869/StudioDev](https://github.com/Modder4869/StudioDev)
    * [aelurum/AssetStudio](https://github.com/aelurum/AssetStudio)
      * [FrankNine/AssetStudio](https://github.com/FrankNine/AssetStudio/tree/main)
        * 6.2 Shader 格式 patch
* [AssetBundles-Browser](https://github.com/Unity-Technologies/AssetBundles-Browser)


# Addressable
* [Unity Addressable 獨立資源包](https://arclee0117.wordpress.com/2020/09/10/unity-addressable-%E7%8D%A8%E7%AB%8B%E8%B3%87%E6%BA%90%E5%8C%85)
* [SmartAddresser](https://github.com/CyberAgentGameEntertainment/SmartAddresser)
  * CyberAgent 的自動 Addressable 切分工具


# WebExtract / Binary2Text
* Unity 打出資源的最底層
* [UnityDataTool](https://github.com/Unity-Technologies/UnityDataTools)
* [[2018 TGDF] 刘伟贤 ─【Unity 議程】AssetBundle 細節解析](https://youtu.be/mMjcDjM8Fm8)
  * 網路上唯一一場 WebExtract / Binary2Text 官方介紹


# 破解
* [BepInEx](https://docs.bepinex.dev/index.html)
  * 注入點使用 [UnityDoorstop](https://github.com/NeighTools/UnityDoorstop)
* [Unity Game Hacking Guide](https://github.com/imadr/Unity-game-hacking)
* [A practical tutorial to hack (and protect) Unity games](https://www.alanzucconi.com/2015/09/02/a-practical-tutorial-to-hack-and-protect-unity-games/)

## 拆 AssetBundle
* [AssetRipper](https://github.com/AssetRipper/AssetRipper)
* [AssetStudio](https://github.com/FrankNine/AssetStudio)
### TypeTree
* 更新 AssetStudio 等資源破解工具需要用的
* [TypeTreeDumper](https://github.com/DaZombieKiller/TypeTreeDumper)
* [TypeTreeDumps](https://github.com/AssetRipper/TypeTreeDumps)


# 內嵌 Unity 到原生 App
* [flutter-unity-view-widget](https://github.com/juicycleff/flutter-unity-view-widget)
* [FlutterUnityWidgetを使ってUaaL(Flutter)を試す](https://qiita.com/K0uhe1D/items/611771ea0dae1de9d5fd)

## Android
* [Unity and Android — Connecting the dots](https://medium.com/android-news/unity-and-android-connecting-the-dots-6368b31e86c5)
* [AndroidアプリにUnity as a Libraryを導入する](https://qiita.com/hayato-c18/items/ee04bb320161e3c09d1d)
* [UnityでPicture in Pictureを実装する方法(Android編)](https://shibuya24.info/entry/unity-pip-android)


# HTTP/2
* [【Unity】YetAnotherHttpHandlerを用いてHTTP/2を扱えるHttpClientを作成する](https://www.hanachiru-blog.com/entry/2024/10/03/120000)
* [HttpClient と YetAnotherHttpHandler で AssetBundle のダウンロードを HTTP/2 化してみる](https://zenn.dev/happy_elements/articles/eb64dd0a472a38)
* [Unity(YetAnotherHttpHandler)とMagicOnionで自己署名証明書を使ったHTTPS&HTTP/2通信](https://zenn.dev/toutou/articles/2611fe24bd1939)
* [Re: C#(Unity)でHTTP/3通信してみる その参 ～Unityから使ってみる～](https://qiita.com/takehara-ryo/items/00017c8e223171446a63)


# gRPC
* [UnityとC#で簡単にgRPCする in 2023](https://zenn.dev/turing_motors/articles/7f5cc78c5d5b55)
* [YetAnotherHttpHandlerを利用してUnityでgRPC通信を行う](https://qiita.com/mattak/items/0c5e6065459f251b87c5)


# Client - Server
## Firebase
* [サーバーサイドなんもわからんアナタに向けたハンズオン　Unity × gRPC × Go × Firebase × Docker 〜第一章、環境構築〜](https://qiita.com/4_mio_11/items/08e972ae361c55b317f0)

## [MagicOnion](https://github.com/Cysharp/MagicOnion)
* Client 跟 Server 都寫 C# 共用 Project 的開發結構
* [C#によるクライアント/サーバーの開発言語統一がもたらす高効率な開発体制](https://speakerdeck.com/cygames/sabanokai-fa-yan-yu-tong-gamotarasugao-xiao-lu-nakai-fa-ti-zhi-purikone-gurandomasutazukai-fa-shi-li)
* [MagicOnion + NATS + LogicLooperでC#大統一！やってみた](https://qiita.com/Euglenach/items/bbafa918f114f51e4104)
* [MagicOnion + MessagePack + YetAnotherHttpHandler でリアルタイム通信を行う](https://zenn.dev/toutou/articles/7918da3d1a9e1d)

## Apps Script
* [Google Spreadsheet を簡易 Webサーバーとして動かして、手軽にWebHookを受け取る方法](https://qiita.com/kunichiko/items/7f64c7c80b44b15371a3)


# 版本控制
* [Unity 和 git](https://www.chunfuchao.com/posts/unity-git/)


# Texture
* [PVRTC vs ASTC texture compression on an iOS device](https://medium.com/@5argon/pvrtc-vs-astc-texture-compression-on-an-ios-device-38278a2345d)
  * 基本上都用 ASTC 了，只是這個實驗很詳盡想留著
* [Compressed GPU texture formats – a review and compute shader decoders](https://themaister.net/blog/2020/08/12/compressed-gpu-texture-formats-a-review-and-compute-shader-decoders-part-1/)

# Plugin
* [Overdrive Toolset](https://www.overdrivetoolset.com/)


# Rendering
## URP
* [Universal Render Pipeline (URP) Guide](https://vehiclephysics.notion.site/universal-render-pipeline-urp-guide)
## 自訂 RP
* [IllusionRP：Unity URP高质量渲染开发实践](https://zhuanlan.zhihu.com/p/1978425877839761874)
## NativeRenderingPlugin
* Renderer C++ 介面
* [Native plug-in API for graphics and rendering](https://docs.unity3d.com/Manual/low-level-native-plugin-rendering-extensions.html)
* [Native code (C++) rendering plugin example for Unity](https://github.com/Unity-Technologies/NativeRenderingPlugin)
* [DX12 Bindless Plugin for Unity3D](https://github.com/Meetem/DX12BindlessUnity)
* [在Unity中使用NativePlugin接入移动端Vulkan光追RayQuery](https://zhuanlan.zhihu.com/p/25578376917)
  * [Unity Ray Tracing Plugin](https://github.com/afuzzyllama/UnityRayTracingPlugin)

## Shader
* [HLSL shader examples in the Built-in Render Pipeline](https://docs.unity3d.com/Manual/built-in-shader-examples.html)
  * 官方 Shader 範例
* [HLSL data types in Unity](https://docs.unity3d.com/Manual/SL-DataTypesAndPrecision.html)
* [Shader input](https://docs.unity3d.com/Manual/writing-shader-shader-input.html)
* [Creating Assets with Photogrammetry using a rotating surface](https://docs.unity3d.com/2019.3/Documentation/uploads/ExpertGuides/Creating_Assets_with_Photogrammetry_using_a_rotating_surface.pdf)
* [Custom Shader FX Nodes - No Boilerplate](https://youtu.be/uFYLIdYXntk)
  * Unity 6.5 Shader Reflection API
  * `UNITY_EXPORT_REFLECTION`

# SRP
## Batching
* [SRP Batcher: Speed up your rendering](https://unity.com/blog/engine-platform/srp-batcher-speed-up-your-rendering)
* [Renderer Shader User Value](https://docs.unity3d.com/6000.5/Documentation/Manual/renderer-shader-user-value.html)
## Render Graph
* [Unity6からRenderGraphを使いこなそう ー 基本機能編](https://blog.sge-coretech.com/entry/2024/06/04/171757)
* [サイバーエージェントSGEコア技術本部、Unity 6.3のRenderGraph新機能・変更点をブログにて紹介](https://gamemakers.jp/article/2026_01_30_129836/)
  * [RenderGraph](https://blog.sge-coretech.com/archive/category/RenderGraph)
* [Unity 6 Render Graph入門～Render Graphの仕組みと簡単なポストプロセス実装～](https://github.com/CyberAgentGameEntertainment/RenderGraphTutorial)
* [Custom Renderer Features](https://www.cyanilux.com/tutorials/custom-renderer-features/?tab=Unity6)
* [Render Graph 移行への実践的ガイド](https://youtu.be/kMD4-TMn5jw?t=1140)
### UnsafePass
* [UnsafePassでうまくシャドウが扱えない問題](https://zenn.dev/minaduki/articles/202df983444eb0)

## 效果
* 實在太多了
### Better Shaders
* [Better Shaders](https://medium.com/@jasonbooth_86226/better-shaders-7c7b79ca66ec)
### 系列教學
* [Outline Post Process in Unity Shader Graph (URP)](https://danielilett.com/2023-03-21-tut7-1-fullscreen-outlines/)
* [Halftone Effect in URP Shader Graph](https://danielilett.com/2022-07-28-tut6-1-halftone/)
* [【Unity Shader编程】浅墨 毛星云](https://blog.csdn.net/poem_qianmo/category_9264739.html)
* [王烁](https://web.archive.org/web/20240625020649/http://geekfaner.com/unity/)
* [知乎 Unity Graphics](https://zhuanlan.zhihu.com/UnityGraphics)
* [UnityのShader(ShaderLab/HLSL)入門その1 : Shaderの書き方](https://qiita.com/Yumuru/items/77a642004d015b83e0ce)
* [The Unity Shader Bible](https://jettelly.com/store/the-unity-shaders-bible)
### Screen Space Reflections
* [Screen Space Local Reflection](https://discussions.unity.com/t/screen-space-local-reflection/517596)
* [Screen Space Reflections in Unity 5](https://www.kode80.com/blog/2015/03/11/screen-space-reflections-in-unity-5/index.html)
### Postprocessing
* [Adventures in postprocessing with Unity](https://interplayoflight.wordpress.com/2015/07/03/adventures-in-postprocessing-with-unity/)
* [【Unity】FullScreen ShaderGraphで画面転換表現用Materialを作る](https://zenn.dev/simsimworld/articles/f014b9c0bd16c2)
* [【Unity ガンマ補正】フェードアニメーションの色の歪みについて考えてみる](https://zenn.dev/r_ngtm/articles/gamma-fade-animation)
### Photoshop 模擬
* [Photoshop Blend Modes Without Backbuffer Copy](https://www.elopezr.com/photoshop-blend-modes-in-unity/)
### 水面
* [Dynamic flowing foam in Unity](https://medium.com/@jmprocco/dynamic-flowing-foam-in-unity-11811775043e)
### 頭髮
* [runevision/HairShader](https://github.com/runevision/HairShader)
### 傳送門
* [Stencil Portal in Unity — VFX Breakdown](https://shahriyarshahrabi.medium.com/stencil-portal-in-unity-vfx-breakdown-3dd76b60ad07)
### Outline
* [The easiest way to render an outline in Unity](https://ameye.dev/notes/easiest-outline-in-unity/)
* [2D Sprite Outlines in Unity](https://nielson.dev/2016/04/2d-sprite-outlines-in-unity)
* [Sprite Outline Sample](https://github.com/keijiro/SpriteOutlineSample)
* [【Unity】モデルインポート時にアウトライン用の法線を生成する](https://qiita.com/rittora/items/b3da1795958c7da0b627)
* [Outline Shader](https://roystan.net/articles/outline-shader/)
### Compute
* [Unity の DX11 向け機能のサンプルを読んでみた](https://tips.hecomi.com/entry/2016/06/06/003119)
* [【Unity2022】スプラインをCompute Shaderから扱う方法](https://nekojara.city/unity-splines-compute-shader)
* [Compute Shaders in Unity: Processing transforms with GPU](https://www.artstation.com/blogs/degged/KOre/compute-shaders-in-unity-processing-transforms-with-gpu)
* [【Unity】実践！Compute Shaderを最適化してみよう](https://zenn.dev/ruccho/articles/f9a58ae9a48704)
### 陰影
* [Unity移动端动态阴影总结](https://blog.uwa4d.com/archives/sparkle_shadow.html)
* [Unityでステンシルシャドウボリューム](https://daiki-eguchi.hatenablog.com/entry/2023/10/31/191145)
* [Unity上でスポットライトとシャドウマップを自作してみた](https://qiita.com/bino_rdl/items/2cee6e2bbfe77618d113)
* [_CameraDepthTexture迷思：为什么要用再渲染一边shadowcaster来实现](https://answer.uwa4d.com/question/5fa4f888dc477370c2c1f07f)
* [Blob-based Analytical Ambient Occlusion on Primitives](https://twitter-thread.com/t/1975506073319567393)
* [Distant Shadows URP](https://twitter.com/EtherionDesigns/status/2128941911524151366)
#### Planar Shadow
* [[Shader sharing] the most simple shadow shader (Planar projection shadowing)](https://discussions.unity.com/t/shader-sharing-the-most-simple-shadow-shader-planar-projection-shadowing/577060)

### 深度重建
* [Unity Shader-深度相关知识总结与效果实现（LinearDepth，Reverse Z，世界坐标重建，软粒子，高度雾，运动模糊，扫描线效果）](https://blog.csdn.net/puppet_master/article/details/77489948)
* [Unity のシェーダ内でスクリーンの色と深度を取得するときの注意点](https://blog.oimo.io/2022/07/19/unity-ss/)
### 車
* [【Unity Shader编程】之十六 基于MatCap实现适于移动平台的“次时代”车漆Shader](https://blog.csdn.net/poem_qianmo/article/details/55803629)
### 粒子
* [Unity Particle System でメッシュの頂点番号順にパーティクルを発生させる方法](https://qiita.com/nukotyan2020/items/7885eaa7029251a09000)
### 天氣
* [Unity5 PBR如何实现天气系统的雪景效果](https://news.16p.com/862772.html)
### 角色
* [Mask的艺术 – 近似PBR的Dota2角色渲染](https://zhuanlan.zhihu.com/p/27254617)
* [[Unity]崩壊スターレイルのキャラクターレンダリング再現](https://qiita.com/metaaa/items/c8968257e40dcfb7d0d8)
* [【令和最新版】原神MMDをUnityで動かす話 ~URP対応を添えて~](https://zenn.dev/matsuataru/articles/c9605392a12b77)
* [Advanced tips for character art production in Unity](https://unity.com/blog/games/advanced-tips-for-character-art-production-in-unity)
  * Sakura Rabbit
* [【Unity URP】キャラクタートゥーンシェーダの表現手法をまとめる その２(明暗境界線の彩度上げ)](https://zenn.dev/inpro/articles/6e380445a3f98f)
* [学園アイドルマスターの眉毛のShaderをUnityで再現してみた](https://gam0022.net/blog/2024/05/29/gakumasu-mayuge-shader/)
### PBR
* [如何在Unity中造一个PBR Shader轮子](https://zhuanlan.zhihu.com/p/68025039)
* [【Unity】URPでPBRライティングをする基本的なシェーダの書き方まとめ](https://light11.hatenadiary.com/entry/2022/04/25/190849)
### Path Tracer
* [Coding Adventure: Ray Tracing](https://youtu.be/Qz0KTGYJtUk)
* [Unity Toy Path Tracer](https://theinstructionlimit.com/unity-toy-path-tracer)
### RenderQueue
* [【Unity】MaterialのRenderQueueが2000に戻る罠](https://zenn.dev/r_ngtm/articles/unity-material-renderqueue-2000)
### Instancing
* [【Unityにおける大量描画のテクニック】ライフゲームタワーを使ったパフォーマンス比較](https://technote.qualiarts.jp/article/56/)
* [【Unity】オブジェクト大量描画のスタート地点に立とう](https://zenn.dev/nigiri/articles/a94a92a3f50a2f)
* [そろそろShaderをやるパート91 -URP編- GPU Instancingで大量に草を生やす](https://zenn.dev/kento_o/articles/4b9166e1ed5fba)
* [在 Unity URP 打造跨平台的 GPU 程序式草地系統](https://medium.com/@pioneering_catawba_cheetah_996/%E5%9C%A8-unity-urp-%E6%89%93%E9%80%A0%E8%B7%A8%E5%B9%B3%E5%8F%B0%E7%9A%84-gpu-%E7%A8%8B%E5%BA%8F%E5%BC%8F%E8%8D%89%E5%9C%B0%E7%B3%BB%E7%B5%B1-da9a4abae8dd)
### Grab
* [【Unity】オブジェクトスペースでモザイクをかける](https://qiita.com/yuri_tsukimi/items/fd43005a5c27c4628f44)
### 破壞
* [2D Destructable Terrain in Unity using QuadTrees](https://medium.com/@hesmeron/2d-destructible-terrain-in-unity-using-quadtrees-09e99a161b96)
* [Voronoi destruction effect](https://github.com/OskarSigvardsson/unity-delaunay)
### 切割
* [A Cool Method for Slicing Meshes in Unity](https://80.lv/articles/a-cool-method-for-slicing-meshes-in-unity)
* [画面を切断するポストプロセスのシェーダコード](https://qiita.com/ScreenPocket/items/60c52ed97d659028541f)
### 流體模擬
* [Making fire feel alive: Real-time fluid simulation in Ignitement](https://unity.com/cn/blog/real-time-fluid-simulation-fire-vfx-ignitement-breakdown)
### UV
* [Local UVs for Sprites in Sprite Sheet/Atlas](https://www.cyanilux.com/tutorials/sprite-local-uv/)
### SDF
* [UnityにおけるSDFを使った円の描画とアンチエイリアス](https://qiita.com/sune2/items/834b17f68f495c570c9f)
### Ray Marching
* [Coding Adventure: Clouds](https://youtu.be/4QOcCGI6xOU)
* [Unity でボリュームレンダリングをしてみる - vol.6 ボリュームの内部](https://tips.hecomi.com/entry/2023/08/27/185303)
* [Ray Marching Metaball in Unity3D](https://web.archive.org/web/20191113012106/https://medium.com/@avseoul/ray-marching-metaball-in-unity3d-fc6f83766c5d)
### Blending
* [what is the formula for blending two transparent textures in a shader?](https://discussions.unity.com/t/what-is-the-formula-for-blending-two-transparent-textures-in-a-shader/496864/2)
### 掃描
* [Recreating Death Stranding Odradek Terrain Scanner in Unity](https://80.lv/articles/recreating-death-stranding-odradek-terrain-scanner-in-unity)
* [Grid Shader in Unity LWRP](https://youtu.be/JgmIM7qhGh8)
### 球面場景
* [Sphere Scene in Unity URP](https://medium.com/@jcaballol94/sphere-scene-in-unity-urp-627a71a5fa4e)
### Voxelize
* [【Unity】GPUで3Dモデルをリアルタイムにボクセル化する](https://qiita.com/seyakara/items/b635939f6c6106a15d40)
### Cluster Renderer
* [【渲染流程】Cluster_Unity实现详解三GpuDriven](https://zhuanlan.zhihu.com/p/72747058)
### Decal
* Screen Space vs DBuffer (需要 Normal Pass)
* [Decal Renderer Feature](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@12.0/manual/renderer-feature-decal.html)
* [UnityURP-Unlit ScreenSpaceDecal Shader](https://github.com/ColinLeung-NiloCat/UnityURPUnlitScreenSpaceDecalShader)
* [【URP】屏幕空间贴花（ScreenSpaceDecal）学习笔记](https://zhuanlan.zhihu.com/p/361927374)
* [關於Unity Project Decal的做法分析](https://makedreamvsogre.blogspot.com/2019/07/unity-project-decal.html)
### Lightmap
* [GPU Lightmapper: A Technical Deep Dive](https://unity.com/blog/technology/gpu-lightmapper-a-technical-deep-dive)
  * 已經被 Unity 放生，留作紀錄
  * [RadeonRays](https://gpuopen.com/radeon-rays/)
    * [RadeonRaysContext](https://docs.unity3d.com/6000.5/Documentation/ScriptReference/LightTransport.RadeonRaysContext.html)
### Isometric
* [Isometric 2D environments with Tilemap](https://unity.com/blog/engine-platform/isometric-2d-environments-with-tilemap)
### Pixel Perfect
* [2D Pixel Perfect: How to set up your Unity project for retro 8-bit games](https://unity.com/blog/games/2d-pixel-perfect-how-to-set-up-your-unity-project-for-retro-8-bits-games)
### Mesh Generation
* [Procedurally generated meshes in Unity without garbage](https://nothkedev.blogspot.com/2018/08/procedurally-generated-meshes-in-unity.html)
### 深度遮擋
* [Unity Shader-遮挡处理（X-Ray，遮挡描边，遮挡半透，遮挡溶解）](https://blog.csdn.net/puppet_master/article/details/73478905)
### 案例
* [网易技术美术总监：深度解析次世代手游的贴图与着色技巧](https://zhuanlan.zhihu.com/p/149053944)
* [分享《生死狙击2》的大场景草渲染](https://zhuanlan.zhihu.com/p/368621046)
* [分享《生死狙击2》的抖动半透明技术](https://zhuanlan.zhihu.com/p/363793724)
### BlendShape
* [BlendShapeBuilder](https://twitter.com/unity_japan/status/953244274589450241)
### 冰凍
* [[Unity]3Dモデルを凍らせる表現](https://qiita.com/flankids/items/5af1ddbe5ac3e83803fe)
### Deferred Rendering
* [【Unity】URPでDeferred Renderingの概要を学んでサクッと使う](https://light11.hatenadiary.com/entry/2021/09/13/195925)
### 沙
* [A Journey Into Journey’s Sand Shader](https://www.alanzucconi.com/2019/10/08/journey-sand-shader-6/)
* [关于原神沙漠痕迹效果的完全解析](https://zhuanlan.zhihu.com/p/569687521)

## Bgolus 的 Unity 教室
* [Switching between regular alpha and alpha fade in shader pragma](https://discussions.unity.com/t/switching-between-regular-alpha-and-alpha-fade-in-shader-pragma/760622/2)
* [Some more advanced shader questions](https://discussions.unity.com/t/some-more-advanced-shader-questions/866506/2)
* [Questions on how to get and work with the depth/z-position of a fragment](https://discussions.unity.com/t/questions-on-how-to-get-and-work-with-the-depth-z-position-of-a-fragment/665811/2)
* [Light distance in shader](https://discussions.unity.com/t/light-distance-in-shader/685998/2)
* [Is Linear lighting more CPU intensive than Gamma lighting on mobile?](https://discussions.unity.com/t/is-linear-lighting-more-cpu-intensive-than-gamma-lighting-on-mobile/737131/2)
* [Outline effect](https://discussions.unity.com/t/help-to-find-an-asset-solution/760550/3)
  * https://twitter.com/bgolus/status/1482863883626823683
* [Correct use of UNITY_BRANCH](https://discussions.unity.com/t/correct-use-of-unity_branch/667931/3)
* [How expensive is Smooth step in Shaders for Mobile?](https://discussions.unity.com/t/how-expensive-is-smooth-step-in-shaders-for-mobile/680914/7)
* [Standard Shader (modified to be double sided) is very shiny on the underside](https://discussions.unity.com/t/standard-shader-modified-to-be-double-sided-is-very-shiny-on-the-underside/621204/2)
* [Extracting depth value from camera projection matrix](https://discussions.unity.com/t/extracting-depth-value-from-camera-projection-matrix/678292/2)
* [How to use fwidth?](https://discussions.unity.com/t/how-to-use-fwidth/622745/2)
* [Renderer without overdraw?](https://discussions.unity.com/t/renderer-without-overdraw/630245/10)

## CJCat
* [MudBun: Volumetric VFX & Modeling](https://assetstore.unity.com/packages/tools/particles-effects/mudbun-volumetric-vfx-modeling-177891)
* [High-accuracy dual contouring on the GPU](https://www.reddit.com/r/Unity3D/comments/ieenax/comment/g2fky0f/)
* [Physics Constraints](https://github.com/TheAllenChou/unity-physics-constraints)

## Rendering Debug
* [Debug shaders with Visual Studio](https://docs.unity3d.com/Manual/SL-DebuggingD3D11ShadersWithVS.html)
  * `#pragma enable_d3d11_debug_symbols`
* [Debug shaders with PIX](https://docs.unity3d.com/Manual/DebuggingShadersWithPIX.html)
* [ShaderDebugPrint.hlsl](https://github.com/Unity-Technologies/Graphics/blob/master/Packages/com.unity.render-pipelines.core/ShaderLibrary/ShaderDebugPrint.hlsl)
* [【Unity】【URP】あらゆる描画のデバッグをできるRendering Debuggerの概要&よく使う機能まとめ](https://light11.hatenadiary.com/entry/2023/05/30/193111)
### RenderDoc
* [RenderDoc integration](https://docs.unity3d.com/6000.2/Documentation/Manual/RenderDocIntegration.html)
* [When Unity's Frame Debugger is not enough: RenderDoc](https://www.gamedeveloper.com/programming/when-unity-s-frame-debugger-is-not-enough-renderdoc)
  * RenderDoc 可用 `#pragma enable_d3d11_debug_symbols`
* [10万オブジェクトを低レイヤーの力で描画する](https://zenn.dev/ebimonaca/articles/508462b7fb9594)
* [【Unity】Z-Fightingと計算誤差【RenderDoc】](https://zenn.dev/r_ngtm/articles/unity-z-fighting)

# 物理
* [Unity Rigidbody’s Interpolate property](https://blog.terresquall.com/2020/08/unity-rigidbodys-interpolate-property/)
* [Collision detection modes in Unity’s Rigidbody component](https://blog.terresquall.com/2019/12/collision-detection-modes-in-unitys-rigidbody-component/)
* [Unityで物理演算ゲームの作り方](https://qiita.com/divideby_zero/items/491d18cbc91d7fabd700)
* [The Fundamentals of Unity 2D colliders](https://diegogiacomelli.com.br/the-fundamentals-of-unity-2d-colliders/)
## 2D
### Low-level 2D Physics
* [Low-level 2D Physics in Unity 6.3](https://discussions.unity.com/t/low-level-2d-physics-in-unity-6-3/1683247)
* [Low-Level Digger](https://github.com/keijiro/LowLevelDigger)
* [OnContactFilter2D](https://github.com/Unity-Technologies/PhysicsExamples2D/blob/b24dc292c70405c8d9b3d9a7b5de077983a746e1/LowLevel/Projects/Primer/Assets/Examples/Scripts/PhysicsShapeContactFiltering.cs#L64)
  * 控制 Contact 是否產生，可做單面平台

# Video
* [【Unity】VideoPlayerで発生するメモリリークを徹底検証してみた](https://qiita.com/marcy_st_tech/items/0301198f39167df0a6b4)

# 數學
## Quaternion
* [【Unity】面に対象なクォータニオンを求める](https://nekojara.city/unity-quaternion-reflect)
* [【Unity】クォータニオンのLerpとSlerpの挙動の違い](https://nekojara.city/unity-quaternion-lerp-slerp)

# Curve
* [【Unity2022】スプラインに沿ってオブジェクトを配置する](https://nekojara.city/unity-splines-instantiate)

# Audio
## System
* [【Unity】Unity6.3の目玉であるAudioPipelineでチップチューンサウンドジェネレーターを作ってみた](https://qiita.com/Cova8bitdot/items/07bf2e0f7ab6fa029e82)
## Latency
* 5argon
  * [Android Native Audio Primer for Unity Developers](https://medium.com/@5argon/androids-native-audio-primer-for-unity-developers-65acf66dd124)
  * [Unity’s Android audio latency improvement in 2019.1.0](https://medium.com/@5argon/unitys-android-audio-latency-improvement-in-2019-1-0-ebcffc31a947)
* [Android Sound Latency Fix](https://discussions.unity.com/t/android-sound-latency-fix/577153)
* [TempoStudio](https://github.com/Starpelly/TempoStudio/tree/87a68118d9a54825e2ac136412294ab615bc0e15)

# 最佳化
* [Unity优化百科（UWA 博客目录）](https://blog.uwa4d.com/archives/Index.html)
* [Unity手游性能优化](https://gameinstitute.qq.com/course/detail/10085)
* [Diagnosing Performance Problems - Unity Learn](https://learn.unity.com/tutorial/diagnosing-performance-problems-2019-3)
* [Optimize your game performance for consoles and PCs in Unity](https://unity.com/resources/console-pc-game-performance-optimization-unity-6)
* [Unity Performance Tuning Bible](https://github.com/CyberAgentGameEntertainment/UnityPerformanceTuningBible)
* [So your code is slow: General C# and DOTS-specific performance tips](https://discussions.unity.com/t/so-your-code-is-slow-general-c-and-dots-specific-performance-tips/1654372)
* [Arm Guide for Unity Developer](https://web.archive.org/web/20200629010158/https://developer.arm.com/solutions/graphics-and-gaming/gaming-engine/unity/arm-guide-for-unity-developers)
* [Tackling profiling for mobile games with Unity and Arm](https://unity.com/blog/games/tackling-profiling-for-mobile-games-with-unity-and-arm)
* [Optimizing performance of Unity games](https://www.m2h.nl/optimizing-performance-of-unity-games/)
* [Performance benchmarking in Unity: How to get started](https://unity.com/blog/engine-platform/performance-benchmarking-in-unity-how-to-get-started)
* [Fix your (Unity) Timestep!](https://johnaustin.io/articles/2019/fix-your-unity-timestep)
* [Fast Domain Reloads in Unity](https://johnaustin.io/articles/2020/domain-reloads-in-unity)
* [Unity パフォーマンスチューニング ティップス 2026](https://developers.cyberagent.co.jp/blog/archives/67318/)

## 演講
* [Advanced performance tips and tricks from a Unity consultant | Unite 2025](https://youtu.be/wCPDgyR0nSc)
* [Performance tips & tricks from a Unity consultant | Unite 2024](https://youtu.be/CmD8MVGkDxQ)
* [Deep Impact: Optimizing Outer Wilds for a new platform | Unite 2024](https://youtu.be/F9dZHEcpj6M)
* [Unite 2016 - Let's Talk (Content) Optimization](https://youtu.be/n-oZa4Fb12U)
* [Unite 2016 - Tools, Tricks and Technologies for Reaching Stutter Free 60 FPS in INSIDE](https://youtu.be/mQ2KTRn4BMI)
* [Unite Europe 2016 - Optimizing Mobile Applications](https://youtu.be/j4YAY36xjwE)
* [Unite Europe 2017 - Squeezing Unity: Tips for raising performance](https://youtu.be/_wxitgdx-UI)
* [Bringing Call of Duty to mobile - Unite Copenhagen](https://youtu.be/r-kICWS-XWI)
* [Ori And The Will of the Wisps Switch Analysis: Inside An 'Impossible' Port](https://youtu.be/kH6wTpIObxE)
* [Too Close to Draw Call: Pushing Unity to Max Performance on Mobile VR](https://youtu.be/belVA1C013A)
* [Unity Developer Summit: Performance Tips & Tricks from a Unity Consultant](https://gdcvault.com/play/1035397/Unity-Developer-Summit-Performance-Tips)
* [Oculus Connect 5 | Reinforcing Mobile Performance with RenderDoc](https://youtu.be/CQxkE_56xMU)
* [Unity台北場優化分享 II](https://www.slideshare.net/slideshow/unity-ii/93897878)
* [2019 Unity優化講座 III - TGDF](https://www.slideshare.net/slideshow/2019-unity-iii-tgdf/155851646#10)

## Unity 功能
* [How on-demand rendering can improve mobile performance](https://unity.com/blog/technology/how-on-demand-rendering-can-improve-mobile-performance)
* [BatchRendererGroup sample: Achieve high frame rate even on budget devices](https://unity.com/blog/engine-platform/batchrenderergroup-sample-high-frame-rate-on-budget-devices)
* [【Unity】Mesh Rendererから卒業して爆速パフォーマンスをゲットしよう。BatchRendererGroup 2022の詳解](https://www.infiniteloop.co.jp/tech-blog/2023/06/unity_brg_06_2023/)

## 案例
* [Unite Europe 2017 - The AAA graphics of Spellsouls: achieving 60FPS on mobile](https://youtu.be/vJZcbscZ4-o)
* [Why Cities: Skylines 2 performs poorly](https://blog.paavo.me/cities-skylines-2-performance/)
* [【Unite Tokyo 2019】今すぐ現場で覚えておきたい最適化技法 ~「ゲシュタルト・オーディン」開発における最適化事例~](https://www.slideshare.net/slideshow/unite-tokyo-2019-175817968/175817968)

## Coding
* [10000 Update() calls](https://unity.com/blog/engine-platform/10000-update-calls)
  * 直接 C# 呼叫替代由 Update callback
* [Is Vector3.one slow in Unity?](https://va.lent.in/is-vector3-one-slow/)

## 記憶體
* [Understanding Unity memory | Unite 2025](https://youtu.be/0y3erF2tzbI)
  * [Unity DOD - Game Objects as Fast as ECS](https://youtu.be/gbIcSybW4M4)
* [Understanding Memory Management in Unity](https://discussions.unity.com/t/understanding-memory-management-in-unity/1700107)
* [Memory usage on devices](https://docs.unity3d.com/Packages/com.unity.memoryprofiler@1.1/manual/memory-on-device.html)
* [Unity Internals: Memory and Performance](https://www.slideshare.net/slideshow/unity-internals-memory-and-performance/35909332#6)
* [Memory allocator customization](https://docs.unity3d.com/Manual/memory-allocator-customization.html)
* [Memory Arenas in Unity: Heap Allocation Without the GC](https://youtu.be/qIJxPAJ3R-I)
* [Investigating Memory issues in Unity](https://discussions.unity.com/t/investigating-memory-issues-in-unity/1680721)
### String
* [Unity 游戏的String interning优化](https://blog.uwa4d.com/archives/USparkle_String-interning.html)
* [Unity 游戏的 string interning 优化](https://zhuanlan.zhihu.com/p/23877335)
* [String.InternによるUnityでの省メモリ化ハック](https://grani-engineer.hatenablog.com/entry/2017/10/12/220409)
* [アロケーションなしで文字列を分割（Split）](https://qiita.com/sator_imaging/items/1393aa0efa3b064d77ec)
* [【C#】文字列の最適化手法について](https://annulusgames.com/blog/cs-string-optimization/)

## Profiler
* [Jobs Profiler](https://docs.unity3d.com/Packages/com.unity.jobsprofiler@0.0/manual/jobs-profiler-introduction.html)
* [Profile Analyzer](https://docs.unity3d.com/Packages/com.unity.performance.profile-analyzer@0.4/manual/profiler-analyzer-window.html)
* [Selective Profiling for Unity](https://github.com/needle-tools/selective-profiling)
* [使用Simpleperf进行Unity Android性能分析](https://web.archive.org/web/20190322091114/https://www.dpull.com/blog/2018-02-22-simpleperf)
* [Update for Frame Timing Manager](https://discussions.unity.com/t/update-for-frame-timing-manager/860718)
### Xcode Instruments
* [Points of Interest — Profiling Unity with Xcode Instruments](https://medium.com/@gerogerber/points-of-interest-profiling-unity-with-xcode-instruments-cd2634ce704c)
### Unity MemoryProfiler
* [Analyzing your application’s physical memory footprint using Memory Profiler](https://blog.unity.com/engine-platform/analyzing-physical-memory-footprint-using-memory-profiler)
  * Memory State
    * Committed：OS 派發了 Virtual Memory，但不一定有使用到 Physical Memory，沒有 Assignment 就 Lazily
    * Resident: Access Virtual Memeory -> Page Fault -> 作業系統配給 Physical Memory
    * Swap: 降低 Resident，移到 Page File 或是 Compressed Memory Storage
    * Physical memory footprint = Application resident memory + Application compressed memory pages
  * Memory Type
    * Managed memory: C#
    * Graphics memory (estimated): 從圖的長寬與壓縮格式推估
    * Untracked: OS reported 但 Unity 沒有資訊，像是 Native Plugin
    * Native memory -> Reserved memory: allocated by Unity Memory Manager but not used by any Unity object during capture
* [Unity MemoryProfiler 的工作机制及可能的改进](https://web.archive.org/web/20170726233105/http://gulu-dev.com/post/perf_assist/2017-01-25-unity-memoryprofiler)
### Mali Graphics Debugger
* [Building a Unity Application with Mali Graphics Debugger Support](https://community.arm.com/arm-community-blogs/b/mobile-graphics-and-gaming-blog/posts/building-a-unity-application-with-mali-graphics-debugger-support)

## CPU
* [【Unity】CPUプロファイラでパフォーマンスを改善する 前編](https://tsubakit1.hateblo.jp/entry/2016/05/09/073000)

## GPU
* [How to optimize game performance with Camera usage: Part 1](https://unity.com/blog/games/optimize-game-performance-with-camera-usage)
* [【Unity】RenderMeshIndirectを使用して多量描画の負荷を抑えてみた](https://logicalbeat.jp/blog/15467/)
* [UnityでRenderTextureのコピーを爆速にしたい件](https://qiita.com/ogix/items/f0d799da2ca16805acf8)
* [【Unity】モバイルアプリ上で GPU 負荷を計測する](https://qiita.com/mao_/items/3b531d17cacb86036b7f)
### Batching
* [Optimize Rendering Performance with Unity’s Batching Techniques](https://learn.unity.com/tutorial/6751b319edbc2a03420a097f)
* [Unity Draw Call Batching: The Ultimate Guide [2021]](https://thegamedev.guru/unity-performance/draw-call-optimization/)
* [Dynamic Batching Vertex Limit](https://discussions.unity.com/t/dynamic-batching-vertex-limit/56927)
### Shader Variant
* [GraphicsStateCollectionについて](https://note.com/wotakuro/n/n98ff2da237f9)
* [【Unite Seoul 講演アーカイブ】Unity 6 向け ShaderVariant ガイド (ウォームアップとストリッピング)](https://youtu.be/QcKsm2-L9Nw)
  * [ProfilerModuleForShaderCompile](https://github.com/wotakuro/ProfilerModuleForShaderCompile)
* [Scriptable Shader Variant Stripping：Reduce 80% Build Time – 可編程著色器變體剔除：減少 80% 建置時間](https://tedsieblog.wordpress.com/2019/09/18/scriptable_shader_variant_stripping/)
* [一种Shader变体收集和打包编译优化的思路](https://github.com/lujian101/ShaderVariantCollector/blob/master/readme.md)
### LoD
* [HLODSystem](https://github.com/Unity-Technologies/HLODSystem/)
  * [Draw Call Reducer (HLOD) | Unity Tutorial](https://youtu.be/f6KaJHUfE2M)

## Audio
* [Unity Audio Import Optimisation - getting more BAM for your RAM](https://www.gamedeveloper.com/audio/unity-audio-import-optimisation---getting-more-bam-for-your-ram)
* [FMOD热更新在安卓下的堆内存占用](https://blog.uwa4d.com/archives/TechSharing_202.html)

## uGUI
* [Optimization tips for Unity UI](https://unity.com/how-to/unity-ui-optimization-tips)
* [【UGUI】利用CanvasRenderer.cull来实现低消耗界面显隐](https://zhuanlan.zhihu.com/p/30492759)
* [【求知探新】《为谁而炼金》UI界面加载性能分析](https://blog.uwa4d.com/archives/2006.html)

## 讀取
* [Unity加载模块深度解析（网格篇）](https://blog.uwa4d.com/archives/LoadingPerformance_Mesh.html)
* [Accessing texture data efficiently](https://unity.com/blog/engine-platform/accessing-texture-data-efficiently)
* [Optimizing loading performance: Understanding the Async Upload Pipeline](https://unity.com/blog/engine-platform/understanding-the-async-upload-pipeline)

## 建置時間
* [The Clock’s Ticking: How to Optimize Compile Time in Unity](https://medium.com/the-unity-developers-handbook/the-clocks-ticking-how-to-optimize-compile-time-in-unity-45d1f200572b#.8ubeteewx)
* [アセットバンドルビルドが長い問題](https://qiita.com/Nakamuro-unl/items/90ce378a2b4d1d3fed59#%E3%82%A2%E3%82%BB%E3%83%83%E3%83%88%E3%83%90%E3%83%B3%E3%83%89%E3%83%AB%E3%83%93%E3%83%AB%E3%83%89%E3%81%8C%E9%95%B7%E3%81%84%E5%95%8F%E9%A1%8C)
  * 提高 Unity Editor Heap size 可以節省大量時間
* [【Unity】コンパイル時間計測&プラットフォーム毎のコンパイルエラーチェックできるOSS『Compilation Visualizer for Unity』紹介](https://light11.hatenadiary.com/entry/2022/08/09/195601)
* [ccache で Unity の生成する Xcode プロジェクトのビルドを高速化する](https://zenn.dev/pobo380/articles/1a5d838ee857e1)


## 建置容量
* [Unityシーン容量削減勉強会 第1回 ～容量順でソートする編～](https://qiita.com/segur/items/c766b0512ab51b6bed4a)
* [Investigating Unity iOS executable bloat](https://www.gamedeveloper.com/programming/investigating-unity-ios-executable-bloat)


# CI
* DeNA
  * [大規模ゲーム開発における build 高速化と安定化](https://www.slideshare.net/dena_tech/build-87960933)
    * git 歷史推導 AssetBundle Rebuild 範圍
  * [Unity 2018-2019を見据えたDeNAのUnity開発のこれから](https://www.slideshare.net/dena_tech/unity-20182019denaunity-dena-techcon-2019)
    * https://youtu.be/gCFmNZiOv9A
  * [Deep-Dive into Scriptable Build Pipeline](https://youtu.be/iCrgOOFobng)
  * [PCにあるアセットを 実機からホットリロードする](https://speakerdeck.com/dena_tech/pcniaruasetutowo-shi-ji-karahotutorirodosuru)
    * Aladin / Abdool
  * [モバイルゲームを支えるリソース管理基盤のつくりかた](https://speakerdeck.com/dena_tech/techcon2021-10)
* [Exporting a project to Gradle and building/deploying on Android Studio](https://support.unity.com/hc/en-us/articles/115005695763-Exporting-a-project-to-Gradle-and-building-deploying-on-Android-Studio)
## GitHub Action
* [Github ActionsでUnity製アプリをSteamにアップロードする](https://zenn.dev/nonchalant0303/articles/a1ff60963f59e7)
* [Automating Unity Builds with GitHub Actions](https://dev.to/virtualmaker/automating-unity-builds-with-github-actions-1inf)

## Troubleshooting
* [FAILED TO establish the default connection to the WindowServer](https://stackoverflow.com/questions/13966595/build-unity-project-with-jenkins-failed)
* [Gitlab Runner as Windows service freezed when building Unity project](https://dxball.github.io/2020/05/gitlab-runner-service-unity-build-failed/)

## AssetBundle 建置
* [Unity 2018-2019を見据えたDeNAのUnity開発のこれから [DeNA TechCon 2019]](https://www.slideshare.net/slideshow/unity-20182019denaunity-dena-techcon-2019/132192861)

## Notarization
* [【Unity】Macアプリを、公証済みpkg（インストーラー）で配布する](https://zenn.dev/flamers/articles/253507ae7b3608)


# Scriptable Build Pipeline
* [Unity Scriptable Build Pipeline](https://docs.unity3d.com/Packages/com.unity.scriptablebuildpipeline@2.4/manual/index.html)
* [初めてのScriptableBuildPipeline](https://learning.unity3d.jp/1718/)
* [Deep-Dive into Scriptable Build Pipeline](https://learning.unity3d.jp/2527/)


# Lint
* [Making our Unity Analyzers Open-Source](https://devblogs.microsoft.com/visualstudio/making-our-unity-analyzers-open-source/)
* [Rider 2023.1: Discovering New Features for Unity Developers](https://hackernoon.com/rider-20231-release-discovering-new-features-for-unity-developers)
* [【Unity】Unityに既存のRoslyn Analyzerを導入する手順まとめ](https://light11.hatenadiary.com/entry/2022/11/01/193339)
* [GitHub Actions で unity-meta-check を利用して Unity の meta ファイルの commit 忘れを防止する](https://xrdnk.hateblo.jp/entry/unity_meta_check)


# Mobile
* [[2019 TGDF] Unity 手機遊戲開發防火指南](https://youtu.be/kdnm_osNZ9s)
* [手機營運類遊戲筆記](https://www.chunfuchao.com/posts/gatcha-game-notes/)
* [Unity3D移动平台动态读取外部文件全解析](https://www.cnblogs.com/murongxiaopifu/p/4199541.html)
* [Making a mobile game with motion sensors in Unity](https://blog.logrocket.com/making-mobile-game-motion-sensors-unity/)

## iOS
* [【Unity】iOS で HealthKit から歩数を取得する NativePlugin 開発](https://qiita.com/Teach/items/44af894e625ec3918708)
* [【Unity】iPhone アプリでの Haptic Feedback 入門](https://qiita.com/mao_/items/8bc9e646d6ca6185cda5)

## Android
* [Using Play Asset Delivery in Unity games](https://developer.android.com/codelabs/unity-gamepad)
* [Troubleshooting Unity build for Android platform](https://medium.com/@samzgamz/troubleshooting-unity-build-for-android-platform-17b16049f491)
* [Unity Android下Streaming Assets特殊姿势](https://zhuanlan.zhihu.com/p/27990112)
* [UnityでAndroidのCameraX APIを利用して動画撮影する](https://zenn.dev/meson_tech_blog/articles/android-camerax-library-for-unity)
* [【Unity】アプリから他のアプリを起動する【Android】](https://zenn.dev/sunmax/articles/fae0a16f8a8703)


# 測試
* [Game Automated Testing Resource Hub](https://trello.com/b/nGE5yqZk/game-automated-testing-resource-hub)
* [Dodging Bullets: Lightweight Automated Testing in Rollerdrome](https://youtu.be/e9dsX_VEz28)
  * [Automated Testing Rollerdrome](https://trello.com/c/29lC43Wj/136-dodging-bullets-lightweight-automated-testing-in-rollerdrome-andrew-fray-develop-2023)
* [リアルタイムリモートデバッグ環境によるゲーム開発イテレーションの高速化](https://www.slideshare.net/dena_tech/real-time-remote-debugging)
  * gRPC 控制安裝在手機上的 Build
  * Unity gRPC Build Patch: https://github.com/grpc/grpc/issues/22485#issuecomment-933666885
* [Tile 16 Effective unit testing in Unity](http://codensuch.com/tile-16)
* [Unit Testing Made Easy: Unity ECS Best Practices](https://gamedev.center/unit-testing-made-easy-unity-ecs-best-practices/)
* [How I use Test Driven Development to make games](https://arielcoppes.dev/2023/10/29/tdd-to-make-games.html)
* [Unity Immediate and the Art of Automating Playthroughs](https://thegamedev.guru/unity-workflows/immediate-automated-playthroughs/)
* [Unity Test Runnerを活用して内部品質を向上しよう](https://learning.unity3d.jp/3300/)
* [Airtest](https://airtest.netease.com/)
  * Python 介面不錯，但是影像識別 false negative 太高變成測試不可信任


# Crash Handling
## Symbolicate
* [iOS Crash Reports from Unity3D Games](https://web.archive.org/web/20190329101313/http://www.markj.net/ios-crash-reports-unity3d-symbolicate/)


# Bug 回報
* [使用 Discord Webhook 來實現遊戲內 Bug 回報系統](https://qwe321qwe321qwe321.github.io/posts/13673/)


# Telemetry
* [Unityのための高速かつクラウドネイティブな構造化ロギング及びテレメトリ収集基盤](https://speakerdeck.com/dena_tech/unityfalsetamefalsegao-su-katukuraudoneiteibunagou-zao-hua-roginguji-biteremetorishou-ji-ji-pan-dena-techcon-2022)


# API
* [StaticBatchingUtility](https://docs.unity3d.com/ScriptReference/StaticBatchingUtility.html)
* [Transform.lossyScale](https://docs.unity3d.com/ScriptReference/Transform-lossyScale.html)
* [MaterialPropertyDrawer](https://docs.unity3d.com/ScriptReference/MaterialPropertyDrawer.html)
* [PropertyCallbackScope](https://docs.unity3d.com/ScriptReference/EditorGUIUtility.PropertyCallbackScope.html)
* [Application.SetStackTraceLogType](https://docs.unity3d.com/ScriptReference/Application.SetStackTraceLogType.html)
* [Handles.BeginGUI](https://docs.unity3d.com/ScriptReference/Handles.BeginGUI.html)
* [EditorGUIUtility.PingObject](https://docs.unity3d.com/ScriptReference/EditorGUIUtility.PingObject.html)
* [Transform.SetSiblingIndex](https://docs.unity3d.com/ScriptReference/Transform.SetSiblingIndex.html)
* [AnimatorController](https://docs.unity3d.com/ScriptReference/Animations.AnimatorController.html)
* [Managing importers with scripts](https://docs.unity3d.com/Manual/ScriptedImporters.html)
* [PlayerLoopSystem](https://docs.unity3d.com/ScriptReference/LowLevel.PlayerLoopSystem.html)
* [ComputeBuffer.GetData](https://docs.unity3d.com/ScriptReference/ComputeBuffer.GetData.html)
* [RaycastCommand](https://docs.unity3d.com/ScriptReference/RaycastCommand.html)
* [AssetModificationProcessor](https://docs.unity3d.com/ScriptReference/AssetModificationProcessor.html)
* [ShaderVariantCollection.WarmUp](https://docs.unity3d.com/ScriptReference/ShaderVariantCollection.WarmUp.html)
* [IAnimationClipSource](https://qiita.com/nemuke_cs/items/307b277b9202ab553bc2)
* [UNITY_DISABLE_AUTOMATIC_SYSTEM_BOOTSTRAP](https://docs.unity3d.com/Packages/com.unity.entities@0.1/manual/world.html)


# Script
* [Unity Patterns](https://web.archive.org/web/20150821045700/http://unitypatterns.com:80/)
* [Unity Gems](https://web.archive.org/web/20140626101041/http://unitygems.com/)
* Unify Wiki
  * [FindMissingScripts](https://web.archive.org/web/20201111203553/http://wiki.unity3d.com/index.php?title=FindMissingScripts)
  * [MirrorReflection3](https://web.archive.org/web/20210506152640/http://wiki.unity3d.com/index.php/MirrorReflection3)
  * [MeshMerger](https://web.archive.org/web/20120906034205/http://wiki.unity3d.com/index.php/MeshMerger)
* [Simple Geometry Painter for Unity](https://gist.github.com/phosphoer/8cccb00e20d9892af1438a795779bee0)
* [Quit a Unity Android application](https://docs.unity3d.com/6000.0/Documentation/Manual/android-quit.html)
* [Unityで非同期に行うスクリーンショットの取得・永続化・読み出し](https://zenn.dev/waz/articles/0a69c809439944)
* [Unity-AssetDependencyGraph](https://github.com/Unity-Harry/Unity-AssetDependencyGraph)
* [Unity – generate SpriteSheets at runtime!](https://davikingcode.com/blog/unity-generate-spritesheets-at-runtime/)


# Plugin
* [ParticleEffectForUGUI](https://github.com/mob-sakai/ParticleEffectForUGUI)
  * uGUI 上畫粒子
* [Recyclable Scroll Rect](https://github.com/MdIqubal/Recyclable-Scroll-Rect)
  * 自動重用元件的 Scroll Rect
* [Animancer](https://kybernetik.com.au/animancer/)
  * 使用 Playable API 的 Animator 替代
* [BestHttp 系列](https://assetstore.unity.com/publishers/4137)
  * UnityWebRequest 的替代，用來迴避 Unity [POST 問題](https://discussions.unity.com/t/unitywebrequest-post-url-jsondata-sending-broken-json/632685)
* https://assetstore.unity.com/publishers/14941
  * Upscaler 集合
* [GPU Instancer Pro](https://assetstore.unity.com/packages/tools/utilities/gpu-instancer-pro-290293)
  * GPU Instancing 套件
* [UnityDenoiserPlugin](https://github.com/guoxx/UnityDenoiserPlugin)

## Lightmap
* [Bakery](https://assetstore.unity.com/packages/tools/level-design/bakery-gpu-lightmapper-122218)
  * [Bakery Real-Time Preview](https://assetstore.unity.com/packages/tools/level-design/bakery-real-time-preview-164462)
* https://x.com/guycalledfrank
* [Manual](https://geom.io/bakery/wiki/index.php)

## WebView
* [UniWebView](https://docs.uniwebview.com/)
* [gree/unity-webview](https://github.com/gree/unity-webview)
  * [【Unity】gree/unity-webviewを用いてUnityでWebViewを実装する](https://www.hanachiru-blog.com/entry/2023/12/15/120000)


# 外部工具整合
* https://github.com/unity3d-jp/MeshSync
## Maya
* [【Maya/MEL】法線をUVセットに格納し、Unityシェーダーでライティングに使う](https://developer.aiming-inc.com/unity/maya-normal-uv-unity-shader/)

## Blender
* [Blender Pythonでドット絵を3Dモデルに自動変換してUnityへ持っていく](https://qiita.com/ttttpzm/items/3a25d7d68c9ccd4b2605)
* [Rapid design iteration in Breachers using AssetPostprocessor and Blender](https://unity.com/blog/games/rapid-design-iteration-in-breachers-using-assetpostprocessor-and-blender)

## Houdini
* [Houdini for Unity](https://www.sidefx.com/products/houdini-engine/plug-ins/unity-plug-in/)
* [実践 Houdini Engine for Unity](https://note.com/aoi/n/n8fbfd54c349f)

## Figma
* [FigmaからUnityの画面を作りたい](https://zenn.dev/happy_elements/articles/66c199160b017d)

## Speed Tree
* [Building the Ohi' a Lehua tree in SpeedTree Games](https://youtu.be/ejEXJnEkBsY)

## Tool
* [
Editor tooling for A Monster's Expedition - Alan Hazelden (ThinkyCon 2024)](https://youtu.be/98tmqN0bUGc)

# 案例
* [《恋与深空》首次深度技术分享](https://www.youxituoluo.com/533928)
* [Arknights: Endfield Performance Review](https://youtu.be/OyAOvOnE8Zg)
* [Unity Creator Spotlight](https://www.youtube.com/playlist?list=PLX2vGYjWbI0S44qONl7OmB5tpq1YaFN8F)
  * [The Art of Outer Wilds | Unity Creator Spotlight](https://youtu.be/Ww12q6HsmJA)
* [『ドラゴンクエストモンスターズ３』で実践された、多種・大量の3Dキャラクターを制作するための工夫。鍵は「仕様の共通化」と「自動化」にあり](https://unity3d.jp/game/dragonquest-monsters-3/)
* [Spotlight Team best practices: Optimizing the hierarchy](https://unity.com/blog/engine-platform/best-practices-from-the-spotlight-team-optimizing-the-hierarchy)
* [2D Pixel Perfect for a crisp conquest in Skul: The Hero Slayer](https://web.archive.org/web/20210121140652/https://blogs.unity3d.com/2021/01/21/2d-pixel-perfect-for-a-crisp-conquest-in-skul-the-hero-slayer/)
* [腾讯是如何利用Unity引擎技术实现首个3A级手游画面的？](https://xueqiu.com/1058212218/126673368)
* [精彩回顾|第十二期西山居技术沙龙，LOD技术在Unity手游项目中的应用](https://mp.weixin.qq.com/s?srcid=1031Ny7ipYhknBMGsIqCG7bC&scene=1&mid=2247484545&sn=a1d2cd7c20e55792751614a026ac952f&idx=1&rd2werd=1&__biz=MzI1NTU5NDUzMA%3D%3D&chksm=ea32ddccdd4554dade7390f2289ed3bd03191ea6ff03ca849a96627206d8e8b49cb3cb1130f2&mpshare=1#wechat_redirect)
* [『呪術廻戦 ファントムパレード』は、いかに“神を細部に宿した”のか？Unityで「史上最高峰の2Dグラフィック」に挑戦した開発環境](https://unity3d.jp/game/jujutsuphanpara/)
* [「IDOLY PRIDE」の着替えのカメラ実装の紹介](https://technote.qualiarts.jp/article/71/)
* [Luaと自作ビューアで作り込んだ『ヘブンバーンズレッド』の裏側──Unityの拡張性を活かすWright Flyer Studiosの開発メソッド](https://web.archive.org/web/20220418072331/https://forpro.unity3d.jp/case_study/wright-flyer-studios/)
* Re:Dive 制作事例 ～UIを高速かつ高品質に作るためのプロトタイプ開発のススメ！
  * https://tech.cygames.co.jp/archives/3141/
  * https://jp.gamesindustry.biz/article/1808/18082801/
* [作家性を拡張する技術ドリブンの開発スタイル『Dreams of Another』](https://cgworld.jp/article/202601-cgw329-dreams.html)

## MiHoYo
  * [From mobile to high-end PC: Achieving high quality anime style rendering on Unity](https://youtu.be/egHSE0dpWRw)
  * [「原神」におけるコンソールプラットフォーム開発](http://docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi)
  * [【開發經驗分享】專題系列－《原神》開發及其渲染技術](https://indie-guider.games/post/DevStudy-Genshin-Impact/)
    * [Unite 2018 | 《崩坏3》：在Unity中实现高品质的卡通渲染（上）](https://mp.weixin.qq.com/s?__biz=MzkyMTM5Mjg3NQ==&mid=2247535606&idx=1&sn=ffbbc875211e7b8072a9921ec2f79d35&source=41&poc_token=HBR9ymijodOEcPNpByp7IMPlv8SGOrGmqQFCsdFA)
    * [Unite 2018 | 《崩坏3》：在Unity中实现高品质的卡通渲染（下）](https://mp.weixin.qq.com/s?__biz=MzkyMTM5Mjg3NQ==&mid=2247535607&idx=1&sn=b6767cabfa0cf5f2796e247c2e46c24e&source=41&poc_token=HEh9ymijZctKgiRbQMXk4j_lldga-tKwETWPiHq3)


# 雜項
* [Unite 2014 - The Hack Spectrum: Tips, Tricks and Hacks for Unity](https://youtu.be/SyR4OYZpVqQ)
* [Unity Tip](https://web.archive.org/web/20231015061417/https://unitytip.com/)
* [The Knight of U](https://theknightsofu.com/blog)
* [50 Tips and Best Practices for Unity (2016 Edition)](https://www.gamedeveloper.com/design/50-tips-and-best-practices-for-unity-2016-edition-)
* [A thread about some of the gears and cogs of the Unity release machine.](https://twitter.com/QAThomasNoUnity/status/1000713047995027456)