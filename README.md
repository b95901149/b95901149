# 👋 Hi, I'm Chih-Han Lin (林致翰 / Derek Lin)

**R&D Engineer · RF / THz Electromagnetics · Open-Source IC Design · Hardware & Practical Tools**

這裡整理了我目前的公開專案與線上互動網頁，依照「射頻／太赫茲電磁與晶片設計」、「個人網站與日本遊記」、「硬體儀控與實用工具」分類，方便直接瀏覽與點擊開啟網頁。

---

## 🌐 線上網頁快速入口（Quick Web Portals）

點擊下方按鈕或連結即可直接開啟各專案的線上網頁（GitHub Pages）：

| 主題分類 | 線上網頁入口 | 內容亮點 |
| :--- | :--- | :--- |
| 🏠 **個人主站** | **[👉 進入「湖中月影」個人網站 ↗](https://b95901149.github.io/chihhanlin/)** | 隨筆雜文、LaTeX 教學、Hi-Fi / R2R DAC 實作、單車與旅遊紀錄 |
| 🗾 **日本遊記** | **[👉 開啟 2026 日本交換研究旅遊紀錄 ↗](https://b95901149.github.io/2026JPkashiwanoha/)** | 2026 年 8–10 月東京大學柏校區紀錄：Garmin/Strava 運動數據、3D 騎乘軌跡、御朱印、清酒美食與花費統計 |
| 🔬 **開源晶片 (GF180)** | **[👉 瀏覽 GF180PDK 實戰課程網 ↗](https://b95901149.github.io/GF180PDK-Practice/)**（[English](https://b95901149.github.io/GF180PDK-Practice/?lang=en)） | 用開源 EDA（Xschem / ngspice / KLayout / Magic）走完 RF 晶片到 DRC/LVS clean GDS 的 8 份雙語圖文教材 |
| ⚡ **開源晶片 (IHP)** | **[👉 瀏覽 IHP SG13G2 實戰課程網 ↗](https://b95901149.github.io/IHP-SG13G2-Practice/)**（[English](https://b95901149.github.io/IHP-SG13G2-Practice/?lang=en)） | `GF180PDK-Practice` 姊妹專案：以 **IHP SG13G2（130 nm SiGe BiCMOS）** 開源 PDK 重現並重新調參 RX-5G LNA |
| 📡 **電磁模擬** | **[👉 開啟 openEMS 天線與 THz 3D 報告 ↗](https://b95901149.github.io/openEMS-THz-AI-Tuning/)** | openEMS CUDA GPU 加速 FDTD、雙階段參數最佳化與免安裝 3D 輻射場型／時變場互動動畫 |

---

## 📡 射頻、太赫茲電磁與開源晶片設計（RF / THz EM & IC Design）

| 專案名稱 | 內容簡介 | 技術棧 / 工具 | 快速連結 |
| :--- | :--- | :--- | :--- |
| **[GF180PDK-Practice](https://github.com/b95901149/GF180PDK-Practice)** | 以 GlobalFoundries 0.18 µm **GF180MCU 開源 PDK** 從電路圖一路做到 DRC／LVS 通過的 GDS，附 8 份中英圖文教材、配音教學影片與可重跑腳本。 | `Python` `Xschem` `ngspice` `KLayout` `Magic / Netgen` | **[🌐 課程網頁 ↗](https://b95901149.github.io/GF180PDK-Practice/)**<br>[📦 GitHub Repo](https://github.com/b95901149/GF180PDK-Practice) |
| **[IHP-SG13G2-Practice](https://github.com/b95901149/IHP-SG13G2-Practice)** | `GF180PDK-Practice` 姊妹專案：以 **IHP SG13G2（130 nm SiGe BiCMOS）開源 PDK** 搭配 Xschem／ngspice／KLayout，將 RX-5G LNA 架構移植到 IHP 製程並重新調參模擬。 | `Python` `Xschem` `ngspice` `KLayout` `IHP SG13G2` | **[🌐 課程網頁 ↗](https://b95901149.github.io/IHP-SG13G2-Practice/)**<br>[📦 GitHub Repo](https://github.com/b95901149/IHP-SG13G2-Practice) |
| **[openEMS-THz-AI-Tuning](https://github.com/b95901149/openEMS-THz-AI-Tuning)** | AI 協作天線與太赫茲電磁模擬自動化 Tuning 工作流：CUDA GPU 加速 FDTD、10× 網格收斂驗證、Space-Mapping 最佳化、雷射製程容差預補償與 ngspice 等效電路萃取。 | `openEMS (CUDA)` `ngspice` `Python` `HTML / 3D` | **[🌐 3D 互動報告 ↗](https://b95901149.github.io/openEMS-THz-AI-Tuning/)**<br>[📦 GitHub Repo](https://github.com/b95901149/openEMS-THz-AI-Tuning) |
| **[siw-generator](https://github.com/b95901149/siw-generator)** | **SIW（基片集成波導）圖形化設計工具**：支援圓形 Via 圍牆、圓角矩形 Slot Via、自訂銅層挖孔模組與 M×N 組合版面 XY/YZ 預覽，輸出 **CST**（DXF / STL / VBA）與 **HFSS** VBScript。 | `Python GUI` `CST VBA` `HFSS VBScript` `DXF / STL` | [📦 GitHub Repo](https://github.com/b95901149/siw-generator) |

---

## 🌏 個人網站與日本遊記（Personal Website & Travelogue）

| 專案名稱 | 內容簡介 | 技術棧 / 特色 | 快速連結 |
| :--- | :--- | :--- | :--- |
| **[chihhanlin（湖中月影）](https://github.com/b95901149/chihhanlin)** | **Lake's Shadow of the MooN** 個人網站（Eleventy + GitHub Pages），收錄個人介紹、隨筆雜文、LaTeX 排版教學、Hi-Fi 耳機與 R2R DAC 硬體實作、LabVIEW 筆記與過往單車／旅遊遊記。 | `Eleventy (11ty)` `Markdown` `GitHub Pages` | **[🌐 進入個人網站 ↗](https://b95901149.github.io/chihhanlin/)**<br>[📦 GitHub Repo](https://github.com/b95901149/chihhanlin) |
| **[2026JPkashiwanoha](https://github.com/b95901149/2026JPkashiwanoha)** | **2026 年 8–10 月日本東京大學柏校區交換研究旅遊紀錄**：支援繁中／英文／日文切換，整合 Garmin/Strava 跑步與單車功率分析、3D 騎乘路線軌跡、柏之葉 parkrun、御朱印、清酒美食與花費統計。 | `HTML / Leaflet` `3D Ride / Video` `繁中 / EN / 日本語` | **[🌐 開啟遊記網站 ↗](https://b95901149.github.io/2026JPkashiwanoha/)**<br>[📦 GitHub Repo](https://github.com/b95901149/2026JPkashiwanoha) |

---

## 🛠️ 硬體儀控與實用工具（Hardware & Utility Tools）

| 專案名稱 | 內容簡介 | 技術棧 / 平台 | 快速連結 |
| :--- | :--- | :--- | :--- |
| **[Arduino-Nano-Simple-Signal-Generator](https://github.com/b95901149/Arduino-Nano-Simple-Signal-Generator)** | **Arduino Nano 雙通道方波信號產生器**：以 Timer1 ISR 輸出兩路可調頻率與相位差的方波（D2/D3），支援 D5–D8 輸入偵測與 D9–D13 輸出控制，附 Serial CLI 與 Python GUI 遠端操作介面。 | `Arduino (ATmega328P)` `Python GUI` `pyserial` `Serial CLI` | [📦 GitHub Repo](https://github.com/b95901149/Arduino-Nano-Simple-Signal-Generator)<br>[📖 CLI 指令手冊](https://github.com/b95901149/Arduino-Nano-Simple-Signal-Generator/blob/main/CLI.md) |
| **[swimFitEditor](https://github.com/b95901149/swimFitEditor)** | **Garmin 游泳 FIT 趟數視覺化修正器**：純本機瀏覽器／Electron 執行的 `.fit` 分趟編輯工具，提供長條圖編輯介面、一鍵自動合併轉身誤拆短趟與統一泳姿，並匯出可重新匯入 Garmin Connect / Strava 的修正檔。 | `HTML / JS` `Electron` `Garmin .fit` | [📦 GitHub Repo](https://github.com/b95901149/swimFitEditor)<br>[📖 圖文使用說明](https://github.com/b95901149/swimFitEditor/blob/master/docs/USAGE.md) |

---

<div align="center">

🔗 **[個人主網站（湖中月影）](https://b95901149.github.io/chihhanlin/)** · **[2026 日本交換遊記](https://b95901149.github.io/2026JPkashiwanoha/)** · **[GF180 開源晶片教材](https://b95901149.github.io/GF180PDK-Practice/)** · **[IHP SG13G2 開源晶片教材](https://b95901149.github.io/IHP-SG13G2-Practice/)** · **[openEMS 3D 互動報告](https://b95901149.github.io/openEMS-THz-AI-Tuning/)**

</div>
