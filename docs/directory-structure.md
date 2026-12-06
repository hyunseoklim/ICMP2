# 디렉터리 구조

[← README로 돌아가기](../README.md)

```
ICMP2/
├── config/                 # Django 프로젝트 설정
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py             # Daphne ASGI 진입점
│   ├── celery.py           # Celery 앱 + Beat 스케줄
│   └── wsgi.py
│
├── accounts/               # 사용자 인증 및 권한
├── facilities/             # 시설·층·지오펜스·작업자 위치
│   ├── services/           # geofence_checker, 그리드 생성·검증·좌표 변환
│   ├── repositories/       # IndexGrid 읽기/쓰기
│   ├── signals.py          # Floor/FloorGrid 변경 감지 → Celery 태스크 큐잉
│   └── tasks.py            # handle_floor_grid_changed / handle_floor_dimensions_changed (events 큐)
├── monitoring/             # 가스·전력 센서 및 임계값 관리
│   ├── ai/                 # Isolation Forest(이상 탐지) + ARIMA(예측) 모듈 (가스·전력)
│   └── anomaly/            # Z-Score / 슬라이딩 윈도우 / Change Point
├── alerts/                 # 알람 규칙 및 이벤트 라이프사이클
│   └── tasks.py            # 가스 인제스트(ingest_gas_task)·ARIMA 예측·알람 발송·누락 감지·보존 정책 (Celery)
├── dashboard/              # 관제 대시보드 위젯·레이아웃
├── safety/                 # 안전 체크리스트 및 VR 교육
├── manager/                # 보고서 및 관리 기능
├── core/                   # 공통 모델·유틸리티
│   └── management/commands/seed.py   # 통합 시드 데이터 생성 (--flush / --section)
│
├── fastapi_app/            # 가짜 데이터 생성 서버 (FastAPI)
│   ├── main.py             # FastAPI 앱 + 데이터 루프
│   ├── fake_data.py        # 가스·전력·위치 더미 데이터 생성 함수
│   ├── routers/            # gas / power 라우터 (Phase 5 placeholder, 미구현)
│   ├── ai_engine/          # AI 모델 학습·검증·시나리오 생성용 (라이브 파이프라인 미연동)
│   │   ├── common/         # 공통 모듈 (Z-Score, ARIMA, IForest, Change Point)
│   │   ├── gas/            # 가스 이상 탐지·예측 (학습 스크립트용)
│   │   ├── power/          # 전력 이상 탐지·예측 (학습 스크립트용)
│   │   └── generator/      # 시나리오 기반 데이터 생성기
│   ├── adapters/           # ORM ↔ 데이터 변환
│   └── sender.py           # Django REST API 비동기 POST 클라이언트 (httpx)
│
├── docs/                   # 프로젝트 문서 (디렉터리 구조, 기술문서)
├── prometheus/             # Prometheus 설정 + 알림 규칙
├── alertmanager/           # Alertmanager 설정
├── grafana/                # Grafana 대시보드 프로비저닝
├── k8s/                    # Kubernetes 매니페스트
│
├── static/
│   ├── css/
│   │   ├── facility/       # 시설·지도 화면 스타일
│   │   └── map/
│   └── js/
│       ├── map/            # Leaflet 지도 관련 JS
│       ├── admin/          # 관리자 화면 JS
│       ├── common/         # 공통 유틸
│       └── websocket.js
│
├── templates/              # Django HTML 템플릿
├── media/                  # 업로드 파일 (도면 이미지 등)
├── docker-compose.yml      # 전체 스택 (DB, Redis, Django, FastAPI, Celery, 모니터링)
├── Dockerfile
├── Dockerfile.fastapi
├── entrypoint.sh
├── setup.sh                # 초기 환경 설정 스크립트
├── k6_icmp2_test.js        # k6 부하 테스트 스크립트
├── manage.py
└── requirements.txt
```
