# ruigo-skills

AIエージェント用スキルの束（83本）。各フォルダが1スキルで、フォルダごと自分の skills ディレクトリに入れれば使えます。

## 使い方

1. このリポジトリを clone するか ZIP でダウンロード
2. 使いたいスキルのフォルダを、自分の環境の skills フォルダへコピー
3. スキルによっては API キーや追加のセットアップが要るものがあります（各 SKILL.md を参照）

## 注意

- 各スキルのライセンスは元の配布元に従います（フォルダ内の LICENSE を参照）
- 一部のスキルは作成者の運用ルールをそのまま含みます。自環境に合わせて書き換えてください
- スクリプトを含むスキルがあります。実行前に中身を確認してください

## スキル一覧

| スキル | 概要 |
|---|---|
| ad-library-teardown | Use when the user wants to analyze active ads from Meta/Facebook, Google, or LinkedIn ad libraries; tear down  |
| audience-research | Use when the user wants to evaluate a creator, influencer, or brand audience using public profile signals, Tik |
| better-accessibility | Reviews and fixes keyboard and focus behavior, ARIA, accessible names, forms, screen-reader announcements, mot |
| better-colors | Builds and checks color systems by generating palettes, naming semantic tokens, converting between formats and |
| better-layout | Sets grouping, alignment, reading order, responsive structure and room for translated text, so a layout holds  |
| better-motion | Decides what should animate and builds it, with exact values for duration, easing, scale and distance and reci |
| better-typography | Sets and reviews how text renders, from the type scale and spacing to font features, wrapping, truncation and  |
| better-ui | Polishes surfaces and icons with exact values for border radius, optical alignment, shadows and icon states. |
| blender-addon-development | Write Blender 5.3 add-ons as extensions - blender_manifest.toml, operators/panels/menus/property groups/prefer |
| blender-animation | Animation in Blender 5.3 - slotted/layered actions and the channelbag API, Python keyframing, F-curves, game l |
| blender-asset-qa | Mandatory review gate for any mesh or asset created or edited in Blender. Detects z-fighting, floating/detache |
| blender-character-rigging | Character rigging in Blender 5.3 - Rigify metarig fit/generate, bone naming/roll/collections, DEF/MCH/control  |
| blender-clothing | Game clothing in Blender 5.3 - garments from body regions (ease offset, thickness), skin-weight transfer, hidi |
| blender-core | Foundation for any Blender 5.2+ task an agent drives - running bpy via MCP (live) or headless CLI, context ove |
| blender-environment-kits | Game environments in Blender 5.3 - terrain from noise or heightmaps (erosion, terraces, play areas, slope/heig |
| blender-export-pipelines | Export from Blender 5.3 with verified presets - Roblox (FBX/glTF, cages, R15, SurfaceAppearance), Unity (FBX,  |
| blender-facial-shapekeys | Facial rigs and shape keys in Blender 5.3 - ARKit 52 blendshapes, visemes for lip-sync, sculpting expressions, |
| blender-game-optimization | Optimize Blender assets for real-time engines - triangle/material/texture/bone budgets per platform (mobile, R |
| blender-geometry-nodes | Geometry Nodes in Blender 5.3 - fields, domains, attributes, instancing, zones (simulation/repeat/for-each), c |
| blender-hair-grooming | Hair and fur in Blender 5.3 - hair curves on a surface, guides + interpolated children with the bundled hair n |
| blender-hardsurface-modeling | Hard-surface and prop modeling in Blender 5.3 - blockout-to-detail flow, non-destructive modifier stacks (Mirr |
| blender-lighting-lookdev | Lighting, cameras and look-dev in Blender 5.3 - studio 3-point and product lighting, HDRI environments, sun/sk |
| blender-pbr-materials | Physically based materials in Blender 5.3 - metal/roughness rules, Principled BSDF inputs, color spaces (sRGB  |
| blender-pipeline-automation | Automate Blender 5.3 at scale - headless CLI flags, batch convert/inventory/run-any-skill-script over folders  |
| blender-rendering | Render with Blender 5.3 Cycles/EEVEE/Workbench - quality presets, GPU setup, adaptive sampling, denoising, lig |
| blender-retopology-uv | Retopology and UVs in Blender 5.3 - auto retopo (Quadriflow, Decimate, planar), deformation edge flow, seams,  |
| blender-scene-setup | Set up and audit Blender scenes the way studios do - units and real-world scale, collection layout, naming con |
| blender-sculpting | Sculpting in Blender 5.3 - base-to-detail workflow, voxel remesh, dyntopo, multires, 5.x brush types, masks/fa |
| blender-simulation | Physics in Blender 5.3 - rigid bodies (density mass, shapes, bake to keys), classic cloth presets and pinning, |
| blender-stylized-npr | Stylized / NPR looks in Blender 5.3 - toon and cel shading (bands, shadow tint, rim, hard specular), anime fac |
| blender-texture-baking | Bake texture maps in Blender 5.3 Cycles - high-to-low normal maps with cage/extrusion, AO, curvature, ID, thic |
| blender-texturing | Texture authoring in Blender 5.3 - smart-material layers (edge wear, cavity grime, dust, rust, roughness break |
| blender-time-of-day | Time of day and atmosphere in Blender 5.3 - measured sky + sun for dawn, morning, noon, golden hour, sunset, b |
| blender-video-editing | Video in Blender 5.3 - Video Sequencer edits from Python (clips, image sequences, crossfades, titles, music fa |
| blender-weather-fx | Weather effects in Blender 5.3 - looping Geometry Nodes rain, snow, dust, ash and embers with ground hits and  |
| blender-workflow-recipes | End-to-end Blender 5.3 playbooks chaining the blender-* skills with QA gates - game props (mid-poly, high-to-l |
| browser_account_identity_check | Browser Account Identity Check |
| canonical_faq_source_first | Canonical FAQ Source First |
| code-review-and-quality | Conducts multi-axis code review. Use before merging any change. Use when reviewing code written by yourself, a |
| comment-mining | Use when the user wants to mine comments and replies for audience reactions, customer language, questions, obj |
| competitor-social-research | Use when the user wants to research competitors' social media strategy, compare brands or creators, find what  |
| content-repurposing | Use when the user wants to turn public social videos, transcripts, posts, or creator research into reusable co |
| copywriting | When the user wants to write or rewrite page copy (homepage, landing, pricing, feature), or asks which headlin |
| creator-profile-teardown | Use when the user wants to analyze a creator, influencer, founder, or brand social account and understand posi |
| customer_message_send_approval | Customer Message Send Approval |
| debugging-and-error-recovery | Guides systematic root-cause debugging. Use when tests fail, builds break, something that worked yesterday bro |
| design-textbook | UI/UX design foundations textbook (CRAP, Gestalt, spacing, typography incl. Japanese, color/WCAG, mobile thumb |
| diagram-design | Create branded architecture, architecture delta, IT current-state, flowchart, sequence, state machine, ER/data |
| doc-coauthoring | Guide users through a structured workflow for co-authoring documentation. Use when user wants to write documen |
| explicit_post_approval | Explicit Post Approval |
| git-workflow-and-versioning | Structures git workflow practices. Use when making any code change. Use when committing, branching, resolving  |
| hallmark | Design skill for websites and new pages that look designed, not generated. Use when the user asks to build or  |
| imogui | / |
| imozuru | / |
| impeccable | Use when the user wants to design, redesign, shape, critique, audit, polish, simplify, harden, animate, or oth |
| influencer-prospecting | Use when the user wants to find creators, influencers, affiliates, or social accounts in a niche for outreach, |
| last30days | Research the last 30 days; doctor diagnoses broken sources. |
| live_listing_verification | Live Listing Verification |
| mcp-builder | Guide for creating high-quality MCP (Model Context Protocol) servers that enable LLMs to interact with externa |
| memory_token_cleanup | メモリ・トークンダイエット。毎回読み込まれるメモリファイル（MEMORY.md、SOUL.md、USER.md、IDENTITY.md、AGENTS.md など）の文字数を、行動が変わらない範囲で削減しトークン消費を抑え |
| muse_video_prompting | Muse Video Prompting — 動画生成プロンプトと一貫性の型 |
| outlier-post-finder | Use when the user wants to find posts, videos, reels, shorts, tweets, or social content that overperformed ver |
| pptx | Use this skill any time a .pptx or .potx file is involved in any way — as input, output, or both. This include |
| product-demand-research | Use when the user wants to validate a product idea, find pain points, mine demand signals, discover objections |
| production_path_verification | Production Path Verification |
| questioned_scheduled_post_guard | Questioned Scheduled Posts |
| remotion-best-practices | Router for all Remotion skills |
| revised_preview_unique_filename | Revised Preview Delivery |
| scheduled_post_content_recheck | Scheduled Post Content Recheck |
| scrapecreators-api | >- |
| scrolltide-ai-studio | Build scroll-driven websites (pinned scroll films, layered parallax scenes, paths that draw themselves, sidewa |
| security-and-hardening | Hardens code against vulnerabilities. Use when auditing an input handler for vulnerabilities, when handling us |
| security-audit | Security guidance and vulnerability review for codebases, APIs, services, CLI tools, libraries, and daemons. U |
| shared_quota_polling_guard | Shared Quota Polling Guard |
| short_form_video_production | Short-Form Video Production |
| social-listening-brief | Use when the user wants a social listening report about what people are saying about a brand, person, product, |
| social_post_publish_guards | Social Post Publish Guards |
| supplied_video_analysis | Analyze a Supplied Video Before You Advise on It |
| test-driven-development | Drives development with tests using the red-green-refactor loop. Use when implementing any logic, fixing any b |
| transcript-intelligence | Use when the user wants to summarize, analyze, or repurpose transcripts from TikTok, Instagram, YouTube, Faceb |
| trend-discovery | Use when the user wants to discover trending social topics, hashtags, sounds, posts, reels, shorts, creators,  |
| verify_before_claiming_absence | Verify Before Claiming an Absence |
| webapp-testing | Toolkit for interacting with and testing local web applications using Playwright. Supports verifying frontend  |
