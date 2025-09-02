### 文章三：資料載入與相機內參（約 10 分鐘）

本篇解說 `mast3r_slam/dataloader.py` 的資料來源與 `Intrinsics` 內參處理。若你不熟內外參與相機模型，先理解「有內參模式會使用投影幾何做更嚴格的殘差」即可，細節可於之後再深究。

---

#### 1) 支援的資料來源
- TUM、Euroc、ETH3D、SevenScenes
- RealSense（即時）、Webcam（即時）
- MP4 檔案、資料夾中的 PNG

自動判別依 `--dataset` 路徑字串與副檔名。你可以快速測試不同來源：

```bash
# 1) TUM
python main.py --dataset datasets/tum/rgbd_dataset_freiburg1_desk --config config/base.yaml

# 2) Euroc（灰階轉 BGR）
python main.py --dataset datasets/euroc/MH_01_easy --config config/base.yaml

# 3) 影片檔（mp4）
python main.py --dataset datasets/video/room.mp4 --config config/base.yaml --no-viz

# 4) 影像資料夾（*.png）
python main.py --dataset datasets/images --config config/base.yaml
```

---

#### 2) 影像前處理與大小
所有影像會用 `resize_img` 正規到 MASt3R 期望的輸入大小（224 或 512）。若你需降低顯存，可在 `config/base.yaml` 調整：

```yaml
dataset:
  subsample: 2         # 降低處理頻率
  img_downsample: 2    # 顯示與可視化時再降採樣
```

---

#### 3) 內參 `Intrinsics`
當 `use_calib: True`（或特定資料來源強制去畸變），系統會建立 `Intrinsics`：
- 讀取 `fx, fy, cx, cy` 與畸變係數
- 生成去畸變 remap（`cv2.remap`）與對應 MASt3R 尺寸的 `K_frame`
- 在有內參的追蹤/優化模式下，殘差使用像素與 log-depth（較嚴格）

快速示範（以 TUM 為例）：

```bash
# 1) 開啟校正模式
sed -i 's/use_calib: False/use_calib: True/' config/base.yaml

# 2) 提供一個 calib yaml（可參考 config/intrinsics.yaml）
python main.py \
  --dataset datasets/tum/rgbd_dataset_freiburg1_desk \
  --config config/base.yaml \
  --calib config/intrinsics.yaml
```

你可以觀察到位姿更穩或更嚴格的匹配要求（具體取決於影像品質與內參準確度）。

---

#### 4) 自訂內參檔案（範例）

```yaml
width: 640
height: 480
calibration:
  [520.9, 521.0, 325.1, 249.7, 0.2312, -0.7849, -0.0033, -0.0001, 0.9172]
```

將其存為 `my_calib.yaml`，配合 `--calib my_calib.yaml` 即可。

---

#### 5) 小測試：驗證去畸變
用以下 Python 片段比對 `use_calib=False/True` 前後影像中心是否更居中：

```python
import cv2, yaml
import numpy as np
from mast3r_slam.dataloader import Intrinsics

img = cv2.imread('datasets/tum/rgbd_dataset_freiburg1_desk/rgb/1305031453.359684.png')
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

with open('config/intrinsics.yaml') as f:
    calib = yaml.safe_load(f)
W, H = calib['width'], calib['height']
intr = Intrinsics.from_calib(512, W, H, calib['calibration'], always_undistort=True)
img_undist = intr.remap(img)

print('K_frame:', intr.K_frame)
cv2.imwrite('undist.png', cv2.cvtColor(img_undist, cv2.COLOR_RGB2BGR))
```

---

#### 6) 下一步
資料已順利進入系統且（選擇性）完成去畸變。接下來請閱讀：
- 文章四：MASt3R 推論與匹配（如何從影像得到 3D/描述子）

