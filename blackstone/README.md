# 黑石王庭素材庫

| 類別 | 目錄 | 放什麼 |
| --- | --- | --- |
| 角色 | [characters](characters) | 哥布林、成人村民、冒險者、原創人物 |
| 敵人 | [enemies](enemies) | 可供不同世界使用的敵方立繪 |
| 場景 | [scenes](scenes) | 地圖、背景、地景 |
| 建築 | [buildings](buildings) | 營地、入口、工坊等設施 |
| 圖示 | [icons](icons) | 行動點、食物、工具等小圖 |
| 特效 | [effects](effects) | 動畫 WebP 或靜態特效 |

## 自行新增素材

1. 把 WebP 上傳到其中一個目錄。檔名使用小寫英文、數字及連字號，例如 `goblin-scout-night.webp`。
2. 在 [素材索引](catalog.md) 對應分類下補一行，寫上素材 ID 與簡短中文名稱。
3. 在 LunaTalk 回覆中使用 `【素材|characters/goblin-scout-night|夜間斥候】` 測試。共用正則會直接載入同一路徑。

原本的檔名若需要保留既有對話，請另外上傳新版檔名。角色卡選圖時以世界書的素材清單為候選。新增素材如要讓模型積極推薦，把同一行 ID 和中文用途補到世界書的素材條目即可。

## 接到 LunaTalk

- [正則設定](lunatalk-regex.json) 內含 `find` 與 `replace`。一張卡啟用這一條就能讀取上方六類素材。
- [世界書素材條目](worldbook-catalog.txt) 提供模型可用的素材 ID 與輸出規則。
- [機器索引](index.json) 提供 URL、來源驗證、尺寸、SHA-256 等資訊。一般加圖和顯示只依賴目錄、檔名與共用正則。

回覆標記須獨立成行，放在敘事之後。先選與當前畫面相符的素材，再填具體圖說。例：
```text
【素材|scenes/forest-village|薄暮中的森林村莊】
```
