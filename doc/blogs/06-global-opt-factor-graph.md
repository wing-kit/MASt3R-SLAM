### 文章六：因子圖與全域最佳化（約 10 分鐘）

本篇解說 `mast3r_slam/global_opt.py` 的因子圖與高斯–牛頓解法，以及 CUDA 後端的呼叫路徑。後端在「新增關鍵幀」時被喚起，將關鍵幀間的對稱匹配轉成圖的邊，並在滑動視窗內解位姿（可選同時考慮相機內參）。

---

#### 1) 建立因子（邊）
後端會挑選窗口內的關鍵幀（含相鄰與檢索回來的候選），做對稱匹配：

```python
from mast3r_slam.global_opt import FactorGraph

fg = FactorGraph(model, keyframes, K=None, device='cuda')  # 若 use_calib=True 則帶 K

ii = [10, 11, 12]  # 目標關鍵幀索引（例）
jj = [9,  8,  7 ]  # 與之相連的過往關鍵幀索引（例）

added = fg.add_factors(ii, jj, min_match_frac=0.1)  # 內部會用 mast3r_match_symmetric
print('added edges?', added)
```

邊的有效性會同時看 C、Q 與匹配比例，避免把不穩定對應納入圖中。

---

#### 2) 解算（無內參 / 有內參）
無內參模式：

```python
fg.solve_GN_rays()  # 使用射線與距離殘差
```

有內參模式（建議 K 準確時採用）：

```python
fg.solve_GN_calib()  # 使用像素殘差與 log-depth 殘差
```

兩者皆會呼叫 CUDA 後端（`mast3r_slam_backends.*`）加速多幀聯合解算，解完的位姿會回寫到共享的 `SharedKeyframes` 供視覺化與前端使用。

---

#### 3) 重要參數
在 `config/base.yaml`：
- `local_opt.pin`：固定前幾幀作為圖的根（避免全域漂移）
- `local_opt.window_size`：滑動視窗大小
- `local_opt.C_conf`, `local_opt.Q_conf`：信心門檻
- `local_opt.max_iters`, `local_opt.delta_norm`：收斂條件
- `sigma_*`：各殘差權重

---

#### 4) 小實驗：只用後端微調
你可以在 TRACKING 產生幾個關鍵幀後，暫停主迴圈（視覺化 UI 的 pause），手動觸發後端：

```python
# 在一個互動式 session 中，取得當前 FactorGraph 物件後：
fg.solve_GN_rays()
# 或
fg.solve_GN_calib()
```

觀察視覺化中的軌跡是否更平滑、邊連結是否更合理。

---

#### 5) 下一步
請繼續閱讀：
- 文章七：重定位與檢索資料庫（loop closure / relocalization）

