# GameplayPortfolio

UE5 C++ 게임플레이 프로그래머 취업을 위한 포트폴리오 저장소입니다. (임시 이름: 게임 이름이 정해지면 바꿉니다)

## 목표

- PC를 중심으로 완성도 있는 3인칭 액션 게임을 만들어 공개한다
- 그 완성도를 해치지 않으면서 휴대폰에서 60fps로 돌아가게 최적화한다
- 어디서 병목을 찾았고, 무엇을 지키고 어디서 줄였는지 수치와 함께 기록한다

배경과 진로 결정은 학습 저장소 [XRStudy](https://github.com/eshoong2/XRStudy)의 ADR 0005에 있습니다.

## 저장소 구조

```
GameplayPortfolio/
├── README.md
├── CLAUDE.md             # AI 작업 지침: 역할 분담, 코드 규칙
├── Arena/                # 프로젝트 1: 언리얼 프로젝트 (UE 5.8, C++)
└── docs/
    ├── design/           # 기능별 설계 문서
    ├── decisions/        # 결정 기록 (ADR): 비교한 대안, 선택, 이유
    └── troubleshooting/  # 버그의 증상, 원인, 해결 과정
```

## 결정 기록

| ADR | 제목 | 상태 |
|---|---|---|
| [0001](docs/decisions/0001-project-composition.md) | 포트폴리오 프로젝트 구성 | 승인 (AI 활용 원칙은 0002로, 테스트 기기와 미정 사항 1~4는 0003으로) |
| [0002](docs/decisions/0002-ai-led-development.md) | 프로젝트 1은 AI 주도로 구현하고, 뜯어볼 수 있는 구조를 강제한다 | 승인 |
| [0003](docs/decisions/0003-project1-product-direction.md) | 프로젝트 1의 제품 방향: 3인칭 아레나 액션, 멀티 구조와 싱글 공개, 60fps 모바일 예산 | 승인 (범위는 0005로, 멀티 구조는 미정) |
| [0004](docs/decisions/0004-ue-project-foundation.md) | 언리얼 프로젝트 기반: UE 5.8, 빈 C++ 프로젝트, 외부 에셋은 공개 저장소에서 제외 | 승인 |
| [0005](docs/decisions/0005-pc-first-then-mobile.md) | PC 중심으로 완성도 있는 게임을 만들고, 완성도를 지키며 모바일 60fps로 최적화한다 | 승인 |

## 설계 문서

| 문서 | 내용 |
|---|---|
| [project1-goals.md](docs/design/project1-goals.md) | 프로젝트의 목표, 정한 것, 완료 기준 |

## AI 활용 방식

**프로젝트 1(게임)은 AI(Claude Code)가 구현을 주도하고, 프로젝트 2(모바일 최적화)는 내가 직접 공부하며 진행합니다.** 근거는 [ADR 0002](docs/decisions/0002-ai-led-development.md)에 있습니다.

- **AI가 하는 일**: C++ 구현, 구현 수준의 설계 결정과 그 기록, 에디터 작업 안내, 설계·구조·트러블슈팅 문서 작성
- **내가 하는 일**: 게임의 방향과 범위 결정(장르, 싱글/멀티, 모바일 예산, 완료 기준), 에디터 작업, 플레이 테스트와 버그 제보, 실기기 측정과 최적화
- **원칙**: AI가 만든 코드도 시스템을 하나씩 떼어 보고 테스트할 수 있는 구조로 만든다. 규칙은 [CLAUDE.md](CLAUDE.md)에 있다. 결정 사항은 [docs/decisions/](docs/decisions/)에 근거와 함께 남긴다
