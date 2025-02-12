# 4팀 백엔드 API 명세서

## 1. 홈화면(이번주 포인트, 근력운동 횟수, 운동 상세기록)

1-1.  포인트 조회
**URI**: `GET /api/points/thisweek`

**설명**: 유저의 일주일간의 총 운동 포인트를 조회합니다.

### 응답 본문

```json
{
"message" : "포인트 조회 성공",
"user_id" : int,
"point" : "int"
}
``` 