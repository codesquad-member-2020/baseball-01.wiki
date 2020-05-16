# API 문서
* **200513(수) 수정 사항**
    * 1번 api
        * 매치 리스트 로고 이미지 url 주소 변경 (클라 사진 사이즈 통일 요청)
        * 게임 참여 가능한 팀인지 상태를 표시하는 변수 user_status로 변경
    * 2번 api
        * data 안에 있던 message를 status_code와 같은 depth에서 제공
        * 참여 불가능한 팀을 선택 했을 때는 message만 제공 (data는 제공X)
    * 3번 api
        * user_status만 제공하지 않고 해당 팀의 정보도 추가로 제공
    * **4번 api**
        * api url 변경 GET /matches/{match_id}/teams/{teamId}/setup
        * 로고 이미지 url 추가
    * **5번 api**
        * 공수전환 boolean 추가

---

## API 요청 주소 
* http://52.79.100.252:8080 (전체 api 요청 주소)
* http://52.6.242.151:8080 (백업용)

## 시나리오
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
|user_status|false일 때 선택할 수 있음, true이면 팀이 선택된 상태
|team_type|홈/원정 팀 구분

---
## api 설명
|number|method|url|설명|참고
|--|--|--|--|--|
|1|GET|/matches|매치 리스트 전체 조회|실시간
|2|PATCH|/matches/{match_id}/teams/{team_id}|선택 가능한 팀인지|
|3|GET|/matches/{match_id}|대기 여부 조회|실시간
|4|GET|/matches/{match_id}/teams/{teamId}/setup|플레이 초기 데이터|
|5|POST|/matches/{match_id}/pitch|수비 시 pitch 버튼 로그|
|6|GET|/matches/{match_id}/pitch|POST pitch 후 or 공격 시 화면 업데이트|실시간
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
                "logo_image": "https://sports-phinf.pstatic.net/team/kbo/default/OB.png",
                "user_status": false
            },
            "away": {
                "team_id": 2,
                "team_name": "한화",
                "logo_image": "https://sports-phinf.pstatic.net/team/kbo/default/HH.png",
                "user_status": false
            }
        },
        {
            "match_id": 2,
            "home": {
                "team_id": 3,
                "team_name": "기아",
                "logo_image": "https://sports-phinf.pstatic.net/team/kbo/default/HT.png",
                "user_status": false
            },
            "away": {
                "team_id": 4,
                "team_name": "키움",
                "logo_image": "https://sports-phinf.pstatic.net/team/kbo/default/WO.png",
                "user_status": false
            }
        },
        {
            "match_id": 3,
            "home": {
                "team_id": 5,
                "team_name": "KT",
                "logo_image": "https://sports-phinf.pstatic.net/team/kbo/default/KT.png",
                "user_status": false
            },
            "away": {
                "team_id": 6,
                "team_name": "LG",
                "logo_image": "https://sports-phinf.pstatic.net/team/kbo/default/LG.png",
                "user_status": false
            }
        },
        {
            "match_id": 4,
            "home": {
                "team_id": 7,
                "team_name": "롯데",
                "logo_image": "https://sports-phinf.pstatic.net/team/kbo/default/LT.png",
                "user_status": false
            },
            "away": {
                "team_id": 8,
                "team_name": "NC",
                "logo_image": "https://sports-phinf.pstatic.net/team/kbo/default/NC.png",
                "user_status": false
            }
        },
        {
            "match_id": 5,
            "home": {
                "team_id": 9,
                "team_name": "삼성",
                "logo_image": "https://sports-phinf.pstatic.net/team/kbo/default/SS.png",
                "user_status": false
            },
            "away": {
                "team_id": 10,
                "team_name": "SK",
                "logo_image": "https://sports-phinf.pstatic.net/team/kbo/default/SK.png",
                "user_status": false
            }
        }
    ]
}
```
---
### 2. 팀 선택 시 게임 참여 가능한 지 확인
PATCH {url}/matches/{match_id}/teams/{team_id}

* 참여 가능할 때 - 해당 매치 상대 팀이 없음
```json
{
    "status_code": 200,
    "message": "매치 상대를 찾고 있습니다.",
    "data": {
        "user_status": true,
        "team_name": "두산",
        "team_type": "home"
    }
}
```

* 참여 가능할 때 - 매치 상대 팀이 정해짐
```json
{
    "status_code": 200,
    "message": "매치가 완료되었습니다.",
    "data": {
        "user_status": true,
        "team_name": "한화",
        "team_type": "away"
    }
}      
```

* 참여 불가능할 때 - 선택한 팀에 다른 유저가 대기중
```json
{
    "status_code": 200,
    "message": "다른 유저가 대기 중입니다. 다른 팀을 골라주세요."
}        
```
            
* ~~참여 불가능할 때 - 비활성화 된 게임 접근~~
```json
{
    "status_code": 403,
    "message": "이 팀으로 참여할 수 없습니다."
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
            "team_id": 1,
            "team_name": "두산",
            "user_status": true
        },
        "away": {
            "team_id": 2,
            "team_name": "한화",
            "user_status": true
        }
    }
}       
```

---
### 4. 플레이 화면 초기 데이터
GET {url}/matches/{match_id}/teams/{team_id}/setup
* 전체 정보
```json
{
    "status_code": 200,
    "home_team": {
        "team_name": "두산 베어스",
        "logo_url": "https://sports-phinf.pstatic.net/team/kbo/default/OB.png",
        "pitcher_name": "곽빈",
        "hitter_name": "박건우",
        "plate_appearance": 0,
        "total_hit_count": 0,
        "is_turn_to_pitch": true
    },
    "away_team": {
        "team_name": "한화 이글스",
        "logo_url": "https://sports-phinf.pstatic.net/team/kbo/default/HH.png",
        "pitcher_name": "안영명",
        "hitter_name": "김태균",
        "plate_appearance": 0,
        "total_hit_count": 0,
        "is_turn_to_pitch": false
    }
}
```

---

### 5. Pitch 버튼 클릭 시
POST {url}/matches/{match_id}/pitch
```json
{
    "status_code": 200,
    "data": {
        "inning_id": 1,
        "team_id": 0,
        "round": "1회 초",
        "hit_score": 0,
        "pitcher_name": "곽빈",
        "number_of_pitches": 4,
        "out_sum": 2,
        "change_status": false,
        "top_status": true,
        "game_over": false,
        "logs": [
            {
                "log_id": 1,
                "hitter_name": "김태균",
                "hitter_number": "1",
                "plate_appearance": 1,
                "action_result": "Out",
                "strike_count": 0,
                "ball_count": 0,
                "out_count": 1,
                "hit_count": 0,
                "available": false
            },
            {
                "log_id": 2,
                "hitter_name": "이동훈",
                "hitter_number": "2",
                "plate_appearance": 1,
                "action_result": "Hit!!",
                "strike_count": 0,
                "ball_count": 0,
                "out_count": 0,
                "hit_count": 1,
                "available": false
            },
            {
                "log_id": 3,
                "hitter_name": "최재훈",
                "hitter_number": "3",
                "plate_appearance": 1,
                "action_result": "Out",
                "strike_count": 0,
                "ball_count": 0,
                "out_count": 1,
                "hit_count": 0,
                "available": false
            },
            {
                "log_id": 4,
                "hitter_name": "호잉",
                "hitter_number": "4",
                "plate_appearance": 1,
                "action_result": "Ball",
                "strike_count": 0,
                "ball_count": 1,
                "out_count": 0,
                "hit_count": 0,
                "available": true
            }
        ]
    }
}
```

---

### 6(1) Pitch 진행 후 로그 조회 (POST pitch 요청 후 or 공격 팀 화면 업데이트)
GET {url}/matches/{match_id}/pitch

```json
{
    "status_code": 200,
    "data": {
        "inning_id": 1,
        "team_id": 0,
        "round": "1회 초",
        "hit_score": 0,
        "pitcher_name": "곽빈",
        "number_of_pitches": 4,
        "out_sum": 2,
        "change_status": false,
        "top_status": true,
        "game_over": false,
        "logs": [
            {
                "log_id": 1,
                "hitter_name": "김태균",
                "hitter_number": "1",
                "plate_appearance": 1,
                "action_result": "Out",
                "strike_count": 0,
                "ball_count": 0,
                "out_count": 1,
                "hit_count": 0,
                "available": false
            },
            {
                "log_id": 2,
                "hitter_name": "이동훈",
                "hitter_number": "2",
                "plate_appearance": 1,
                "action_result": "Hit!!",
                "strike_count": 0,
                "ball_count": 0,
                "out_count": 0,
                "hit_count": 1,
                "available": false
            },
            {
                "log_id": 3,
                "hitter_name": "최재훈",
                "hitter_number": "3",
                "plate_appearance": 1,
                "action_result": "Out",
                "strike_count": 0,
                "ball_count": 0,
                "out_count": 1,
                "hit_count": 0,
                "available": false
            },
            {
                "log_id": 4,
                "hitter_name": "호잉",
                "hitter_number": "4",
                "plate_appearance": 1,
                "action_result": "Ball",
                "strike_count": 0,
                "ball_count": 1,
                "out_count": 0,
                "hit_count": 0,
                "available": true
            }
        ]
    }
}
```


### 6(2) 경기가 끝나기 바로 직전 pitch 를 던졌을 때 game_over의 boolean 값이 true 로 변경됨.

```json

	"status_code":200,
	"data":{
		"inning_id":18,
		"team_id":0,
		"round":"9회 말",
		"hit_score":0,
		"pitcher_name":"안영명",
		"number_of_pitches":16,
		"out_sum":3,
		"change_status":true,
		"game_over":true,
		"logs":[
               ...생략 ....
```
### 6(3) game_over 값이 true 로 변한 후 같은 주소로 한 번 더 요청하면 아래와 같은 메세지가 리턴됨

```json
{
    "status_code": 200,
    "message": "9회말까지 플레이하여 경기가 끝났습니다. 이제 게임이 초기화됩니다."
}
```

### 6(4) 그리고 다시 한 번 더 같은 주소로 요청하면 경기가 처음부터 다시 시작되어 새 로그를 리턴합니다.

```json
{
    "status_code": 200,
    "data": {
        "inning_id": 1,
        "team_id": 0,
        "round": "1회 초",
        "hit_score": 0,
        "pitcher_name": "곽빈",
        "number_of_pitches": 1,
        "out_sum": 1,
        "change_status": false,
        "game_over": false,
        "logs": [
            {
                "log_id": 55,
                "hitter_name": "박건우",
                "hitter_number": "1",
                "plate_appearance": 1,
                "action_result": "아웃",
                "strike_count": 0,
                "ball_count": 0,
                "out_count": 1,
                "hit_count": 0,
                "available": false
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
    "status_code": 200,
    "home_team": {
        "team_name": "두산 베어스",
        "players_info": [
            {
                "name": "박건우",
                "plate_appearance": 0,
                "total_hit_count": 0,
                "total_out_score": 0,
                "average": 0
            },
            {
                "name": "오재원",
                "plate_appearance": 0,
                "total_hit_count": 0,
                "total_out_score": 0,
                "average": 0
            },
            {
                "name": "페르난데스",
                "plate_appearance": 0,
                "total_hit_count": 0,
                "total_out_score": 0,
                "average": 0
            },
            {
                "name": "김재환",
                "plate_appearance": 0,
                "total_hit_count": 0,
                "total_out_score": 0,
                "average": 0
            },
            {
                "name": "김인태",
                "plate_appearance": 0,
                "total_hit_count": 0,
                "total_out_score": 0,
                "average": 0
            },
            {
                "name": "김재호",
                "plate_appearance": 0,
                "total_hit_count": 0,
                "total_out_score": 0,
                "average": 0
            },
            {
                "name": "정수빈",
                "plate_appearance": 0,
                "total_hit_count": 0,
                "total_out_score": 0,
                "average": 0
            },
            {
                "name": "박세혁",
                "plate_appearance": 0,
                "total_hit_count": 0,
                "total_out_score": 0,
                "average": 0
            },
            {
                "name": "허경민",
                "plate_appearance": 0,
                "total_hit_count": 0,
                "total_out_score": 0,
                "average": 0
            }
        ]
    },
    "away_team": {
        "team_name": "한화 이글스",
        "players_info": [
            {
                "name": "김태균",
                "plate_appearance": 1,
                "total_hit_count": 0,
                "total_out_score": 1,
                "average": 0
            },
            {
                "name": "이동훈",
                "plate_appearance": 1,
                "total_hit_count": 1,
                "total_out_score": 0,
                "average": 0
            },
            {
                "name": "최재훈",
                "plate_appearance": 1,
                "total_hit_count": 0,
                "total_out_score": 1,
                "average": 0
            },
            {
                "name": "호잉",
                "plate_appearance": 1,
                "total_hit_count": 0,
                "total_out_score": 0,
                "average": 0
            },
            {
                "name": "정근우",
                "plate_appearance": 0,
                "total_hit_count": 0,
                "total_out_score": 0,
                "average": 0
            },
            {
                "name": "송광민",
                "plate_appearance": 0,
                "total_hit_count": 0,
                "total_out_score": 0,
                "average": 0
            },
            {
                "name": "하주석",
                "plate_appearance": 0,
                "total_hit_count": 0,
                "total_out_score": 0,
                "average": 0
            },
            {
                "name": "정은원",
                "plate_appearance": 0,
                "total_hit_count": 0,
                "total_out_score": 0,
                "average": 0
            },
            {
                "name": "이성열",
                "plate_appearance": 0,
                "total_hit_count": 0,
                "total_out_score": 0,
                "average": 0
            }
        ]
    }
}
```

