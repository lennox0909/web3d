# Web 3D 在 VR／MR 眼鏡上的應用

關鍵在於：**一般 Web 3D 負責「畫出 3D 場景」，WebXR 則負責把場景接進 VR／MR 眼鏡，取得頭部位置、雙眼視角、手勢與手把輸入。**

可以把它們理解成：

- **Three.js／Babylon.js／A-Frame**：建立 3D 場景、模型、材質與互動。
- **WebGL／WebGPU**：進行圖形渲染。
- **WebXR**：取得頭顯姿態、雙眼視角、手把與手勢。
- **VR／MR 眼鏡**：分別渲染左眼、右眼畫面，讓使用者看到具有立體感、可走動互動的虛擬世界。

```text
Three.js／Babylon.js／A-Frame
        ↓ 建立 3D 場景、模型、材質與互動
WebGL／WebGPU
        ↓ 進行圖形渲染
WebXR
        ↓ 取得頭顯姿態、雙眼視角、手把與手勢
VR／MR 眼鏡
        ↓ 分別渲染左眼、右眼畫面
使用者看到具有立體感、可走動互動的虛擬世界
```

## 一、戴上眼鏡後，Web 3D 會發生什麼變化？

普通網頁中的 3D 模型通常只能用滑鼠旋轉；進入 WebXR 後，則可以：

- **頭部追蹤（6DoF）**：使用者低頭、走動或轉身，虛擬場景會跟著改變視角。
- **立體渲染**：分別計算左右眼看到的畫面，產生深度感。
- **真實尺度**：WebXR 通常以「公尺」為單位，因此可以把虛擬機器或建築直接放大到 1:1。
- **空間互動**：用手把射線、雙手抓取，或 Apple 的「注視＋捏合」選取物件。
- **沉浸式音效**：搭配 Web Audio API，讓聲音看起來來自虛擬物體的位置。

WebXR 主要有三種呈現方式：

| 模式 | 說明 |
| --- | --- |
| `inline` | 3D 內容仍嵌在一般網頁中，不進入完整沉浸模式 |
| `immersive-vr` | 進入完整虛擬環境，取代使用者原本看到的真實環境 |
| `immersive-ar` | 透過 passthrough 看到真實環境，再疊加虛擬物件；支援度依裝置而定 |

## 二、在 Apple Vision Pro 上的應用

Apple Vision Pro 使用 **visionOS Safari**。Apple 已在 visionOS 2 的 Safari 中支援 WebXR 的沉浸式 VR 體驗，因此使用者可以：

1. 開啟 Safari 網址。
2. 點擊網頁中的「進入 VR」按鈕。
3. 授權後進入完整的 Web 3D 虛擬場景。
4. 使用眼睛注視並捏合手指來操作。
5. 隨時按下 Digital Crown 離開沉浸式體驗。

### 適合的應用

- **虛擬產品發表會**：使用者走進虛擬展場，近距離查看汽車、家具或建築。
- **設計審查**：設計師以真實尺寸檢查產品，用注視與捏合切換顏色、拆解零件。
- **虛擬教學**：進入人體、歷史場景或實驗室，透過互動式模型學習。
- **沉浸式展覽**：將 3D 模型、動畫、空間音效與導覽資訊組合在同一個網址中。

### 開發時要注意

Vision Pro 的互動核心是**眼睛與雙手**，不是傳統 VR 手把，所以不能直接假設 Meta 的手把介面一定適用。

此外，**Vision Pro 的 WebXR 與 Meta 的 MR／passthrough 能力不能視為完全相同**。若專案需要深度結合真實房間、空間錨定或複雜 MR 效果，應依目前的 visionOS 版本實機確認，並評估原生 **RealityKit／visionOS** 開發，而非直接移植 Meta 的 `immersive-ar` 程式。

## 三、在 Meta Quest VR／MR 眼鏡上的應用

這裡的 Meta 裝置指 **Quest 系列 VR／MR 頭顯**。Meta Quest Browser 支援 WebXR，使用者同樣能透過網址進入瀏覽器中的沉浸式體驗，不一定要先從商店安裝原生 App。

Meta 通常可支援：

- `immersive-vr`：完整虛擬實境。
- `immersive-ar`：彩色 passthrough 混合實境。
- 頭部與 Touch 手把追蹤。
- 雙手追蹤。
- 平面偵測：尋找桌面、牆壁或地面。
- 空間錨點：把虛擬物件固定在真實世界的特定位置。

實際功能仍會依頭顯型號、Horizon OS 與瀏覽器版本而不同。

### 適合的應用

- **工廠與設備培訓**：學員在虛擬設備前練習操作，手把或雙手模擬維修流程。
- **MR 工業導覽**：在真實桌面上疊加 1:1 或縮小比例的設備模型，顯示即時感測數據。
- **多人虛擬會議**：透過 WebSocket 或 WebRTC 同步多人位置、語音與模型狀態。
- **房地產與建築展示**：在桌上呈現建築模型，或進入 1:1 虛擬空間參觀。
- **輕量 VR 遊戲與教育內容**：更新網站即可發布新版本，不必每次重新安裝。

> **Ray-Ban Meta AI 眼鏡屬於另一個穿戴式平台**，不能直接假設它與 Quest 一樣支援完整的 WebXR 沉浸式開發。

## 四、Apple Vision Pro 與 Meta Quest 的差異

| 項目 | Apple Vision Pro | Meta Quest |
| --- | --- | --- |
| 主要瀏覽器 | visionOS Safari | Meta Quest Browser |
| Web 3D 進入方式 | Safari＋WebXR | Quest Browser＋WebXR |
| 主要沉浸模式 | 以 `immersive-vr` 為核心 | VR，以及依機型支援的 MR／`immersive-ar` |
| 典型輸入 | 注視、捏合、雙手追蹤 | Touch 手把、雙手、頭部追蹤 |
| 空間運算 | 可結合 visionOS 的空間能力，但 WebXR 能力需個別確認 | Passthrough、平面偵測、錨點等 MR 功能較常見 |
| 跨平台設計重點 | 不能假設有手把，也不能直接複製 Meta 的 MR 程式 | 不能假設所有機型與瀏覽器版本功能一致 |

## 五、用 Three.js 的基本開發方式

Three.js 已封裝大部分 WebXR 細節。以下程式只示意 WebXR 的接入方式，`scene` 與 `camera` 請先自行建立：

```js
import * as THREE from "three";
import { VRButton } from "three/addons/webxr/VRButton.js";

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.xr.enabled = true;

document.body.appendChild(renderer.domElement);

// 產生「Enter VR」按鈕，並處理 WebXR Session
document.body.appendChild(VRButton.createButton(renderer));

renderer.setAnimationLoop(() => {
  // 更新動畫、手把或手勢互動
  renderer.render(scene, camera);
});
```

實際專案還需要：

- 建立場景、相機、燈光與 glTF／GLB 模型。
- 使用射線（Raycaster）處理選取、抓取與 UI 按鈕。
- 以 `navigator.xr.isSessionSupported()` 偵測裝置能力。
- 提供不支援 XR 時的一般網頁 3D 退路。
- 部署到 **HTTPS**，並由使用者主動點擊才能進入 XR。

## 六、實務上最大的挑戰：效能與舒適度

VR 眼鏡多是獨立運算裝置，不能直接把高階 PC 的 3D 場景搬進去。建議：

- 壓低模型面數、貼圖尺寸與 Draw Calls。
- 使用 glTF／GLB，並搭配適當的模型與貼圖壓縮。
- 盡量使用烘焙燈光，減少即時陰影和後製效果。
- 維持穩定幀率，避免掉幀造成暈眩。
- 減少強制移動攝影機；必要時提供傳送移動、快速轉向等舒適選項。
- UI 要夠大、夠遠，並以真實尺寸設計。
- 最後一定在**真實眼鏡上測試**，模擬器無法完整驗證舒適度、手勢與效能。

## 七、總結與選擇建議

**簡單選擇建議：**若目標是快速交付、容易更新、跨裝置使用的 VR 展示、培訓或 MR 原型，Web 3D＋WebXR 很適合；若需要頂級畫質、複雜系統整合或深度原生空間能力，則原生 Unity、Unreal、RealityKit 或 Meta 原生開發通常更合適。

## 官方參考資料

- [Apple：Build immersive web experiences with WebXR](https://developer.apple.com/videos/play/wwdc2024/10066/)
- [Meta：WebXR Workflow](https://developer.oculus.com/documentation/web/webxr-workflow/)
- [Meta：WebXR Mixed Reality](https://developer.oculus.com/documentation/web/webxr-mixed-reality/)
