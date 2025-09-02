### 文章七：重定位與檢索資料庫（約 10 分鐘）

本篇解說 `mast3r_slam/retrieval_database.py` 與 `main.py` 的 RELOC 流程。當追蹤退化時，系統利用已建的關鍵幀資料庫做影像檢索，找出可能對應的關鍵幀，若匹配充足，則把這些關係加入因子圖並求解，達成重定位與迴圈閉合。

---

#### 1) 檢索資料庫的來源
檢索模型以 MASt3R backbone 的特徵為基礎，抽取局部特徵向量，建立倒排檔（IVF）並支援快速查詢。關鍵幀在產生時會被加入資料庫（或延後加入，依流程需要）。

---

#### 2) 最小可行測試：加入與查詢

```python
import torch, cv2
from mast3r_slam.mast3r_utils import load_mast3r, load_retriever
from mast3r_slam.frame import create_frame
from mast3r_slam.mast3r_utils import mast3r_inference_mono

device = 'cuda:0'
model = load_mast3r(device=device)
retriever = load_retriever(model, device=device)

# 建立兩個 keyframe
img_a = cv2.cvtColor(cv2.imread('datasets/tum/.../rgb/a.png'), cv2.COLOR_BGR2RGB)
img_b = cv2.cvtColor(cv2.imread('datasets/tum/.../rgb/b.png'), cv2.COLOR_BGR2RGB)
fa = create_frame(0, img_a, torch.zeros(1,1,7, device=device))
fb = create_frame(1, img_b, torch.zeros(1,1,7, device=device))

# 為了有檢索特徵，需要至少跑一次編碼（單張推論即可）
Xa, Ca = mast3r_inference_mono(model, fa)
Xb, Cb = mast3r_inference_mono(model, fb)

# 先把第一張加入資料庫，再用第二張查詢
retriever.update(fa, add_after_query=True, k=3, min_thresh=5e-3)
inds = retriever.update(fb, add_after_query=False, k=3, min_thresh=5e-3)
print('top-k retrieved indices for b:', inds)
```

RELOC 階段的程式碼會把檢索到的候選轉為邊，驗證匹配比例門檻，成功則觸發解算，並把當前狀態切回 TRACKING。

---

#### 3) 參數與門檻
在 `config/base.yaml`：
- `retrieval.k`：每次檢索取前 k 個候選
- `retrieval.min_thresh`：最低相似度門檻
- `reloc.min_match_frac`：加入邊前的匹配比例門檻
- `reloc.strict`：在重定位時採更嚴格策略

---

#### 4) 何時會失敗？
- 場景視角差異過大或光線極差，特徵不足
- 關鍵幀加入資料庫太稀疏（可降低新增門檻、多產生關鍵幀）
- `min_thresh` 太高導致候選為空

---

#### 5) 下一步
請繼續閱讀：
- 文章八：視覺化與多程序（如何觀看/除錯整個管線）

