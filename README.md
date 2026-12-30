# NiDAQ-C-Package-Unit

讀取 NI MAX 匯出的 INI 設定，從 NI-DAQmx 裝置連續採集多通道類比訊號，分段存成 CSV 的 C++ 命令列程式。

> **使用多通道資料前請先看這裡：** 目前寫出的 CSV 欄位與通道不對應，讀檔時必須重新排列。見[輸出格式](#輸出格式)。

## 用途

程式直接讀取 NI MAX 匯出的通道、量程與感測器設定，不需要在程式裡重寫一份。更換通道或裝置時，換掉 INI 檔即可，不必重新編譯。

## 驗證狀態

- 實機：尚未驗證。repo 內的 `API/NiDAQ.ini` 全部是模擬裝置（`DevIsSimulated = 1`）。
- 目前的 Makefile 只適用 Windows 與 MinGW-w64。它連結 `lib64/msvc` 下的函式庫，在 Linux 上無法連結。

## 快速開始

需要 Windows、MinGW-w64（支援 C++17）與 NI-DAQmx 驅動程式。沒有 NI 硬體時，可在 NI MAX 建立模擬裝置，名稱要與 `API/NiDAQ.ini` 相同。

```bash
git clone https://github.com/JW-Albert/NiDAQ-C-Package-Unit.git
cd NiDAQ-C-Package-Unit
mingw32-make -B
./main.exe
```

`-B` 會強制重新編譯。repo 內含先前的 `.o` 與 `main.exe`，不加的話可能沿用舊檔。

啟動後終端會持續印出 `NiDAQ Program Count`，並在 `output/NiDAQ/` 產生 CSV。按 `Ctrl+C` 結束。請在專案根目錄執行，因為設定與輸出都使用相對路徑。

## 設定

`API/Master.ini` 決定每個檔案包含幾次讀取，每次讀取為 1 秒的資料：

```ini
[SaveUnit]
second = 2
```

也可以用 `Master_ini_Maker` 產生這個檔案，須在該目錄內執行：

```bash
cd Master_ini_Maker
make
./main
```

`API/NiDAQ.ini` 是 NI MAX 的匯出檔。程式只讀取下列欄位，其餘區段（Scale、Chassis、Module）會略過：

| 區段 | 使用的欄位 |
|---|---|
| `DAQmxChannel`（共用） | `ChanType`、`PhysicalChanName`、`AI.MeasType`、`AI.Min`、`AI.Max` |
| `DAQmxChannel`（電流） | `AI.CurrentShunt.Resistance` |
| `DAQmxChannel`（加速度） | `AI.Accel.Sensitivity`、`AI.Excit.Val` |
| `DAQmxTask`（只用第一個） | `SampClk.Rate`、`SampQuant.SampPerChan` |

支援的 `AI.MeasType` 為 `Voltage`、`Current` 與 `Accelerometer`。

## 輸出格式

檔名為 `YYYY_MM_DD_HH_MM_SS_mmm.csv`，時間是寫檔時間。檔案沒有標題列，也沒有時間戳欄位。

**欄位順序有錯。** 程式以「先放完一個通道，再放下一個」的順序讀取資料，寫檔時卻當成「每列一個時間點」。因此在多通道時，同一列的數值其實是同一通道的連續樣本。單一通道不受影響。

設取樣率為 `S`、通道數為 `C`。每 `S` 列是一次讀取的資料塊，可以這樣還原：

```python
import numpy as np

S, C = 12800, 5  # 取樣率、通道數
raw = np.loadtxt("output/NiDAQ/<檔名>.csv", delimiter=",", ndmin=2)
data = raw.reshape(-1, C, S).transpose(0, 2, 1).reshape(-1, C)  # 每欄一個通道
```

通道順序是 INI 區段名稱的字母順序，不是 `Channels` 欄位的順序。以 repo 內的設定為例，依序是 `Acceleration_0`、`Acceleration_1`、`Acceleration_2`、`Current`、`Voltage`。

## 架構

```mermaid
flowchart LR
    INI["API/NiDAQ.ini"] --> T["NiDAQHandler<br/>建立工作"]
    T --> R["讀取執行緒<br/>每次 1 秒"]
    R --> B["共用緩衝區<br/>只留最新一塊"]
    B --> M["主迴圈<br/>累積 N 塊"]
    M --> C["CSVWriter<br/>output/NiDAQ/"]
```

## 關鍵設計決策

- **沿用 NI MAX 的 INI。** 重複填寫通道設定容易出錯，所以直接解析匯出檔。代價是檔案很長，而且多數欄位不會生效。
- **讀取與寫檔分開。** 讀取在獨立執行緒，寫檔不會直接擋住 `DAQmxReadAnalogF64`。代價是兩邊共用一個緩衝區，而目前沒有加鎖。
- **靜態連結 GCC 執行階段函式庫。** 執行的電腦不必另外安裝 MinGW 執行階段，代價是執行檔較大。

## 限制

- 多通道 CSV 欄位錯置，如上所述。
- 緩衝區只保留最新一塊且沒有鎖。主迴圈來不及處理時會漏掉資料，或讀到新舊混合的內容，程式不會警告。
- 資料先留在記憶體，累積到 `second` 次才寫檔。按 `Ctrl+C` 時，尚未寫出的資料會遺失。
- 讀取發生錯誤後，讀取執行緒會停止，但主程式不會結束。
- 主迴圈沒有等待，會持續占用一個 CPU 核心。

## 相關專案

- [DAQ-Utility](https://github.com/JW-Albert/DAQ-Utility)：Linux 版，同時採集 NI-DAQmx 與兩個音效裝置，並已改為每列一個時間點的讀取順序。

## 授權

本 repo 目前沒有 `LICENSE` 檔案。第三方檔案依各自的授權：

- `include/NiDAQmx/`：National Instruments 的標頭檔與函式庫，版權屬 National Instruments。
- `include/iniReader/`：[inih](https://github.com/benhoyt/inih)，BSD-3-Clause，Copyright (C) 2009-2020 Ben Hoyt。
