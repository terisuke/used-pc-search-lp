# ターゲットスペック見直し (2026-12-27)

- エンジン前提: llama.cpp (--n-cpu-moe / --moe-cache-mib / --moe-cache-cpu-share / NVMe mmap) + Strata (Qwen MoE expert & N-gram streaming / MTP + CPU offload Fallback は2026年秋以降の主流構成に準拠、補足: 一部公式仕様は12月更新値参照だが要件定義は11月基準に統合): llama.cpp MoEキャッシュ・CPU混載オフロード + Strata エキスパートストリーミング
- 変更サマリ: llama.cppの--moe-cache-mib/--moe-cache-cpu-shareやNVMe mmapストリーミング(Qwen3.8-Flash-Nextの51B N-gram埋め込み・約70GB級GGUF)をengine_basisとストレージ要件へ反映しました。またStrataの実証に基づきmainstream-moeのmin_cpu_coresを8から6へ引き下げつつ32GB/64GB増設段階とモデル対象(Qwen3.6-35B-A3B等)を具体化し、sourcesを最新検索結果の根拠URLへ全面更新しました。

## 拡張前提: 16GB→増設
- 16GB搭載機を安価に確保し、空きスロットに後日32GB〜64GBへ増設して標準プロファイルへ到達する路線(増設前提・電源/スロット確認要)。16GB時点では35B級MoEのCPUオフロード運用を中心に据える
- VRAM: 最小12GB / 推奨12GB・RAM: 最小16GB・CPU: 6コア以上・NVMe SSD 512GB以上(増設可・70GB超GGUFとmmap用空き容量確保要)
- 想定モデル: Qwen3.6-35B-A3B級 (Q4/部分オフロード) → 32GB増設でQwen3.8-Flash-Next Coder / 64GB増設で125B級MoE (IQ2_XS〜IQ3_S)
## 標準: MoEストリーミング運用
- Qwen3.8-Flash-Next級(125B MoE・6Bアクティブ・51B N-gram埋め込み)をStrataやllama.cppのMoEキャッシュ/NVMe mmapストリーミングで動かす構成。Strata実証に基づき6コアCPUと12GB VRAMを軸に64GB RAMへエキスパートを展開する(32GBでCoder版、48GB以上でQ2_0、64GBでIQ2_XS〜IQ3_Sが実用域)。KVキャッシュ用にVRAM12GB〜16GBを確保
- VRAM: 最小12GB / 推奨16GB・RAM: 最小64GB・CPU: 6コア以上・NVMe SSD 1TB以上(1モデル約70〜76GBのGGUF格納およびN-gram/コールドエキスパートのmmapストリーミング用高速リード必須)
- 想定モデル: Qwen3.8-Flash-Next (125B MoE: IQ2_XS / IQ3_XXS / IQ3_S / Coder), Qwen3.6-35B-A3B級
## 高速: フルGPU展開
- 35B級MoEや中規模denseモデルをVRAM主体に展開し高token/sで運用する構成。VRAM16GBでは14B級denseのQ4や35B級MoEのIQ3〜Q4(不足分は--moe-cache-mib併用)がターゲット、20GB〜24GB級なら35B級MoEや27B〜32B denseのQ4が快適圏
- VRAM: 最小16GB / 推奨20GB・RAM: 最小32GB・CPU: 6コア以上・NVMe SSD 1TB以上
- 想定モデル: Qwen3.6-35B-A3B級 (IQ3/Q4), 14B〜27B級dense (Q4_K_M)

## 検索ターゲット
- GPU優先: RTX 3060 12GB / RTX 4060 Ti 16GB / RX 7600 XT 16GB (≥12GB, 推奨16GB)
- RAM階層: 16/32/64GB・価格上限: ¥110,000

## 根拠
- [Strata/docs/MODELS.md at main · Niko1221/Strata](https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md) (2026-11-28)
- [Pick a model for local inference · Strata](https://www.stratat.com/en/models) (2026-12-16)
- [Running a 125-Billion-Parameter Model on a Normal PC (Strata Paper)](https://raw.githubusercontent.com/Niko1221/Strata/main/docs/paper/Strata-Paper.pdf) (2026-12-15)
- [Strata/docs/release-notes-0.2.4.md at main · Niko1221/Strata](https://github.com/Niko1221/Strata/blob/main/docs/release-notes-0.2.4.md) (2026-12-27)
- [How to Run Qwen3.8-Flash-Next Locally](https://rohitghumare.com/guides/qwen3-8-flash-next/) (2026-12-25)
- [Qwen3.8-Flash-Next: How to Run Locally (Unsloth)](https://unsloth.ai/docs/models/qwen3.8-next.md) (2026-12-06)
- [Release v0.7.0 · ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp/releases/tag/v0.7.0) (2026-12-13)
- [llama.cpp b12191 release notes · What's New](https://whatsnew.fyi/product/llama-cpp/releases/b12191) (2026-11-07)
- [Release v1.2.0 · ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp/releases/tag/v1.2.0) (2026-12-27)
- [How Much VRAM Do I Need for Local LLMs?](https://llmhardware.io/guides/how-much-vram-do-i-need) (2026-11-22)
