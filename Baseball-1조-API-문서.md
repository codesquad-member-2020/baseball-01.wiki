## API 요청 주소 : http://52.6.242.151:8080
- 위의 주소가 열리지 않을 때는 아래의 주소로 요청해주세요 
- pitch , score, player info 요청할때는 아래의 주소로 요청해주세요, 초기화면은 아직 못했어요
-  ## 13.124.60.97:8080   (<-피치는 요기로)

# API 문서

## API 요청 시나리오
* 로그인 X -> 컴퓨터 대전
* 로그인 O 
    -> Github OAuth 로그인 버튼 클릭
    -> 로그인 완료 후 팀 매치 리스트 제공
* 팀 매치 리스트
    * 팀 클릭 후 선택 가능한 팀인지, 매치 상대가 존재하는지 확인
* 홈팀 선택 후 pitch 버튼 클릭
* 원정팀 선택 후 홈팀의 투구가 시작됨
---
## 변수명 설명
|이름|설명|
|--|--|
|match_id|매치 리스트의 아이디
|user|true이면 팀이 선택 당한 상태, false일 때 선택할 수 있음
|type|홈/원정 팀 구분
|pitcher|투수
|hitters|전체 타자의 정보
|number_of_pitches|투구 수 
|plate_appearance|전체 타석
|hit_count|안타 수
|out_count|아웃 수

---
## api 설명
|number|method|url|설명|참고
|--|--|--|--|--|
|1|GET|/matches|매치 리스트 전체 조회|실시간
|2|PATCH|/matches/{match_id}/teams/{team_id}|선택 가능한 팀인지|
|3|GET|/matches/{match_id}|대기 여부 조회|실시간
|4|GET|/matches/{match_id}/play|플레이 초기 데이터|
|5|POST|/matches/{match_id}/pitch|수비 시 pitch 버튼 로그|
|6|GET|/matches/{match_id}/pitch|공격 시 화면 업데이트|실시간
|7|GET|/matches/{match_id}/scores|상세 점수 팝업|실시간
|8|GET|/matches/{match_id}/players|선수 명단 팝업|실시간

---
## Json 형태
### 1. 매치 리스트
GET {url}/matches
```json
{
    "status_code": 200,
    "data": [
        {
            "match_id": 1,
            "home": {
                "team_id": 1,
                "team_name": "두산",
                "logo_image": "https://github.com/codesquad-member-2020/baseball-01/blob/dev/images/logo/Doosan.png?raw=true",
                "user": false
            },
            "away": {
                "team_id": 2,
                "team_name": "한화",
                "logo_image": "https://github.com/codesquad-member-2020/baseball-01/blob/dev/images/logo/Hanwha.png?raw=true",
                "user": false
            }
        },
        {
            "match_id": 2,
            "home": {
                "team_id": 3,
                "team_name": "기아",
                "logo_image": "https://github.com/codesquad-member-2020/baseball-01/blob/dev/images/logo/Kia.png?raw=true",
                "user": false
            },
            "away": {
                "team_id": 4,
                "team_name": "키움",
                "logo_image": "https://github.com/codesquad-member-2020/baseball-01/blob/dev/images/logo/Kiwoom.png?raw=true",
                "user": false
            }
        },
        ...
        생략
        ...
    ]
}
```
---
### 2. 팀 선택 시 게임 참여 가능한 지 확인
PATCH {url}/matches/{match_id}/teams/{team_id}

* 참여 가능할 때 - 매치 상대 팀이 없음
```json
{
    "status_code": 200,
    "data": {
        "message": "매치 상대를 찾고 있습니다.",
        "user": true,
        "my_team": "두산",
        "type": "home",
    }
}
```

* 참여 가능할 때 - 매치 상대 팀이 정해짐
```json
{
    "status_code": 200,
    "data": {
        "message": "매치가 완료되었습니다.",
        "user": true,
        "my_team": "두산",
        "type": "home"
    }
}        
```

* 참여 가능하지 않을 때 - 선택한 팀에 다른 유저가 대기중
```json
{
    "status_code": 200,
    "data": {
        "message": "다른 유저가 대기 중입니다. 다른 팀을 골라주세요."
    }
}        
```
            
* 참여 가능하지 않을 때 - 선택한 팀과 상대 팀으로 게임이 진행중
```json
{
    "status_code": 403,
    "data": {
        "message": "이 팀으로 참여할 수 없습니다."
    }
}
```
---
### 3. 대기 여부 조회
GET {url}/matches/{match_id}
* user가 둘 다 true일 때 플레이 가능

```json
{
    "status_code": 200,
    "data": {
        "match_id": 1,
        "home": {
            "user": true
        },        
        "away": {
            "user": false
        }
    }
}        
```

---
### 4. 플레이 화면 초기 데이터
GET {url}/matches/{match_id}/play
* 전체 정보
```json
{
    "status_code": 200,
    "data": {
        {
            "match_id": 1,
            "inning_id": "1회 초",
            "home": {
                "team_id": 1,
                "team_name": "두산",
                "team_score": 0,
                "inning_round": "초 수비",
                "pitcher": {
                    "pitcher_id": 1,
                    "pitcher_name": "곽빈",
                    "number_of_pitches": 0
                    },
                "hitters": [
                    {
                        "hitter_number": 1,
                        "hitter_name": "박건우",
                        "plate_appearance": 0,
                        "hit_count": 0,
                        "out_count": 0
                    },
                    {
                        "hitter_id": 2,
                        "hitter_name": "오재원",
                        "plate_appearance": 0,
                        "hit_count": 0,
                        "out_count": 0
                    },
                ...
                생략
                ...
                ]
            },
            "away": {
                "team_id": 2,
                "team_name": "한화",
                "team_score": 0,
                "inning_round": "초 공격",
                "pitcher": {
                    "pitcher_id": 2,
                    "pitcher_name": "강민",
                    "number_of_pitches": 0
                    },
                "hitters": [
                    {
                        "hitter_number": 1,
                        "hitter_name": "김태균",
                        "plate_appearance": 0,
                        "hit_count": 0,
                        "out_count": 0
                    },
                    {
                        "hitter_number": 2,
                        "hitter_name": "이동훈",
                        "plate_appearance": 0,
                        "hit_count": 0,
                        "out_count": 0
                    },
                ...
                생략
                ...
                ]
            }
}
```

---

### 5. Pitch 버튼 클릭 시
POST {url}/matches/{match_id}/pitch
```json
{
	"status_code":200,
	"message":null,
	"data":{
		"inning_id":8,
		"round":"4회 말",
		"hit_score":0,
		"pitcher_name":"안영명",
		"number_of_pitches":2,
		"out_sum":2,
		"logs":[
			{
				"log_id":22,
				"hitter_name":"김태균",
				"hitter_number":"1",
				"plate_appearance":2,
				"action_result":"아웃",
				"strike_count":0,
				"ball_count":0,
				"out_count":2,
				"hit_count":0,
				"available":false
			},
			{
				"log_id":23,
				"hitter_name":"이동훈",
				"hitter_number":"2",
				"plate_appearance":2,
				"action_result":"아웃",
				"strike_count":0,
				"ball_count":0,
				"out_count":1,
				"hit_count":0,
				"available":false
			}
		]
	}
}
```

---

### 6. Pitch 버튼 클릭 시
GET {url}/matches/{match_id}/pitch

```json
{
	"status_code":200,
	"message":null,
	"data":{
		"inning_id":9,
		"round":"5회 초",
		"hit_score":0,
		"pitcher_name":"곽빈",
		"number_of_pitches":2,
		"out_sum":2,
		"logs":[
			{
				"log_id":25,
				"hitter_name":"김재환",
				"hitter_number":"4",
				"plate_appearance":2,
				"action_result":"아웃",
				"strike_count":0,
				"ball_count":0,
				"out_count":1,
				"hit_count":0,
				"available":false
			},
			{
				"log_id":26,
				"hitter_name":"김인태",
				"hitter_number":"5",
				"plate_appearance":2,
				"action_result":"아웃",
				"strike_count":0,
				"ball_count":0,
				"out_count":1,
				"hit_count":0,
				"available":false
			}
		]
	}
}
```

### 7. 상세 점수 팝업
GET /matches/{match_id}/scores

```json
{
	"homeTeam":[
		0,
		0,
		0
	],
	"awayTeam":[
		0,
		0
	],
	"status_code":200,
	"message":"scores"
}
```

### 8. 선수 명단 팝업
/matches/{match_id}/players

```json
{
	"homeTeam":{
		"team_name":"삼성",
		"players_info":[
			{
				"name":"김헌곤",
				"plate_appearance":0,
				"hit_score":0,
				"out_score":0,
				"average":0
			},
			{
				"name":"박찬도",
				"plate_appearance":0,
				"hit_score":0,
				"out_score":0,
				"average":0
			},
			{
				"name":"러프",
				"plate_appearance":0,
				"hit_score":0,
				"out_score":0,
				"average":0
			},
			{
				"name":"윌리엄슨",
				"plate_appearance":0,
				"hit_score":0,
				"out_score":0,
				"average":0
			},
			{
				"name":"김상수",
				"plate_appearance":0,
				"hit_score":0,
				"out_score":0,
				"average":0
			},
			{
				"name":"구자욱",
				"plate_appearance":0,
				"hit_score":0,
				"out_score":0,
				"average":0
			},
			{
				"name":"이학주",
				"plate_appearance":0,
				"hit_score":0,
				"out_score":0,
				"average":0
			},
			{
				"name":"박한이",
				"plate_appearance":0,
				"hit_score":0,
				"out_score":0,
				"average":0
			},
			{
				"name":"박계범",
				"plate_appearance":0,
				"hit_score":0,
				"out_score":0,
				"average":0
			}
		]
	},
	"awayTeam":{
		"team_name":"SK",
		"players_info":[
			{
				"name":"고종욱",
				"plate_appearance":0,
				"hit_score":0,
				"out_score":0,
				"average":0
			},
			{
				"name":"최정",
				"plate_appearance":0,
				"hit_score":0,
				"out_score":0,
				"average":0
			},
			{
				"name":"김재현",
				"plate_appearance":0,
				"hit_score":0,
				"out_score":0,
				"average":0
			},
			{
				"name":"정의윤",
				"plate_appearance":0,
				"hit_score":0,
				"out_score":0,
				"average":0
			},
			{
				"name":"김성현",
				"plate_appearance":0,
				"hit_score":0,
				"out_score":0,
				"average":0
			},
			{
				"name":"이재원",
				"plate_appearance":0,
				"hit_score":0,
				"out_score":0,
				"average":0
			},
			{
				"name":"로맥",
				"plate_appearance":0,
				"hit_score":0,
				"out_score":0,
				"average":0
			},
			{
				"name":"한동민",
				"plate_appearance":0,
				"hit_score":0,
				"out_score":0,
				"average":0
			},
			{
				"name":"노수광",
				"plate_appearance":0,
				"hit_score":0,
				"out_score":0,
				"average":0
			}
		]
	},
	"status_code":200,
	"message":"test"
}
```

