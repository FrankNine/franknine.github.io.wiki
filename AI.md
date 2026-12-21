* [Deep Dive into LLMs like ChatGPT](https://youtu.be/7xTGNNLPyMI)
* [DeepSeek FAQ](https://stratechery.com/2025/deepseek-faq/)
* [brain floating point](https://en.wikipedia.org/wiki/Bfloat16_floating-point_format)
* [AI tools for software engineers, but without the hype – with Simon Willison](https://www.youtube.com/watch?v=uRuLgar5XZw)
* Ted Chiang
  * [Life Is More Than an Engineering Problem](https://lareviewofbooks.org/article/life-is-more-than-an-engineering-problem/)
  * [ChatGPT Is a Blurry JPEG of the Web](https://www.newyorker.com/tech/annals-of-technology/chatgpt-is-a-blurry-jpeg-of-the-web)
  * [Silicon Valley Is Turning Into Its Own Worst Fear](https://www.buzzfeednews.com/article/tedchiang/the-real-danger-to-civilization-isnt-ai-its-runaway)
* Yoko Taro
  * https://twitter.com/yokotaro/status/1917430467281698919
    * 所有人都會變成創作者
    * 原來的創作者會無法以創作為生
    * 但他們還是會去創作
* [iRobot Founder: Don’t Believe The (AI & Robotics) Hype!](https://crazystupidtech.com/2025/09/29/irobot-founder-dont-believe-the-ai-robotics-hype/)
  > The Roomba was this little disc on the floor. It didn’t promise much—you saw it and thought, that’s not going to clean the windows. But you can imagine it cleaning the floor. But the human form sort of promises it can do anything a human can. And that’s why it’s so attractive to people—it’s selling a promise that is amazing.
* [The Case Against Generative AI](https://www.wheresyoured.at/the-case-against-generative-ai/)
* [The Waymo World Model: A New Frontier For Autonomous Driving Simulation](https://waymo.com/blog/2026/02/the-waymo-world-model-a-new-frontier-for-autonomous-driving-simulation)
  * 以 Genie 3 生成特殊情境影像與深度去訓練 Waymo
* [AI Doesn’t Reduce Work—It Intensifies It](https://hbr.org/2026/02/ai-doesnt-reduce-work-it-intensifies-it)
* [Coding after coders: The end of computer programming as we know it?](https://www.nytimes.com/2026/03/12/magazine/ai-coding-programming-jobs-claude-chatgpt.html?unlocked_article_code=1.SlA.iAbQ.SHJOG4M1qGu0&smid=url-share)
* [Building Claude Code with Boris Cherny](https://youtu.be/julbw1JuAz0)
* [Who Owns the Code Claude Wrote?](https://legallayer.substack.com/p/who-owns-the-claude-code-wrote)
* [I Don't Care If AI Clones My Game](https://youtu.be/TDjW515EfbA)
* [I am also genuinely curious about the anti-AI motivations.](https://twitter.com/ID_AA_Carmack/status/2130364067005251907)
* [i give up on games](https://ivysly.com/blog/i-give-up-on-games)

# Reverse Engineering
* [What reverse engineering and modernising an old war game tells us about the economic impact of the transformer](https://this.os.isfine.org/blog/posts/what-reverse-engineering-and-modernising-an-old-war-game-tells-us-about-the-econ/)
* [Porting my 1993 Amiga game to Godot, with an LLM reading the 68000 assembly](https://babyloniantwins.com/blog/porting-a-1993-amiga-game-to-godot/)

# Rewrite
* [Microsoft Distinguished Eng: Why And How To Port Your Entire Codebase to Rust | Stephen Toub](https://youtu.be/PLMOVlZC4eU)
  * 花了 136B token 以市價來說約 USD 12 萬，加上他自己 14.5 週花 1/5 的工作時間 on 在 Rewrite
  * 很多經濟上不可行的 Rewrite 現在都有可能
  * 因為不能像 Bun 一樣停止 Release，所以要分段 Port 成 Rust，過程中 Ship TS 跟 Rust 混合的版本
  * 還有寫成 TS 的新功能加入，最後 Port 的行數比預期的高很多
  * 最後看效能兩個選擇是 Rust 跟 C# AOT，決選 Rust 是 GitHub 人比較熟 Rust（還蠻意外跟沒跟 MS 走，是組織拆很開嗎？）
  * End to end test 抓到最多東西，然後還有漸進 Release 跟 Telemetry
  * 他認為 Line by line review 已經是 Agent 優於人了，人只看大方向

# Code Review
* [How software engineering is changing: a tale of two eras](https://newsletter.pragmaticengineer.com/p/how-software-engineering-is-changing)