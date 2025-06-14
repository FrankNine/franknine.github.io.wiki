# Unity
* [Let's Talk (Content) Optimization](https://youtu.be/n-oZa4Fb12U)
* [Optimizing Mobile Applications](https://youtu.be/j4YAY36xjwE)
* [Fix your (Unity) Timestep!](https://johnaustin.io/articles/2019/fix-your-unity-timestep)
* [Fast Domain Reloads in Unity](https://johnaustin.io/articles/2020/domain-reloads-in-unity)
* [Too Close to Draw Call: Pushing Unity to Max Performance on Mobile VR](https://youtu.be/belVA1C013A)
* [Unite 2016 - Tools, Tricks and Technologies for Reaching Stutter Free 60 FPS in INSIDE](https://youtu.be/mQ2KTRn4BMI)
* [Bringing Call of Duty to mobile - Unite Copenhagen](https://youtu.be/r-kICWS-XWI)
* [Ori And The Will of the Wisps Switch Analysis: Inside An 'Impossible' Port](https://youtu.be/kH6wTpIObxE)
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
* [Memory allocator customization](https://docs.unity3d.com/Manual/memory-allocator-customization.html)
* [Unity Developer Summit: Performance Tips & Tricks from a Unity Consultant](https://gdcvault.com/play/1035397/Unity-Developer-Summit-Performance-Tips)
* [So your code is slow: General C# and DOTS-specific performance tips](https://discussions.unity.com/t/so-your-code-is-slow-general-c-and-dots-specific-performance-tips/1654372)
* Book
  * [Optimize your game performance for consoles and PCs in Unity](https://unity.com/resources/console-pc-game-performance-optimization-unity-6)
  * [Unity Performance Tuning Bible](https://github.com/CyberAgentGameEntertainment/UnityPerformanceTuningBible)
* [Oculus Connect 5 | Reinforcing Mobile Performance with RenderDoc](https://youtu.be/CQxkE_56xMU)

# Shader
* [The Hidden Cost of Shader Instructions](https://interplayoflight.wordpress.com/2025/01/19/the-hidden-cost-of-shader-instructions/)
  * [不使用 atan2 Snap 45 度](https://twitter.com/iquilezles/status/1878967410272965053)

# Pipeline
* [GPU Gems Chapter 28. Graphics Pipeline Performance](https://developer.nvidia.com/gpugems/gpugems/part-v-performance-and-practicalities/chapter-28-graphics-pipeline-performance)
* [GPU Optimization for GameDev](https://gist.github.com/silvesthu/505cf0cbf284bb4b971f6834b8fec93d)

# ECS
* [Bob Nystrom - Is There More to Game Architecture than ECS?](https://youtu.be/JxI3Eu5DPwE)
* [Understanding data-oriented design for entity component systems](https://youtu.be/0_Byw9UMn9g)
* [Unity 6 + ECS 1.3 で Boids シミュレーションを書き直してみた](https://tips.hecomi.com/entry/2025/01/30/235143)
* [DOTS Samples](https://github.com/Unity-Technologies/EntityComponentSystemSamples)
  * [Misconceptions about DOTS and Entities](https://docs.google.com/document/d/18hFIQipNxTsKsWk9eRroRwkGgswWs6m40X8N4Kkjhy4)
  * [Performance checklist](https://docs.google.com/document/d/1QQZz6xzmWpe6NMdL3t2o7RXmya6UFyl_Xgo3KPfGxzQ)

# Cache
* [Cold, Hard Cache Insomniacs Cache Simulator](https://youtu.be/SZOr0m-K5PQ)

# 削減工作
* [going fast is about doing less](https://youtu.be/5rb0vvJ7NCY)