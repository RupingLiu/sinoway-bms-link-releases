# Sinoway BMS Mate 1.13.0+64

## 简体中文

- 蓝牙意外断开后会自动尝试重连，并显示重连进度。优化批量读取，避免把旧连接的返回值显示在新设备上。
- 加快大批量设备的分组统计、告警筛选和轨迹回放。修复横屏时定位按钮无法点击、部分读数显示不全的问题。
- 修复切换设备时可能混入其他设备数据、目录分页遗漏设备的问题。缺失读数显示为 `--`，保留真实零值。
- 在写入参数前重新核对账号权限和设备绑定。改进切换账号后的状态清理和更新包下载校验。

## 繁體中文

- 藍牙意外中斷後會自動嘗試重新連線，並顯示進度。改善批次讀取，避免將舊連線的讀數顯示在新設備上。
- 加快大量設備的群組統計、警報篩選與軌跡回放。修正橫向顯示時定位按鈕無法點選、部分讀數顯示不全的問題。
- 修正切換設備時可能混入其他設備的資料、清單分頁遺漏設備的問題。缺少的讀數顯示為 `--`，保留實際零值。
- 寫入參數前重新確認帳號權限與設備綁定。改善切換帳號後的狀態清理與更新套件下載驗證。

## English

- Bluetooth now retries unexpected disconnections and shows reconnection progress. Batch reads are faster, and late replies from a previous connection are discarded.
- Large device lists, alarm filters and route playback are faster. The location button works in landscape, and the playback panel keeps readings in view.
- Fixed cases where switching devices could show another device’s readings or pagination could skip devices. Missing readings show `--`, while real zero values remain visible.
- The app rechecks permissions and device binding before writing parameters. Account switching and update package verification are more reliable.
