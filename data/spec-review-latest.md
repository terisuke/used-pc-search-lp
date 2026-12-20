# ターゲットスペック見直し (2026-12-20)

- エンジン前提: llama.cpp (--n-cpu-moe / --moe-cache-mib / --moe-cache-cpu-share) + Strata (Qwen MoE expert-streaming / NVMe mmap)
- 変更サマリ: llama.cppのMoE GPUキャッシュ(--moe-cache-mib / --moe-cache-cpu-share)とQwen3.8-Flash-NextのN-gram埋め込みNVMe mmap要件をengine_basisおよびmainstream-moeに反映し、出典を最新検索結果へ更新しました。また、35B級MoE(Q4)のフルGPU展開には24GB VRAMが妥当という最新計測に基づき、all-in-vramのpreferred_vram_gbを20から24へ引き上げ、16GB時のtarget_modelsを14B〜20B級dense・26B級MoEへ見直しました。

## 拡張前提: 16GB→増設
- 16GB搭載機を安価に確保し、空きスロットに後日増設して標準プロファイルへ到達する路線(増設前提・電源/スロット確認要)。初期はVRAM12GB+RAM16GBのハイブリッド配置で運用
- VRAM: 最小12GB / 推奨12GB・RAM: 最小16GB・CPU: 6コア以上・NVMe SSD 512GB以上(増設可・mmap高速読込対応推奨)
- 想定モデル: 14B級dense / 35B級MoE (Q4・MoEオフロード) → 増設後に125B級MoE
## 標準: MoEストリーミング運用
- Qwen3.8-Flash-Next (125B MoE)等をStrataやllama.cppのGPUエキスパートキャッシュ(--moe-cache-mib)とCPU/RAMオフロードで動かす構成。Coder系(32GB)やQ2_0(48GB)も動くがIQ2_XS〜IQ3_S推奨はRAM 64GB、PLE/N-gram埋め込み用に高速NVMeが必須
- VRAM: 最小12GB / 推奨16GB・RAM: 最小64GB・CPU: 8コア以上・NVMe SSD 1TB以上(モデル単体70〜111GB+mmap用)
- 想定モデル: Qwen3.8-Flash-Next級 (125B MoE: IQ2_XS〜IQ3_S / UD-Q4_K_XL), 35B級MoE
## 高速: フルGPU展開
- 14B〜20B級denseや26B級MoEを16GB VRAMに全展開、または24GB VRAMで35B級MoE(Q4)を全展開し高token/sで運用する構成
- VRAM: 最小16GB / 推奨24GB・RAM: 最小32GB・CPU: 6コア以上・NVMe SSD 1TB以上
- 想定モデル: 14B〜20B級dense / 26B級MoE (16GB時), 35B級MoE Q4 / 27B〜32B級dense (24GB時)

## 検索ターゲット
- GPU優先: RTX 3060 12GB / RTX 4060 Ti 16GB / RX 7600 XT 16GB (≥12GB, 推奨16GB)
- RAM階層: 16/32/64GB・価格上限: ¥110,000

## 根拠
- [How Much VRAM Do You Need for Local LLMs? 2026 Guide | Llama Builds](https://www.llamabuilds.ai/guides/how-much-vram-do-you-need) (2026-10-14)
- [How Much VRAM Do I Need for Local LLMs?](https://llmhardware.io/guides/how-much-vram-do-i-need) (2026-11-22)
- [How Much VRAM Do You Need for Local LLMs? (2026) | ModelFit](https://modelfit.io/blog/how-much-vram-for-llms/) (2026-10-22)
- [Qwen3.8-Flash-Next hardware requirements: VRAM, GPU and RAM](https://localrigcheck.com/qwen-3-8-flash-next/) (2026-11-05)
- [Strata/docs/MODELS.md at main · Niko1221/Strata](https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md) (2026)
- [Pick a model for local inference · Strata](https://www.stratat.com/en/models) (2026)
- [llama.cpp v0.7.0 release notes · What's New](https://whatsnew.fyi/product/llama-cpp/releases/v0.7.0) (2026-10-15)
- [llama.cpp b12191 release notes · What's New](https://whatsnew.fyi/product/llama-cpp/releases/b12191) (2026-11-07)
