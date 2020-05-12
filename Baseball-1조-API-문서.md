## API 요청 주소 : http://52.6.242.151:8080
- 위의 주소가 열리지 않을 때는 이 주소로 요청해주세요 http://52.79.241.36:8080

### 1. /matches
- 팀 선택 화면 api
- 상세 주소 : http://52.6.242.151:8080/matches
```
{
	"status_code":200,
	"message":null,
	"data":[
		{
			"match_id":1,
			"home":{
				"team_name":"두산",
				"logo_image":"https://github.com/codesquad-member-2020/baseball-01/blob/dev/images/logo/Doosan.png?raw=true",
				"player":"none"
			},
			"away":{
				"team_name":"한화",
				"logo_image":"https://github.com/codesquad-member-2020/baseball-01/blob/dev/images/logo/Hanwha.png?raw=true",
				"player":"none"
			}
		},
		{
			"match_id":2,
			"home":{
				"team_name":"기아",
				"logo_image":"https://github.com/codesquad-member-2020/baseball-01/blob/dev/images/logo/Kia.png?raw=true",
				"player":"none"
			},
			"away":{
				"team_name":"키움",
				"logo_image":"https://github.com/codesquad-member-2020/baseball-01/blob/dev/images/logo/Kiwoom.png?raw=true",
				"player":"none"
			}
		},
		{
			"match_id":3,
			"home":{
				"team_name":"KT",
				"logo_image":"https://github.com/codesquad-member-2020/baseball-01/blob/dev/images/logo/Kt.png?raw=true",
				"player":"none"
			},
			"away":{
				"team_name":"LG",
				"logo_image":"https://github.com/codesquad-member-2020/baseball-01/blob/dev/images/logo/Lg.png?raw=true",
				"player":"none"
			}
		},
		{
			"match_id":4,
			"home":{
				"team_name":"롯데",
				"logo_image":"https://github.com/codesquad-member-2020/baseball-01/blob/dev/images/logo/Lotte.png?raw=true",
				"player":"none"
			},
			"away":{
				"team_name":"NC",
				"logo_image":"https://github.com/codesquad-member-2020/baseball-01/blob/dev/images/logo/Nc.png?raw=true",
				"player":"none"
			}
		},
		{
			"match_id":5,
			"home":{
				"team_name":"삼성",
				"logo_image":"https://github.com/codesquad-member-2020/baseball-01/blob/dev/images/logo/Samsung.png?raw=true",
				"player":"none"
			},
			"away":{
				"team_name":"SK",
				"logo_image":"https://github.com/codesquad-member-2020/baseball-01/blob/dev/images/logo/Sk.png?raw=true",
				"player":"none"
			}
		}
	]
}
```

### 2. /matches/{matchId}/pitch
- 게임 플레이 화면 api
- 상세주소 : http://52.6.242.151:8080/matches/1/pitch 
         ~ http://52.6.242.151:8080/matches/5/pitch


```
{
	"status_code":200,
	"message":null,
	"data":{
		"inning_id":1,
		"round":"1회 초",
		"hit_score":0,
		"pitcher_name":"곽빈",
		"number_of_pitches":3,
		"out_sum":3,
		"logs":[
			{
				"log_id":1,
				"hitter_name":"박건우",
				"hitter_number":"1",
				"plate_appearance":1,
				"action_result":"아웃",
				"strike_count":0,
				"ball_count":0,
				"out_count":1,
				"hit_count":0,
				"available":false
			},
			{
				"log_id":2,
				"hitter_name":"오재원",
				"hitter_number":"2",
				"plate_appearance":1,
				"action_result":"아웃",
				"strike_count":0,
				"ball_count":0,
				"out_count":1,
				"hit_count":0,
				"available":false
			},
			{
				"log_id":3,
				"hitter_name":"페르난데스",
				"hitter_number":"3",
				"plate_appearance":1,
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

```
{
	"status_code":200,
	"message":null,
	"data":{
		"inning_id":2,
		"round":"1회 말",
		"hit_score":0,
		"pitcher_name":"안영명",
		"number_of_pitches":3,
		"out_sum":3,
		"logs":[
			{
				"log_id":4,
				"hitter_name":"김태균",
				"hitter_number":"1",
				"plate_appearance":1,
				"action_result":"아웃",
				"strike_count":0,
				"ball_count":0,
				"out_count":1,
				"hit_count":0,
				"available":false
			},
			{
				"log_id":5,
				"hitter_name":"이동훈",
				"hitter_number":"2",
				"plate_appearance":1,
				"action_result":"아웃",
				"strike_count":0,
				"ball_count":0,
				"out_count":1,
				"hit_count":0,
				"available":false
			},
			{
				"log_id":6,
				"hitter_name":"최재훈",
				"hitter_number":"3",
				"plate_appearance":1,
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


### 3. /scores 

```
- 하프이닝 별 스코어 반환 api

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
