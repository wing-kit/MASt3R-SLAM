### 文章九：Benchmark 與評測流程（約 10 分鐘）

本篇帶你一步步跑官方評測腳本（TUM / 7-Scenes / EuRoC / ETH3D），並解釋設定差異、輸出內容，以及如何用 `evo` 計算 APE（Absolute Pose Error）。若你剛完成前面八篇，這裡會把系統化驗證的最後一哩路補齊。

---

#### 1) 先備條件
- 已完成安裝與權重下載（見「文章一」）
- 已下載對應資料集（見 README 的 download scripts 或 `scripts/download_*.sh`）
- 安裝 evo 套件：

```bash
pip install evo --upgrade
```

---

#### 2) 評測設定檔（單執行緒 / 子採樣）
系統在評測時預設使用單執行緒與固定子採樣，確保可重現：

```yaml
# config/eval_calib.yaml
inherit: "config/base.yaml"
use_calib: True
single_thread: True
dataset:
  subsample: 2

# config/eval_no_calib.yaml
inherit: "config/base.yaml"
use_calib: False
single_thread: True
dataset:
  subsample: 2
```

ETH3D 額外覆寫：

```yaml
# config/eth3d.yaml
inherit: "config/eval_calib.yaml"
dataset:
  subsample: 1
  center_principle_point: False
reloc:
  strict: False
```

---

#### 3) 一鍵評測腳本（自動跑序列 + APE）
以下腳本會以 `--no-viz`、單執行緒模式跑完所有序列，並在最後用 `evo_ape` 與對應 groundtruth 計算 APE（`-as` 同時計算統計量）：

```bash
# TUM（有/無內參）
bash ./scripts/eval_tum.sh
bash ./scripts/eval_tum.sh --no-calib

# 7-Scenes（有/無內參）
bash ./scripts/eval_7_scenes.sh
bash ./scripts/eval_7_scenes.sh --no-calib

# EuRoC（有/無內參）
bash ./scripts/eval_euroc.sh
bash ./scripts/eval_euroc.sh --no-calib

# ETH3D（固定使用 eth3d.yaml）
bash ./scripts/eval_eth3d.sh
```

每個腳本的核心步驟可參考檔案內容，例如 TUM：

```bash
python main.py --dataset datasets/tum/<seq>/ --no-viz --save-as tum/calib/<seq> --config config/eval_calib.yaml
evo_ape tum datasets/tum/<seq>/groundtruth.txt logs/tum/calib/<seq>/<seq>.txt -as
```

---

#### 4) 產出與檔案結構
執行後會在 `logs/` 生成以下結構：

```
logs/
  tum/
    calib/<seq>/
      <seq>.txt       # 軌跡（timestamp + pose）
    no_calib/<seq>/
      <seq>.txt
  euroc/
    calib|no_calib/<seq>/
      <seq>.txt
  7-scenes/
    calib|no_calib/<scene>/
      <scene>.txt
  eth3d/
    <seq>/<seq>.txt
```

此外主程式也會在收尾時輸出重建：

```python
from mast3r_slam import evaluate as eval
eval.save_traj(save_dir, f"{seq_name}.txt", dataset.timestamps, keyframes)
eval.save_reconstruction(save_dir, f"{seq_name}.ply", keyframes, last_msg.C_conf_threshold)
eval.save_keyframes(save_dir / "keyframes" / seq_name, dataset.timestamps, keyframes)
```

你可以把 `.ply` 載入 Meshlab/CloudCompare 檢視點雲品質。

---

#### 5) 自訂評測：單序列、不同參數
若你想只跑單一序列，或替換部分參數：

```bash
# 單序列（TUM），無視覺化、另存命名
python main.py \
  --dataset datasets/tum/rgbd_dataset_freiburg1_desk/ \
  --no-viz \
  --save-as tum/custom/rgbd_dataset_freiburg1_desk \
  --config config/eval_calib.yaml

# 改為無內參
python main.py --dataset ... --no-viz --save-as tum/no_calib/... --config config/eval_no_calib.yaml
```

常見變更：
- 提高 `dataset.subsample` 以更快跑完（但精度可能下降）
- 調整 `tracking/local_opt` 的 `max_iters` 或 `sigma_*` 以測試穩定性

---

#### 6) APE 結果解讀
`evo_ape` 會輸出 RMSE/mean/median/std/max 等統計值。你可以使用 `--plot` 產生圖像或 `--save_results` 存 JSON：

```bash
evo_ape tum <gt.txt> <est.txt> -as --plot --plot_mode xyz --save_results ape.json
```

建議將不同設定的結果彙整成表格，方便比較（例如 calib vs no-calib、不同 subsample、不同 sigma_*）。

---

#### 7) 常見問題
- OOM 或跑太慢：提高 `subsample`、關閉視覺化、確保使用 GPU。
- 軌跡飄移：增加關鍵幀密度（降低 `match_frac_thresh`）、使用 `use_calib=True`。
- APE 超高：確認時間同步與座標系（TUM 格式、時間戳精度）。

---

#### 8) 結語
完成本篇後，你已能批次重現主要基準數據，並以 APE 與重建點雲檔檢查系統表現。建議建立自動化表格彙整 pipeline，以便長期追蹤最佳化進展。

