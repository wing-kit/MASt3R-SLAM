### 文章二：主程式與狀態機（約 10 分鐘）

本篇帶你讀懂 `main.py` 如何調度整個系統：資料載入、MASt3R 模型、狀態機（INIT / TRACKING / RELOC）、後端最佳化與視覺化進程。若你不熟 SLAM 名詞，不必卡在定義，先把流程看懂、能修改參數並觀察影響即可。

---

#### 1) 啟動重點

`main.py` 入口會：
- 讀取設定（`config/base.yaml`）
- 建立共享狀態與關鍵幀容器（`SharedStates`, `SharedKeyframes`）
- 載入資料集（`load_dataset`）與 MASt3R 模型（`load_mast3r`）
- 啟動後端最佳化與視覺化兩個進程
- 進入主循環，依狀態處理每張影像

---

#### 2) 狀態機速覽

- INIT：
  - 對第一張影像做單張推論 `mast3r_inference_mono`；得到每像素 3D 點與信心。
  - 建立第一個關鍵幀，排入後端工作，狀態切換到 TRACKING。

- TRACKING：
  - 新影像與最新關鍵幀做非對稱匹配 `mast3r_match_asymmetric`。
  - 依匹配與信心（C、Q）篩選，解相對位姿（Sim3）。
  - 若覆蓋率或唯一性不足，將此影像升級為新關鍵幀，並通知後端做全域最佳化。
  - 若追蹤退化（匹配比例過低），切到 RELOC。

- RELOC：
  - 再跑單張推論填充描述子，送入檢索資料庫尋找匹配關鍵幀。
  - 若檢索成功且匹配充足，加入因子圖、觸發解算，回到 TRACKING。

---

#### 3) 小實驗：列印狀態轉移
你可以用下列方式在執行時快速觀察狀態切換（不改動核心邏輯）：

```bash
python main.py --dataset datasets/tum/rgbd_dataset_freiburg1_desk --config config/base.yaml | tee run.log
```

然後用簡單的 grep 檢索關鍵訊息（例如 `RELOCALIZING` 或 `FPS:`）：

```bash
rg -n "RELOCALIZING|FPS|Success! Relocalized|Skipped frame" run.log
```

---

#### 4) 視覺化進程與 UI
預設會啟動視覺化視窗（可用 `--no-viz` 關閉）。UI 支援：
- 切換跟隨相機、顯示所有點雲或僅目前幀
- 調整置信度門檻 `C_conf_threshold`
- 顯示關鍵幀連線（因子圖的邊）

這些都透過 `WindowMsg` 與共享記憶體在進程間同步。

---

#### 5) 參數修改與重跑
想測試狀態切換的敏感度，可以修改 `config/base.yaml`：

```bash
# 降低 TRACKING 的匹配門檻，可能更容易新增關鍵幀
perl -0777 -pe 's/match_frac_thresh: 0.333/match_frac_thresh: 0.25/g' -i config/base.yaml

# 降低 RELOC 的最小匹配比例（更容易成功重定位）
perl -0777 -pe 's/min_match_frac: 0.3/min_match_frac: 0.2/g' -i config/base.yaml
```

重新執行並觀察 log 與視覺化，即可體會狀態機對門檻的敏感度。

---

#### 6) 收斂檢查（基礎）
當出現追蹤失敗或反覆 RELOC，你可以：
- 提高影像品質（光線/曝光）
- 降低 `dataset.subsample`（更密的影格有時更穩）
- 使用內參模式（`use_calib: True` 並提供 `--calib`）以改善投影殘差

---

#### 7) 下一步
請繼續閱讀：
- 文章三：資料載入與相機內參
- 文章四：MASt3R 推論與匹配

