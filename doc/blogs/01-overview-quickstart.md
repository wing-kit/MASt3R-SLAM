### 文章一：專案總覽與快速上手（約 10 分鐘）

本篇帶你用最短時間跑起 MASt3R-SLAM，並快速理解整體管線。若你尚未熟悉 MASt3R 或 SLAM，先不用緊張，跟著步驟跑過一遍，後續文章會逐一拆解細節。文中會出現必要術語（如 Sim3、因子圖、重定位），請先略過概念負擔，能跑起與看懂輸出即可。

---

#### 你將完成
- 安裝與環境準備
- 下載或指定資料集
- 執行主程式 `main.py`
- 了解 INIT → TRACKING → RELOC 的基本節奏
- 存檔輸出與常見問題排查

---

#### 1) 需求與安裝
建議使用具備 NVIDIA GPU 的環境（CUDA），Python 3.11。

```bash
# 建議使用 Conda 建立環境
conda create -n mast3r-slam python=3.11 -y
conda activate mast3r-slam

# 於專案根目錄安裝（會編譯 CUDA 後端）
pip install -U pip setuptools wheel
pip install -e .

# 下載 MASt3R 權重（若尚未下載）
mkdir -p checkpoints
wget https://download.europe.naverlabs.com/ComputerVision/MASt3R/MASt3R_ViTLarge_BaseDecoder_512_catmlpdpt_metric.pth -P checkpoints/
wget https://download.europe.naverlabs.com/ComputerVision/MASt3R/MASt3R_ViTLarge_BaseDecoder_512_catmlpdpt_metric_retrieval_trainingfree.pth -P checkpoints/
```

如果安裝期間遇到 CUDA 編譯問題，請確認：
- 顯示卡驅動與 CUDA Toolkits 相容
- `torch` 與 `cuda` 版本相容
- 系統可用 RAM/VRAM 足夠

---

#### 2) 準備資料
本專案支援多種來源（TUM、Euroc、ETH3D、SevenScenes、RealSense、Webcam、MP4、資料夾 PNG）。先以 TUM 為例：

```bash
# 假設你已經下載 TUM rgbd_dataset_freiburg1_desk 到 datasets/tum/
python main.py \
  --dataset datasets/tum/rgbd_dataset_freiburg1_desk \
  --config config/base.yaml
```

如需使用相機內參（建議之後玩進階再加）：

```bash
# 以提供的範例內參檔為例
python main.py \
  --dataset datasets/tum/rgbd_dataset_freiburg1_desk \
  --config config/base.yaml \
  --calib config/intrinsics.yaml
```

---

#### 3) 執行流程速覽
執行 `main.py` 時，核心節奏如下：

- INIT：以單張 MASt3R 推論建立第一個關鍵幀（keyframe）。
- TRACKING：針對每張新影像，與最新關鍵幀做非對稱匹配、解當前位姿（採用 Sim3），必要時產生新關鍵幀。
- 後端最佳化（背景程序）：新增關鍵幀時，使用對稱匹配建立因子圖邊，並以高斯–牛頓法做全域位姿最佳化。
- RELOC：若追蹤退化，會切換到重定位模式，利用影像檢索資料庫尋找相似關鍵幀作為錨點。

你會在終端看到 FPS、關鍵幀數、以及可能的重定位訊息；如果開啟視覺化（預設開啟），會有 3D 視窗顯示相機軌跡與點雲著色。

---

#### 4) 常用選項與建議

```bash
# 關閉視覺化（例如伺服器環境沒有顯示器）
python main.py --dataset <path> --config config/base.yaml --no-viz

# 降低輸入頻率，較省資源
sed -i 's/subsample: 1/subsample: 2/' config/base.yaml

# 若使用內參模式，務必同時設 use_calib: True
sed -i 's/use_calib: False/use_calib: True/' config/base.yaml
```

---

#### 5) 產出與評估
若資料載入類型支援儲存，系統會在 `logs/` 或 `eval` 指定路徑輸出：
- 相機軌跡（`.txt`）
- 重建點雲（`.ply`）
- 關鍵幀快照

你可以用以下小段程式碼讀取軌跡檔並視覺化（簡易）：

```python
import numpy as np
import matplotlib.pyplot as plt

traj = np.loadtxt('logs/your_seq.txt')  # 假設第一行是時間，後面是位姿或平移
t = traj[:, 0]
tx, ty, tz = traj[:, 1], traj[:, 2], traj[:, 3]

plt.figure(figsize=(5,5))
plt.plot(tx, tz, '-k')
plt.xlabel('x')
plt.ylabel('z')
plt.title('Top-down trajectory')
plt.axis('equal')
plt.show()
```

---

#### 6) 故障排除（快速）
- 後端編譯錯誤：確認 `pip install -e .` 的輸出；必要時刪除 `build/` 後重裝。
- CUDA OOM：提高 `dataset.subsample`、縮小輸入、關閉視覺化或改用 `--no-viz`。
- 推論速度慢：檢查是否使用 GPU、驅動與 CUDA 是否正確。

---

#### 7) 下一步
你已成功跑起 MASt3R-SLAM。接著請閱讀：
- 文章二：主程式與狀態機（`main.py`）
- 文章三：資料載入與相機內參（`dataloader.py`）
- 文章四：MASt3R 推論與匹配（`mast3r_utils.py`）

其餘文章將逐步深入追蹤、全域最佳化、重定位與視覺化。

