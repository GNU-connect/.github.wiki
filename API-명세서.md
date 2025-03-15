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
| ├ `outputs`      | Array    | 출력 목록 (1개 이상의 응답 포함) |
| │ ├ `carousel`   | Object   | `carousel` 타입 응답 |
| │ │ ├ `type`     | String   | `"listCard"` (리스트 카드) |
| │ │ ├ `items`    | Array    | 리스트 카드 항목 목록 |
| │ │ │ ├ `header` | Object   | 리스트 카드의 헤더 |
| │ │ │ │ ├ `title` | String  | 리스트 제목 (예: `"기관"`) |
| │ │ │ ├ `items`  | Array    | 리스트 내 항목들 |
| │ │ │ │ ├ `title` | String  | 항목 제목 |
| │ │ │ │ ├ `description` | String | 항목 설명 (예: 날짜) |
| │ │ │ │ ├ `link.web` | String | 항목 웹 링크 |
| │ │ │ ├ `buttons` | Array | 리스트 카드 하단 버튼 목록 |
| │ │ │ │ ├ `label` | String | 버튼 텍스트 |
| │ │ │ │ ├ `action` | String | `"webLink"` (웹 링크) |
| │ │ │ │ ├ `webLinkUrl` | String | 버튼 클릭 시 이동할 URL |

```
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
> Request

> Response

# 학식
## 캠퍼스 식당 조회
```
POST /api/spring/v2/cafeteria
```

## 식단 조회
```
POST /api/spring/v2/dish
```

# 학사일정
## 월별 학사일정 조회
```
POST /api/spring/academic-calendar
```

# 열람실
## 캠퍼스 조회
```
POST /api/node/clicker/get/campus
```

## 열람실 조회
```
POST /api/node/clicker/get/reading-room
```

# 열람실 좌석 상세 조회
```
POST /api/node/clicker/get/reading-room-detail
```

# 유저
## 캠퍼스 조회
```
POST /api/node/user/get/campus
```

## 단과대학 조회
```
POST /api/node/user/get/college
```

## 학과 조회
```
POST /api/node/user/get/department
```

## 학과 등록 및 수정
```
POST /api/node/user/update/department
```

## 프로필 조회
```
POST /api/node/user/get/profile
```