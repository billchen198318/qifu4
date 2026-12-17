# qífū-4 前端開發手冊 (Frontend Development Guide)

本文件詳述 qífū-4 前端系統的架構設計、狀態管理、權限控制及開發指引。

## 1. 架構概述 (Architecture Overview)

前端基於 **Nuxt 3** 框架構建，設定為 **SPA 模式** (ssr: false)，主要使用 **TypeScript** 與 **Composition API (`<script setup>`)** 進行開發。

### 主要技術
*   **Framework**: Nuxt 3 (Vue 3 + Vite)。
*   **Language**: TypeScript。
*   **State Management**: Pinia (使用 `baseStore` 並定義 Interface 確保型別安全)。
*   **Styling**: Bootstrap 5 (透過 `useBootstrap.client.ts` 插件載入) 與 Bootstrap Icons。
*   **HTTP Client**: `composables/useApi.ts` 封裝 Nuxt `$fetch`。

## 2. 身份驗證與安全性 (Auth & Security)

後端以 HttpOnly、Secure Cookie 傳送實際 Token。`components/BaseHelper.ts` 另寫入 `QIFU4VNX__uat_flag` 與 `QIFU4VNX__urt_flag`，值為 `Y`，供前端判斷是否嘗試還原登入狀態。

### 路由中間件 (`middleware/auth.ts`)
*   **具名中間件**: 頁面透過 `definePageMeta({ middleware: ['auth'] })` 引用。
*   **還原登入狀態**：除 `/login` 外，缺少任一旗標就導向登入頁。兩個旗標都存在且 Store 尚無登入資料時，呼叫 `/auth/validLogined`。驗證失敗會清除旗標和使用者資料並返回登入頁。
*   **載入選單**：已登入且 `menuList` 為空時，呼叫 `/menu/getMemuItemAndProgList`，將回應的 `menuList` 和 `programList` 分別存入 Store 的 `menuList` 和 `progList`。
*   **權限校驗**: 透過 `checkHasPermission` 檢查使用者路徑權限。

### CSRF 防護
*   透過 `plugins/csrf.client.ts` 自動處理 Token 同步。
*   在 `useApi` 中已封裝自動在 Header 帶入 `X-XSRF-TOKEN`。

### API 呼叫與攔截 (`composables/useApi.ts`)
*   **續期與重試**：一般 API 回傳 401 時，`useApi` 呼叫 `/auth/refreshNewToken`。同時遇到 401 的請求會等待同一次刷新，成功後各自重試一次。刷新失敗會清除旗標並導向 `/login`。
*   **例外**：登入頁及 `/auth/signin`、`/auth/logout`、`/auth/validLogined`、`/auth/refreshNewToken` 不觸發自動續期。
*   **錯誤處理**：400、404、500 等錯誤會在瀏覽器以 `alert` 提示並拋出錯誤。

## 3. 目錄結構 (Directory Structure)

*   `pages/`: 頁面組件，採用 `<script setup lang="ts">` 寫法。
*   `components/`: 通用 UI 組件。
    *   `BaseHelper.ts`: 核心工具函數（Cookie、權限、路徑處理等）。
    *   `GridHelper.ts`: 提供表格配置與分頁輔助函式。
    *   `Grid.vue` / `GridPagination.vue`: 現代化的表格與分頁組件。
*   `store/`: Pinia Store 定義（`baseStore.ts`）。
*   `types/`: 全域 TypeScript 介面定義（`index.ts`）。
*   `composables/`: 自定義組合式函式（如 `useApi.ts`）。

## 4. 開發規範 (Development Guide)

### 環境變數
以下指令及路徑以 `frontend-v-nx/` 為基準。`.env` 的本機設定如下。
```text
VITE_API_URL=http://127.0.0.1:8088/api
VITE_CK_HEAD_NAME=QIFU4VNX
```

後端 Token 和前端旗標都設有 `Secure`。若用 HTTP 開發時瀏覽器未保存或送出 Cookie，請檢查瀏覽器的 Cookie 封鎖原因，並改用 HTTPS 同時提供前端與 API。

### 常用指令
```bash
# 安裝依賴
npm install

# 啟動開發環境 (預設 8077 port)
npm run dev

# 專案打包
npm run build
```

### 呼叫 API 範例 (推薦方式)
```typescript
// 在 <script setup> 中
const response = await useApi('/your-feature/query', {
  method: 'POST',
  body: { id: 'test' }
});
```
