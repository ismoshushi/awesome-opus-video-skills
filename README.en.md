# awesome-opus-video-skills

[中文说明](README.md)

A curated index of **hot** video-related skills and prompts — **500 stars minimum**, nothing below the line.

Two kinds of entries: **video skills** (Claude Code, Codex, or generic agents; open-source license plus a verifiable `SKILL.md` required) and **video prompt libraries** (prompt collections for Sora, Veo, Kling, Seedance, Runway and friends; links only, no re-hosting). Every entry lists: what it does, render stack or covered models, install command or usage, license, and star count (snapshot 2026-12-17; 2 entries added 2026-12-18 show that day's count).

## ⚡ Quick overview — all 41 entries (by stars, descending)

Categories: **①** Code-to-video · **②** Product videos & footage editing · **③** External video-model callers · **④** Prompt libraries

| # | Repo | One-liner | ⭐ | License |
| --- | --- | --- | --- | --- |
| ① | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | HeyGen open-source code-to-video framework: write HTML, render MP4 frame by frame | 108.7k | Apache-2.0 |
| ① | [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | Open-source agent video production system: prompt to finished video | 89.1k | AGPL-3.0 |
| ② | [browser-use/video-use](https://github.com/browser-use/video-use) | Edit videos with coding agents: cuts, captions, color, overlaid animation | 32.4k | MIT |
| ① | [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 43 film-style catalogs, generate by style name | 30.4k | MIT |
| ① | [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | Cinematic product promos in Remotion: 152 shot recipe cards + production template | 27.5k | Apache-2.0 |
| ② | [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) | Reverse-engineer any video shot by shot: filmed, AI or coded, plus how to remake it | 20.0k | Apache-2.0 |
| ④ | [yihui-dev/awesome-opus5-5-videos](https://github.com/yihui-dev/awesome-opus5-5-videos) | Hot Opus 5.5 videos and the prompts behind them: 703 prompts, 418 live remakes | 17.9k | MIT |
| ② | [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Local FFmpeg editing skill: 41 tools + MCP, no cloud, no API key | 17.3k | MIT |
| ① | [doorlessai/stickman-video-director](https://github.com/doorlessai/stickman-video-director) | Script to stickman animation video: 20+ styles with voice, captions, SFX | 12.2k | MIT |
| ① | [alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | Art-history topics: 35 animatable art styles + 9 explainer formats | 8.8k | MIT |
| ③ | [eternityspring/shuohao-skills](https://github.com/eternityspring/shuohao-skills) | AI short-drama skill set: characters, outline, sets/props, script, storyboard | 7.8k | Apache-2.0 |
| ③ | [zenstory-ai/drama-skills](https://github.com/zenstory-ai/drama-skills) | 11 skills: full AI short-drama pipeline (script → storyboard → prompts → film) | 5.9k | MIT |
| ③ | [scenario-labs/skills](https://github.com/scenario-labs/skills) | Scenario MCP: model picking for image/video/audio/3D + drives Blender/Maya/Unreal | 5.1k | MIT |
| ① | [Vincentwei1021/mg-styles-15](https://github.com/Vincentwei1021/mg-styles-15) | 15 MG styles, ~10s each, with prompts + source (not an installable skill) | 4.9k | MIT |
| ④ | [dexhunter/seedance2-skill](https://github.com/dexhunter/seedance2-skill) | Skill that writes Seedance 2.0 video prompts, with templates and cases | 4.7k | MIT |
| ③ | [lixiaoxiao9888-create/manju-laoli-skill](https://github.com/lixiaoxiao9888-create/manju-laoli-skill) | AIGC short-drama/comic pipeline: script → assets → storyboard → feed → QA | 3.9k | MIT |
| ② | [FireRedTeam/FireRed-OpenStoryline](https://github.com/FireRedTeam/FireRed-OpenStoryline) | Natural-language intent-driven AI video editing agent | 3.8k | Apache-2.0 |
| ① | [bangtutorial/bang-motion](https://github.com/bangtutorial/bang-motion) | Browser motion-graphics skill, single index.html output | 3.8k | MIT |
| ② | [0xsline/OpenChatCut](https://github.com/0xsline/OpenChatCut) | Conversational AI editor: Agent Skills + MCP + Remotion, multi-track timeline | 3.7k | AGPL-3.0 |
| ① | [JohnHeibel/ClaudeAnimationBase](https://github.com/JohnHeibel/ClaudeAnimationBase) | Hand-painted cartoon starter kit: p5.js + Clawd character + 31 emotions | 3.7k | MIT |
| ④ | [ai-boost/awesome-image-video-prompts](https://github.com/ai-boost/awesome-image-video-prompts) | Copy-paste image/video prompt collection with results, sources and agent editing recipes | 3.7k | GPL-3.0 |
| ② | [nateherkai/herk-edit-kit](https://github.com/nateherkai/herk-edit-kit) | 15 editing skills + 406 motion cards + HyperFrames templates | 3.6k | MIT |
| ③ | [UnderleveledBuilder/awesome-short-drama-skills](https://github.com/UnderleveledBuilder/awesome-short-drama-skills) | Curated AI short-drama/comic skill index with a finder skill | 3.5k | CC0-1.0 |
| ① | [iart-ai/motion-skills](https://github.com/iart-ai/motion-skills) | 56 motion/animation/video skills in 19 installable packs | 3.2k | MIT |
| ④ | [ZeroLu/awesome-seedance](https://github.com/ZeroLu/awesome-seedance) | High-fidelity Seedance 2.0 prompts and resources collection | 2.9k | MIT |
| ④ | [LearnPrompt/awesome-seedance](https://github.com/LearnPrompt/awesome-seedance) | 1000+ Seedance cases, cross-model retests, templates and installable skills | 2.9k | MIT + CC BY 4.0 |
| ③ | [andyhuo520/digital-human-koubo](https://github.com/andyhuo520/digital-human-koubo) | One photo + one line → full AI digital-human talk video | 2.4k | MIT |
| ④ | [YouMind-OpenLab/awesome-seedance-2-prompts](https://github.com/YouMind-OpenLab/awesome-seedance-2-prompts) | 2000+ curated Seedance 2.0 video prompts | 2.3k | CC BY 4.0 |
| ① | [petergpt/cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles) | 630 C++ 3D animation styles + 15 longer films; pick a look, adapt the code | 2.2k | MIT |
| ① | [Barty-Bart/motion-graphics](https://github.com/Barty-Bart/motion-graphics) | Adds motion-graphics B-roll to your footage (Claude Code / Codex) | 1.8k | MIT |
| ③ | [0xsline/short-drama](https://github.com/0xsline/short-drama) | Short-drama script pipeline: topic → episodes → self-check → compliance → overseas | 1.8k | MIT |
| ③ | [zhanghao123vip/ai-manju-skills](https://github.com/zhanghao123vip/ai-manju-skills) | AI comic-drama full-pipeline skills across 21 genres | 1.2k | MIT |
| ① | [charlie947/motion-graphics-skills](https://github.com/charlie947/motion-graphics-skills) | 13 launch-grade motion-graphics skills, frame-by-frame code rendering | 1.0k | MIT |
| ③ | [smixs/visual-skills](https://github.com/smixs/visual-skills) | AI director skills: editing theory + Seedance/Kling/Veo prompt syntax | 938 | CC-BY-4.0 |
| ② | [blotato/contentskills](https://github.com/blotato/contentskills) | Content skills: make/edit video, scripts, 1000+ effects, social posting | 857 | MIT |
| ② | [Orkas-AI/Orkas-VideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio) | Trim footage, add captions and render MP4 locally from an editable timeline | 725 | MIT |
| ② | [Jaycheng1103/chatgpt-video-editing-skills](https://github.com/Jaycheng1103/chatgpt-video-editing-skills) | Set up an AI editing environment with ChatGPT/Codex, eight-step short-video editing | 658 | MIT |
| ② | [actionow-ai/vvv](https://github.com/actionow-ai/vvv) | Reusable wedding-video templates + agent skill for 25+ coding agents | 593 | MIT |
| ① | [mileson/chaojifeng-video-design](https://github.com/mileson/chaojifeng-video-design) | Agent video methodology: storyline, storyboard, rhythm, delivery acceptance | 585 | MIT |
| ③ | [VanGong1999/screen-creative-skills](https://github.com/VanGong1999/screen-creative-skills) | 31 film/TV creative evaluation and planning agent skills | 555 | MIT |
| ③ | [wuwangzhang1216/DirectorSKILL](https://github.com/wuwangzhang1216/DirectorSKILL) | AI filmmaking: shot lists, keyframe/video prompts, 10 director styles | 529 | MIT |

## Category details (click to expand)

### ① Code-to-video

<details>
<summary><b>Expand 14 entries: what it does / stack or models / install or usage / license</b></summary>

| Repo | What it does | Stack / models | Install / usage | License |
| --- | --- | --- | --- | --- |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | HeyGen open-source AI video editing/rendering framework: author video in HTML/CSS/JS and render MP4, built for Claude Code, Codex and other agents; local, Docker, cloud and AWS Lambda rendering.<br>HeyGen 开源 AI 视频编辑/渲染框架，用 HTML/CSS/JS 写视频并渲染 MP4，供 Claude Code、Codex 等 agent 使用；可本地、Docker、云端及 AWS Lambda 渲染。 | HTML/CSS/JS + GSAP + 无头 Chrome/Puppeteer 逐帧捕获 + FFmpeg | `npx skills add heygen-com/hyperframes` | Apache-2.0 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | Open-source agent video production system that turns a natural-language prompt into a complete video with script, animation, voiceover, editing and rendering; zero-key local rendering or external model APIs.<br>开源 agent 视频生产系统，把自然语言提示词变成含脚本、动画、配音、剪辑与渲染的完整视频；零密钥可本地渲染，也可接外部模型 API。 | Remotion / HyperFrames + FFmpeg + Piper TTS，可选 fal.ai 等外部模型 | `git clone https://github.com/OpenMontageInc/OpenMontage.git` then `make setup` | AGPL-3.0 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 43 film-style catalogs (thick oil painting, Chinese ink, ukiyo-e, whiteboard explainer, etc.), generate by style name.<br>43 种影片风格图册（厚涂油画、中国水墨、浮世绘、白板讲解等），按风格名生成。 | 代码渲染 + ffmpeg | `/plugin marketplace add lemomo-ai/lemo-opuscar` | MIT |
| [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | Cinematic product promos in Remotion: 152 shot recipe cards, 209 motion previews, production-ready template.<br>Remotion 电影感产品宣传片：152 张镜头配方卡、209 个动效预览、生产级模板。 | Remotion | `npx skills add Vincentwei1021/video-shotcraft` | Apache-2.0 |
| [doorlessai/stickman-video-director](https://github.com/doorlessai/stickman-video-director) | Agent skill that turns any script into stickman animation videos in 20+ styles with voiceover, captions and SFX for YouTube/Shorts/TikTok; dual engines: external video models or local code animation.<br>把任意脚本做成火柴人动画视频的 agent skill，20+ 风格，带配音、字幕与音效，面向 YouTube/Shorts/TikTok；双引擎：外部视频模型生成或本地代码动画。 | 外部视频模型（如 Google Flow）或本地代码动画 + FFmpeg + TTS | See upstream README (paste the install prompt to your agent) | MIT |
| [alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | Art-history topics: 35 animatable art styles (cave murals to pixel games) + 9 explainer-animation formats.<br>美术史题材：35 种可动化艺术风格（洞穴壁画到像素游戏）+ 9 种解说动画讲法。 | Playwright Chromium + ffmpeg（scripts/engine/render.py 引擎），uv | `npx skills add alchaincyf/huashu-art-motion` | MIT |
| [Vincentwei1021/mg-styles-15](https://github.com/Vincentwei1021/mg-styles-15) | 15 MG motion-design styles, ~10s each, with full prompts + source; music generated in code. Not an installable skill.<br>15 种 MG 动态设计风格，每支约 10 秒，附完整提示词和源码，配乐代码生成。⚠️ 非可安装 skill（成片 + 提示词 + 模板）。 | HTML + JS 渲染 + 代码生成配乐 | None (films + prompts + templates) | MIT |
| [bangtutorial/bang-motion](https://github.com/bangtutorial/bang-motion) | Browser motion-graphics skill: HTML/GSAP compositions exported via Node+Puppeteer+FFmpeg, single index.html output.<br>浏览器动态图形 skill，HTML/GSAP 构图，Node+Puppeteer+FFmpeg 导出，单 index.html 输出。 | HTML / GSAP + Puppeteer + FFmpeg | `/plugin marketplace add bangtutorial/bang-motion` then `/plugin install bang-motion@bang-motion` | MIT |
| [JohnHeibel/ClaudeAnimationBase](https://github.com/JohnHeibel/ClaudeAnimationBase) | Starter kit for hand-painted cartoons: p5.js + p5.brush, the Clawd character, 31 acted emotions.<br>手绘动画底板：p5.js + p5.brush、Clawd 角色、31 种表演情绪。 | p5.js（p5.brush）+ Playwright + ffmpeg | See upstream README | MIT |
| [iart-ai/motion-skills](https://github.com/iart-ai/motion-skills) | 56 motion, animation and video skills in 19 installable packs across Remotion/GSAP/Three.js/Manim/JS Canvas.<br>56 个动效/动画/视频 skill，19 个可安装包，覆盖 Remotion/GSAP/Three.js/Manim/JS Canvas。 | Remotion / GSAP / Three.js / Manim / JS Canvas | `npx skills add iart-ai/motion-skills` | MIT |
| [petergpt/cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles) | Each style ships a 6-second film, a look recipe and the C++ source; the code-to-video-cpp skill guides the agent to pick a style, adapt the scene and render frame by frame.<br>每种风格附 6 秒成片、风格配方与 C++ 源码；code-to-video-cpp skill 引导 Agent 选风格、改场景、逐帧渲染成片。 | C++ 逐帧渲染 | Give your agent the repo link plus a story (sample prompt in upstream README) | MIT |
| [Barty-Bart/motion-graphics](https://github.com/Barty-Bart/motion-graphics) | Motion-graphics skill pack for Claude Code / Codex — adds MG B-roll to your footage.<br>Claude Code / Codex 运动图形技能包：给成片加 MG B-roll。 | Playwright + ffmpeg | See upstream README (multi-skill subdirs) | MIT |
| [charlie947/motion-graphics-skills](https://github.com/charlie947/motion-graphics-skills) | 13 launch-grade motion-graphics skills with frame-by-frame code rendering on HyperFrames, no video models.<br>13 个发布级动效 skill，逐帧代码渲染，HyperFrames 路线，不调用视频模型。 | 代码 / HyperFrames | `npx skills add charlie947/motion-graphics-skills` | MIT |
| [mileson/chaojifeng-video-design](https://github.com/mileson/chaojifeng-video-design) | Agent video methodology: storyline, storyboard, audio-visual rhythm and delivery acceptance, outputs finished video + editable project. Samples CC BY 4.0.<br>AI Agent 视频主线/分镜/声画节奏方法论与交付验收，交付成片与可编辑工程。样片 CC BY 4.0。 | 渲染栈未明示；音频提及 Whisper、ACE-Step、HTDemucs | `git clone https://github.com/mileson/chaojifeng-video-design.git`, place in your agent skills directory | MIT |

</details>

### ② Product videos & footage editing

<details>
<summary><b>Expand 10 entries: what it does / stack or models / install or usage / license</b></summary>

| Repo | What it does | Stack / models | Install / usage | License |
| --- | --- | --- | --- | --- |
| [browser-use/video-use](https://github.com/browser-use/video-use) | Edit videos with coding agents — structural cuts, captions, color, overlaid animation.<br>用编码 Agent 剪成片：结构精剪、字幕、调色、叠加动画。 | ffmpeg + Remotion / HyperFrames 叠加 + TTS | `npx skills add browser-use/video-use` | MIT |
| [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) | Shot-by-shot breakdown of live/AI/code/3D/screen-recording footage; outputs a VIDEO.md package plus a remake plan (reverse-engineered prompt per shot, model and batching advice); optional vision model for accuracy.<br>逐镜头拆解实拍/AI/代码/3D/录屏，输出 VIDEO.md 拆解包与复刻方案（逐镜头反推提示词、模型与批次建议）；可接视觉模型提高判定准确率。 | Python CLI + ffmpeg（可选 Gemini/豆包视觉模型） | `claude plugin marketplace add JuneYaooo/rea-video`, then install; or tell your agent to install the repo URL | Apache-2.0 |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Local video-editing skill for coding agents: 41 FFmpeg tools plus an MCP server for cuts, captions, reframing, loudness and platform exports. No cloud, no API key.<br>面向 coding agent 的本地视频编辑 skill，41 个 FFmpeg 工具加 MCP server：剪切、字幕、重构图、响度与平台导出，无云、无 API key。 | FFmpeg + MCP（Claude Code / Cursor / Codex） | `npx ffmpeg-skill setup` | MIT |
| [FireRedTeam/FireRed-OpenStoryline](https://github.com/FireRedTeam/FireRed-OpenStoryline) | Natural-language intent-driven AI video editing agent built on Python/MoviePy/FFmpeg with LangChain/MCP.<br>自然语言意图驱动的 AI 视频剪辑 agent，Python/MoviePy/FFmpeg + LangChain/MCP。 | Python / MoviePy / FFmpeg / LangChain / MCP | `npx skills add FireRedTeam/FireRed-OpenStoryline --skill openstoryline-install` | Apache-2.0 |
| [0xsline/OpenChatCut](https://github.com/0xsline/OpenChatCut) | Open-source ChatCut alternative: conversational AI editor that keeps a professional multi-track timeline editable.<br>开源 ChatCut 替代：对话式 AI 剪辑器，专业多轨时间线保持可编辑。 | Agent Skills + MCP + Remotion 渲染 | `npx skills add 0xsline/OpenChatCut` | AGPL-3.0 |
| [nateherkai/herk-edit-kit](https://github.com/nateherkai/herk-edit-kit) | Toolkit for editing video, Reels and Shorts with Codex or Claude Code: 15 skills, transcript-driven editing, 406 motion-graphics cards and HyperFrames templates. Brand assets are not licensed for reuse; see its LICENSE note.<br>用 Codex 或 Claude Code 剪视频、Reels 与 Shorts 的工具包：15 个 skill、逐字稿驱动剪辑、406 张动态图形卡与 HyperFrames 模板。品牌资产不授权复用，见其 LICENSE 说明。 | HyperFrames / FFmpeg | `git clone https://github.com/nateherkai/herk-edit-kit.git` then `npm ci && npm run setup` | MIT |
| [blotato/contentskills](https://github.com/blotato/contentskills) | Content skill set: make and edit video, write scripts, 1000+ effects, social posting; Node/FFmpeg/Python local voice.<br>内容 skill 集：做/剪视频、写脚本、1000+ 特效、社媒发布；Node/FFmpeg/Python 本地语音。 | Node / FFmpeg / Python 本地语音 | `/plugin marketplace add blotato/contentskills` | MIT |
| [Orkas-AI/Orkas-VideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio) | Trim footage, add captions and render MP4 locally from an editable timeline.<br>用本地素材剪辑视频、生成字幕并渲染 MP4，保留可编辑时间线。 | FFmpeg + HyperFrames | `npm install -g @orkas-ai/video-studio; ovs skills --install --target claude` | MIT |
| [Jaycheng1103/chatgpt-video-editing-skills](https://github.com/Jaycheng1103/chatgpt-video-editing-skills) | Set up an AI editing environment with ChatGPT/Codex and edit short videos in eight steps, on FFmpeg/HyperFrames/ElevenLabs.<br>用 ChatGPT/Codex 装 AI 剪辑环境并八步剪短影音，FFmpeg/HyperFrames/ElevenLabs 路线。 | FFmpeg / HyperFrames / ElevenLabs | `npx skills add Jaycheng1103/chatgpt-video-editing-skills --full-depth` | MIT |
| [actionow-ai/vvv](https://github.com/actionow-ai/vvv) | Reusable wedding-video templates + agent skill: build once, use across 25+ coding agents, incl. reference-video breakdown rebuilds. Media under MEDIA_LICENSE.md.<br>可复用婚礼视频模板 + Agent Skill：一次构建，供 25+ 编程 Agent 使用，含参考视频拆解重建。媒体另见 MEDIA_LICENSE.md。 | Remotion + ffmpeg | `/plugin install vvv --marketplace actionow-ai/vvv` or `npx skills add actionow-ai/vvv` | MIT |

</details>

### ③ External video-model callers

<details>
<summary><b>Expand 11 entries: what it does / stack or models / install or usage / license</b></summary>

| Repo | What it does | Stack / models | Install / usage | License |
| --- | --- | --- | --- | --- |
| [eternityspring/shuohao-skills](https://github.com/eternityspring/shuohao-skills) | AI short-drama skill set: character breakdown, outlining, set/prop design, scripting and storyboarding in Claude Code and Codex; outputs assets and keyframe prompts for external generation models.<br>AI 短剧制作 skill 集合：拆角色、排大纲、出场景与道具设定、写剧本、切分镜，在 Claude Code 与 Codex 中运行；产出投喂外部生成模型的素材与关键帧提示词。 | 外部生成模型（分镜与关键帧提示词） | `git clone https://github.com/eternityspring/shuohao-skills.git` then `./scripts/install.sh` | Apache-2.0 |
| [zenstory-ai/drama-skills](https://github.com/zenstory-ai/drama-skills) | 11 skills: full AI short-drama pipeline (source analysis → episodic scripts → storyboard → prompts → film → review).<br>11 个 skill：AI 短剧/漫剧全流程（原著分析 → 分集剧本 → 分镜 → 提示词 → 成片 → 审查）。 | 视频生成模型 + 剪辑 | See upstream README | MIT |
| [scenario-labs/skills](https://github.com/scenario-labs/skills) | Scenario MCP: smart model picking for image/video/audio/3D + expert skill teams that drive Blender/Maya/Unreal.<br>Scenario MCP：智能选模型出图/视频/音频/3D + 驱动 Blender/Maya/Unreal 的专家 skill 团队。 | Scenario MCP + DCC 软件 | See upstream README | MIT |
| [lixiaoxiao9888-create/manju-laoli-skill](https://github.com/lixiaoxiao9888-create/manju-laoli-skill) | AIGC short-drama/comic-drama pipeline skill: script → assets → storyboard → model feeding → QA, prompt-only for Seedance 2.5/2.0.<br>AIGC 短剧/漫剧全流程 skill：剧本→资产→分镜→投喂→质检，纯提示词投喂 Seedance 2.5/2.0。 | 外部 Seedance 2.5/2.0（纯提示词） | `openclaw skills install ./short-drama-director --as short-drama-director` (see upstream) | MIT |
| [UnderleveledBuilder/awesome-short-drama-skills](https://github.com/UnderleveledBuilder/awesome-short-drama-skills) | Curated index of AI short-drama/comic-drama skills plus a finder skill, pointing to Seedance/Kling/MiniMax generation routes.<br>AI 短剧/漫剧 Skill 精选索引加查找器 skill，指向 Seedance/可灵/MiniMax 等生成路线。 | 索引 + finder（Seedance / 可灵 / MiniMax） | `npx skills add UnderleveledBuilder/awesome-short-drama-skills` | CC0-1.0 |
| [andyhuo520/digital-human-koubo](https://github.com/andyhuo520/digital-human-koubo) | One photo + one line → full AI digital-human talk video: script, lip-synced host, captions, packaging, fully agent-automated.<br>一张照片加一句话，生成带 AI 数字人的完整口播视频（文案、对口型主播、字幕、包装全自动化）。 | Renoise MCP（Grok Video 1.5 / Wan 3.0）+ Remotion + ffmpeg | `git clone https://github.com/andyhuo520/digital-human-koubo.git`, copy skills/ to `~/.claude/skills/`, connect Renoise MCP | MIT |
| [0xsline/short-drama](https://github.com/0xsline/short-drama) | Short-drama script pipeline skill: topic selection → episodic scripts → self-check → compliance → overseas release, pure Markdown output.<br>短剧剧本全流程 skill：选题→分集→自检→合规→出海，纯 Markdown 剧本产出。 | 纯 Markdown 剧本（投喂外部生成模型） | `git clone https://github.com/0xsline/short-drama.git ~/.claude/skills/short-drama` | MIT |
| [zhanghao123vip/ai-manju-skills](https://github.com/zhanghao123vip/ai-manju-skills) | AI comic-drama full-pipeline skills across 21 genres, pure SKILL.md prompt output.<br>21 题材 AI 漫剧全流程 skill，纯 SKILL.md 提示词产出。 | 纯 SKILL.md 提示词（投喂外部生成模型） | Copy the skills/ folder into `~/.claude/skills/` (see upstream) | MIT |
| [smixs/visual-skills](https://github.com/smixs/visual-skills) | AI film-director skills — Murch-style dramaturgy, blocking, montage + exact prompt syntax for Seedance 2.5 / Kling 3.0 / Veo 3.1.<br>AI 导演技能：Murch 剪辑理论、走位、蒙太奇 + Seedance 2.5 / Kling 3.0 / Veo 3.1 精确提示词语法。 | 外部视频模型（提示词语法库） | `npx skills add smixs/visual-skills` | CC-BY-4.0 |
| [VanGong1999/screen-creative-skills](https://github.com/VanGong1999/screen-creative-skills) | 31 film/TV creative evaluation and planning agent skills, text-only planning output. Note: its README install link owner differs from the repo; follow upstream.<br>31 个影视创作评估/策划 agent skill，纯文本策划产出。注：其 README 安装链接 owner 与仓库不一致，以原仓库为准。 | 纯文本策划（影视前期） | See upstream README | MIT |
| [wuwangzhang1216/DirectorSKILL](https://github.com/wuwangzhang1216/DirectorSKILL) | AI filmmaking skill: shot lists, keyframe and video prompts, 10 director styles, prompts adapted for external models.<br>AI 电影制作 skill：分镜表、关键帧与视频提示词、10 种导演风格，提示词适配外部模型。 | 提示词适配外部视频模型 | `git clone https://github.com/wuwangzhang1216/DirectorSKILL.git ~/.claude/skills/cinematic-director` | MIT |

</details>

### ④ Prompt libraries

<details>
<summary><b>Expand 6 entries: what it does / stack or models / install or usage / license</b></summary>

| Repo | What it does | Stack / models | Install / usage | License |
| --- | --- | --- | --- | --- |
| [yihui-dev/awesome-opus5-5-videos](https://github.com/yihui-dev/awesome-opus5-5-videos) | Collection of hot Claude Opus 5.5 videos and the prompts behind them: 703 prompts, 418 live remakes, 100 curated picks (motion graphics 58, explainers 16, 3D 14, games 12).<br>Claude Opus 5.5 制作的热门视频及其背后提示词合集：703 条提示词、418 个在线复刻、100 条精选（动效 58、讲解 16、3D 14、游戏 12）。 | Claude Opus 5.5（代码视频提示词） | No install; copy a prompt into Claude Opus 5.5 to generate a renderable HTML file, or open the live remake on Skillry | MIT |
| [dexhunter/seedance2-skill](https://github.com/dexhunter/seedance2-skill) | Skill for generating high-quality Seedance 2.0 video prompts, with templates and cases, bilingual EN/ZH.<br>为即梦 Seedance 2.0 生成高质量视频提示词的 skill，含模板与案例，中英双语。 | 即梦 Seedance 2.0（提示词） | `npx skills add dexhunter/seedance2-skill` | MIT |
| [ai-boost/awesome-image-video-prompts](https://github.com/ai-boost/awesome-image-video-prompts) | Copy-paste image and video prompt collection with rendered results, sources and agent editing recipes; covers Seedance, MiniMax H3, Wan, Kling, with Veo/Sora in topics.<br>可直接复制的图像/视频提示词合集，附成片与来源、agent 剪辑配方；覆盖 Seedance、MiniMax H3、Wan、Kling，topics 含 Veo/Sora。 | Seedance / MiniMax H3 / Wan / Kling / Veo / Sora | No install; copy prompts into the target model | GPL-3.0 |
| [ZeroLu/awesome-seedance](https://github.com/ZeroLu/awesome-seedance) | High-fidelity Seedance 2.0 prompt and resource collection, bilingual/multilingual.<br>即梦 Seedance 2.0 高保真提示词与资源合集，双语/多语。 | 即梦 Seedance 2.0 | No install; copy prompts into Seedance | MIT |
| [LearnPrompt/awesome-seedance](https://github.com/LearnPrompt/awesome-seedance) | 1000+ Seedance cases with cross-model retests, templates and installable skills; mainly Seedance 2.5/2.0, retested on MiniMax H3/Grok. Code MIT, curation CC BY 4.0.<br>1000+ Seedance 案例、跨模型复测、模板与可安装 Skills；Seedance 2.5/2.0 为主，跨 MiniMax H3/Grok 复测。代码 MIT，策展内容 CC BY 4.0。 | Seedance 2.5/2.0，跨 MiniMax H3 / Grok | No install; copy case prompts, or install its skills (see upstream) | MIT + CC BY 4.0 |
| [YouMind-OpenLab/awesome-seedance-2-prompts](https://github.com/YouMind-OpenLab/awesome-seedance-2-prompts) | 2000+ curated Seedance 2.0 video prompts in English (German/Spanish translations available).<br>2000+ 即梦 Seedance 2.0 视频提示词精选，英文（另有德/西等译本）。 | 即梦 Seedance 2.0 | No install; copy prompts into Seedance | CC BY 4.0 |

</details>

## Installing a skill / using prompts

Most skill repos follow the common skills CLI convention:

```bash
npx skills add <owner>/<repo>
```

Other routes:

- Copy the skill directory into `~/.claude/skills/`
- Plugin form: `/plugin marketplace add <owner>/<repo>` in Claude Code, then `/plugin install <name>`
- If the upstream repo documents its own install command, follow upstream
- Prompt libraries need no install: open the repo, copy a prompt, paste it into the target model (Seedance, Kling, Veo, Sora, ...)

## Related lists

- [athemeroy/awesome-opus-5-5-videos](https://github.com/athemeroy/awesome-opus-5-5-videos) — provenance guide to 1000+ Opus 5.5 films (watch the films there)
- [opusvideo/awesome-claude-video](https://github.com/opusvideo/awesome-claude-video) — Opus 5.5 video & animation collection: demos, prompts, workflows (EN/ZH)
- [LeaddeOpenLab/awesome-opus-5-5-video-prompts](https://github.com/LeaddeOpenLab/awesome-opus-5-5-video-prompts) — Opus 5.5 video prompt collection (copy prompts there)
- [jacobbubu/claude-opus-5-5-js-animation-research](https://github.com/jacobbubu/claude-opus-5-5-js-animation-research) — 30 verified Opus 5.5 browser-animation cases ranked by X views
- [Amal-David/awesome-video-skills](https://github.com/Amal-David/awesome-video-skills) — video/motion skills index by model (Claude Code/Opus/Astra)
- [bilaldemirerr/opus-video-recipes](https://github.com/bilaldemirerr/opus-video-recipes) — Opus 5.5 in the wild: real MP4s + exact prompts + measured token costs (HyperFrames + Remotion)
- [2600th/game-with-ai-starter-pack](https://github.com/2600th/game-with-ai-starter-pack) — Opus 5.5 field guide: games/art/animation/3D/coded video prompts

## Contributing

PRs welcome — read [CONTRIBUTING.md](CONTRIBUTING.md) first. Short version: public repo, **500+ stars**, a video skill (with `SKILL.md` or plugin form and a stated open-source license) or a video prompt collection, **links only, no copied source**; new entries update both `README.md` and `README.en.md`.

## License & disclaimer

- This index is [MIT](LICENSE) licensed and contains no third-party code, only links and short descriptions.
- Not affiliated with Anthropic, OpenAI, Google, Kuaishou, ByteDance or others; Claude, Opus, Sora, Veo, Kling, Seedance etc. are trademarks of their owners.
- Each listed project keeps its own license; upstream always wins.
