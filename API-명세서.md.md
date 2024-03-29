```
```jsx
[ REQUEST ] 

< heder >
jwt-auth-token : eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyQHNhbXBsZS5jb20iLCJpYXQiOjE2NzE3MzAzNDQsImV4cCI6MTY3MTgxNjc0NH0.VpoW_KX-KHOW3QJ7ulVWnYnN-4xtv670Fde3xCL1Iiw
jwt-auth-refresh-token : d4e011f3-acd7-4951-84f9-ceeec3f478c6

==================================================
< 메인 >
GET	/api/main

==================================================

< 회원가입 >
POST	/api/auth/signup
{
	"username" : "user@sample.com",
	"password" : "1234",
	"role" : ["user, mod, admin"] -> 프론트에서 만들어서 줘야됨
}	

< 로그인 >
POST	/api/auth/signin
{
	"username": "user@sample.com",
	"password" : "1234"
}

< 단기 목표 >

- 데일리 등록 
POST	/api/daily
{
	"title" : "test제목",
	"alertDates" : "월화수목금",
	"alertStatus" : "ON",
	"alertTime" : "13:00",
	"content" : "test설명"

}

- daily_dates 등록
POST	/api/daily/{dailyId}/{2020-10-10}
{
	"dailyStatus" : "ON"

}

- 데일리 상세 조회
GET	/api/daily/{dailyId}/{date}

- 데일리 수정 
PUT	/api/daily/{dailyId}
{

	"title" : "test제목",
	"alertDates" : "월화수",
	"alertStatus" : "ON",
	"alertTime" : "13:00",
	"content" : "test설명"

}

- 데일리 삭제
DELETE	/api/daily/{dailyId}

- daily_dates 상태 변화 
PATCH	/api/daily/{dailyId}/{2020-10-10}/status
{
	"dailyStatusChange" : "OFF"
}

===============================================================

< 장기 목표 >

- 등록
POST	/api/goal
{	
	"title" : "test제목",
	"endDate" : "2023-01-16",
	"alertStatus" : "ON",
	"alertTime" : "15:00",
	"content" : "test설명",
	"goalStatus" : "ON"
}

- 상세 조회
GET	/api/goal/{goalId}

- 수정
PUT	/api/goal/{goalId}
{
	"title" : "test제목",
	"endDate" : "2020-10-16",
	"alertStatus" : "ON",
	"alertTime" : "15:00",
	"content" : "test설명",
	"goalStatus" : "ON"
}

- 삭제
DELETE	/api/goal/{goalId}

- 상태변화
PATCH	/api/goal/{goalId}/status
{
	"goalStatusChange" : "ON"
}

===============================================================

<성취 현황 캘린더, 한달 기준>
GET	/api/users/calender/{2020-10}

===============================================================

<완료 목표>
GET	/api/users/goals

===============================================================

< 일기 >

- 등록
POST	/api/diary/{goalId}
{
	"content" : "test내용"			
}

- 조회
GET	/api/diary/{goalId}

- 수정
PUT	/api/diary/{diaryId}
{
	"content" : "test내용"
}

- 삭제
DELETE	/api/diary/{diaryId}

===============================================================
===============================================================
===============================================================

[ RESPONSE ] 

< 회원가입 성공시>
{
	"message" : "USER REGISTERED SUCCESSFULLY!"
}

< 유저 정보(로그인), 리프레쉬 토큰 만료 후 >
{
	"userId" : 1,
	"username" : "user@sample.com",
	"roles" : ["ROLE_USER", "ROLE_MODERATOR", "ROLE_ADMIN],
	"accessToken" : "adfafdfdsf.aaffdsdf.asdfasfsaf",(jwt)
	"refreshToken" : "owefwisafofas-fwefasfd-wef"(uuid)
}

< 토큰 만료시 jwt 토큰 재발급 >
{
	"message" : "Token is refreshed successfully!",
	"accessToken" :asdfafadfdf.asdfwefasfd.asdfasfsf"(jwt)
}

===============================================================

< 메인 > 
{
    "dailyResponseList": {
        "daily": [
            {
                "title": "test제목2",
                "daily_id": 2,
                "alert_dates": "월화수목금",
                "daily_status": "OFF"
            }
        ]
    },
    "goalResponseList": {
        "goal": [
            {
                "title": "test제목2",
                "goal_id": 2,
                "created_at": "2022-12-30T02:17:36",
                "end_date": "2023-01-16",
                "goal_status": "ON"
            }
        ]
    }
}
 

===============================================================

< 단기 목표 >

- 데일리 등록 
{
	"success"
}

- daily_dates 등록
{
	"success"
}

- 데일리 상세 조회
{
	"dailyId" : 1,
	"title" : "test제목",
	"alertDates" : "월화수"
	"alertStatus" : "ON",
	"alertTime" : "13:00",
	"content" : "test설명",
	"dailyStatus" : "ON"
}

- 데일리 수정
{
	"success"
}

- 데일리 삭제
{
	"success"
}

- daily_dates 상태 변화 
{
	"success"
}

===============================================================

<장기 목표>

- 등록
{
	 "success"
}

- 상세 조회
{
	"goalId" : 1,
	"title" : "test제목",
	"statDate" : "2020-10-10",
	"endDate : "2020-10-12",
	"alertStatus" : "ON",
	"alertTime" : "15:00",
	"content" : "test설명",
	"goalStatus" : "ON",
}

- 수정
{
	"success"
}

- 삭제
{
	"success"
}

- 상태변화
{
	"success"
}

===============================================================

<성취 햔황 캘린더, 한달 기준> 

{
    "dailyResponseList": {
        "2020-10-15": [
            {
                "title": "test제목2",
                "daily_id": 2,
                "daily_status": "ON"
            }
        ],
        "2020-10-14": [
            {
                "title": "test제목1",
                "daily_id": 1,
                "daily_status": "ON"
            }
        ],
        "2020-10-17": [
            {
                "title": "test제목3",
                "daily_id": 3,
                "daily_status": "ON"
            }
        ],
        "2020-10-16": [
            {
                "title": "test제목3",
                "daily_id": 3,
                "daily_status": "ON"
            }
        ],
        "2020-10-11": [
            {
                "title": "test제목1",
                "daily_id": 1,
                "daily_status": "ON"
            },
            {
                "title": "test제목2",
                "daily_id": 2,
                "daily_status": "ON"
            }
        ],
    }
}

===============================================================

<완료 목표>

- 완료 목표 화면
{
    "goalResList": [
        {
            "goalId": 1,
            "title": "test제목1",
            "goalStatus": "ON"
        },
        {
            "goalId": 4,
            "title": "test제목",
            "goalStatus": "ON"
        }
    ]
}

================================================================

<일기>

- 등록
{
	 "success"
}

- 조회
{
	"diaryId" : 1,
	"content" : "test설명"
}

- 수정
{
	"success"
}

- 삭제
{
	"success"
}
```
```