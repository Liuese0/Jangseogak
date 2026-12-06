# 장서각

Library management system with QR returns.
QR 반납을 지원하는 도서관 관리 시스템.

## Features

- 도서 검색, 대출, 내 대출 현황
- QR 스캔으로 반납 (로그인 불필요)
- 연체료 계산 (14일, 1일 500원)
- 구역 평면도, 3D 책장 (three.js)
- 관리자: 도서·회원·대출·연체 관리

## Stack

Python · Flask · SQLite · qrcode · three.js

## Run

```bash
pip install -r requirements.txt
python app.py
```

첫 실행 시 샘플 데이터 생성. 관리자 계정 `admin / admin123`

CLI 버전: `python library_dict.py`
