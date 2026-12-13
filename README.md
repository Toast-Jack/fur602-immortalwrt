# HONOR FUR-602 純淨 ImmortalWrt（湖南單臂旁路由）

透過 GitHub Actions 由 `padavanonly/immortalwrt-mt798x-6.6`（`openwrt-24.10-6.6`）源碼雲編譯嘅 **HONOR FUR-602 / FUR-603** 純淨固件，專為**湖南中國聯通 華為 V175 + K155-11（FTTR）單臂旁路由**環境預先配置。

## 內建功能與預設設定
- **透明代理**：`luci-app-homeproxy` ＋ `sing-box`（可於網頁切換香港 Mac Mini / 新加坡 `sg-vps` 節點）
- **遠端管理**：`tailscale` ＋ `luci-app-ttyd`（網頁終端機）
- **單臂旁路由（唔使改華為光貓）**：
  - 預設 IP：`192.168.1.254/24`，Gateway：`192.168.1.1`，DNS：`223.5.5.5 / 119.29.29.29`
  - **已關閉 DHCP**，唔會同華為 V175 衝突
  - 已開啟 LAN 區 NAT Masquerade
  - 插線方式：**華為 V175 LAN → FUR-602 LAN**（WAN 留空）
- **Wi-Fi 預設關閉**：避免干擾湖南 FTTR 主從光貓無線
- **時區**：`Asia/Shanghai` (`CST-8`)
- **預置 SSH 公鑰**：`win-main-pc`（刷完機免密碼 SSH 入去設定）

## 觸發編譯
1. Push 到 GitHub Repo 嘅 `main` 分支，或者喺 **Actions** 分頁手動按 **Run workflow**。
2. 等待編譯完成（約 45-60 分鐘）。
3. 喺該次 workflow 頁面底部 **Artifacts** 下載 `fur602-mt798x-6.6-openwrt-24.10-6.6`，入面會有 `*-sysupgrade.bin` 同 `*-factory.bin`。

## 刷機注意事項
- 必須確保 FUR-602 已經刷入 `hanwckf/bl-mt798x` 嘅 `mt7981_honor_fur-602` U-Boot 並使用 **`expand (114m)`** 分區佈局（本機已確認符合）。
- 建議先刷入後再另外安裝 `luci-theme-vantage` + `luci-app-vantage-tailscale`。
