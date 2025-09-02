### 文章五：追蹤與位姿優化（約 10 分鐘）

本篇聚焦 `mast3r_slam/tracker.py`。追蹤的任務是：取得當前影像與最新關鍵幀的對應，篩選可信配對，解出相對位姿（Sim3），並決定是否產生新關鍵幀。

---

#### 1) 追蹤步驟總覽
1) 非對稱匹配：`mast3r_match_asymmetric` 取得 f→k 的索引與信心 `Q`。
2) 篩選：根據 `C`（點雲平均信心）、`Q`（描述子信心）與匹配有效性。
3) 解位姿：
   - 無內參：`opt_pose_ray_dist_sim3`（以射線距離與點距離殘差）
   - 有內參：`opt_pose_calib_sim3`（以像素殘差 + log-depth 殘差）
4) 更新：用估計位姿將關鍵幀點雲轉到當前座標，累積/濾波更新關鍵幀點雲。
5) 選關鍵幀：依覆蓋率與唯一性判定是否新增。

---

#### 2) 最小可行測試：兩張影像估計相對位姿

```python
import torch, cv2
from mast3r_slam.mast3r_utils import load_mast3r, mast3r_match_asymmetric
from mast3r_slam.frame import create_frame
from mast3r_slam.tracker import FrameTracker
from mast3r_slam.frame import SharedKeyframes

device = 'cuda:0'
model = load_mast3r(device=device)

img_k = cv2.cvtColor(cv2.imread('datasets/tum/.../rgb/1305031453.359684.png'), cv2.COLOR_BGR2RGB)
img_f = cv2.cvtColor(cv2.imread('datasets/tum/.../rgb/1305031453.391064.png'), cv2.COLOR_BGR2RGB)

# 先建立一個 keyframes 緩衝（模擬環境）
h, w = 384, 512
keyframes = SharedKeyframes(torch.multiprocessing.Manager(), h, w)

frame_k = create_frame(0, img_k, torch.zeros(1,1,7, device=device))
frame_f = create_frame(1, img_f, torch.zeros(1,1,7, device=device))

# 初始化第一個 keyframe
from mast3r_slam.mast3r_utils import mast3r_inference_mono
X0, C0 = mast3r_inference_mono(model, frame_k)
frame_k.update_pointmap(X0, C0)
keyframes.append(frame_k)

tracker = FrameTracker(model, keyframes, device)
add_new_kf, match_info, try_reloc = tracker.track(frame_f)

print('new_kf?', add_new_kf, 'try_reloc?', try_reloc)
print('pose T_WC (f):', frame_f.T_WC.data)
```

這段程式演示了從兩張 TUM 影像估計 f 相對於 k 的位姿。實際 `main.py` 會處理完整狀態、佇列與可視化。

---

#### 3) 殘差與收斂參數
可在 `config/base.yaml` 調整：
- `tracking.sigma_ray`, `tracking.sigma_dist`, `tracking.sigma_pixel`, `tracking.sigma_depth`
- `tracking.max_iters`, `tracking.rel_error`, `tracking.delta_norm`

若反覆出現 `Cholesky failed` 或收斂困難，建議：
- 提高信心門檻 `C_conf`/`Q_conf`、減少 outliers
- 開啟 `use_calib`，若你有可靠內參
- 下降 subsample 讓影格更密

---

#### 4) 關鍵幀策略
`match_frac_thresh` 越高，新增關鍵幀越頻繁，後端負擔也會增加。可視化中觀察關鍵幀連線的密度，調整到你場景的合適平衡。

---

#### 5) 下一步
請繼續閱讀：
- 文章六：因子圖與全域最佳化

