
# 第 13 週：Nand2Tetris 作業系統

## 基本資料

- 姓名：禚鎮龍
- 學號：111410567
- 課程：計算機結構
- 作業週次：第 13 週
- 作業編號：Issue #20

---

## 一、專案介紹

本週作業主要探討 Nand2Tetris 第 12 章的作業系統（Operating System），了解作業系統的設計架構、核心功能以及實際運作原理。

Nand2Tetris 的作業系統是使用 Jack 語言撰寫的系統函式庫，提供應用程式操作硬體所需要的基本功能，例如記憶體管理、數學運算、文字輸出、圖形繪製及鍵盤輸入。

與 Windows、Linux 等現代作業系統相比，Jack OS 並沒有多工處理、檔案系統及使用者權限管理等複雜功能，而是著重於展示電腦硬體與軟體之間的關係。

---

## 二、系統整體架構

```mermaid
flowchart TD
    A[Jack 應用程式] --> B[Jack OS 系統函式庫]
    A --> C[Jack Compiler]
    B --> C
    C --> D[VM Code]
    D --> E[VM Translator]
    E --> F[Hack Assembly]
    F --> G[Assembler]
    G --> H[Hack Machine Code]
    H --> I[Hack CPU]
    I --> J[RAM]
    I --> K[Screen]
    I --> L[Keyboard]
```

Jack 應用程式與作業系統經過編譯器轉換為 VM 指令，再透過 VM Translator 與 Assembler 轉換成 Hack CPU 可以執行的機器碼。

作業系統在其中提供高階的操作介面，讓程式設計者不需要直接處理底層硬體指令。

---

## 三、作業系統八大核心模組

| 檔案名稱 | 主要功能 | 常用函式 |
|---|---|---|
| Array.jack | 陣列管理 | new、dispose |
| Keyboard.jack | 鍵盤輸入 | keyPressed、readChar、readLine |
| Math.jack | 數學運算 | multiply、divide、sqrt |
| Memory.jack | 記憶體管理 | peek、poke、alloc、deAlloc |
| Output.jack | 文字輸出 | printChar、printString、printInt |
| Screen.jack | 螢幕圖形繪製 | drawPixel、drawLine、drawRectangle |
| String.jack | 字串處理 | new、appendChar、charAt、intValue |
| Sys.jack | 系統控制 | init、halt、wait、error |

這八個模組各自負責不同的系統功能，並透過函式呼叫互相合作。

---

## 四、各模組的設計與運作原理

### 4.1 Memory：記憶體管理

Memory 模組負責讀取、寫入、配置及回收記憶體。

主要函式：

- Memory.peek(address)：讀取指定記憶體位址。
- Memory.poke(address, value)：寫入指定記憶體位址。
- Memory.alloc(size)：配置指定大小的記憶體空間。
- Memory.deAlloc(object)：釋放不再使用的記憶體。

Hack 電腦的記憶體配置如下：

| 記憶體位址 | 用途 |
|---|---|
| 0～15 | 系統指標與暫存區 |
| 16～255 | Static 等保留區 |
| 256～2047 | Stack 慣用範圍 |
| 2048～16383 | Heap |
| 16384～24575 | 螢幕映射記憶體 |
| 24576 | 鍵盤映射位址 |

其中 Heap 主要用來儲存動態建立的物件、陣列及字串。

當程式需要新的記憶體空間時，Memory.alloc() 會尋找可用區塊並回傳位址；當物件不再使用時，則透過 Memory.deAlloc() 回收空間。

---

### 4.2 Array：陣列管理

Array 模組利用 Memory 模組配置連續的記憶體空間，讓程式可以透過索引存取資料。

例如：

```jack
var Array data;
let data = Array.new(3);
let data[0] = 10;
let data[1] = 20;
let data[2] = 30;
```

假設陣列的起始位址為 3000，記憶體配置如下：

| 記憶體位址 | 陣列索引 | 儲存數值 |
|---|---|---|
| 3000 | data[0] | 10 |
| 3001 | data[1] | 20 |
| 3002 | data[2] | 30 |

陣列元素的位址可以表示為：

```text
元素位址 = 陣列起始位址 + 索引
```

使用完畢後，可以透過 dispose() 釋放記憶體。

Jack 不會自動檢查陣列索引是否超出範圍，因此需要由程式設計者自行確認。

---

### 4.3 Math：數學運算

Hack ALU 主要提供基本算術與邏輯運算，沒有直接執行乘法及除法的指令，因此需要由 Math 模組透過軟體演算法完成。

主要功能：

- multiply()：乘法。
- divide()：整數除法。
- sqrt()：整數平方根。
- abs()：絕對值。
- min()：取得較小值。
- max()：取得較大值。

以 12 × 5 為例：

```text
5 = 101（二進位）

12 × 5
= 12 × (4 + 1)
= 48 + 12
= 60
```

乘法可以利用二進位位元判斷、數值倍增及加法完成。

除法可以透過倍增與減法求出整數商，而平方根則可以利用逐步搜尋的方式取得結果。

這些方法展示了如何使用基本硬體運算完成較複雜的數學功能。

---

### 4.4 String：字串處理

String 模組負責建立、儲存及修改字串。

字串通常由以下資料組成：

- 字元陣列。
- 目前字串長度。
- 最大儲存容量。

例如：

```jack
var String message;

let message = String.new(5);
do message.appendChar(72);
do message.appendChar(105);
```

ASCII 編碼 72 代表 H，105 代表 i，因此字串內容為：

```text
Hi
```

String 模組也提供字串與整數之間的轉換，例如 intValue() 與 setInt()。

---

### 4.5 Screen：螢幕繪製

Hack 電腦的螢幕解析度為：

```text
512 × 256 pixels
```

每個像素使用一個位元表示：

- 0：白色。
- 1：黑色。

每個記憶體字組包含 16 個位元，因此可以控制 16 個水平像素。

螢幕記憶體從位址 16384 開始。

像素座標與記憶體位址的關係如下：

```text
address = 16384 + y × 32 + floor(x / 16)

bit = x mod 16
```

例如像素座標為 (32, 3)：

```text
address = 16384 + 3 × 32 + 32 / 16
        = 16384 + 96 + 2
        = 16482

bit = 32 mod 16
    = 0
```

因此該像素對應 RAM[16482] 的第 0 位元。

Screen 模組透過位元遮罩修改指定像素，並利用像素繪製功能組合成直線、矩形及圓形。

---

### 4.6 Output：文字輸出

Hack 電腦沒有獨立的文字顯示硬體，因此文字需要透過螢幕像素繪製。

Output 模組使用字元點陣資料，將字母、數字及符號顯示在螢幕上。

典型的字元格大小為：

```text
8 × 11 pixels
```

主要函式：

- printChar()：輸出單一字元。
- printString()：輸出完整字串。
- printInt()：輸出整數。
- println()：換行。
- moveCursor()：移動游標。

例如：

```jack
do Output.printString("Hello World");
do Output.println();
do Output.printInt(100);
```

預期輸出：

```text
Hello World
100
```

Output 模組將文字轉換為像素資料，並寫入螢幕映射記憶體。

---

### 4.7 Keyboard：鍵盤輸入

Keyboard 模組透過記憶體映射方式取得鍵盤狀態。

Hack 電腦的鍵盤映射位址為：

```text
RAM[24576]
```

沒有按鍵時，該位址的數值為 0；按下按鍵時，則會儲存對應的鍵碼。

```mermaid
flowchart TD
    A[開始讀取鍵盤] --> B[讀取鍵盤映射位址]
    B --> C{是否有按鍵}
    C -->|否| B
    C -->|是| D[取得按鍵代碼]
    D --> E{按鍵是否放開}
    E -->|否| E
    E -->|是| F[回傳按鍵代碼]
```

Keyboard 模組透過輪詢方式等待使用者輸入，並提供單一字元、字串及整數的讀取功能。

---

### 4.8 Sys：系統控制

Sys 模組負責作業系統的初始化、程式啟動、延遲及錯誤處理。

主要函式：

- Sys.init()：初始化系統。
- Sys.halt()：停止程式。
- Sys.wait()：等待指定時間。
- Sys.error()：顯示錯誤代碼並停止程式。

系統啟動流程：

```mermaid
flowchart TD
    A[電腦啟動] --> B[VM Bootstrap]
    B --> C[設定 SP = 256]
    C --> D[Sys.init]
    D --> E[初始化 Memory]
    E --> F[初始化 Math]
    F --> G[初始化 Screen]
    G --> H[初始化 Output]
    H --> I[初始化 Keyboard]
    I --> J[Main.main]
    J --> K[Sys.halt]
```

以上為典型的系統初始化流程。

當所有必要模組完成初始化後，系統會執行 Main.main()，主程式結束後則停止正常執行流程。

---

## 五、Jack OS 實際應用範例

以下設計一個簡單的計算與圖形顯示程式，展示不同作業系統模組如何互相配合。

```jack
class Main {
    function void main() {
        var int a, b, result;
        var Array data;

        let a = 12;
        let b = 5;
        let result = a * b;

        let data = Array.new(3);

        let data[0] = a;
        let data[1] = b;
        let data[2] = result;

        do Output.printString("Calculation Result:");
        do Output.println();

        do Output.printInt(data[0]);
        do Output.printString(" * ");
        do Output.printInt(data[1]);
        do Output.printString(" = ");
        do Output.printInt(data[2]);
        do Output.println();

        do Screen.setColor(true);
        do Screen.drawRectangle(20, 40, 140, 80);

        do data.dispose();

        return;
    }
}
```

### 預期執行結果

```text
Calculation Result:
12 * 5 = 60
```

另外，螢幕上會顯示一個黑色矩形。

### 使用到的作業系統模組

| 模組 | 程式中的用途 |
|---|---|
| Math | 執行乘法運算 |
| Memory | 配置及回收記憶體 |
| Array | 儲存運算資料 |
| String | 建立輸出的文字內容 |
| Output | 顯示計算結果 |
| Screen | 繪製矩形 |
| Sys | 初始化與控制程式執行 |

此範例展示應用程式如何透過多個作業系統模組完成不同功能。

---

## 六、作業系統模組之間的關係

```mermaid
flowchart TD
    A[Main.jack] --> B[Array]
    A --> C[Math]
    A --> D[String]
    A --> E[Output]
    A --> F[Screen]
    A --> G[Keyboard]
    B --> H[Memory]
    D --> H
    E --> I[螢幕記憶體]
    F --> I
    G --> J[鍵盤映射位址]
    K[Sys] --> A
    H --> L[RAM]
```

作業系統的各個模組並不是完全獨立的。

例如：

- Array 需要 Memory 配置記憶體。
- String 需要記憶體空間儲存字元。
- Output 需要操作螢幕記憶體顯示文字。
- Keyboard 需要讀取鍵盤映射位址。
- Sys 負責初始化系統並啟動應用程式。

透過模組化設計，可以降低程式的複雜度，並提高程式碼的重複使用性。

---

## 七、測試程式介紹

第 12 章提供不同的測試程式，用來驗證各個作業系統模組。

| 測試資料夾 | 測試內容 |
|---|---|
| ArrayTest | 陣列建立、資料存取及釋放 |
| KeyboardTest | 鍵盤按鍵與輸入功能 |
| MathTest | 乘法、除法及平方根等運算 |
| MemoryTest | 記憶體讀寫、配置與回收 |
| OutputTest | 文字、數字及符號輸出 |
| ScreenTest | 像素及圖形繪製 |
| StringTest | 字串建立、修改及轉換 |
| SysTest | 系統控制及延遲功能 |

### 測試流程

1. 使用 Jack Compiler 編譯 Jack 原始碼。
2. 將 Jack 程式轉換成 VM 檔案。
3. 使用 VM Emulator 載入測試程式。
4. 執行測試並觀察結果。
5. 若有提供 .tst 與 .cmp 檔案，則進行自動比對。
6. 若結果不符合預期，則檢查並修正程式碼。

### 測試檔案用途

| 副檔名 | 用途 |
|---|---|
| .jack | Jack 原始程式碼 |
| .vm | 編譯後的 VM 指令 |
| .tst | 自動測試腳本 |
| .cmp | 預期測試結果 |
| .png | 測試結果參考圖片 |
| .gif | 測試結果參考動畫 |

本週主要進行作業系統架構與運作原理的閱讀整理，以上程式範例及測試流程為說明用途，尚未實際執行驗證。

---

## 八、Jack OS 與現代作業系統比較

| 比較項目 | Jack OS | 現代作業系統 |
|---|---|---|
| 記憶體管理 | 基本動態配置 | 完整記憶體管理 |
| 虛擬記憶體 | 無 | 通常支援 |
| 多工處理 | 無 | 通常支援 |
| 檔案系統 | 無 | 有 |
| 使用者權限隔離 | 無 | 有 |
| 鍵盤輸入 | 記憶體映射 | 驅動程式管理 |
| 螢幕輸出 | 直接操作螢幕記憶體 | 圖形系統與驅動程式 |
| 主要用途 | 電腦系統原理教學 | 一般電腦及應用程式執行 |

雖然 Jack OS 的功能較少，但仍然具有作業系統提供硬體抽象化及系統服務的基本概念。

---

## 九、學習心得

透過本週的作業，我了解到作業系統不只是提供使用者操作電腦的介面，也負責將底層硬體功能轉換成應用程式可以使用的系統服務。

在前幾週的課程中，學習了邏輯閘、ALU、CPU、記憶體、組合語言及 VM 指令，而本週的 Jack OS 則將這些內容連接起來。

其中讓我印象較深刻的是螢幕與鍵盤的記憶體映射方式。原本看似複雜的文字顯示及鍵盤輸入，其實可以透過讀取與修改特定記憶體位址完成。

另外，Math 模組也讓我了解到，即使硬體沒有直接提供乘法與除法指令，仍然可以利用基本的算術運算與軟體演算法完成。

透過這次整理，我對電腦從底層硬體到上層應用程式的整體架構有了更完整的認識，也更加了解作業系統在電腦系統中所扮演的角色。

---

## 十、結論

Nand2Tetris 的 Jack OS 透過八個核心模組，提供記憶體管理、數學運算、陣列、字串、螢幕、文字輸出、鍵盤輸入及系統控制等功能。

藉由模組化設計與 API 封裝，應用程式可以使用高階函式操作硬體，而不需要直接處理複雜的底層指令。

從邏輯閘到 CPU，再到 VM、編譯器與作業系統，Nand2Tetris 展示了一個完整電腦系統的建立過程。

---

## 十一、參考資料

- [Nand2Tetris 官方網站](https://www.nand2tetris.org/)
- [Project 12：The Operating System](https://www.nand2tetris.org/project12)
- [老師提供的 Nand2Tetris 第 12 章](https://github.com/ccc115a/co/tree/main/nand2tetris/12)
- [老師提供的課程教材](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view)
- [第 13 週作業 Issue #20](https://github.com/ccc115a/_co/issues/20)

---

本文件依據課程提供的參考內容及典型 Jack OS 設計原理整理，實際演算法細節可能因原始碼版本而有所不同。
