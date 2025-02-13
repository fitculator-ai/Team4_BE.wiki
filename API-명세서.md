# 4팀 백엔드 API 명세서

## 1. 홈화면
* 포인트 조회
* 근력운동 횟수 조회
* 운동 기록 조회
* 운동 추가
* 운동 기록 수정
* 운동 기록 삭제
* 유산소 리스트
* 근력 리스트
* 유저 리스트(로그인 대용)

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
**URI**: GET /api/exercise-logs/strength/count?user_id={user_id}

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
**URI**: GET api/exercise-logs?user_id={user_id}

**설명**: 유저가 이번주에 한 운동의 기록을 가져옵니다. 운동 획득 포인트, 운동의 이름, 끝난 시간, 진행한 시간, 운동 강도 등이 포함됩니다.

### 응답 본문
```json
{
"message" : "유저 운동기록 조회 성공"
"gained_point" : "36",
"avg_bpm" : "130",
"exercise_name" : "달리기"
"end_at" : "YYYY-MM-DD HH:MM:SS",
"duration" : "MM",
"exercise_intensity" : "높음"
}
```

### 1-4. + 버튼(운동 기록 추가)
**URI**: POST api/exercise-logs/

**설명**: 유저가 운동기록을 직접 추가합니다. 

### 요청 본문
```json
{
"user_id" : "123",
"exercise_name" : "등산",
"exercise_type" : "[유산소, 근력]",
"avg_bpm" : "123",
"max_bpm" : "123",
"end_at" : "YYYY-MM-DD HH:MM:SS",
"duration" : "30",
"earned_point" : "30",
"exercise_intensity" : "높음",
"exercise_detail" : "힘들다"
}
```

### 응답 본문
```json
{
"message" : "기록 저장이 완료되었습니다",[{
"user_id" : "123",
"exercise_name" : "등산",
"exercise_type" : "[유산소, 근력]",
"avg_bpm" : "123",
"max_bpm" : "123",
"end_at" : "YYYY-MM-DD HH:MM:SS",
"duration" : "30",
"earned_point" : "30",
"exercise_intensity" : "높음",
"exercise_detail" : "힘들다"
}]
}
```
### 1-5. 운동 기록 수정
**URI**: PATCH api/exercise-logs/

**설명**: 운동 기록을 항목별로 수정합니다.

### 요청 본문 ex) 운동 이름만 바꾸고싶다(등산 -> 하이킹)
```json
{"exercise_name" : "하이킹"}
```

### 응답 본문
```json
{"message" : "변경이 완료되었습니다", [{"exercise_name" : "하이킹"}]}
```

### 1-6. 운동 기록 삭제
**URI**: DELETE api/exercise-logs?user_id={user_id}&id={id}

**설명**: 유저의 운동기록을 삭제합니다.

### 응답 본문
```json

{
"message" : "삭제 완료"
}
```
### 1-7. 유산소, 근력 리스트
**URI**: GET api/cardio-exercise?exercise_type={type}

**설명**: 운동 로그 추가 시, 유산소운동 리스트를 반환합니다. 유산소/근력 버튼 클릭하면 클릭한 값이 type에 저장됩니다.
### 응답 본문
```json
["하이킹", "등산", "달리기", "걷기", "HIIT"]
["벤치프레스", "스쿼트", "데드리프트"]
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
**URI**: PUT /api/edit_profile?user_id=123


**설명**: 사용자의 정보를 수정합니다.

### 요청 본문
```json
{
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
