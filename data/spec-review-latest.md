# ターゲットスペック見直し (2026-11-29)

- エンジン前提: llama.cpp (--n-cpu-moe / --moe-cache-mib / --ple) + Strata (Qwen MoE expert-streaming + SSD lookup table)
- 変更サマリ: llama.cpp v0.7.0のGPUエキスパートキャッシュ(--moe-cache-mib)と--ple対応をengine_basisに反映し、reviewed_atを2026-11-29へ更新した。また2026年11月時点のVRAM要件ガイドに基づき、all-in-vramの推奨VRAMを20GBから24GB(27B-35B Q4全展開基準)へ引き上げ、16GB時のターゲットモデル表記を14B-20B級中心に調整した。さらにStrataの対応GPU要件に合わせてsearch_targetのAMD候補をRX 7700 XT 12GBへ見直した。

## 拡張前提: 16GB→増設
- 16GB搭載機を安価に確保し、空きスロットに後日RAM増設して標準プロファイルへ到達する路線(増設前提・電源/スロット確認要)。12GB VRAMでも--n-cpu-moe等で35B級MoEを運用可能
- VRAM: 最小12GB / 推奨12GB・RAM: 最小16GB・CPU: 6コア以上・NVMe SSD 512GB以上(増設可・70-90GB超モデル格納用空き容量要確保)
- 想定モデル: 35B級MoE (Q4/部分オフロード) → RAM増設後にQwen3.8-Flash-Next級(125B MoE)
## 標準: MoEストリーミング運用
- Qwen3.8系125B級MoEをStrataやllama.cpp(--n-cpu-moe/--moe-cache-mib)で動かす構成。頻繁に使うエキスパートやキャッシュを12-16GB VRAMに置き、残りを64GB RAMとNVMe SSD(n-gram/lookup table)で捌く
- VRAM: 最小12GB / 推奨16GB・RAM: 最小64GB・CPU: 8コア以上・NVMe SSD 1TB以上
- 想定モデル: Qwen3.8-Flash-Next級 (125B MoE IQ3_XXS-IQ3_S), 35B級MoE
## 高速: フルGPU展開
- 14B-20B級(16GB VRAM)から27B-35B級MoE Q4(24GB VRAM)までをVRAMに全展開し高token/sで運用する構成。16GB構成では--moe-cache-mib併用で35B級も高速化可能
- VRAM: 最小16GB / 推奨24GB・RAM: 最小32GB・CPU: 6コア以上・NVMe SSD 1TB以上
- 想定モデル: 14B-20B級dense/MoE (16GB VRAM), 27B-35B級MoE Q4 (24GB VRAM推奨)

## 検索ターゲット
- GPU優先: RTX 3060 12GB / RTX 4060 Ti 16GB / RX 7700 XT 12GB (≥12GB, 推奨16GB)
- RAM階層: 16/32/64GB・価格上限: ¥110,000

## 根拠
- [How Much VRAM Do You Need for Local LLMs? 2026 Guide](https://www.llamabuilds.ai/guides/how-much-vram-do-you-need) (2026-10-26)
- [LLMHardware.io: Local LLM VRAM Calculator & GPU Buying Guide](https://llmhardware.io/) (2026-11-29)
- [Qwen3.8 Flash Next VRAM Requirements to Run Locally](https://vramglass.com/model/qwen/qwen3-8-flash-next) (2026-11-29)
- [Qwen3.8-Flash-Next: How to Run Locally](https://unsloth.ai/docs/models/qwen3.8-next) (2026-11-23)
- [Strata LLM Engine: Requirements, Setup and vs vLLM](https://vdf.ai/blog/strata-local-llm/) (2026-11-23)
- [Strata LLM: Setup and Benchmarks vs llama.cpp and Ollama](https://atomic.chat/blog/guides/strata-llm-inference-engine) (2026-11-29)
- [GitHub - ggilman/strata: Strata ai inference engine in docker](https://github.com/ggilman/strata) (2026-11-26)
- [Strata Local AI: Run Qwen3.8-Flash-Next on a Gaming PC](https://aitokenprice.com/guides/strata-local-ai) (2026-11-27)
- [llama.cpp v0.7.0 Adds a GPU Cache for CPU-Offloaded MoE Experts](https://blogs.a2techify.com/ai/engineering/2026/10/21/llama-cpp-moe-gpu-cache.html) (2026-10-30)
- [Run a model bigger than your VRAM with MoE expert offload](https://vramneeded.com/guides/moe-expert-offload/) (2026-11-21)
