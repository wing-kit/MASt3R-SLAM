### 文章八：視覺化與多程序（約 10 分鐘）

本篇解說 `mast3r_slam/visualization.py` 與主程式中的多程序溝通。你將學會如何利用 UI 快速觀察與除錯，以及在純伺服器環境下改用 `--no-viz`。

---

#### 1) 啟動與關閉視覺化

```bash
# 預設開啟視覺化
python main.py --dataset <path> --config config/base.yaml

# 關閉視覺化（例如遠端伺服器無顯示）
python main.py --dataset <path> --config config/base.yaml --no-viz
```

---

#### 2) UI 功能速覽
- 跟隨相機、顯示/隱藏所有關鍵幀點雲
- 顯示關鍵幀間邊（綠線）
- 調整 `C_conf_threshold` 濾除低信心點
- 切換不同著色 shader（surfel/triangle）

練習：在同一段序列中，嘗試不同 `C_conf_threshold`，觀察點雲稠密度變化與軌跡穩定度。

---

#### 3) 多程序溝通
主程式會啟動：
- 後端最佳化進程（處理因子圖與 GN）
- 視覺化進程（渲染 UI 與 3D 場景）

透過共享記憶體（`SharedStates`, `SharedKeyframes`）與佇列訊息（`WindowMsg`）同步：
- 視覺化讀取當前影像、點雲與關鍵幀姿態
- 主程式接收 UI 指令（暫停、單步 next、終止）

---

#### 4) 無頭模式與錄製
在伺服器沒有顯卡輸出時：
- 使用 `--no-viz`
- 降低 `dataset.subsample` 或 `img_downsample` 降載
- 以 `save-as` 標記一次實驗輸出，便於離線檢視

```bash
python main.py --dataset <path> --config config/base.yaml --no-viz --save-as exp1
```

---

#### 5) 進階：自訂顯示內容
若你想把某些中介量（例如對應線、殘差熱圖）加到視覺化：
1) 在 `SharedStates` 增加共享的張量緩衝
2) 在主循環寫入該數據
3) 在 `visualization.py` 中以新 shader 或現有材質繪製

---

#### 6) 完結
恭喜你完成本系列！建議回頭針對你在意的環節（如追蹤參數、後端視窗大小、內參模式）做系統化實驗，記錄 FPS、迴圈閉合成功率與軌跡誤差，逐步調到最適合你的應用設定。

