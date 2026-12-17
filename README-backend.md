# qífū-4 後端開發手冊 (Backend Development Guide)

本文件詳述 qífū-4 後端系統的架構設計、核心技術、安全性機制及開發指南。

## 1. 架構概述 (Architecture Overview)

qífū-4 後端基於 **Spring Boot 4.1.0** 構建，採用多模組 (Multi-module) Maven 結構。各模組的 `pom.xml` 指定 Java 21。

### 核心模組
*   **core-app (`backend/app`)**: 主應用程式，包含 Controller、Config、API 定義及主要業務邏輯。
*   **core-base (`backend/base`)**: 基礎架構模組，定義 Constants、Exception、Message、以及通用的 Service/DAO 基礎介面。包含支援 JWT 與資料庫 Token 驗證的 `TokenStore` 體系。
*   **core-std (`backend/core`)**: 標準核心模組，包含與權限管理 (ACL)、系統代碼 (SysCode) 相關的實體類 (Entity) 與服務。

## 2. 技術棧 (Technology Stack)

*   **Runtime**: Java 21。
*   **Web Server**: `spring-boot-starter-web` 預設的內嵌 Tomcat（`server.port=8088`）。
*   **Persistence**: MyBatis (半自動 ORM，靈活控制 SQL)。
*   **Database**: MariaDB (支援 MySQL 協定)。
*   **Security**: Spring Security（版本由 Spring Boot 管理）。
*   **API Documentation**: SpringDoc OpenAPI (Swagger UI)。
*   **Web Services**: Apache CXF 4.1.x (支援 JAX-WS 與 JAX-RS)。
*   **Reporting**: JasperReports (PDF/Excel 報表生成)。

## 3. 安全性機制 (Security Mechanisms)

Spring Security 使用 `SessionCreationPolicy.STATELESS`。後端仍會在資料庫保存 Token 與到期時間，供驗證及撤銷使用。

### 身份驗證 (Authentication)
1.  **JWT 與 Cookie**: 登入成功後，後端生成 JWT Access Token 與 UUID Refresh Token。
2.  **HttpOnly Cookie**: Token **不返回**給前端 JS，而是透過 `Set-Cookie` 存入瀏覽器的 HttpOnly、Secure Cookie (`QIFU4VNX__uat` 與 `QIFU4VNX__urt`)。這能有效防止 XSS 攻擊竊取 Token。
3.  **前端旗標**: `AuthController` 返回 `accessToken: "Y"` 與 `refreshToken: "Y"` 給前端，僅作為登入狀態旗標。

### 刷新機制 (Token Refresh)
*   `POST /api/auth/validLogined` 會驗證兩種 Token。前端還原登入狀態時呼叫此端點，驗證失敗會回到登入頁。
*   `POST /api/auth/refreshNewToken` 不要求有效的 Access Token。當請求本文的 `refreshToken` 為空或 `Y` 時，後端從 Cookie 取得 Refresh Token，查核資料庫紀錄、期限及帳號狀態，再核發新的一組 Token。此端點仍需通過 CSRF 檢查。
*   **舊 Token 的效期**：刷新會覆寫瀏覽器 Cookie。`TokenStoreBuilder.save()` 新增紀錄，刷新流程未撤銷舊的 Refresh Token，因此舊值在到期前仍可能有效。

### 授權與攔截器 (Authorization & Interceptors)
*   **ControllerAuthorityCheckInterceptor**: 攔截 `/api/**` 請求，排除 `CoreAppConstants.AUTH_PATH` 所列的四個驗證端點及 `/api/PROG004D0001/**`。攔截器根據使用者的 Role 與 Permission 檢查是否有權存取特定功能 (PROG ID)。

### CSRF 防護
*   **SPA 支援**: 使用 `CookieCsrfTokenRepository` 並配合 `SpaCsrfTokenRequestHandler`。
*   **CSRF Token**: 前端優先讀取 `XSRF-TOKEN` Cookie，讀不到時使用先前從 `X-CSRF-TOKEN` 回應標頭保存的值，透過 `X-XSRF-TOKEN` 請求標頭送出。

## 4. 核心配置 (Key Configuration)

*   **資料庫配置**: 位於 `backend/app/src/main/resources/db1-config.properties`。
*   **MyBatis 配置**: `MyBatisConfig.java` 自動掃描 `org.qifu.core.mapper`。
*   **CORS 配置**: 在 `WebConfig.java` 中定義，允許跨域請求並暴露 `X-CSRF-TOKEN`。

## 5. API 開發範例

控制器位於 `org.qifu.core.api`。開發新功能時請遵循以下命名規範：
*   **命名**: `PROG[編號]Controller.java` (例如 `PROG001D0001Controller.java`)。
*   **路徑**: 統一掛載在 `/api/` 下。

### Auth API
*   `POST /api/auth/signin`: 使用者登入。
*   `POST /api/auth/validLogined`: 驗證登入狀態 (檢查 Cookie 內的 Token)。
*   `POST /api/auth/refreshNewToken`: 刷新 Access Token 與 Refresh Token。
*   `POST /api/auth/logout`: 登出並清除 Cookie。

---
*[返回安裝與初始化說明](./README.md)*
