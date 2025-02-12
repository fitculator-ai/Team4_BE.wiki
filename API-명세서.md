# 4팀 백엔드 API 명세서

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
    "user_age": "int",
    "creat_at": "date",
    "photo_url": []
}
```
### 응답 본문

```json
{
    "message": "회원가입 성공",
    "user": {
        "id": "int",
        "name": "string",
        "nickname": "string",
        "age": "int",
        "gender": "string",
        "email": "string",
        "phone": "string",
        "create_at": "date",
        "photo_url": []
    }
}
```

## 1. 홈화면(주간 포인트, 근력운동 횟수, 운동 상세기록)

1-1. 주간 포인트 조회
**URI**: `GET /api/points/weekly`

**설명**: 유저의 일주일간의 총 운동 포인트를 조회합니다.

### 요청 본문

```json
{
}
