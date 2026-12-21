# 電子報
* [Technically Art](https://halisavakis.com/category/technically-art/)
* [Graphics Programming weekly](https://www.jendrikillner.com/tags/weekly/)


# 課程
* [Udacity CS291](https://classroom.udacity.com/courses/cs291)
  * 使用 [Three.js](https://threejs.org/) 的基礎圖學課程，雖然老但講得好
* [Catlike Coding](https://catlikecoding.com/)
  * 中文翻譯：[[教程汇总+持续更新]Unity从入门到入坟——收藏这一篇就够了](https://zhuanlan.zhihu.com/p/151238164)
* [Graphics Codex](https://graphicscodex.com/app/app.html)
* [Red Blob Games](https://www.redblobgames.com/)
* [Song Ho OpenGL](http://www.songho.ca/opengl/index.html)
* [Learn OpenGL](https://learnopengl.com/)
* [Khronos Vulkan® Tutorial](https://docs.vulkan.org/tutorial/latest/00_Introduction.html)
* [Vulkan Guide](https://www.vkguide.dev/)
* [Why I still teach OpenGL ES 3.0](https://eliasfarhan.ch/graphics/cpp/2026/01/27/why-i-teach-opengles.html)


# Conference
* [Graphics Programming Conference](https://graphicsprogrammingconference.com/archive/)
* [SIGGRAPH 2025 Course: Physically Based Shading in Theory and Practice](https://blog.selfshadow.com/publications/s2025-shading-course/)


# 教學作家
* [Bartosz Ciechanowski](https://ciechanow.ski/)
* [Sebastian Lague](https://www.youtube.com/@SebastianLague)
* [Dan Hollick - Making Software](https://www.makingsoftware.com/)
* [Alan Zucconi](https://www.alanzucconi.com/)


# 光學
* [Lights and Shadows](https://ciechanow.ski/lights-and-shadows/)
  * 互動式光的數學式教學
* [Ray Optics Simulation](https://ricktu288.github.io/ray-optics/)
* [Half Lambert](https://developer.valvesoftware.com/wiki/Half_Lambert)
* [Surfel-based global illumination on the web](https://juretriglav.si/surfel-based-global-illumination-on-the-web/)
* [Physically based rendering from first principles](https://imadrahmoune.com/pbr/)


# GPU
* [No Graphics API](https://www.sebastianaaltonen.com/blog/no-graphics-api)
* [Arm Mali GPU Training Series](https://www.youtube.com/watch?v=tnR4mExVClY&list=PLKjl7IFAwc4QUTejaX2vpIwXstbgf8Ik7)
  * 有中文字幕 by Owen
* [A trip through the Graphics Pipeline 2011](https://fgiesen.wordpress.com/2011/07/09/a-trip-through-the-graphics-pipeline-2011-index/)
* [Adreno™ Hardware Tutorial 1: Graphics Pipeline Overview](https://youtu.be/ynm0_EFYVhc)
* [Optimizing Triangles for a Full-screen Pass](https://wallisc.github.io/rendering/2021/04/18/Fullscreen-Pass.html)
  * Quad vs 超過螢幕的 Triangle
  * Fragment Shader 2x2 單位啟動造成的消耗
* [Pixel Shading Happens in 2x2 Quads (and Why Tiny Triangles Hurt)](https://canberkpitirli.com/blog/pixel-shading-in-2x2-quads/)
* [Vector graphics on GPU](https://gasiulis.name/vector-graphics-on-gpu/)


# IEEE 754 浮點數
* [Floating Point Visually Explained](https://fabiensanglard.net/floating_point_visually_explained/)
* [Floating-point Precision Breakdown](https://twitter.com/BigVinegar/status/1239181197172826112)
  * VRchat 第一人稱觀測遠離原點，浮點數開始喪失精度的現象
  * [Floating Point Leviathan](https://twitter.com/floatingpointl1/status/1344978040732971009)
    * 刻意製造喪失精度視覺效果的遊戲
  * [曠野之息喪失精度案例](https://twitter.com/old_sound/status/1036515934540771328)
  * https://twitter.com/AlanZucconi/status/1295302970536603648
  * https://twitter.com/CiroContns/status/1843945859907821657
* [動態網格視覺化](https://twitter.com/D_M_Gregory/status/1044008750162604032)
* [靜態網格視覺化](https://twitter.com/_AlecJacobson/status/1339666344061628432)
* [Don’t Store That in a Float](https://randomascii.wordpress.com/2012/02/13/dont-store-that-in-a-float/)
* [IEEE-754 Floating Point Converter](https://www.h-schmidt.net/FloatConverter/IEEE754.html)
* [The gaps between floats](https://twitter.com/b0rk/status/1645846633240842245)
* [Onboarding floating-point](https://www.altdevarts.com/p/onboarding-floating-point)
* [What Every Programmer Should Know About Floating-Point Arithmetic](https://floating-point-gui.de/)
* [浮點數一直兩倍到出現一分錢的誤差](https://twitter.com/DJSnM/status/1684289075682115585)
* [The Secrets of Floating-Point Numbers](https://asawicki.info/articles/secrets_of_floating_point_numbers_en.php)
* [0.30000000000000004](https://0.30000000000000004.com/)
* [Float Exposed](https://float.exposed/)
  * [Integer Exposed](https://integer.exposed/)
* [無限走廊](https://x.com/kameinon/status/1967185431197622521)
* [Herbie](https://herbie.uwplse.org/doc/latest/tutorial.html)
  * 算式改善工具
* [It's OK to compare floating-points for equality](https://lisyarus.github.io/blog/posts/its-ok-to-compare-floating-points-for-equality.html)
* [Debugging Across Time and Platforms: The Power of Determinism | AI and Games Conference 2025](https://youtu.be/H3B_C0qV3ok)
  * IEEE 754 Strict mode vs fastmath
  * 但是 IEEE 754 不包含三角函數，需要自己實作
* [Day 1 of UE/Main dev tree having disabled "fast math" for Windows editor builds.](https://mastodon.gamedev.place/@rygorous/116581307538089783)
* [Origin of Quake3's Fast InvSqrt()](https://www.beyond3d.com/content/articles/8/)
  * [This is a copy of a drafted paper by Prof W. Kahan and K.C. Ng, written in May, 1986](https://github.com/freemint/fdlibm/blob/master/e_sqrt.c#L215)
  * [Reciproot Algorithm Correctly Rounded?](https://mastodon.gamedev.place/@rygorous/116690387283718875)
* [Unity vs floating point](https://aras-p.info/blog/2026/06/11/Unity-vs-floating-point/)
* [What Every Programmer Should Know About Floating-Point Arithmetic](https://floating-point-gui.de/)


# Z-Buffer
* [Depth Precision Visualized](https://developer.nvidia.com/content/depth-precision-visualized)
* [Learning to Love your Z-buffer.](https://web.archive.org/web/20260104093408/https://www.sjbaker.org/steve/omniv/love_your_z_buffer.html)
* [To Early-Z, or Not To Early-Z](https://therealmjp.github.io/posts/to-earlyz-or-not-to-earlyz/)


# Handness
* [Coordinate system chart](https://twitter.com/FreyaHolmer/status/1325556229410861056)
* [OpenGL is not Right-Handed](https://www.gingerbill.org/article/2024/11/10/opengl-is-not-right-handed/)
* Unreal Z-UP
  * [Sorry y’all I was young and this coordinate system stuff was confusing](https://twitter.com/TimSweeneyEpic/status/952661474501111808)
  * [Unreal 5.6 加入 Y-UP](https://twitter.com/TimSweeneyEpic/status/1930678660098408669)


# Mehs
* [meshoptimizer](https://meshoptimizer.org/v1)


# Shader
* [The Book of Shaders](https://thebookofshaders.com/)
* [The Illusion of Motion: Making Magic with Textures in the Vertex Shader](https://youtu.be/EUTE1SoOGrk)
* [Shader Fundamentals - Normal Mapping](https://youtu.be/6_-NNKc4lrk)
* [Shaders](https://www.makingsoftware.com/chapters/shaders)
* [Removing Banding in Linelight](https://pixelmager.github.io/linelight/banding)
  * 蓄意加入 Noise
* [Shader Academy](https://shaderacademy.com/explore)
* [Shader To Human (GPC 2025) - a HLSL/GLSL library for debugging shaders](https://youtu.be/jsFRJa8gJAw)
* [The 10 Levels of Shader Math](https://fragcoord.xyz/t/tf1bv2g5)
  * [Mini: Derivatives](https://fragcoord.xyz/t/gm-shaders-mini-derivatives)
    * [Difference between dFdxFine and dFdxCoarse](https://stackoverflow.com/a/39581818)

# API
* [Reducing Graphics API Complexity: A Clean Slate Design for Modern GPUs](https://youtu.be/aQv9pUl9PBM)
* [The Shader Permutation Problem - Part 1: How Did We Get Here?](https://therealmjp.github.io/posts/shader-permutations-part1/)
  * [The Shader Permutation Problem - Part 2: How Do We Fix It?](https://therealmjp.github.io/posts/shader-permutations-part2/)

# Vulkan
* [Vulkan Tutorial](https://vulkan-tutorial.com/Introduction)
* [It's Not About The API - Fast, Flexible, and Simple Rendering in Vulkan](https://youtu.be/7bSzp-QildA) [投影片](https://docs.google.com/presentation/d/1Q094GSIotDeLtApZUXfGopGDmBlltKC6s7NlGwPg1Xc)
  * 連續記憶體空間，Bump Allocate，傳給 Shader decode
  * [Let's talk about the minimal draw call abstraction.](https://xcancel.com/SebAaltonen/status/1494587075240370178)
* [API without Secrets: Introduction to Vulkan* Part 1: The Beginning](https://www.intel.com/content/www/us/en/developer/articles/training/api-without-secrets-introduction-to-vulkan-part-1.html)
* [What is the difference between framebuffer and image in Vulkan?](https://stackoverflow.com/questions/39557141/what-is-the-difference-between-framebuffer-and-image-in-vulkan)
* [How I learned Vulkan and wrote a small game engine with it](https://edw.is/learning-vulkan/)

# DirectX 12
* [Compute with DirectX 12](https://stefanpijnacker.nl/article/compute-with-directx12-part-1/)


# 數學
* [3Blue1Brown](https://www.youtube.com/@3blue1brown)
* [3D Math Primer for Graphics and Game Development](https://gamemath.com/book/intro.html)
* [avoiding trigonometry](https://iquilezles.org/articles/noacos/)
  * [Shader 迴避使用 atan2](https://twitter.com/iquilezles/status/1878967410272965053)

## Curve
* [The Beauty of Bézier Curves](https://youtu.be/aVwxzDHniEw)
* [The Continuity of Splines](https://youtu.be/jvPPXbo87ds)
  * 影片收益：https://twitter.com/FreyaHolmer/status/1625187065548750852
* [Curves and Surfaces](https://ciechanow.ski/curves-and-surfaces/)
* [Sin approximation](https://twitter.com/sebaaltonen/status/1790822571937562744)
* [A Primer on Bézier Curves](https://pomax.github.io/bezierinfo/)

## Half-edge
* [Half-Edge Data Structure. Part 1](https://alexsyniakov.com/2024/04/09/half-edge-data-structure-part-1/)

## 線性代數
* [Essence of linear algebra](https://www.youtube.com/watch?v=fNk_zzaMoSs&list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)
* [Immersive linear algebra](http://immersivemath.com/ila/index.html)

### Homogeneous Coordinate
* [Projective geometry](https://www.youtube.com/watch?v=NYK0GBQVngs)
* [M435 Ep 3 of 8 The Projective Plane RP2 Topology](https://www.youtube.com/watch?v=dBH-Id8VC3U)
* [Introduction to Projective Geometry via Tic-Tac-Toe Grids](https://youtu.be/mTw3o8-xMIo)
  * Projective Transformation
  * Cross-ratio
* [Math for Game Programmers: Understanding Homogeneous Coordinates](https://youtu.be/o1n02xKP138)
* [Clipping Using Homogeneous Coordinates](https://www.microsoft.com/en-us/research/publication/clipping-using-homogeneous-coordinates/)  
  除以 Homogeneous Coordinate w 之後，相機會到 -∞ 相機後的線段會繞過 -∞ 從 +∞ 到 1 的 External Segment 造成 Clipping 困難。所以 Clipping 在尚未除 w 的四維 Clip Space 執行。
* [Homogeneous Coordinates](https://www.cs.usfca.edu/~cruse/math202s11/homocoords.pdf)

## Geometric Algebra
* [What is the Inverse of a Vector?](https://mattferraro.dev/posts/geometric-algebra)
* [Siggraph2019 Geometric Algebra](https://youtu.be/tX4H_ctggYo)
* [Let's remove Quaternions from every 3D Engine: Intro to Rotors from Geometric Algebra](http://marctenbosch.com/quaternions/)
* [Geometric Algebra in 2D - Two Reflections is a Rotation](https://youtu.be/Hy2gbdbrJZ8)
* [BiVector.net: Geometric Algebra Resources](https://bivector.net/)
* [Practical Projective Geometric Algebra](https://terathon.com/gdc23_lengyel.pdf)
* [Why can't you multiply vectors?](https://youtu.be/htYh-Tq7ZBI)
* [Exponentially Better Rotations](https://thenumb.at/Exponential-Rotations/)
* [Geometry and Motion in Projective Exterior and Geometric Algebras](https://terathon.com/vtmath_lengyel.pdf)
* [CJCat 筆記](https://twitter.com/theallenchou/status/1813810499961921915)

## Quaternion
* [Visualizing quaternions (4d numbers) with stereographic projection](https://youtu.be/d4EgbgTm0Bg)
* [Quaternions and 3d rotation, explained interactively](https://youtu.be/zjMuIxRvygQ)
  * [Visualizing Quaternions An explorable video series](https://eater.net/quaternions)
  * 內插踩到 Gimble Lock 範例：[Most realistic graphics ever in Fifa history](https://www.reddit.com/r/FIFA/comments/9gms3n/most_realistic_graphics_ever_in_fifa_history/)
* [Rediscovering Quaternions](https://jasonfantl.com/posts/Space-of-3D-Rotations/)
  * [The Projective Plane RP2 Topology](https://youtu.be/dBH-Id8VC3U)

## 其他
* [THE SIMPLE YET POWERFUL MATH WE DON'T TALK ABOUT - a talk by FREYA HOLMER](https://youtu.be/R6UB7mVO3fY)


# Color Space
* [Computer Color is Broken](https://youtu.be/LKnqECcg6Gw)
  * Gamma Space
  * 顏色內插不應該在 Gamma Space 執行，應該在 Linear Space
* [What is a color space?](https://www.makingsoftware.com/chapters/color-spaces-models-and-gamuts)
* [A perceptual color space for image processing](https://bottosson.github.io/posts/oklab/)
  * 號稱比 Linear Interpolation 更好、介於 Gamma 跟 Linear 之間的 Oklab Perceptual Interpolation
  * [Adobe 採用](https://twitter.com/bjornornorn/status/1453069681082896394)
* [Mixbox - Practical Pigment Mixing for Digital Painting](https://scrtwpns.com/mixbox/)
  * 改良的顏料混色模擬
* [Okay, Color Spaces](https://ericportis.com/posts/2024/okay-color-spaces/)
* [From Texture to Display: The Color Pipeline of a Pixel in Unreal Engine](https://youtu.be/II_rnWU7Uq8)
* [Ubisoft’s Colorblind Simulation Tool, Chroma, Now Available For Public Use](https://news.ubisoft.com/en-gb/article/72j7U131efodyDK64WTJua/ubisofts-colorblind-simulation-tool-chroma-now-available-for-public-use)
* [Should you normalize RGB values by 255 or 256?](https://30fps.net/pages/255-vs-256-division/)
* [Where to Find the Colors Your Screen Can’t Show You](https://moultano.wordpress.com/2026/06/19/where-to-find-the-colors-your-screen-cant-show-you/)


# Premultiplied Alpha
* [CD / The Horrors of the Alpha Channel](https://youtu.be/XobSAXZaKJ8)
* [Inigo Quilez](https://iquilezles.org/articles/premultipliedalpha/)
* [Tom Forsyth](https://tomforsyth1000.github.io/blog.wiki.html)
* [Premultiplied alpha](https://web.archive.org/web/20210210051822/https://microsoft.github.io/Win2D/html/PremultipliedAlpha.htm)

# Framebuffer
* [Two-channel framebuffers for next-gen color schemes](http://www.codersnotes.com/notes/two-channel/)

# Oblique
* [Oblique Near-Plane Clipping with Orthographic Camera](https://aras-p.info/texts/obliqueortho.html)
* [Modifying the Projection Matrix to Perform Oblique Near-Plane Clipping](https://terathon.com/blog/oblique-clipping.html)


# Spatial Tree
* [An interactive intro to quadtrees](https://growingswe.com/blog/quadtrees)


# Retro
* [Retro Shaders Pro - A Technical Breakdown](https://danielilett.com/2026-01-27-article-retro-1-5-1-update/)


# Order-Independent Transparency
* [Implementing Order-Independent Transparency](https://osor.io/OIT)
* [Order-dependent transparency issues are the bane of every rendering developer](https://twitter.com/matiasgoldberg/status/1948068889436250540)


# Universal Scene Description
* [What is USD?](https://www.youtube.com/watch?v=JixC53cQn5U)
* [Book of USD](https://remedy-entertainment.github.io/USDBook/index.html)


# Anti-Aliasing
* [AAA - Analytical Anti-Aliasing](https://blog.frost.kiwi/analytical-anti-aliasing/)


# Shadow
* [Virtual Shadow](https://twitter.com/pushmatrix/status/2128134429767794828)
* [Vertex Shadow](https://twitter.com/Sorcerobe/status/2126463384212365433)


# Impostors
* [Octahedral Impostors Tutorial in three.js TSL](https://kvyverse.com/octahedral-tree-impostors)
* [Octahedral Impostors](https://twitter.com/TruestoryStd/status/2126707814534176974)
* https://twitter.com/bgolus/status/2126180748701098484
* [Imposter Syndrome — BCON26](https://youtu.be/qBPuZ-1StZc)


# Tile
* [Optimizing tile-based light culling](https://wickedengine.net/2018/01/optimizing-tile-based-light-culling/)


# UI Layout
* [How Clay's UI Layout Algorithm Works](https://youtu.be/by9lQvpvMIc)
* [10 years of Dear ImGui 🎉](https://github.com/ocornut/imgui/issues/7892)


# Font Rendering
* [Slug Font Rendering Library](http://sluglibrary.com/)
  * [Optimizing Glyphs for Real-Time Vector Rendering](https://terathon.com/optimizing_glyphs_lengyel.pdf)
  * GPU Font Renderer
  * 作者表示無法只做成 Unity Plugin，需要 Unity 願意改動引擎本體：  
    https://twitter.com/EricLengyel/status/963237915097628672 [XCancel](https://xcancel.com/EricLengyel/status/963237915097628672)
* [Coding Adventure: Rendering Text](https://youtu.be/SO83KQuuZvg)
* [Rendering Crispy Text On The GPU](https://osor.io/text)
* [Font Rendering from First Principles](https://mccloskeybr.com/articles/font_rendering.html)
* [Why is rendering text so complicated?](https://youtu.be/4soZ33MvlW4)
* [Subpixel Text Encoding](https://www.msarnoff.org/millitext/)
* [An interactive introduction to the terrific experience of rendering Arabic typography and its technical debt](https://lr0.org/blog/p/arabic/)
* [Text Rendering Hates You](https://faultlore.com/blah/text-hates-you/)


# Image Display
* [Viewing images](https://wolf.nereid.pl/posts/image-viewer/)


# Compression
* [How JPEG works](https://cgjennings.ca/articles/jpeg-compression/)


# Atmosphere
* [On Rendering the Sky, Sunsets, and Planets](https://blog.maximeheckel.com/posts/on-rendering-the-sky-sunsets-and-planets/)


# 2D Sprite Filtering
* [Tim Soret 評八方旅人](https://twitter.com/timsoret/status/1017673147590561793)
  * [Tim Soret 實作示範](https://twitter.com/timsoret/status/1017676352726687744)
* [Tyler Glaiel 實作](https://twitter.com/TylerGlaiel/status/1580321295379546114)
* [Ben Golus Pixel Art Filtering Comparison](https://www.shadertoy.com/view/ltBfRD)
* [Achieving Artifact-Free Pixel Art Rendering](https://www.youtube.com/watch?v=d6tp43wZqps)

# Pixel Art
* [Pixel Perfect by Red Giraffe](https://www.youtube.com/playlist?list=PLyMQ4QpV-7TYuvsHeW6xMolQkufsV_nRD)
* [Crafting a Better Shader for Pixel Art Upscaling by t3ssel8r](https://youtu.be/d6tp43wZqps)
* [How I Made Real-Time Shadows in 2D](https://youtu.be/NP2rICXE_gQ)
  * 2D height map and ray tracing toward sun
* [How I Created 2D Pixel Art Water For My Indie Game](https://youtu.be/DkfKwfjaVx0)
* [Pixel Art Animation. Reinvented - Astortion Devlog](https://youtu.be/HsOKwUwL1bE)


# Outline
* [Mars First Logistics](https://twitter.com/ianmaclarty/status/1499494878908403712)
  * [備份](https://twitter-thread.com/t/1499494878908403712)
* [Dungeons of Hinterberg](https://twitter.com/PhilippSeifried/status/1362466015976783872)
* [Ben Golus](https://twitter.com/bgolus/status/1532830971573129216)
* https://twitter.com/DanFessler/status/2128435791441658277


# Sprite Dicing
* [NITW](https://twitter.com/desplesda/status/752320174691233792)
* [Elringus / SpriteDicing](https://github.com/Elringus/SpriteDicing)


# Smearing
* [how Overwatch broke everything to animate its characters](https://youtu.be/CQ0YSQFDLLw)


# Dithering
* [Dithering Part 1](https://visualrambling.space/dithering-part-1/)
* [Dithering Part 2](https://visualrambling.space/dithering-part-2/)
* [Ditherpunk — The article I wish I had about monochrome image dithering](https://surma.dev/things/ditherpunk/)
* [Return of the Obra Dinn](https://forums.tigsource.com/index.php?topic=40832.msg1363742#msg1363742)
* [Image Dithering: Eleven Algorithms and Source Code](https://tannerhelland.com/2012/12/28/dithering-eleven-algorithms-source-code.html)
* [Why do we need dithering?](https://typefully.com/DanHollick/why-do-we-need-dithering-Ut7oD4k)
* [Surface-Stable Fractal Dithering Explained](https://youtu.be/HPqGaIMVuLs)


# Deferred
* [The Early History of Deferred Shading and Lighting](https://sites.google.com/site/richgel99/the-early-history-of-deferred-shading-and-lighting)
* [Why you should never use deferred shading](https://youtu.be/QVbOp1h-Jb4)


# Optimization
* [Branching on a GPU](https://medium.com/@jasonbooth_86226/branching-on-a-gpu-18bfc83694f2)


# Debugging
* [Shader To Human (S2H) - HLSL/GLSL library for debugging shaders](https://github.com/electronicarts/ShaderToHuman)


# Radiance Cascades
* [Fundamentals of Radiance Cascades](https://m4xc.dev/articles/fundamental-rc/)
* [Guest: Radiance Cascades](https://mini.gmshaders.com/p/radiance-cascades)
* [Exploring a New Approach to Realistic Lighting: Radiance Cascades](https://youtu.be/3so7xdZHKxw)
* [Demo 2D implementation of radiance cascade global illumination in Unity](https://twitter.com/unitycoder_com/status/1812069942017028576)
* [2d Full Global Illumination #2 (working principle and perf tests)](https://youtu.be/o2kgW2TBpUo)
* [Radiance Cascades](https://jason.today/rc)
* [The Evolution of Real-Time Global Illumination in 'Love and Deepspace'](https://gdcvault.com/play/1035619/The-Evolution-of-Real-Time)
* [Radiance Cascades Wiki](https://radiance.wiki/)
* [Split Radiance Cascades](https://www.jacktollenaar.top/articles/split-rc.html)


# Signed Distance Fields
* [I'm making a game engine based on dynamic signed distance fields (SDFs)](https://youtu.be/il-TXbn5iMA)


# Voxel
* [Ask the Developer Vol. 19: Donkey Kong Bananza — Part 2](https://www.nintendo.com/us/whatsnew/ask-the-developer-vol-19-donkey-kong-bananza-part-2/)
* [Some things Veloren does differently](https://blog.jsbarretto.com/post/veloren)
## Amanatides and Woo
* [Amanatides and Woo's fast Voxel Traversal](https://m4xc.dev/articles/amanatides-and-woo/)



# Pass
* [Optimizing Triangles for a Full-screen Pass](https://wallisc.github.io/rendering/2021/04/18/Fullscreen-Pass.html)


# Raymarching
* [Raymarching The Gunk](https://jarllarsson.github.io/gen/gunkraymarcher.html)


# 反射
* [Alignment chart](https://twitter.com/bgolus/status/1754789542035628048)
* [Walking Dead](https://twitter.com/boundarybreak/status/1949170064994824327)


# Blur
* [Video Game Blurs (and how the best one works)](https://blog.frost.kiwi/dual-kawase/)


# Spherical Harmonics
* [Introduction to Spherical Harmonics for Graphics Programmers](https://gpfault.net/posts/sph.html)


# Gaussian Splatting
* [3D Gaussian Splatting in a Weekend](https://bfeldman.me/3dgs-weekend/)


# Texel Splatting
* [Texel Splatting](https://dylanebert.com/texel-splatting/)


# Vertex Color Skybox
* [Homeworld 2: Backgrounds](https://simonschreibt.de/gat/homeworld-2-backgrounds/)


# 手作
## Rasterizer
* [Tiny Renderer or how OpenGL works](https://github.com/ssloy/tinyrenderer/wiki/Lesson-0:-getting-started)
  * 三角形填充法
    * 非平行：[Line Sweeping](https://github.com/ssloy/tinyrenderer/wiki/Lesson-2:-Triangle-rasterization-and-back-face-culling#old-school-method-line-sweeping)
    * 平行：[Barycentric Coordinate](https://github.com/ssloy/tinyrenderer/wiki/Lesson-2:-Triangle-rasterization-and-back-face-culling#the-method-i-adopt-for-my-code)
* [Coding Adventure: Software Rasterizer](https://youtu.be/yyJ-hdISgnw)
* [Visualization showing how MSAA works, created using Unity ECS.](https://twitter.com/_kzr/status/1708501309245235534)
* [Implementing a tiny CPU rasterizer](https://lisyarus.github.io/blog/posts/implementing-a-tiny-cpu-rasterizer.html)
* [Building a Tiny 3D Renderer for a Tiny Handheld](https://saffroncr.itch.io/katavatis/devlog/1534514/building-a-tiny-3d-renderer-for-a-tiny-handheld)
* [From Zero to Understanding Rasterization](https://www.reddit.com/r/GraphicsProgramming/s/gt5ivLriuX)
## Ray Tracer
* [Ray Tracing in One Weekend](https://raytracing.github.io/books/RayTracingInOneWeekend.html)
  * https://github.com/RayTracing/raytracing.github.io/
  * 可免費閱讀
* [The Ray Tracer Challenge](http://raytracerchallenge.com/)
* [Coding Adventure: Ray Tracing](https://youtu.be/Qz0KTGYJtUk)
* [Coding Adventure: More Ray Tracing!](https://youtu.be/C1H4zIiCOaI)
* [GPU Tracing Participating Media](https://alextardif.com/ParticipatingMedia.html)


# 個別遊戲
## 米哈遊
* [From mobile to high-end PC: Achieving high quality anime style rendering on Unity (崩壞 3)](https://youtu.be/egHSE0dpWRw)
* [「原神」におけるコンソールプラットフォーム開発](https://youtu.be/St1VqOctvnY)
## 其他動畫風格
* [〈七つの大罪〉をゲームで！高品質グラフィックを具現化するための技法と開発最適化のご紹介](https://youtu.be/8iKWEYvozws)
* [アニメ作品の世界にいるかのようなグラフィックスが魅力のファンタジーアートRPG『二ノ国: Cross Worlds』](https://cgworld.jp/feature/202109-2worlds-2.html)
* [Splatoon and Splatoon 2: How to Invent a Stylish Franchise with Global Appeal](https://youtu.be/2VwTVIEge1g)
## 其他
* [The Real-time VFX of Spellsouls](https://youtu.be/YZWKdw03Gls)
* [Creating Portals in Unreal for Psychonauts 2](https://youtu.be/w-Z1Fx0LvDc)
  * 最詳盡的傳送門實作教學


# Frame 分析
## Behind the Pretty Frames
* [Behind the Pretty Frames: Resident Evil](https://mamoniem.com/behind-the-pretty-frames-resident-evil/)
* [Behind the Pretty Frames: Elden Ring](https://mamoniem.com/behind-the-pretty-frames-elden-ring/)
* [Behind the Pretty Frames: God of War](https://mamoniem.com/behind-the-pretty-frames-god-of-war/)
* [Behind the Pretty Frames: Detroit Become Human](https://mamoniem.com/behind-the-pretty-frames-detroit-become-human/)
## Adrian Courrèges
* [Graphics Studies Compilation](https://www.adriancourreges.com/blog/2020/12/29/graphics-studies-compilation/)
* [Metal Gear Solid V - Graphics Study](https://www.adriancourreges.com/blog/2017/12/15/mgs-v-graphics-study/)
* [DOOM (2016) - Graphics Study](https://www.adriancourreges.com/blog/2016/09/09/doom-2016-graphics-study/)
* [GTA V - Graphics Study](https://www.adriancourreges.com/blog/2015/11/02/gta-v-graphics-study/)
  * [GTA V - Graphics Study - Part 2](https://www.adriancourreges.com/blog/2015/11/02/gta-v-graphics-study-part-2/)
  * [GTA V - Graphics Study - Part 3](https://www.adriancourreges.com/blog/2015/11/02/gta-v-graphics-study-part-3/)
## Fabien Sanglard
* [Doom3 Source Code Review](https://fabiensanglard.net/doom3/)
## Persona
* https://twitter.com/bgolus/status/1425002125046673411
## Super Mario Odyssey
* https://twitter.com/chriswade__/status/924061000919285761
## Metaphor ReFantazio
* https://vkguide.dev/docs/extra-chapter/graphics_analysis_metafor/
## Dark Souls III
* [A frame analysis of Dark Souls III](https://blog.simonrodriguez.fr/articles/2026/02/a_frame_analysis_of_dark_souls_iii.html)
## Anno 1800: Frame Analysis
* https://blog.thomaspoulet.fr/posts/anno-1800-frame-analysis/
## Animal Well
* [How is this frame of Animal Well rendered?](https://youtu.be/HtaleVLNws8)
## GTA6
* [GTA 6 Graphics Rendering: What We Know So Far](https://ben3d.ca/blog/gta-6-graphics-rendering-what-we-know-so-far)


# 水
* [Decided to check out how water is rendered in Counter-Strike 2.](https://bsky.app/profile/hillsguy.bsky.social/post/3lrc7446dzs2j)
  * [I'll add a bit more context here for anyone interested.](https://bsky.app/profile/skilful.bsky.social/post/3lrjdpb7gas24)
* [Deconstructing the water effect in Super Mario Sunshine](https://blog.mecheye.net/2018/03/deconstructing-the-water-effect-in-super-mario-sunshine/)


# 茶壺
* [The Utah Teapot](https://graphics.cs.utah.edu/teapot/)


# 舊系統
* [Sony Playsation と SEGA Saturn のポリゴン描画の違い](https://www.youtube.com/watch?v=qnGgmlUpwgs)


# 書籤
* [Technical links](http://tfpsly.free.fr/bookmarks.html)


# 雜項
## Dragon Ball Z-Fighting
* https://twitter.com/Snapman_I_Am/status/800567120765616128
* https://twitter.com/aras_p/status/1524017264529399810
## LoD Pop
* https://twitter.com/Giro_Express/status/2123946269127376980
## 黑洞成像（1978）
* https://twitter.com/br00t4lism/status/1481667163031277571
## 創意軟體定價
* [For-Profit (Creative) Software](https://www.youtube.com/watch?v=I4mdMMu-3fc)
### Softimage XSI
* 與日本業界消沉的關聯：https://twitter.com/TheCartelDel/status/1975407767709249882
* Sonic Adventure
  * https://twitter.com/KakarottaLeah/status/1975617367033192494
  * https://twitter.com/KazuyukiHoshino/status/1406089115569774597
* Silent Hill
  * https://twitter.com/Corto10424/status/1975964010521727449
* Klonoa 2
  * https://twitter.com/GameAnim/status/1440707515042332675
* Zone of the Enders
  * https://twitter.com/GameAnim/status/1616111580315262976
* Street Fighter IV
  * https://twitter.com/GameAnim/status/1392292350387396608
* Metal Gear Solid 4
  * https://twitter.com/GameAnim/status/1134489721747386368
 