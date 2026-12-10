# MAPS-GAN：MIST HER2 / BCI 位置项消融溯源

## 范围与记录规则

本页对应用户提供的 MAPS-GAN 表格截图（2026-12-10 对话附件，文件名 `codex-clipboard-bb1a3356-5e23-435c-a76d-31112f18dc56.png`）。只记录截图数据、可核实的本地指标来源、训练轮次和本地权重位置；截图中的数值按原样抄录，不据此选择正式结果。仓库不包含权重或图片。

截图的共同配置：CGA 勾选；BES 局部 DAB 表达分布=1、局部 DAB 总量=1；2CDM 原颜色=1、可靠区域均值=0.5、可靠最差区域=0.5。三行只改变 BES 位置项：0、0.1、0.5。截图给出的 MIST HER2 / BCI 指标如下（顺序 SSIM、PSNR、FID、Rave）：

| BES 位置项 | MIST HER2（截图） | BCI（截图） |
|---:|---|---|
| 0 | 0.194 / 14.580 / 41.552 / 0.852 | 0.490 / 17.265 / 56.437 / 0.677 |
| 0.1 | 0.208 / 14.787 / 41.005 / 0.843 | 0.508 / 17.768 / 54.618 / 0.653 |
| 0.5 | 0.203 / 14.786 / 42.013 / 0.837 | 0.461 / 18.545 / 55.743 / 0.283 |

## 逐行溯源

### BES 位置项 0

**MIST HER2：已找到 epoch 50 指标来源。** 本地完整指标文件：

`D:\xuniranse\MIST\HER2-003\HER2\HER2_MAPS_V3_ORIGINAL_POSITION_OFF_20261106\maps_v3_original_mist_position_off_40plus10_seed1234\eval_epoch50_val1000_20261107\metrics.json`

SHA-256：`44b64bf53e6ac7b02b9be54516ab03234128b09bcc4d0daf5459efcce26d160c`。测试 1,000 对，native 1024×1024。完整本地 SSIM=0.1938638293、PSNR=14.5804458361、FID=41.5515303967，与截图三位小数一致。权重：

`D:\xuniranse\MIST\HER2-003\HER2\HER2_MAPS_V3_ORIGINAL_POSITION_OFF_20261106\maps_v3_original_mist_position_off_40plus10_seed1234\50_net_G.pth`

权重 SHA-256：`4f13196b7bae24d52a7d5e6984b77a5677c3a1ca69b949a0aa20b2023ab3e173`。本地 `R_content_gray` 均值为 0.8598561954；另有 `R_ave_proxy=0.8532755050`，它不是截图 Rave 的精确复现或直接 Fiji 值。截图 Rave=0.852 仍单独照录。

**BCI：未找到能对应截图第一行的本地完整指标三元组及权重来源。** 截图数值保持为截图记录，不能据此确定轮次或权重。

### BES 位置项 0.1

**MIST HER2：已找到 epoch 50 指标来源。** 本地完整指标文件：

`D:\xuniranse\MIST\HER2-003\HER2\HER2_MAPS_BES_CDM_V3_40plus10_20261030\eval_epoch50_val1000_20261031\epoch50_val1000_metrics.json`

SHA-256：`17a6c12086ed58449f4a00efd84666d42e9386f8f94b5f2614b2f384881cb07a`。测试 1,000 对；本地 SSIM=0.2079951644、PSNR=14.7868241693、FID=41.0052783353，与截图三位小数一致。权重：

`D:\xuniranse\MIST\HER2-003\HER2\HER2_MAPS_BES_CDM_V3_40plus10_20261030\maps_v3_40plus10_seed1234\50_net_G.pth`

权重 SHA-256：`e590dacc156698b00b4107b9da8bc5c6c422a2b646638caa3202ba516cb0ab02`。本地这一轮的原生指标文件没有计算 R_ave；截图 Rave=0.843 作为截图值保留，不为它指定未经核实的本地源。

该同配置训练目录中已核实的其他 native-1024 轮次如下。以下路径为评估快照中的权重副本；这些轮次与 epoch 50 分开记录，不替代截图对应轮次：

| 轮次 | 本地 SSIM / PSNR / FID | 指标文件（相对同一训练根目录） | 评估权重副本 | 指标文件 SHA-256 | 权重 SHA-256 |
|---:|---|---|---|---|---|
| 40 | 0.2308333118 / 15.0670111914 / 52.4287363204 | `eval_epoch40_val1000_20261101/epoch40_val1000_metrics.json` | `eval_epoch40_val1000_20261101/checkpoints/maps_v3_epoch40_eval/40_net_G.pth` | `25f92c9568e9b5afb6b5e6688fb6b624ecc428ecdf94253d0c05a412be6c2677` | `7e290a3996ec5e1a3bc3c4455e477e850403356434f1734dfad33782322dc931` |
| 41 | 0.1876423406 / 14.1506660040 / 60.8111588469 | `eval_epoch41_val1000_20261031/epoch41_val1000_metrics.json` | `eval_epoch41_val1000_20261031/checkpoints/maps_v3_epoch41_eval/41_net_G.pth` | `d14a1016673c0d1df4922d4cdaca9666f2422642412c5f3547ff2819542f5852` | `316b7150880a5f8344aabeec521f9319254c89cedaf27a9ff117cb409c34d556` |
| 45 | 0.2051669692 / 14.7884140942 / 41.4250634922 | `eval_epoch45_val1000_20261101/epoch45_val1000_metrics.json` | `eval_epoch45_val1000_20261101/checkpoints/maps_v3_epoch45_eval/45_net_G.pth` | `4ac7789beab2e091f3cad6272884d1833effd14ad95b12b07612ad902d091d58` | `1a189919ea3839430d17f9e968732fcf0962c7642135d52c5eb4c494e16a3b4a` |
| 46 | 0.1816951670 / 14.3775179704 / 46.0422891864 | `eval_epoch46_val1000_20261031/epoch46_val1000_metrics.json` | `eval_epoch46_val1000_20261031/checkpoints/maps_v3_epoch46_eval/46_net_G.pth` | `01425302987b137c93408fdfb2e03b797517eb725209ebe3729a19a9ae9574e5` | `ceb2c301cd3c1ef44c242775768710ed54edbab034c40b55120fbc7b06d61857` |
| 50 | 0.2079951644 / 14.7868241693 / 41.0052783353 | `eval_epoch50_val1000_20261031/epoch50_val1000_metrics.json` | 训练目录 `maps_v3_40plus10_seed1234/50_net_G.pth` | `17a6c12086ed58449f4a00efd84666d42e9386f8f94b5f2614b2f384881cb07a` | `e590dacc156698b00b4107b9da8bc5c6c422a2b646638caa3202ba516cb0ab02` |

训练根目录：`D:\xuniranse\MIST\HER2-003\HER2\HER2_MAPS_BES_CDM_V3_40plus10_20261030`。该目录还发现 center-512 的 epoch 50 评估；因推理几何不同，不列入上表的 native-1024 轮次。

**BCI：本地 epoch 50 指标三元组与截图相符，但其来源权重不纳入可用溯源。** 指标文件：

`D:\xuniranse\BCI\BCI_HER2_ABMIL_20261110\source_maps_v3_a037\reproducibility\results\bci_v3_epoch50_20261101\metrics.json`

SHA-256：`8ac3045e50631fb67d2ca5595ca39a6048fac6276f4fd4c76ef1d2c9a1157444`。本地 SSIM=0.5084937472、PSNR=17.7682884343、FID=54.6175837133，测试 977 张。相邻 `run_manifest.json` 将原权重来源指向受限挂载；按既有来源限制，不复用或认可该权重，因此此处只记录本地历史指标文件的存在及截图数值对应关系，不给出权重路径或哈希，也不将其标作经批准权重的结果。截图 Rave=0.653；在该本地指标来源中未核实到 Rave。

### BES 位置项 0.5

**MIST HER2：epoch 50 指标候选已找到，PSNR 截图值与本地值末位略有差别。** 本地完整指标文件：

`D:\xuniranse\MIST\HER2-003\HER2\HER2_MAPS_BES_CDM_V3_POSITION_W0P5_20261105\eval_epoch50_native1024\image_metrics.json`

SHA-256：`fd8b4766eeaa108c0fd7dbd9e32b10637a7087ff55179c8514082262ba962525`。测试 1,000 对，native 1024×1024。本地 SSIM=0.2031986378、PSNR=14.7875278333、FID=42.0130158646；截图是 0.203 / 14.786 / 42.013。权重：

`D:\xuniranse\MIST\HER2-003\HER2\HER2_MAPS_BES_CDM_V3_POSITION_W0P5_20261105\maps_v3_position_w0p5_40plus10_seed1234\50_net_G.pth`

权重 SHA-256：`1742941a828deb1142546308d1ac7f9e9a0c3f8f39c8a8d61cf9aa2cc15e4fc3`。该轮本地保存的是 `R_content_gray=0.8496025027`，不是 R_ave；截图 Rave=0.837 单独保留。

**BCI：本地 epoch 50 指标候选的 SSIM/PSNR/FID 与截图三位小数相符，但训练配置不相符。** 本地指标文件：

`D:\xuniranse\MAPS-V3\BCI_MAPS_CGA_UNIFORM_BES1_1_0_CDM2_REL1_0P5_0P5_40PLUS10_SEED1234_20261127\eval_epoch50_native1024_fixed977_20261128_retry1\metrics_verified_native1024.json`

SHA-256：`2ca554adcd004514afd39976d68e33a642211c13680814d952a1ab2573e5524d`。测试 977 张；本地 SSIM=0.4614117966、PSNR=18.5446062924、FID=55.7426062437。候选权重：

`D:\xuniranse\MAPS-V3\BCI_MAPS_CGA_UNIFORM_BES1_1_0_CDM2_REL1_0P5_0P5_40PLUS10_SEED1234_20261127\checkpoints\maps_v3_bci_cga_uniform_bes1_1_0_cdm2_rel1_0p5_0p5_40plus10_seed1234_20261127\50_net_G.pth`

权重 SHA-256：`4753e49bc822c5c12d9ee7699529f83b17ab188c71c8db4c54efe929418a9807`。候选 `run_manifest.json` 记载 BES 请求值为 `[1,1,0]`（位置项为 0），CGA 使用 uniform assignment，CDM outer=2、相对内部权重 `[1,0.5,0.5]`。截图配置是 BES `[1,1,0.5]` 且 CDM 显示 `[1,0.5,0.5]`；因此当前只能称“指标相符的不同配置候选”，不能称截图所列配置的权重来源。候选本地直接 Fiji Rave 复核值为 0.6048228706（文件 `eval_epoch50_native1024_fixed977_20261128_retry1/rave_recheck_20261209/rave_metrics_verified_recheck.json`）；截图 Rave=0.283，二者分开保存，未找到足以解释差别的同口径证据。

## 尚未闭合的对应关系

- BCI 位置项 0：本地完整指标源和权重未找到。
- BCI 位置项 0.1：指标数值找到，但关联的历史权重来源受限，不作为可用权重溯源。
- BCI 位置项 0.5：指标值找到相符候选，但候选配置位置项为 0，与截图配置不一致。
- MIST 各行截图的 Rave 值均已原样登记；仅位置项 0 行找到相近的 Rave proxy，其他行没有核实到本地可比 Rave 源。proxy、`R_content_gray` 和直接 Fiji Rave 不是同一指标，不互相替代。

本页记录的是证据对应状态，不判断哪组应作为正式结果。
