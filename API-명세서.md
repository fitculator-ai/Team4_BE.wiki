# 4팀 백엔드 API 명세서

## 1. 홈화면(포인트 조회, 근력운동 횟수, 운동 기록, +버튼)

### 1-1.  포인트 조회
**URI**: GET /api/points/weekly?user_id={user_id}

**설명**: 유저의 일주일간의 총 운동 포인트를 조회합니다.

### 응답 본문

```json
{
"message" : "포인트 조회 성공",
"user_id" : 123,
"point" : 123
}
``` 

### 1-2. 근력운동 횟수
**URI**: GET /api/training-logs/strength/count?user_id={user_id}

**설명**: 유저의 일주일간 근력 운동 횟수를 조회합니다.

### 응답 본문
```json
{
"message" : "횟수 조회 성공",
"user_id" : "123",
"counts" : "123"
}
```

### 1-3. 운동 기록
**URI**: GET api/training-logs?user_id={user_id}

**설명**: 유저가 이번주에 한 운동의 기록을 가져옵니다. 운동 획득 포인트, 운동의 이름, 끝난 시간, 진행한 시간, 운동 강도 등이 포함됩니다.

### 응답 본문
```json
{
"message" : "유저 운동기록 조회 성공"
"gained_point" : "36",
"avg_bpm" : "130",
"training_name" : "달리기"
"end_at" : "YYYY-MM-DD HH:MM:SS",
"duration" : "MM",
"training_intensity" : "높음"
}
```

### 1-4. + 버튼(운동 기록 추가)
**URI**: POST api/training-logs/

**설명**: 유저가 운동기록을 직접 추가합니다. 

### 요청 본문
```json
{
"user_id" : "123",
"training_type" : "유/무산소",
"training_name" : "등산",
"end_at" : "YYYY-MM-DD HH:MM:SS",
"duration" : "30",
"avg_bpm" : "123",
"max_bpm" : "123"
"training_intensity" : "높음"
}
```

### 응답 본문
```json
{
"message" : "기록 저장이 완료되었습니다",
"user_id" : "123",
"training_type" : "유/무산소",
"training_name" : "등산",
"end_at" : "YYYY-MM-DD HH:MM:SS",
"duration" : "30",
"avg_bpm" : "123",
"max_bpm" : "123"
"training_intensity" : "높음"
}
```

## 2. 마이페이지(마이페이지 조회, 수정)
### 2-1. 마이페이지 조회(get_profile)
**URI**: GET /api/get_profile?user_id=123&date=2025-02-13


**설명**: 사용자의 정보를 조회합니다.

### 응답 본문1

```json
{
	"message" : "이전 운동기록이 없습니다.",
	"user_name" : "홍길동"
}
``` 
### 응답 본문2

```json
{
	"name" : "홍길동",
	"heartbeat" : "80"
	"exercise_records" : [
	{
		"exercise" : "사이클",
		"end_time" : "2025/2/12",
		"duration" : "220",
		"heartbeat" : "120",
		"intensity": "매우낮음"
	},
	{
		"exercise" : "달리기",
		"end_time" : "2025/2/12",
		"duration" : "30",
		"heartbeat" : "100",
		"intensity": "매우낮음"
	},
	]
}
``` 

### 2-2. 프로필수정(edit_profile)
**URI**: PUT /api/PUT/edit_profile?user_id=123


**설명**: 사용자의 정보를 수정합니다.

### 요청 본문
```json
{
	"user_id" : 123,
	"name" : "홍길동",
	"nickname" : "null",
	"birth" : "2023/1/10"
}
```

### 응답 본문
```json
{
	"name" : "홍길동",
	"nickname" : "null",
	"birth" : "2023/1/10"
}
```
