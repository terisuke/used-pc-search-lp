# ターゲットスペック見直し (2026-12-06)

- エンジン前提: llama.cpp (--moe-cache-mib / --n-cpu-moe / --ple mmap) + Strata (Qwen MoE expert-streaming & SSD n-gram offload engine) 
- 変更サマリ: llama.cpp 1.0/v0.7.0でのVRAMエキスパートキャッシュ(--moe-cache-mib)導入およびQwen3.8-Flash-Nextのn-gramテーブルNVMe SSD mmap運用をengine_basisと各プロファイル説明へ反映しました。また最新VRAM実測に基づきall-in-vramの推奨VRAMを20GBから24GBへ引き上げ、16GB時の対象モデルを26B級MoE/14B級denseに整理しました。

## 拡張前提: 16GB→増設
- 16GB搭載機を安価に確保し、空きスロットに後日64GBへ増設して標準プロファイルへ到達する路線(増設前提・電源/スロット確認要・n-gram用の高速NVMe SSD推奨)。初期状態でも12GB VRAMとMoEオフロードで14B級denseや35B級MoEの一部が動作可能。
- VRAM: 最小12GB / 推奨12GB・RAM: 最小16GB・CPU: 6コア以上・NVMe SSD 512GB以上(増設・n-gram mmap推奨用可) 
- 想定モデル: 14B級dense / 26B〜35B級MoE (オフロード) → 増設後に125B級MoE
## 標準: MoEストリーミング運用
- Qwen3.8-Flash-Next (125B MoE, アクティブ6B)をStrataやllama.cppのVRAMエキスパートキャッシュ(--moe-cache-mib)で動かす構成。エキスパートを64GB RAMに、約29〜51GBのn-gramテーブルをNVMe SSDにmmap配置するため、RAM容量とNVMe速度が主戦力。
- VRAM: 最小12GB / 推奨16GB・RAM: 最小64GB・CPU: 8コア以上・NVMe SSD 1TB以上 (n-gramテーブルmmap用) 
- 想定モデル: Qwen3.8-Flash-Next級 (125B MoE), 35B級MoE
## 高速: フルGPU展開
- 中規模MoEやdenseモデルをVRAMに全展開し高token/sで運用する構成。16GB VRAMでは14B級denseや26B級MoE(IQ4_XS)が中心となり、30B〜35B級MoE(Q4)や27B級denseの全展開には24GB VRAMが推奨される。
- VRAM: 最小16GB / 推奨24GB・RAM: 最小32GB・CPU: 6コア以上・NVMe SSD 1TB以上
- 想定モデル: 14B級dense / 26B級MoE (16GB時), 30B〜35B級MoE・27B級dense (24GB時)

## 検索ターゲット
- GPU優先: RTX 3060 12GB / RTX 4060 Ti 16GB / RX 7600 XT 16GB (≥12GB, 推奨16GB)
- RAM階層: 16/32/64GB・価格上限: ¥110,000

## 根拠
- [How Much VRAM Do You Need for Local LLMs? 2026 Guide | Llama Builds](https://www.llamabuilds.ai/guides/how-much-vram-do-you-need) (2026-10-26)
- [How much VRAM do local LLMs need? GPU requirements for 8–32 GB (2026) | CanRun](https://canrunllm.com/guides/vram-requirements) (2026-11-27)
- [How Much VRAM Do You Need for Local LLMs? (2026) | ModelFit](https://modelfit.io/blog/how-much-vram-for-llms/) (2026-11-28)
- [How to Run Qwen3.8-Flash-Next Locally](https://aiengineeringfromscratch.com/guides/qwen3-8-flash-next) (2026-11-03)
- [How to Run Qwen3.8 Flash Next Locally | Atomic Chat](https://atomic.chat/blog/guides/how-to-run-qwen-3-8-flash-next-locally) (2026-12-05)
- [Strata Local AI: Run Qwen3.8-Flash-Next on a Gaming PC](https://aitokenprice.com/guides/strata-local-ai) (2026-12-06)
- [GitHub - Niko1221/Strata](https://github.com/Niko1221/Strata) (2026-12-06)
- [Strata backend (experimental) - LocalAI](https://localai.io/docs/features/strata/) (2026-11-07)
- [llama.cpp 1.0: MoE Offload Became a Cache Problem, Not a Flag](https://kartalio.com/kartaworld/pulse/llamacpp-1-0-moe-expert-cache-2026) (2026-12-06)
- [llama.cpp v0.7.0 MoE Cache: What the 2.2x Decode Claim Actually Delivers on Your GPU (2026) ](https://www.runaihome.com/blog/llama-cpp-v0-7-0-moe-cache-gpu-guide-2026/) (2026-12-04)
- [Run a model bigger than your VRAM with MoE expert offload](https://vramneeded.com/guides/moe-expert-offload/) (2026-11-21)
