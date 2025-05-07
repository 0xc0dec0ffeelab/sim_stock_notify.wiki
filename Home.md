## Design
![image](https://github.com/user-attachments/assets/d511c6a7-f314-40c8-9c9c-8bdb5260d525)


## Spec
實時接收大量股票 tick 資料（每毫秒一筆）；

用戶對特定股票訂閱「X% 變化 / Y 分鐘內」的條件；

若符合條件，發送即時通知（可配合 Redis + SignalR）。


| 技術 | 功能
| -- | --
| TimescaleDB | 儲存價格序列資料
| Redis Pub/Sub + SignalR | 即時通知用戶

