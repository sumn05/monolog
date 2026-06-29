# Monolog API 명세서

## 1. API 설계 개요

Monolog 첫 번째 버전에서는 감정 기록을 생성, 조회, 수정, 삭제하기 위한 CRUD API를 제공한다.

첫 번째 버전에서는 로그인 기능이 없으므로 인증 API는 만들지 않는다.

---

## 2. API 목록

| Method | Endpoint | 설명 |
|---|---|---|
| POST | /records | 기록 생성 |
| GET | /records | 기록 목록 조회 |
| GET | /records/{record_id} | 기록 상세 조회 |
| PATCH | /records/{record_id} | 기록 수정 |
| DELETE | /records/{record_id} | 기록 삭제 |

---

## 3. 공통 데이터 구조

### 3.1 Record 객체

```json
{
  "id": 1,
  "record_date": "2026-06-27",
  "mood": "좋음",
  "memo": "오늘 개발 공부를 시작했다.",
  "created_at": "2026-06-27T21:30:00",
  "updated_at": "2026-06-27T21:30:00"
}