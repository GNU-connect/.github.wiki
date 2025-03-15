# 공지사항
## 학교 공지사항 조회
```
POST /api/spring/v2/main-notice
```
> Response

| **필드**          | **타입**  | **설명** |
|------------------|----------|---------|
| `version`        | String   | API 버전 (`"2.0"`) |
| `template`       | Object   | 응답 템플릿 객체 |
| ├ `outputs`      | Array    | 출력 목록 |
| │ ├ `carousel`   | Object   | `carousel` 타입 응답 |
| │ │ ├ `type`     | String   | `"listCard"` (리스트 카드) |
| │ │ ├ `items`    | Array    | 리스트 카드 항목 목록 |
| │ │ │ ├ `header` | Object   | 리스트 카드의 헤더 |
| │ │ │ │ ├ `title` | String  | 공지사항 카테고리 제목 |
| │ │ │ ├ `items`  | Array    | 리스트 내 항목들 |
| │ │ │ │ ├ `title` | String  | 공지사항 게시글 제목 |
| │ │ │ │ ├ `description` | String | 공지사항 게시글 등록 날짜 |
| │ │ │ │ ├ `link.web` | String | 공지사항 게시글 URL |
| │ │ │ ├ `buttons` | Array | 리스트 카드 하단 버튼 목록 |
| │ │ │ │ ├ `label` | String | 버튼 텍스트 |
| │ │ │ │ ├ `action` | String | `"webLink"` (웹 링크) |
| │ │ │ │ ├ `webLinkUrl` | String | 공지사항 게시판 URL |

```json
{
  "version": "2.0",
  "template": {
    "outputs": [
      {
        "carousel": {
          "type": "listCard",
          "items": [
            {
              "header": { "title": "기관" },
              "items": [
                {
                  "title": "시설사업 현안업무 설명회 자료",
                  "description": "2025-03-14",
                  "link": { "web": "https://example.com" }
                }
              ],
              "buttons": [
                { "label": "더보기", "action": "webLink", "webLinkUrl": "https://example.com" }
              ]
            }
          ]
        }
      }
    ]
  }
} 
```

## 학과 공지사항 조회
```
POST /api/spring/v2/department-notice
```

> Request Body

| **필드**   | **타입**  | **설명** | **필수 여부** |
|-----------|----------|---------|------------|
| `userRequest.user.id`  | String   | 사용자 ID | O |

> Response 1: 학과 등록이 되어 있지 않은 경우

| **필드**         | **타입**  | **설명** |
|-----------------|----------|---------|
| `response`      | Object   | 응답 객체 |
| ├ `version`     | String   | API 버전 (`"2.0"`) |
| ├ `template`    | Object   | 응답 템플릿 객체 |
| │ ├ `outputs`   | Array    | 출력 목록 (1개 이상의 응답 포함) |
| │ │ ├ `textCard` | Object  | 텍스트 카드 응답 |
| │ │ │ ├ `title`  | String  | 안내 메시지 |
| │ │ │ ├ `buttons` | Array  | 버튼 목록 |
| │ │ │ │ ├ `label` | String  | 버튼 텍스트 (예: `"학과 등록"`) |
| │ │ │ │ ├ `action` | String | `"block"` (블록 이동) |
| │ │ │ │ ├ `blockId` | String | 이동할 블록 ID |

```json
{
  "response": {
    "version": "2.0",
    "template": {
      "outputs": [
        {
          "textCard": {
            "title": "학과 등록이 필요한 서비스야! 학과 등록을 진행해줘.",
            "buttons": [
              {
                "label": "학과 등록",
                "action": "block",
                "blockId": "66cf0c8ae5715f75b254dfea"
              }
            ]
          }
        }
      ]
    }
  }
}
```

> Response2: 학과 등록이 되어 있는 경우


| **필드**           | **타입**  | **설명** |
|-----------------|----------|---------|
| `response`      | Object   | 응답 객체 |
| ├ `version`     | String   | API 버전 (`"2.0"`) |
| ├ `template`    | Object   | 응답 템플릿 객체 |
| │ ├ `outputs`   | Array    | 출력 목록 (1개 이상의 응답 포함) |
| │ │ ├ `carousel` | Object  | 리스트 카드(`listCard`)를 포함하는 캐러셀 |
| │ │ │ ├ `type` | String | `"listCard"` (캐러셀 타입) |
| │ │ │ ├ `items` | Array | 리스트 카드 아이템 배열 |
| │ │ │ │ ├ `header` | Object | 리스트 카드 제목 정보 |
| │ │ │ │ │ ├ `title` | String | 리스트 카드 제목 (예: `"공지사항"`) |
| │ │ │ │ ├ `items` | Array | 공지사항 목록 배열 |
| │ │ │ │ │ ├ `title` | String | 공지 제목 |
| │ │ │ │ │ ├ `description` | String | 공지 날짜 |
| │ │ │ │ │ ├ `link` | Object | 공지 상세 링크 정보 |
| │ │ │ │ │ │ ├ `web` | String | 공지 상세 웹 링크 (예: `"https://example.com"`) |
| │ │ │ │ ├ `buttons` | Array | 리스트 카드 하단 버튼 배열 |
| │ │ │ │ │ ├ `label` | String | 버튼 텍스트 (예: `"더보기"`) |
| │ │ │ │ │ ├ `action` | String | 버튼 액션 타입 (`"webLink"`) |
| │ │ │ │ │ ├ `webLinkUrl` | String | 더보기 버튼 클릭 시 이동할 URL (예: `"https://example.com"`) |

```json
{
  "response": {
    "version": "2.0",
    "template": {
      "outputs": [
        {
          "carousel": {
            "type": "listCard",
            "items": [
              {
                "header": {
                  "title": "공지사항"
                },
                "items": [
                  {
                    "title": "[빅데이터 혁신융합대학 사업단] 2025학년도 1학기 빅데이터분야 마이크로디그리 학생 모집 홍보 협조 요청",
                    "description": "2025-03-14",
                    "link": {
                      "web": "https://example.com"
                    }
                  }
                ],
                "buttons": [
                  {
                    "label": "더보기",
                    "action": "webLink",
                    "webLinkUrl": "https://example.com"
                  }
                ]
              }
            ]
          }
        }
      ]
    }
  }
}
```

# 학식
## 캠퍼스 및 식당 조회
```
POST /api/spring/v2/cafeteria
```
> Request Body

| **필드**   | **타입**  | **설명** | **필수 여부** |
|-----------|----------|---------|------------|
| `userRequest.user.id`  | String   | 사용자 ID | O |
| `action.clientExtra.sys_campus_id` | String | 캠퍼스 ID (-1일 경우 캠퍼스 조회, 그 외의 경우 식당 조회) | X |

> Response 1: 학과 등록이 되어 있지 않거나 더보기 버튼을 눌렀을 경우 캠퍼스 조회

| **필드**          | **타입**  | **설명** |
|------------------|----------|---------|
| `version`       | String   | API 버전 (`"2.0"`) |
| `template`      | Object   | 응답 템플릿 객체 |
| ├ `outputs`     | Array    | 출력 목록 (1개 이상의 응답 포함) |
| │ ├ `listCard`  | Object   | 리스트 카드 UI 정보 |
| │ │ ├ `header`  | Object   | 리스트 카드 제목 정보 |
| │ │ │ ├ `title` | String   | 리스트 카드 제목 (예: `"어떤 캠퍼스 식당 정보가 궁금해 ?"`) |
| │ │ ├ `items`   | Array    | 캠퍼스 목록 배열 |
| │ │ │ ├ `title` | String   | 캠퍼스 이름 |
| │ │ │ ├ `imageUrl` | String | 캠퍼스 이미지 URL |
| │ │ │ ├ `blockId` | String | 이동할 블록 ID (`"캠퍼스 및 식당 조회"`) |
| │ │ │ ├ `extra`  | Object   | 추가 데이터 (캠퍼스 ID 포함) |
| │ │ │ │ ├ `sys_campus_id` | Integer | 캠퍼스 고유 ID |
| │ │ │ ├ `action` | String  | 버튼 액션 타입 (`"block"`, 블록 이동) |

```json
{
  "version": "2.0",
  "template": {
    "outputs": [
      {
        "listCard": {
          "header": {
            "title": "어떤 캠퍼스 식당 정보가 궁금해 ?"
          },
          "items": [
            {
              "title": "가좌캠퍼스",
              "imageUrl": "https://example.com/image1.jpg",
              "blockId": "66067167cdd882158c759fc2",
              "extra": { "sys_campus_id": 1 },
              "action": "block"
            },
            {
              "title": "칠암(구.과기대)캠퍼스",
              "imageUrl": "https://example.com/image2.jpg",
              "blockId": "66067167cdd882158c759fc2",
              "extra": { "sys_campus_id": 2 },
              "action": "block"
            }
          ]
        }
      }
    ]
  }
}
```

> Response 2: 학과 등록이 되어 있거나 Response 1에서 버튼을 눌렀을 경우 식당 조회

| 필드          | 타입    | 설명 |
|--------------|--------|-------------------------------------|
| `version`    | String | API 버전 ("2.0") |
| `template`   | Object | 응답 템플릿 객체 |
| ├ `outputs`  | Array  | 출력 목록 |
| │ ├ `listCard` | Object | 리스트 카드 형식의 응답 |
| │ │ ├ `header` | Object | 리스트 카드 헤더 정보 |
| │ │ │ ├ `title` | String | 리스트 제목 (`어떤 교내 식당 정보가 알고 싶어?`) |
| │ │ ├ `items` | Array  | 학과에 맞는 추천 식당 목록 |
| │ │ │ ├ `title` | String | 식당 이름 |
| │ │ │ ├ `description` | String | 운영시간 및 대표 메뉴 정보 |
| │ │ │ ├ `imageUrl` | String | 식당 이미지 URL |
| │ │ │ ├ `blockId` | String | 상세 정보를 조회할 블록 ID |
| │ │ │ ├ `extra` | Object | 추가 정보 (캠퍼스 ID, 학과 ID) |
| │ │ │ ├ `action` | String | `"block"` (블록 이동) |
| │ │ ├ `buttons` | Array  | 추가 버튼 목록 |
| │ │ │ ├ `label` | String | 버튼 텍스트 ("다른 캠퍼스 보기") |
| │ │ │ ├ `action` | String | `"block"` (블록 이동) |
| │ │ │ ├ `blockId` | String | 이동할 블록 ID (`"캠퍼스 및 식당 조회"`) |

```json
{
  "response": {
    "version": "2.0",
    "template": {
      "outputs": [
        {
          "listCard": {
            "header": {
              "title": "어떤 교내 식당 정보가 알고 싶어?"
            },
            "items": [
              {
                "description": "가좌캠퍼스",
                "messageText": "가좌캠퍼스 교육문화식당",
                "title": "교육문화식당",
                "imageUrl": "https://example.com/image1.jpg",
                "action": "message"
              },
              {
                "description": "가좌캠퍼스",
                "messageText": "가좌캠퍼스 교직원식당",
                "title": "교직원식당",
                "imageUrl": "https://example.com/image2.jpg",
                "action": "message"
              }
            ],
            "buttons": [
              {
                "label": "더보기",
                "action": "block",
                "blockId": "66067167cdd882158c759fc2",
                "extra": {
                  "sys_campus_id": -1
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

## 식단 조회
```
POST /api/spring/v2/dish
```

> Request Body

| **필드** | **타입** | **설명** | **필수 여부** |
|----------|---------|---------------------------------|--------------|
| `userRequest.user.id` | `String` | 사용자 ID | O |
| `userRequest.action.detailParams.sys_cafeteria_name` | `String` | 식당 이름 | O |
| `userRequest.action.detailParams.sys_date` | `String` | 조회할 날짜 (`오늘`, `내일`) (기본값: `오늘`) | X |
| `userRequest.action.detailParams.sys_campus_name` | `String` | 캠퍼스 이름 (기본값: `사용자 소속 캠퍼스` or `가좌캠퍼스`) | X |
| `userRequest.action.detailParams.sys_time_period` | `String` | 식사 시간 (`아침`, `점심`, `저녁`) (기본값: `현재 시간에서 가까운 시간대`) | X |

> Response

| 필드              | 타입    | 설명 |
|------------------|--------|-------------------------------------|
| `version`        | String | API 버전 ("2.0") |
| `template`       | Object | 응답 템플릿 객체 |
| ├ `outputs`      | Array  | 출력 목록 |
| │ ├ `basicCard`  | Object | 기본 카드 형식의 응답 |
| │ │ ├ `title`    | String | 카드 제목 (예: `"🍱 아람관(가좌) 메뉴"`) |
| │ │ ├ `description` | String | 메뉴 설명 |
| │ │ ├ `thumbnail` | Object | 이미지 정보 |
| │ │ │ ├ `imageUrl` | String | 식당 이미지 URL |
| │ │ ├ `buttons`  | Array  | 버튼 목록 |
| │ │ │ ├ `label` | String | 버튼 텍스트 (예: `"공유하기"`) |
| │ │ │ ├ `highlight` | Boolean | 버튼 강조 여부 (`false`) |
| │ │ │ ├ `action` | String | 버튼 동작 (`"share"`) |
| ├ `quickReplies` | Array  | 빠른 응답 버튼 목록 |
| │ ├ `label`      | String | 버튼 텍스트 (예: `"아침"`, `"점심"`) |
| │ ├ `action`     | String | 버튼 동작 (`"message"`) |
| │ ├ `messageText` | String | 버튼 클릭 시 전송할 메시지 |

```json
{
  "version": "2.0",
  "template": {
    "outputs": [
      {
        "basicCard": {
          "title": "🍱 아람관(가좌) 메뉴",
          "description": "2025-03-15(토) 저녁\n\n[A코스/한식]\n나물비빔밥*고추장\n계란파국\n궁중떡볶이\n고로케*케찹\n배추김치\n요구르트",
          "thumbnail": {
            "imageUrl": "https://example.com/image.jpg"
          },
          "buttons": [
            {
              "label": "공유하기",
              "action": "share"
            }
          ]
        }
      }
    ],
    "quickReplies": [
      {
        "label": "아침",
        "action": "message",
        "messageText": "가좌캠퍼스 아람관 오늘 아침 메뉴"
      },
      {
        "label": "점심",
        "action": "message",
        "messageText": "가좌캠퍼스 아람관 오늘 점심 메뉴"
      }
    ]
  }
}
```

# 학사일정
## 월별 학사일정 조회
```
POST /api/spring/academic-calendar
```

> Request Body

| **필드**   | **타입**  | **설명** | **필수 여부** |
|-----------|----------|---------|------------|
| `userRequest.action.detailParams.sys_number` | String | 조회할 월 (기본값: 현재 월) | X |

> Response

```json
{
  "version": "2.0",
  "template": {
    "outputs": [
      {
        "textCard": {
          "title": "2025년 4월 학사일정",
          "description": "[01/08 ~ 04/23]\n🗓️1학기 휴학신청(수업일수 1/2선)"
          "buttons": [
            {
              "label": "더보기",
              "highlight": false,
              "action": "webLink",
              "webLinkUrl": "https://example.com/"
            }
          ]
        }
      }
    ],
    "quickReplies": [
      {
        "label": "5월",
        "action": "message",
        "messageText": "5월 학사일정"
      },
      {
        "label": "6월",
        "action": "message",
        "messageText": "6월 학사일정"
      }
    ]
  }
}
```

# 열람실
## 캠퍼스 조회
```
POST /api/node/clicker/get/campus
```

> Response

| **필드**           | **타입**  | **설명** |
|------------------|--------|-------------------------------------|
| `version`        | String | API 버전 (`"2.0"`) |
| `template`       | Object | 응답 템플릿 객체 |
| ├ `outputs`      | Array  | 출력 목록 |
| │ ├ `listCard`   | Object | 리스트 카드 형식의 응답 |
| │ │ ├ `header`   | Object | 리스트 카드 헤더 |
| │ │ │ ├ `title`  | String | 리스트 제목 (`"캠퍼스 선택"`) |
| │ │ ├ `items`    | Array  | 선택 가능한 항목 목록 |
| │ │ │ ├ `title`  | String | 항목 제목 (예: `"가좌캠퍼스"`, `"칠암캠퍼스"`) |
| │ │ │ ├ `imageUrl` | String | 항목 이미지 URL |
| │ │ │ ├ `blockId` | String | 선택 시 이동할 블록 ID (`"열람실 조회 블록 ID"`) |
| │ │ │ ├ `extra`  | Object | 추가 데이터 |
| │ │ │ │ ├ `campusId` | Number | 캠퍼스 ID (`1`: 가좌캠퍼스, `2`: 칠암캠퍼스) |
| │ │ │ ├ `action` | String | 액션 타입 (`"block"`, 블록 이동) |

```json
{
  "version": "2.0",
  "template": {
    "outputs": [
      {
        "listCard": {
          "header": {
            "title": "캠퍼스 선택"
          },
          "items": [
            {
              "title": "가좌캠퍼스",
              "imageUrl": "https://example.com/image1.jpg",
              "blockId": "665dc46a27a8f26cde73d835",
              "extra": {
                "campusId": 1
              },
              "action": "block"
            },
            {
              "title": "칠암(구.과기대)캠퍼스",
              "imageUrl": "https://example.com/image2.jpg",
              "blockId": "665dc46a27a8f26cde73d835",
              "extra": {
                "campusId": 2
              },
              "action": "block"
            }
          ]
        }
      }
    ]
  }
}
```

## 열람실 조회

```
POST /api/node/clicker/get/reading-room
```

> Request Body

| **필드**   | **타입**  | **설명** | **필수 여부** |
|-----------|----------|---------|------------|
| `action.clientExtra.campusId` | String | 캠퍼스 ID | X |

> Response

| **필드**           | **타입**  | **설명** |
|------------------|--------|-------------------------------------|
| `version`        | String | API 버전 (`"2.0"`) |
| `template`       | Object | 응답 템플릿 객체 |
| ├ `outputs`      | Array  | 출력 목록 |
| │ ├ `listCard`   | Object | 리스트 카드 형식의 응답 |
| │ │ ├ `header`   | Object | 리스트 카드 헤더 |
| │ │ │ ├ `title`  | String | 리스트 제목 (`"열람실 선택"`) |
| │ │ ├ `items`    | Array  | 선택 가능한 항목 목록 |
| │ │ │ ├ `title`  | String | 항목 제목 (예: `"[중앙도서관] 새 둥지 1열람실(2층)"`) |
| │ │ │ ├ `description` | String | 항목 설명 (예: `"총 좌석 수: 123석"`) |
| │ │ │ ├ `blockId` | String | 선택 시 이동할 블록 ID (`"열람실 좌석 상세 조회 블록 ID"`) |
| │ │ │ ├ `extra`  | Object | 추가 데이터 |
| │ │ │ │ ├ `readingRoomId` | Number | 열람실 ID (`1`: 새 둥지 1열람실, `2`: 새 둥지 2열람실) |
| │ │ │ ├ `action` | String | 액션 타입 (`"block"`, 블록 이동) |

```json
{
  "version": "2.0",
  "template": {
    "outputs": [
      {
        "listCard": {
          "header": {
            "title": "열람실 선택"
          },
          "items": [
            {
              "title": "[중앙도서관] 새 둥지 1열람실(2층)",
              "description": "총 좌석 수: 123석",
              "blockId": "665db50ec1cc536ebe70d1bf",
              "extra": {
                "readingRoomId": 1
              },
              "action": "block"
            },
            {
              "title": "[중앙도서관] 새 둥지 2열람실(3층)",
              "description": "총 좌석 수: 130석",
              "blockId": "665db50ec1cc536ebe70d1bf",
              "extra": {
                "readingRoomId": 2
              },
              "action": "block"
            }
          ]
        }
      }
    ]
  }
}
```

# 열람실 좌석 상세 조회
```
POST /api/node/clicker/get/reading-room-detail
```

> Request Body

| **필드**   | **타입**  | **설명** | **필수 여부** |
|-----------|----------|---------|------------|
| `action.clientExtra.readingRoomId` | String | 열람실 ID | X |

> Response

| **필드**           | **타입**  | **설명** |
|------------------|--------|-------------------------------------|
| `version`        | String | API 버전 (`"2.0"`) |
| `template`       | Object | 응답 템플릿 객체 |
| ├ `outputs`      | Array  | 출력 목록 |
| │ ├ `simpleImage` | Object | 이미지 출력 객체 |
| │ │ ├ `imageUrl`  | String | 이미지 URL (예: `"https://example.com/image.jpg"`) |
| │ │ ├ `altText`   | String | 이미지 대체 텍스트 (`"열람실 좌석 사진"`) |
| │ ├ `simpleText`  | Object | 텍스트 출력 객체 |
| │ │ ├ `text`      | String | 텍스트 내용 (좌석 상태 및 사용 시간 안내) |

```json
{
  "version": "2.0",
  "template": {
    "outputs": [
      {
        "simpleImage": {
          "imageUrl": "https://example.com/image.jpg",
          "altText": "열람실 좌석 사진"
        }
      },
      {
        "simpleText": {
          "text": "🟩: 사용 가능\n🟪: 사용한 시간\n🟦: 남은 시간\n        \n기본 3시간(최대 4회 연장가능)"
        }
      }
    ]
  }
}
```

# 유저
## 캠퍼스 조회
```
POST /api/node/user/get/campus
```

> Response

| **필드**       | **타입**  | **설명** |
|--------------|--------|-------------------------------------|
| `version`   | String | API 버전 (`"2.0"`) |
| `template`  | Object | 응답 템플릿 객체 |
| ├ `outputs` | Array  | 출력 목록 |
| │ ├ `listCard` | Object | 리스트 카드 출력 객체 |
| │ │ ├ `header` | Object | 리스트 카드 헤더 정보 |
| │ │ │ ├ `title` | String | 리스트 제목 (`"캠퍼스 선택"`) |
| │ │ ├ `items` | Array  | 캠퍼스 목록 |
| │ │ │ ├ `title` | String | 캠퍼스 이름 (`"가좌캠퍼스"`, `"칠암(구.과기대)캠퍼스"`) |
| │ │ │ ├ `imageUrl` | String | 캠퍼스 이미지 URL |
| │ │ │ ├ `blockId` | String | 연결된 블록 ID (`"유저 단과대학 조회 블록 ID"`) |
| │ │ │ ├ `extra` | Object | 추가 정보 객체 |
| │ │ │ │ ├ `campusId` | Integer | 캠퍼스 ID (`1`, `2`) |
| │ │ │ ├ `action` | String | 동작 타입 (`"block"`) |

```json
{
  "version": "2.0",
  "template": {
    "outputs": [
      {
        "listCard": {
          "header": {
            "title": "캠퍼스 선택"
          },
          "items": [
            {
              "title": "가좌캠퍼스",
              "imageUrl": "https://example.com/image1.jpg",
              "blockId": "66cf226fa14fe55e3fc92498",
              "extra": {
                "campusId": 1
              },
              "action": "block"
            },
            {
              "title": "칠암(구.과기대)캠퍼스",
              "imageUrl": "https://example.com/image2.jpg",
              "blockId": "66cf226fa14fe55e3fc92498",
              "extra": {
                "campusId": 2
              },
              "action": "block"
            }
          ]
        }
      }
    ]
  }
}
```

## 단과대학 조회
```
POST /api/node/user/get/college
```

> Request Body

| **필드**   | **타입**  | **설명** | **필수 여부** |
|-----------|----------|---------|------------|
| `action.clientExtra.campusId` | String | 캠퍼스 ID | O |
| `action.clientExtra.page` | String | 페이지 번호 (기본값: `1`) | X |

> Response

| **필드**       | **타입**  | **설명** |
|--------------|--------|-------------------------------------|
| `version`   | String | API 버전 (`"2.0"`) |
| `template`  | Object | 응답 템플릿 객체 |
| ├ `outputs` | Array  | 출력 목록 |
| │ ├ `listCard` | Object | 리스트 카드 출력 객체 |
| │ │ ├ `header` | Object | 리스트 카드 헤더 정보 |
| │ │ │ ├ `title` | String | 리스트 제목 (`"단과대학 선택"`) |
| │ │ ├ `items` | Array  | 단과대학 목록 |
| │ │ │ ├ `title` | String | 단과대학 이름 (`"IT공과대학"`, `"간호대학"`) |
| │ │ │ ├ `imageUrl` | String | 단과대학 이미지 URL |
| │ │ │ ├ `blockId` | String | 연결된 블록 ID (`"유저 학과 조회 블록 ID"`) |
| │ │ │ ├ `extra` | Object | 추가 정보 객체 |
| │ │ │ │ ├ `campusId` | Integer | 캠퍼스 ID (`1`) |
| │ │ │ │ ├ `collegeId` | Integer | 단과대학 ID (`6`, `13`) |
| │ │ │ ├ `action` | String | 동작 타입 (`"block"`) |
| ├ `quickReplies` | Array  | 빠른 응답 버튼 목록 |
| │ ├ `label` | String | 버튼 텍스트 (`"다음"`) |
| │ ├ `action` | String | 버튼 동작 (`"block"`) |
| │ ├ `blockId` | String | 연결된 블록 ID (`"유저 단과대학 조회 블록 ID"`) |
| │ ├ `extra` | Object | 추가 정보 객체 |
| │ │ ├ `campusId` | Integer | 캠퍼스 ID (`1`) |
| │ │ ├ `page` | Integer | 페이지 번호 (`2`) |

```json
{
  "version": "2.0",
  "template": {
    "outputs": [
      {
        "listCard": {
          "header": {
            "title": "단과대학 선택"
          },
          "items": [
            {
              "title": "IT공과대학",
              "imageUrl": "https://example.com/image1.jpg",
              "blockId": "66d05728e5715f75b2552b2c",
              "extra": {
                "campusId": 1,
                "collegeId": 6
              },
              "action": "block"
            },
            {
              "title": "간호대학",
              "imageUrl": "https://example.com/image1.jpg",
              "blockId": "66d05728e5715f75b2552b2c",
              "extra": {
                "campusId": 1,
                "collegeId": 13
              },
              "action": "block"
            }
          ]
        }
      }
    ],
    "quickReplies": [
      {
        "label": "다음",
        "action": "block",
        "blockId": "66cf226fa14fe55e3fc92498",
        "extra": {
          "campusId": 1,
          "page": 2
        }
      }
    ]
  }
}
```

## 학과 조회
```
POST /api/node/user/get/department
```

> Request Body

| **필드**   | **타입**  | **설명** | **필수 여부** |
|-----------|----------|---------|------------|
| `action.clientExtra.campusId` | String | 캠퍼스 ID | O |
| `action.clientExtra.collegeId` | String | 단과대학 ID | O |
| `action.clientExtra.page` | String | 페이지 번호 (기본값: `1`) | X |

> Response

| **필드**        | **타입**  | **설명** |
|---------------|--------|--------------------------------|
| `version`    | String | API 버전 (`"2.0"`) |
| `template`   | Object | 응답 템플릿 객체 |
| ├ `outputs`  | Array  | 출력 목록 |
| │ ├ `listCard` | Object | 리스트 카드 출력 객체 |
| │ │ ├ `header` | Object | 리스트 카드 헤더 정보 |
| │ │ │ ├ `title` | String | 리스트 제목 (`"학과 선택"`) |
| │ │ ├ `items` | Array  | 학과 목록 |
| │ │ │ ├ `title` | String | 학과 이름 (`"AI정보공학과"`, `"메카트로닉스공학부"`) |
| │ │ │ ├ `blockId` | String | 연결된 블록 ID (`"유저 캠퍼스 및 학과 업데이트 블록 ID"`) |
| │ │ │ ├ `extra` | Object | 추가 정보 객체 |
| │ │ │ │ ├ `campusId` | Integer | 캠퍼스 ID (`1`) |
| │ │ │ │ ├ `departmentId` | Integer | 학과 ID (`59`, `50`) |
| │ │ │ ├ `action` | String | 동작 타입 (`"block"`) |
| ├ `quickReplies` | Array  | 빠른 응답 버튼 목록 |
| │ ├ `label` | String | 버튼 텍스트 (`"다음"`) |
| │ ├ `action` | String | 버튼 동작 (`"block"`) |
| │ ├ `blockId` | String | 연결된 블록 ID (`"유저 학과 조회 블록 ID"`) |
| │ ├ `extra` | Object | 추가 정보 객체 |
| │ │ ├ `campusId` | Integer | 캠퍼스 ID (`1`) |
| │ │ ├ `collegeId` | Integer | 단과대학 ID (`6`) |
| │ │ ├ `page` | Integer | 페이지 번호 (`2`) |

```json
{
  "version": "2.0",
  "template": {
    "outputs": [
      {
        "listCard": {
          "header": {
            "title": "학과 선택"
          },
          "items": [
            {
              "title": "AI정보공학과",
              "blockId": "66d13b9fa14fe55e3fc99f7c",
              "extra": {
                "campusId": 1,
                "departmentId": 59
              },
              "action": "block"
            },
            {
              "title": "메카트로닉스공학부",
              "blockId": "66d13b9fa14fe55e3fc99f7c",
              "extra": {
                "campusId": 1,
                "departmentId": 50
              },
              "action": "block"
            }
          ]
        }
      }
    ],
    "quickReplies": [
      {
        "label": "다음",
        "action": "block",
        "blockId": "66d05728e5715f75b2552b2c",
        "extra": {
          "campusId": 1,
          "collegeId": 6,
          "page": 2
        }
      }
    ]
  }
}
```

## 캠퍼스 및 학과 업데이트
```
POST /api/node/user/update/department
```

> Request Body

| **필드**   | **타입**  | **설명** | **필수 여부** |
|-----------|----------|---------|------------|
| `userRequest.user.id`  | String   | 사용자 ID | O |
| `action.clientExtra.campusId` | String | 캠퍼스 ID | O |
| `action.clientExtra.departmentId` | String | 학과 ID | O |

> Response

```json
{
  "version": "2.0",
  "template": {
    "outputs": [
      {
        "simpleText": {
          "text": "학과 정보를 등록했어!"
        }
      }
    ]
  }
}
```

## 프로필 조회
```
POST /api/node/user/get/profile
```

> Request Body

| **필드**   | **타입**  | **설명** | **필수 여부** |
|-----------|----------|---------|------------|
| `userRequest.user.id`  | String   | 사용자 ID | O |

> Response

| **필드**           | **타입**  | **설명** |
|------------------|--------|-------------------------------------|
| `version`        | String | API 버전 (`"2.0"`) |
| `template`       | Object | 응답 템플릿 객체 |
| ├ `outputs`      | Array  | 출력 목록 |
| │ ├ `textCard`   | Object | 텍스트 카드 출력 객체 |
| │ │ ├ `title`    | String | 카드 제목 (`"내 정보"`) |
| │ │ ├ `description` | String | 사용자 정보 (`ID`, `캠퍼스`, `전공`, `부전공` 등) |
| │ │ ├ `buttons`  | Array  | 버튼 목록 |
| │ │ │ ├ `label`  | String | 버튼 텍스트 (`"캠퍼스 및 학과 변경"`) |
| │ │ │ ├ `action` | String | 버튼 동작 (`"block"`) |
| │ │ │ ├ `blockId` | String | 연결된 블록 ID (`"유저 캠퍼스 및 학과 변경 블록 ID"`) |

```json
{
  "version": "2.0",
  "template": {
    "outputs": [
      {
        "textCard": {
          "title": "내 정보",
          "description": "[ID]\test123\n\n[캠퍼스]\n미등록\n\n[전공]\n미등록\n\n[부전공]\n미지원",
          "buttons": [
            {
              "label": "캠퍼스 및 학과 변경",
              "action": "block",
              "blockId": "66cf0c8ae5715f75b254dfea"
            }
          ]
        }
      }
    ]
  }
}
```