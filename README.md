# clevr_cogen_a_train-lfs-test-1.5g（CLEVR 計數 70K，Git LFS 測試版）

測試用：只放 3 個 parquet（約 1.47 GB），用來確認公司鏡像能下載的 repo 大小上限。1 GB 的 [clevr_cogen_a_train-lfs-test-1g](https://github.com/chihyu-wang-tsmc/clevr_cogen_a_train-lfs-test-1g) 已確認可以，2 GB 的失敗；這裡放的檔案和之前的測試都不重複。

用 [Git LFS](https://git-lfs.com/) 存放 Hugging Face 上的原始檔案，**沒有切成分割檔**，下載後直接可用。

這個 repo 放：`README.md`（原作者的 dataset card）和 `data/train-00006-of-00027.parquet`～`train-00008-of-00027.parquet` 共 3 個 parquet，合計 1,471,601,828 bytes。

## 資料集

| 項目 | 說明 |
|---|---|
| 內容 | 數圖裡有幾個物體 |
| 訓練步驟 | ⑦ RL |
| 規模 | 整份 70,000 題（這個 repo 只放其中一部分） |
| 用到的訓練框架 | ms-swift、EasyR1 |
| 授權 | 頁面沒標示 |

授權是 2026-12-17 從資料集頁面查的；「頁面沒標示」代表頁面沒寫授權，使用前要先確認。原作者的說明和引用方式在 `clevr_cogen_a_train/README.md`（原樣保留）。

## 來源

[leonardPKU/clevr_cogen_a_train](https://huggingface.co/datasets/leonardPKU/clevr_cogen_a_train)，revision `d5a8da66aa97c9c19ebe4075b7c7f777fef850a6`，2026-12-20 下載，內容沒有修改。每個 parquet 的 SHA-256 都和 Hugging Face 公布的值相同，`README.md` 的 git blob SHA-1 也相同。

## 收錄範圍

| 檔案（`clevr_cogen_a_train/` 底下） | 大小（bytes） |
|---|---:|
| `README.md` | 364 |
| `data/train-00006-of-00027.parquet` | 490,443,093 |
| `data/train-00007-of-00027.parquet` | 490,175,766 |
| `data/train-00008-of-00027.parquet` | 490,982,605 |

另外有：

- `MANIFEST.tsv`：每個檔案的路徑、大小、SHA-256、核對方式和 Hugging Face 下載網址。
- `SHA256SUMS`：各檔案的 SHA-256。

## 下載

需要先安裝 Git LFS 並執行一次 `git lfs install`，否則 clone 下來的 parquet 只會是一百多 bytes 的指標檔。

```bash
git lfs install
git clone https://github.com/chihyu-wang-tsmc/clevr_cogen_a_train-lfs-test-1.5g.git
cd clevr_cogen_a_train-lfs-test-1.5g
sha256sum -c SHA256SUMS
```
