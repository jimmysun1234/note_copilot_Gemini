# 📅 2026-12-01 (週二)｜【電力電子】Boost 與 Buck-Boost 轉換器 DCM 分析與動態控制基礎
> **科目**：`電力電子` ｜ **上課日期**：`2026-12-01` ｜ **原始檔案**：`incoming/電力電子/2026-12-01.pdf`

## 📌 3 分鐘核心摘要
- 深入探討 **Boost 轉換器** 在不連續導通模式（DCM）下的工作模態、電壓轉換比 $M(D, K)$ 以及峰值電流 $I_{\text{pk}}$ 的完整推導。
- 引入小紋波近似（Small Ripple Approximation），利用電感伏秒平衡與電容安培秒平衡聯立求解非線性電路方程。
- 分析 **Buck-Boost 轉換器** 在邊界導通模式（BCM）下的關鍵參數 $K_{\text{crit}}$ 與轉換效率特性曲線。
- 引入動態與控制（Dynamic & Control）單元，建立小訊號擾動模型與控制迴路方塊圖的基本觀念。

---

## 📖 結構化重點筆記（含自動剪貼圖表）
## 1. Boost 轉換器在 DCM 下之電路模態與基本假設

在分析 **Boost 轉換器** 於不連續導通模式（DCM）的運作時，假設輸出電壓保持近乎定值，並採用小紋波近似（Small Ripple Approximation），即視 $v(t) \approx V$ 。整個開關週期 $T$ 被劃分為三個主要的時間區段：

- **區段一（ $0 \sim D_1 T$ ）**：主開關 $Q$ 導通，二極體 $D$ 截止。
 電感電壓表示式為：
 

$$
v_L(t) = V_g
$$

 電容電流表示式為：
 

$$
i_C(t) = -\frac{V}{R}
$$

- **區段二（ $D_1 T \sim (D_1 + D_2) T$ ）**：主開關 $Q$ 截止，二極體 $D$ 導通釋放能量。
 電感電壓表示式為：
 

$$
v_L(t) = V_g - V
$$

 電容電流表示式為：
 

$$
i_C(t) = i_L(t) - \frac{V}{R}
$$

- **區段三（ $(D_1 + D_2) T \sim T$ ）**：主開關 $Q$ 與二極體 $D$ 皆截止，電感電流歸零（ $i_L(t) = 0$ ）。
 電感電壓表示式為：
 

$$
v_L(t) = 0
$$

 電容電流表示式為：
 

$$
i_C(t) = -\frac{V}{R}
$$

> 🖼️ **Boost轉換器DCM三種電路模態與電壓電流波形**（擷取自第 1 頁）
> ![Boost轉換器DCM三種電路模態與電壓電流波形](assets/2026-12-01_2026-12-01_fig_1.png)

上圖展示了 Boost 轉換器在 DCM 下的電路開關三種模態、電感電壓 $v_L(t)$ 脈衝波形以及電容電流 $i_C(t)$ 的非連續波形。座標軸橫軸為時間 $t$ （週期為 $T$ ），縱軸分別為電壓與電流。在第三區段中，電感電流降至零並維持平坦，這正是 DCM 的核心特徵，導致輸出電壓對負載變化更加敏感。

---

## 2. 完整數學公式推導（Step-by-Step）

為了求得 DCM 下的電壓轉換比 $M(D, K)$ 與峰值電流 $I_{\text{pk}}$ ，必須依序透過電感伏秒平衡與電容安培秒平衡進行代數求解。

### Step 1：利用電感伏秒平衡（Volt-Second Balance on $L$ ）
在穩態下，一個開關週期內電感電壓的平均值必須為零：

$$
\frac{V_g D_1 T + (V_g - V) D_2 T}{T} = 0
$$

展開並化簡可得方程式 $\langle 1 \rangle$ ：

$$
\frac{V}{V_g} = \frac{D_1 + D_2}{D_1} \quad \text{--- } \langle 1 \rangle
$$

### Step 2：利用電容安培秒平衡（Ampere-Second Balance on $C$ ）
一個開關週期內電容電流的平均值必須為零（ $\langle i_C \rangle = 0$ ）：

$$
\int_{0}^{T} i_C(t) \, dt = \left(-\frac{V}{R}\right) D_1 T + \int_{0}^{D_2 T} \left( i_L(t) - \frac{V}{R} \right dt + \left(-\frac{V}{R}\right) (1 - D_1 - D_2) T = 0
$$

利用三角形面積法計算電感電流波形的平均值，峰值電流為：

$$
I_{\text{pk}} = \frac{V_g D_1 T}{L} \quad \text{--- } \langle 3 \rangle
$$

將三角形面積代入安培秒平衡式中可得方程式 $\langle 2 \rangle$ ：

$$
\frac{I_{\text{pk}} D_2 T}{2} = \frac{V}{R} \quad \text{--- } \langle 2 \rangle
$$

### Step 3：聯立求解電壓轉換比 $M(D, K)$ 
將方程式 $\langle 3 \rangle$ 的 $I_{\text{pk}}$ 代入 $\langle 2 \rangle$ 中，消去 $T$ 並引入無因次參數 $K = \frac{2L}{RT}$ ：

$$
D_2 = \frac{V_g D_1^2}{V K}
$$

將 $D_2$ 代回方程式 $\langle 1 \rangle$ 進行整理：

$$
\frac{V}{V_g} = 1 + \frac{D_2}{D_1} = 1 + \frac{V_g D_1^2}{V K D_1} = 1 + \frac{V_g D_1}{V K}
$$

兩邊同乘以 $V/V_g$ 整理成關於 $V/V_g$ 的二次方程式：

$$
\left(\frac{V}{V_g}\right)^2 - \left(\frac{V}{V_g}\right) - \frac{D_1^2}{K} = 0
$$

利用一元二次方程式公式解，並取正根（因 $V/V_g > 0$ 與 $D_1 > 0$ ）：

$$
M(D, K) = \frac{V}{V_g} = \frac{1 + \sqrt{1 + \frac{4D_1^2}{K}}}{2}
$$

> 🖼️ **Boost轉換器Kcrit分界線與DCM特性曲線**（擷取自第 1 頁）
> ![Boost轉換器Kcrit分界線與DCM特性曲線](assets/2026-12-01_2026-12-01_fig_2.png)

上圖描繪了 $M(D, K)$ 隨工作佔空比 $D$ 與參數 $K$ 變化的特性曲線族。橫軸為工作佔空比 $D$ ，縱軸為電壓轉換比 $M$ 。圖中清楚標示了連續導通模式（CCM）與不連續導通模式（DCM）的分界線 $K_{\text{crit}}$ ，當 $K < K_{\text{crit}}$ 時電路自動進入 DCM，電壓轉換比不再僅與 $D$ 有關，還嚴重受負載電阻 $R$ 的影響。

---

## 3. Buck-Boost 轉換器與動態控制基礎

除了 Boost 轉換器外，板書亦延伸探討了 **Buck-Boost 轉換器** 在邊界導通模式（BCM）下的關鍵參數條件：

- **臨界參數 $K_{\text{crit}}$ **：
 

$$
K_{\text{crit}} = D (1 - D)^2
$$

- **DCM 判別準則**：
 當 $K < K_{\text{crit}}$ 時，電路操作於 DCM；反之當 $K > K_{\text{crit}}$ 時，電路操作於 CCM。

在板書的下半部（Part II: Dynamics & control），引入了閉迴路控制系統的動態模型：
- 佔空比擾動表示式：
 

$$
d(s) = D + \hat{d}(s)
$$

- 正弦擾動輸入：
 

$$
\Delta d(s) = \hat{D}_m \cos(\omega t)
$$

- 藉由交流建模（AC Modelling）、控制器設計（Compensator Design）與脈寬調變（PWM）方塊圖，分析輸出電壓 $v_O(t)$ 的小訊號響應與頻域特性。

> 🖼️ **Buck-Boost轉換器BCM推導與M(K,D)特性圖**（擷取自第 2 頁）
> ![Buck-Boost轉換器BCM推導與M(K,D)特性圖](assets/2026-12-01_2026-12-01_fig_3.png)

> 🖼️ **動態與控制小訊號模型與PWM控制方塊圖**（擷取自第 2 頁）
> ![動態與控制小訊號模型與PWM控制方塊圖](assets/2026-12-01_2026-12-01_fig_4.png)

---

## 🖼️ 原始板書/講義高畫質對照（已自動去陰影與銳利化）
<details>
<summary>👉 點此展開查看完整板書原圖（共 2 頁）</summary>

#### 📄 第 1 頁
![第 1 頁](assets/2026-12-01_2026-12-01_page_1.png)

#### 📄 第 2 頁
![第 2 頁](assets/2026-12-01_2026-12-01_page_2.png)

</details>

---

## 💡 後續複習提示詞 (Prompt)
```markdown
你現在是「電力電子」領域的教學專家。請根據上述「Boost 與 Buck-Boost 轉換器 DCM 分析與動態控制基礎」的筆記內容，出 3 題觀念驗證題（包含 1 題陷阱選擇題與 2 題推導/問答題），並附上詳細詳解與評分標準。
```
