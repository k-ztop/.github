<p align="center">
  <img src="kztop-logo.png" alt="K-ZTOP 로고: 한옥 지붕과 기둥" width="160">
</p>

<h1 align="center">K-ZTOP</h1>

<p align="center">
  <b>한국형 제로트러스트 오픈 플랫폼</b> · Korean Zero Trust Open Platform<br>
  요청마다 누가, 어떤 기기로, 어떤 자원에 접근하는지 확인하고 판단하는 제로트러스트 참조 구현과 표준 명세를 공개 소스로 만듭니다.
</p>

---

## K-ZTOP은

K-ZTOP은 NIST SP 800-207 제로트러스트 아키텍처를 따르는 오픈 플랫폼입니다.
정책 결정 지점(PDP), 정책 집행 지점(PEP), 정책 관리를 표준 API로 연결하고, 판단과 집행 기록을 공통 이벤트 형식으로 남깁니다.
1차년도(2026) 공개판은 정책 결정 지점과 정책 도구, PEP가 판단을 묻는 SDK, 그리고 판단 API·정책 관리 API·이벤트 스키마 초안(0.9)을 담습니다.

> **지금 공개 범위**: 아래 저장소와 문서는 초대받은 공동연구기관 계정으로 로그인해야 볼 수 있습니다. 누구나 보는 일반 공개는 검토를 마친 뒤 따로 알립니다.
> 공개 데모 환경은 공동연구기관에 기관별로 API만 제공하며, 별도 홈페이지·데모 화면은 외부에 열지 않습니다.

## 저장소 (1차년도 공개판)

| 저장소 | 내용 | 라이선스 |
|---|---|---|
| [platform](https://github.com/k-ztop/platform) | 참조 구현: PDP(OPA 내장, AuthZEN 1.0), 정책 도구, PEP SDK(Go·Java·TypeScript), 호출 예제, 기본 정책 모델, 시험 도구 | Apache-2.0 |
| [spec](https://github.com/k-ztop/spec) | 표준 명세: 판단 API(F1), 정책 관리 API, 이벤트·감사 스키마, 데이터 모델, 오류 코드, 예시 | Apache-2.0 |

## 1차년도 공개 문서 (spec 저장소)

| 문서 | 내용 |
|---|---|
| [참조 아키텍처](https://github.com/k-ztop/spec/blob/main/docs/architecture.md) | 구성요소의 역할과 경계, 판단 흐름, 신뢰 경계, 공개 범위 |
| [공통 API 개요](https://github.com/k-ztop/spec/blob/main/docs/api-overview.md) | 판단 API(AuthZEN 1.0)와 정책 관리 API의 호출·요청·응답·오류 규칙 |
| [공통 데이터 모델](https://github.com/k-ztop/spec/blob/main/docs/data-model.md) | 접근 요청·결정·의무, 정책·정책 세트·정책 모델, 코드 목록 |
| [이벤트·감사 스키마](https://github.com/k-ztop/spec/blob/main/docs/event-schema.md) | CloudEvents 봉투, 이벤트 유형, 감사 공통 필드 |

## 빠르게 해 보기 (저장소 접근 권한 필요)

```bash
git clone https://github.com/k-ztop/platform.git
cd platform
make run-pdp     # PDP를 127.0.0.1:8181 에 띄움 (Go 1.27 이상)
curl -s http://127.0.0.1:8181/access/v1/evaluation \
  -H 'Content-Type: application/json' -d @samples/quickstart/evaluation.request.json
```

## 릴리스 이름

K-ZTOP은 한옥을 짓는 순서처럼 해마다 한 단계씩 올라갑니다.

| 연차 | 버전 | 이름 |
|---|---|---|
| 1차 (2026) | 0.9 Developer Preview | 주춧돌 Juchudol |
| 2차 (2027) | 1.0 | 기둥 Gidung |
| 3차 (2028) | 2.0 | 대들보 Daedeulbo |
| 4차 (2029) | 3.0 LTS | 용마루 Yongmaru |

## 참여하기

- **공동연구기관**: 기관 담당자의 GitHub 계정 이름과 소속을 아래 메일로 보내 주시면 조직에 초대합니다. 조직은 2단계 인증을 켠 계정만 받습니다.
- **오류·제안**: 각 저장소의 Issues에 올려 주세요. 수정 제안은 저장소를 포크해 Pull request로 보내 주세요(main에 직접 올리지 않습니다). 모든 커밋에 DCO 서명(`git commit -s`)이 필요합니다.
- **보안 취약점**: 이슈에 올리지 말고 아래 메일로 비공개로 알려 주세요.
- **문의**: [sga-zt-platform@sgacorp.kr](mailto:sga-zt-platform@sgacorp.kr)

## 라이선스

소스와 명세는 Apache License 2.0으로 배포합니다.
