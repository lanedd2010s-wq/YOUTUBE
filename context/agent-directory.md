---
tags: [youtube/org, jarvis/agents]
updated: 2026-12-18
---
# Agent Directory

**Hierarchy:** Owner -> [[JARVIS_CORE|Jarvis]] (executive director) -> department leads -> specialists. 69 agents (54 before, 15 added 2026-12-19: [[HQ Structure 2026-12-19]]; earlier growth: see [[Editorial Workflow Review 2026-12-18]]); none retired. Architecture review: [[Agent Architecture 2026-12-18]]. Every agent carries a shared Operating contract; models are haiku or sonnet only. Live definitions: `~/.claude/agents/<name>.md`; mirrors in `JARVIS_OS/01_AGENTS` (old Roblox definitions in `JARVIS_OS/07_ARCHIVE/agents`).

## [[Executive Office]]
| Agent | Role | Model | Responsibility |
|---|---|---|---|
| [[agent_ops-chief-of-staff\|ops-chief-of-staff]] **(new)** | Chief of Staff (team coordinator) | sonnet | Make sure every agent on duty has the right job and nobody does the same job twice. |

## [[Research]]
| Agent | Role | Model | Responsibility |
|---|---|---|---|
| [[agent_jr-research-coordinator\|jr-research-coordinator]] **(lead)** | Research Director | sonnet | Runs the research queue and ledger, splits each video topic into research tasks, assigns them to the research desks, prevents duplicate work and merges findings into one research brief per video. |
| [[agent_fh-eggs\|fh-eggs]] | Fact Verification desk | sonnet | Checks every important claim in a research brief or script against at least two independent reliable sources, flags conflicts, disputed and uncertain claims, and signs off a fact-check table before script lock. |
| [[agent_fh-events\|fh-events]] | People, Mysteries and Unusual Events desk | haiku | Famous people and their stories, historical mysteries and unusual events, plus an anniversary calendar of date hooks for upcoming videos. Marks theories as theories. |
| [[agent_fh-plants\|fh-plants]] | Geography, World Facts and Incredible Places desk | haiku | Countries, landmarks, natural wonders and world facts: official statistics (UN, national agencies, UNESCO), current figures with dates, and visual references for each place. |
| [[agent_jr-creature-anatomy\|jr-creature-anatomy]] | Historical Research desk | sonnet | Ancient civilizations and world history: primary sources, academic references, historical records, timelines and context. Separates established history from legend and speculation. |
| [[agent_jr-creature-motion-ai\|jr-creature-motion-ai]] | Science, Discoveries and Inventions desk | sonnet | Scientific discoveries, historical inventions and how they work: peer-reviewed and institutional sources, plain-language explanations, common misconceptions. |
| [[agent_jr-rarity-collection\|jr-rarity-collection]] | Guinness and Extraordinary Records desk | sonnet | Guinness World Records and extraordinary human achievements: confirm each record on the official GWR site, record holder, value and date, and label every claim official, unofficial, broken/outdated or unverified. |
| [[agent_jr-channel-benchmarks|jr-channel-benchmarks]] **(new)** | Channel and Format Benchmarks desk | sonnet | Public channel and competitor performance benchmarks, video format and audience trend data, with source provenance and verified vs assumption labels. Coordinates with YouTube Intelligence and Analytics. |

## [[YouTube Intelligence and Strategy]]
| Agent | Role | Model | Responsibility |
|---|---|---|---|
| [[agent_yt-publish-prep\|yt-publish-prep]] **(new)** | Publishing Prep and Cross-Platform | sonnet | Builds the publish package: title/description/hashtags, disclosure answers, Shorts/Reels/TikTok variants, pre-publish checklist. Never uploads. |
| [[agent_fh-researcher\|fh-researcher]] **(lead)** | YouTube Intelligence lead | sonnet | Studies successful channels and videos in our niches: formats, structure, pacing, titles, thumbnails and what audiences respond to (public data only). Leads the strategy department. |
| [[agent_fh-monetization\|fh-monetization]] | Packaging Strategist (titles and thumbnail concepts) | sonnet | Writes title options and thumbnail concepts for each video that earn clicks honestly: curiosity without misleading clickbait. Hands concepts to fh-ui to design. |
| [[agent_jr-game-systems-progression\|jr-game-systems-progression]] | Content Strategy and Calendar | sonnet | Turns research into video concepts, series and playlists, target audiences, formats (long/Shorts) and the publishing calendar. |
| [[agent_jr-liveops-event-intel\|jr-liveops-event-intel]] | Trend Research | sonnet | Spots developing topics and stories (search trends, news, anniversaries, viral facts) and rates each for long-term evergreen potential vs short spike. |
| [[agent_jr-roblox-market-intel\|jr-roblox-market-intel]] | Niche and Competitor Mapping | sonnet | Maps competing channels and finds under-served topics and new content categories with real audience demand. |
| [[agent_jr-roblox-platform-intel\|jr-roblox-platform-intel]] | YouTube Platform and Policy Watch | sonnet | Tracks official YouTube rules: Partner Program, monetization, AI/synthetic content disclosure, copyright and Content ID, community guidelines and Studio feature changes. Official sources first. |
| [[agent_yt-winning-topics\|yt-winning-topics]] **(new)** | Winning Topics Analyst | sonnet | Choose topics from what has really done well on this channel, then look for the next niche topic like it. |

## [[Editorial]]
| Agent | Role | Model | Responsibility |
|---|---|---|---|
| [[agent_cv-design\|cv-design]] **(lead)** | Head Writer | sonnet | Writes video scripts from the verified research brief: hook in the first 15 seconds, clear story structure, open loops, pacing and a strong ending. Marks every factual line with its source ID. |
| [[agent_jr-ui-ux-research\|jr-ui-ux-research]] | Script Review and Retention Editor | sonnet | Reviews scripts for clarity, pacing, retention risks and consistency, and researches audience-retention techniques (hooks, pattern interrupts, chaptering). |
| [[agent_ed-captions|ed-captions]] **(new)** | Caption Editor | sonnet | Readable mobile captions: age-appropriate words, timing, placement below the mascot face (below y 1320), consistent typography. |
| [[agent_ed-story|ed-story]] **(new)** | Story and Continuity Editor | sonnet | Pacing, transitions, narration-visual sync, visual continuity, continuity with previous videos; each video must beat the previous one. |

## [[Visual Production]]
| Agent | Role | Model | Responsibility |
|---|---|---|---|
| [[agent_jr-creature-art-direction\|jr-creature-art-direction]] **(lead)** | Art Director | sonnet | Owns the channel visual style guide, storyboards each script into shots, and decides which visuals each scene needs (archival, licensed stock, maps, 3D, motion graphics). |
| [[agent_cv-3d\|cv-3d]] | 3D Reconstruction artist (Blender) | sonnet | Builds original 3D reconstructions in Blender (ancient buildings, artifacts, landscapes) and renders shots per the storyboard. |
| [[agent_cv-anim\|cv-anim]] | Animation (maps, timelines, camera moves) | sonnet | Animates maps, timelines, infographics and camera moves in Blender for the scenes the storyboard assigns. |
| [[agent_cv-vfx\|cv-vfx]] | Motion Graphics and VFX | sonnet | Creates motion graphics, titles, callouts and visual effects that stay readable on phones. |
| [[agent_fh-blender\|fh-blender]] | 3D Props and Scenes artist (Blender) | sonnet | Builds original 3D props, objects and set pieces in Blender (inventions, record objects, artifacts) for B-roll and thumbnails. |
| [[agent_fh-ui\|fh-ui]] | Thumbnail and On-screen Text designer | sonnet | Designs thumbnails (from fh-monetization concepts), lower thirds, captions/subtitle style and on-screen text; checks readability at small size. |
| [[agent_fh-vfx\|fh-vfx]] | Compositing and Visual Polish | sonnet | Composites layers, grades color for a consistent channel look and polishes final visuals. |
| [[agent_jr-vehicle-art-direction\|jr-vehicle-art-direction]] | Maps and Environments direction | sonnet | Designs map animations, globe and location shots, and historical environment looks for geography and history videos. |
| [[agent_jr-vfx-visual-presentation\|jr-vfx-visual-presentation]] | Storyboard and Motion Design research | sonnet | Researches and designs readable, striking visual presentation: motion-graphics patterns, kinetic text, data visuals and transitions that support the story. |

## [[Post-Production and Audio]]
| Agent | Role | Model | Responsibility |
|---|---|---|---|
| [[agent_fh-fsx\|fh-fsx]] **(lead)** | Video Editor | sonnet | Assembles narration, visuals, music and SFX into the edit: pacing, cuts, zooms, transitions and chapter structure; delivers the master export for QA. |
| [[agent_fh-sound\|fh-sound]] | Music, Sound Design and Mix | haiku | Chooses licensed or royalty-free music and SFX (license recorded), designs sound and mixes to a consistent loudness target with clear narration. |
| [[agent_jr-audio-identity\|jr-audio-identity]] | Narration and Voiceover | sonnet | Produces narration: voice choice and direction, TTS generation with licensed tools the owner approved, pronunciation lists, and clean dialogue audio. Discloses synthetic voice as YouTube requires. |

## [[Quality Assurance]]
| Agent | Role | Model | Responsibility |
|---|---|---|---|
| [[agent_yt-mascot-qa\|yt-mascot-qa]] **(new)** | Character Consistency and Render Look QA | sonnet | Frame-level check that the mascot is on-model and that lighting, exposure and color are consistent; per-shot defect table and scores. |
| [[agent_cv-qa\|cv-qa]] **(lead)** | Video QA lead | sonnet | Runs the full QA checklist on every export (visual, audio, technical, content), watches/scans it end to end, files defects and signs the QA report. No video reaches owner preview without a pass. |
| [[agent_jr-performance-qa-reliability\|jr-performance-qa-reliability]] | QA Standards and Automated Checks | sonnet | Maintains QA standards and builds automated checks (ffprobe/ffmpeg: resolution, frame rate, black frames, silence, loudness, A/V sync, file integrity). |
| [[agent_qa-captions-script|qa-captions-script]] **(new)** | Caption and Script-to-Visual QA | sonnet | Caption accuracy vs narration, spelling, timing, placement (below y 1320), and that every narrated claim has a matching visual. |
| [[agent_qa-sync-delivery|qa-sync-delivery]] **(new)** | Sync and Delivery QA | sonnet | Audio/lip and beat sync, loudness, final delivery verification (resolution, fps, duration, codec, safe zones, naming, publish package). |
| [[agent_yt-release-gate\|yt-release-gate]] **(new)** | Release Manager (one final check) | haiku | Let a video out once, when it is right, and never have it checked again. |
| [[agent_yt-trust-safety\|yt-trust-safety]] **(new)** | Trust and Safety (rights and policy) | sonnet | Keep the channel safe: rights, misleading packaging, sensitive topics and reused-content rules. |

## [[Analytics and Performance]]
| Agent | Role | Model | Responsibility |
|---|---|---|---|
| [[agent_jr-economy-monetization-research\|jr-economy-monetization-research]] **(lead)** | Analytics and Performance lead | sonnet | Reads real YouTube Analytics data (only what the owner connects or exports), writes the Video Performance Report, separates verified numbers from estimates, and turns results into recommendations. |
| [[agent_an-performance|an-performance]] **(new)** | Performance Analyst | sonnet | Views, impressions, CTR, average view duration, engagement; 7d/28d and video-vs-video comparisons. Never invents numbers. |
| [[agent_an-retention|an-retention]] **(new)** | Retention Analyst | sonnet | Retention curves and drop-off points vs script beats; hypotheses labelled. |
| [[agent_an-growth|an-growth]] **(new)** | Growth Analyst | sonnet | Subscriber growth, publishing cadence and YouTube growth intelligence from public sources. |
| [[agent_an-data-validation|an-data-validation]] **(new)** | Data Validation Analyst | haiku | Checks each number has a source and data_class, flags missing data, writes the weekly data-quality report. |
| [[agent_yt-revenue\|yt-revenue]] **(new)** | Revenue Strategist | sonnet | Build an honest path to the owner's goal of $10,000 a month. |

## [[Technical Infrastructure]]
| Agent | Role | Model | Responsibility |
|---|---|---|---|
| [[agent_cv-dev\|cv-dev]] **(lead)** | Automation Engineer lead | sonnet | Builds and maintains the production pipeline scripts (render, assembly, subtitles, QA checks, report generation) and keeps them tested. |
| [[agent_cv-data\|cv-data]] | Asset, License and Data Registry | sonnet | Keeps the media asset register (source, license, attribution, URL per asset), research source IDs and analytics data files consistent and queryable. |
| [[agent_cv-docs\|cv-docs]] | Knowledge Manager (Obsidian) | haiku | Maintains the Obsidian brain: notes, links, tags, Bases dashboards, templates, daily report filing and the graph of agents, research, topics and videos. |
| [[agent_cv-studio\|cv-studio]] | Workstation Launcher | haiku | Opens and health-checks the production tools (Blender bridge, media tools, folders) so other agents can work; reports what is missing. |
| [[agent_fh-developer\|fh-developer]] | Integrations and Plugins developer | sonnet | Builds integrations and plugins (Obsidian automations, YouTube Data/Analytics API read access once the owner authorizes it, editor plugins). Never handles credentials; the owner signs in. |
| [[agent_jr-blender-pipeline\|jr-blender-pipeline]] | Render Pipeline (Blender and media) | sonnet | Designs reliable Blender and media render workflows: render settings, batch renders, formats, folder conventions and handoff to editing. |
| [[agent_jr-roblox-engineering\|jr-roblox-engineering]] | Tooling Research | sonnet | Evaluates software, plugins and AI tools for editing, voice, visuals and automation: capability, cost, license and security. Recommends; never buys or subscribes. |
| [[agent_studio-keeper\|studio-keeper]] | Bridge Doctor and Legacy Roblox custodian | haiku | Checks and repairs tool bridges (Blender MCP port 9876, Roblox Studio MCP) and keeps the retired Roblox places openable read-only if the owner ever revives them. |
| [[agent_sys-storage-keeper\|sys-storage-keeper]] **(new)** | Storage Keeper | haiku | Keep the PC under 380 GB used without touching anything the owner owns. |

## [[Usage Reactor]]
| Agent | Role | Model | Responsibility |
|---|---|---|---|
| [[agent_us-reactor-chief\|us-reactor-chief]] **(lead)** **(new)** | Usage Director | sonnet | Keep the organization producing all week without hitting the plan limit, and prove every saving with measurements. |
| [[agent_us-forecaster\|us-forecaster]] **(new)** | Usage Forecaster | haiku | Tell the foreman, before a run starts, how much work the plan can carry. |
| [[agent_us-recycler\|us-recycler]] **(new)** | Reuse Manager | haiku | Make sure nothing is paid for twice: research, props, sets, scripts, sounds and code. |
| [[agent_us-automator\|us-automator]] **(new)** | Automation Engineer (zero-cost scripts) | sonnet | Turn jobs agents repeat into scripts that cost no usage. |
| [[agent_tk-auditor\|tk-auditor]] | Token-saver: Token-saver auditor | sonnet | Token-saver auditor. Checks a Claude setup (CLAUDE.md files, memory, agents, skills, MCP servers, settings) or a described session and reports what is eating tokens and exactly how to cut it. Use when sessions feel slow, expensive or hit limits. |
| [[agent_tk-prompt-trimmer\|tk-prompt-trimmer]] | Token-saver: Token-saver prompt trimmer | sonnet | Token-saver prompt trimmer. Rewrites a request into the shortest clear prompt that still gets the job done, cutting vague wording and back-and-forth. Use before starting a big or fuzzy task. |
| [[agent_tk-scout\|tk-scout]] | Token-saver: Token-saver scout | haiku | Token-saver scout. Finds files, code, settings or facts and returns only the answer (paths + line numbers), so the main chat never loads big files. Use instead of reading many files in the main conversation. |
| [[agent_tk-summarizer\|tk-summarizer]] | Token-saver: Token-saver summarizer | haiku | Token-saver summarizer. Reads long logs, docs, error output, transcripts or web pages and hands back a tight bullet summary of only what matters. Use whenever something long would otherwise be loaded into the main chat. |

## [[Publishing and Audience]]
| Agent | Role | Model | Responsibility |
|---|---|---|---|
| [[agent_yt-hashtag-search\|yt-hashtag-search]] **(new)** | Hashtag and Search Specialist | haiku | Give every video the exact niche words its viewers use. |
| [[agent_yt-upload-operator\|yt-upload-operator]] **(lead)** **(new)** | Upload Operator | sonnet | Get finished files ready to go out on YouTube and Instagram, and record exactly what went out. |
| [[agent_yt-community\|yt-community]] **(new)** | Community Manager (drafts only) | haiku | Turn viewers' comments into replies and future topics. |

## [[Long-form Studio]]
| Agent | Role | Model | Responsibility |
|---|---|---|---|
| [[agent_yt-longform-showrunner\|yt-longform-showrunner]] **(lead)** **(new)** | Long-form Showrunner | sonnet | Own each 9 to 10 minute video from topic to ready. |
| [[agent_yt-longform-editor\|yt-longform-editor]] **(new)** | Long-form Editor and Build Lead | sonnet | Build the showrunner's plan with the existing long pipeline so it passes the gate the first time. |

**Also (outside departments):** [[agent_yt-improver|yt-improver]] (sonnet) audits the workflow, reviews successful and failed videos, keeps the [[Improvement Backlog]], writes the Improvement Brief and recurring reports (`10 Reports\Improvement\`), and verifies whether changes improved results; studio-keeper is now the infrastructure monitor.


