# 星座 × MBTI 個人分析網站｜後端

輸入生日與 MBTI，取得星座、今日運勢與人格分析的全端網站。
本 repo 是 **Django REST API 後端**；前端（Vue 3）請見 [zodiac-mbti-project](https://github.com/lien-123/zodiac-mbti-project)。

## 功能與 API
| 功能 | API | 說明 |
|---|---|---|
| 註冊 | `POST /api/register/` | 建立使用者帳號 |
| 登入 | `POST /api/login/` | 回傳 JWT（access / refresh token） |
| 更新 Token | `POST /api/token/refresh/` | 以 refresh token 換新的 access token |
| 送出個人資料 | `POST /api/submit/` | 由生日計算星座，並儲存使用者的 MBTI |
| 今日運勢 | `POST /api/horoscope/` | 依星座回傳今日運勢 |
| MBTI 查詢 / 更新 | `GET`、`POST /api/mbti/` | 需登入；驗證是否為 16 型人格之一 |

## 技術重點
- **JWT 驗證**：使用 `djangorestframework-simplejwt`，受保護的 API 需帶 access token
- **資料模型**：`Profile` 與 Django `User` 一對一關聯，儲存 MBTI
- **輸入驗證**：生日格式、MBTI 類型白名單檢查
- **跨來源請求**：以 `django-cors-headers` 讓 Vue 前端呼叫 API
- **設定管理**：機密設定由 `.env` 讀取（見 `.env.example`）

## 技術棧
Python · Django 5 · Django REST Framework · SimpleJWT · SQLite

## 執行方式
```bash
python -m venv venv
venv\Scripts\activate          # macOS / Linux: source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python manage.py migrate
python manage.py runserver     # http://localhost:8000
```
再依 [前端 README](https://github.com/lien-123/zodiac-mbti-project) 啟動 Vue 前端。
