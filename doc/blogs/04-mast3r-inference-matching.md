### 文章四：MASt3R 推論與匹配（約 10 分鐘）

本篇解說 `mast3r_slam/mast3r_utils.py` 中的單張/雙幀推論與匹配。關鍵重點：
- 單張推論 `mast3r_inference_mono`：從單張影像預測每像素 3D 點 `X` 與信心 `C`。
- 非對稱匹配 `mast3r_match_asymmetric`：前景幀對最新關鍵幀建立對應，供追蹤解位姿。
- 對稱匹配 `mast3r_match_symmetric`：用於後端同時建立雙向邊，利於全域最佳化。

---

#### 1) 先跑單張推論（最小可行範例）

```python
import torch, cv2
from mast3r_slam.mast3r_utils import load_mast3r, resize_img, mast3r_inference_mono
from mast3r_slam.frame import create_frame

device = 'cuda:0'
model = load_mast3r(device=device)

# 讀一張影像並建立 frame
img = cv2.cvtColor(cv2.imread('datasets/tum/rgbd_dataset_freiburg1_desk/rgb/1305031453.359684.png'), cv2.COLOR_BGR2RGB)
frame = create_frame(0, img, torch.zeros(1,1,7, device=device))

X, C = mast3r_inference_mono(model, frame)  # X: (N,3) C: (N,1)
print('points:', X.shape, 'conf:', C.shape, 'mean conf:', C.mean().item())
```

你應該能得到每像素的 3D 與信心平均值，接著可視化深度或信心來感受品質。

---

#### 2) 非對稱匹配：用於追蹤
在追蹤中，前景影像 f 會與最新關鍵幀 k 做非對稱推論與匹配，取得 `idx_f2k` 與信心 `Q` 等：

```python
import torch, cv2
from mast3r_slam.mast3r_utils import load_mast3r, mast3r_match_asymmetric
from mast3r_slam.frame import create_frame

device = 'cuda:0'
model = load_mast3r(device=device)

img_f = cv2.cvtColor(cv2.imread('datasets/tum/.../rgb/frame_f.png'), cv2.COLOR_BGR2RGB)
img_k = cv2.cvtColor(cv2.imread('datasets/tum/.../rgb/frame_k.png'), cv2.COLOR_BGR2RGB)

frame_f = create_frame(10, img_f, torch.zeros(1,1,7, device=device))
frame_k = create_frame(0,  img_k, torch.zeros(1,1,7, device=device))

idx_f2k, valid_match_k, Xff, Cff, Qff, Xkf, Ckf, Qkf = mast3r_match_asymmetric(model, frame_f, frame_k)
print('f->k indices:', idx_f2k.shape, 'valid ratio:', valid_match_k.float().mean().item())
```

系統會據此在 `tracker.py` 解出相對位姿（Sim3），並更新關鍵幀/當前幀的點雲統計。

---

#### 3) 對稱匹配：用於後端
後端會成批對多個關鍵幀做雙向匹配，以同時建立 ii→jj 與 jj→ii 的邊，再統計 C、Q 過濾不可靠對應：

```python
from mast3r_slam.mast3r_utils import mast3r_match_symmetric

# 準備多個關鍵幀的 feat/pos/shape，以下僅展示函式呼叫介面
# idx_i2j, idx_j2i, valid_j, valid_i, Qii, Qjj, Qji, Qij = mast3r_match_symmetric(...)
```

---

#### 4) 調參建議
- 降低 `tracking.C_conf` 或 `local_opt.C_conf` 可放寬點雲信心門檻。
- 降低 `tracking.Q_conf` 或 `local_opt.Q_conf` 可放寬描述子匹配門檻。
- 謹慎調整 `matching.radius`/`dilation_max` 影響鄰域搜尋範圍與速度。

---

#### 5) 下一步
請繼續閱讀：
- 文章五：追蹤與位姿優化（前端）

