# GameplayPortfolio

UE5 C++ 게임플레이 프로그래머 취업을 위한 포트폴리오 저장소입니다. (임시 이름: 게임 이름이 정해지면 바꿉니다)

## 목표

- 깊게 설계한 게임 하나를 만들어 공개한다
- 그 게임을 안드로이드 실기기에서 측정하고 모바일 최적화한 과정을 수치와 함께 기록한다

배경과 진로 결정은 학습 저장소 [XRStudy](https://github.com/eshoong2/XRStudy)의 ADR 0005에 있습니다.

## 저장소 구조

```
GameplayPortfolio/
├── README.md
└── docs/
    ├── design/           # 기능별 설계 문서
    ├── decisions/        # 결정 기록 (ADR): 비교한 대안, 선택, 이유
    └── troubleshooting/  # 버그의 증상, 원인, 해결 과정
```

## 결정 기록

| ADR | 제목 | 상태 |
|---|---|---|
| [0001](docs/decisions/0001-project-composition.md) | 포트폴리오 프로젝트 구성 | 승인 (세부 미정) |

## AI 활용 방식

이 프로젝트는 AI(Claude Code)를 **설계 논의와 구현 보조**로 활용합니다.

- **AI가 하는 일**: 설계 대안 제시와 비교, 개념 설명, 합의된 설계에 따른 코드 작성, 문서 초안 작성
- **내가 하는 일**: 목표와 범위 결정, 설계 선택, 코드 리뷰와 이해, 실기기 측정과 최적화 판단
- **원칙**: AI가 작성한 코드도 모두 이해하고 넘어간다. 결정 사항은 [docs/decisions/](docs/decisions/)에 근거와 함께 남긴다
