# 회원가입 API 명세서

## 1. 회원가입 요청

**URI**: `POST /api/signup`

**설명**: 새로운 사용자를 등록합니다. (소셜 로그인)

### 요청 본문

```json
{
    "user_name": "string",
    "user_nickname": "string",
    "user_email": "string",
    "user_phone_num": "string",
    "user_age": int,
    "creat_at": "date",
    "photo_url": []
}