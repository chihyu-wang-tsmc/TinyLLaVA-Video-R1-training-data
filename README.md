# TinyLLaVA-Video-R1-training-data（TinyLLaVA-Video-R1）

Hugging Face 資料集 [Zhang199/TinyLLaVA-Video-R1-training-data](https://huggingface.co/datasets/Zhang199/TinyLLaVA-Video-R1-training-data) 的完整複本。整份 2.78 GB，一個 repo 放得下，沒有分 part。

## 資料集

| 項目 | 說明 |
|---|---|
| 內容 | 影片選擇題，選自 NextQA |
| 訓練步驟 | 影片 RL |
| 規模 | 頁面沒寫 |
| 用到的訓練框架 | verl 的 Qwen3.5-2B 影片範例 |
| 授權 | Apache-2.0 |

授權是 2026-12-17 從資料集頁面查的；「頁面沒標示」代表頁面沒寫授權，使用前要先確認。原作者的說明和引用方式在 `TinyLLaVA-Video-R1-training-data/README.md`（Hugging Face 上的 dataset card，原樣保留）。

## 來源

[Zhang199/TinyLLaVA-Video-R1-training-data](https://huggingface.co/datasets/Zhang199/TinyLLaVA-Video-R1-training-data)，revision `87b6047e4479bada98ad17ca48032cf92013190b`，2026-12-18 下載，收錄 4 個檔案、2,778,559,264 bytes，內容沒有修改。每個檔案都核對了位元組數；Git LFS 檔案的 SHA-256 和 Hugging Face 公布的值相同，其他小檔案的 git blob SHA-1 和 Hugging Face 的值相同。`SHA256SUMS` 是下載時算的。

沒有收錄 Hugging Face 的 `.gitattributes`：它只是 Hugging Face 端的 Git LFS 設定，放進來反而會讓有裝 git-lfs 的電腦誤判檔案。

## 收錄範圍

| 檔案（`TinyLLaVA-Video-R1-training-data/` 底下） | 大小（bytes） | 放在 |
|---|---|---|
| `NextQA.zip` | 2,776,626,214 | TinyLLaVA-Video-R1-training-data |
| `README.md` | 1,114 | TinyLLaVA-Video-R1-training-data |
| `nextqa-coldstart-16.json` | 17,005 | TinyLLaVA-Video-R1-training-data |
| `nextqa_0-30s.jsonl` | 1,914,931 | TinyLLaVA-Video-R1-training-data |

超過 49 MiB 的檔案切成 49 MiB 的分割檔（`檔名.part00`、`.part01`……）；分割檔超過 100 個的，編號用三位數（`.part000`……）。另外有：

- `MANIFEST.tsv`：每個檔案的路徑、大小、SHA-256、核對方式、存放位置和 Hugging Face 下載網址。
- `SHA256SUMS`：合併後各檔案的 SHA-256。

## 還原

下載後合併分割檔：

```bash
git clone --depth 1 https://github.com/chihyu-wang-tsmc/TinyLLaVA-Video-R1-training-data.git
cd TinyLLaVA-Video-R1-training-data
for p in $(find TinyLLaVA-Video-R1-training-data -name '*.part00' -o -name '*.part000'); do f=${p%.part*}; cat "$f".part* > "$f" && rm "$f".part*; done
sha256sum -c SHA256SUMS
```

合併後的 `TinyLLaVA-Video-R1-training-data/` 和 Hugging Face 上的檔案結構相同，可以用 `datasets.load_dataset("./TinyLLaVA-Video-R1-training-data")` 讀，或直接讀裡面的檔案。
