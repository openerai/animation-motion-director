# 애니메이션 모션 디렉터

**Animation Motion Director** — 원하는 모션을 찾는 질문부터 포즈·타이밍 설계, 구현, 재생 검수까지 이어주는 AI 에이전트 스킬입니다.

디즈니의 애니메이션 12원칙을 작업 절차로 연결합니다. 픽셀아트뿐 아니라 캐릭터 애니메이션, 모션그래픽, 로고, 자막, 웹 UI에 적용할 수 있습니다.

## 주요 기능

- **스타일 탐색**: 결과를 바꾸는 질문 1~3개로 원하는 인상과 리듬을 파악합니다. 이미 알려준 조건은 다시 묻지 않습니다.
- **모션 설계**: 취향을 주요 포즈, 시간표, 무게, 탄성, 후속동작으로 번역합니다.
- **분야별 적용**: 카툰·실사·타이포·로고·웹 UI·픽셀 표현에 맞춰 원칙의 적용 강도를 조절합니다.
- **도구별 구현**: 코드, 2D/3D 키프레임, 영상 생성 프롬프트의 제어 범위를 구분합니다.
- **검수와 수정**: 접촉, 발 미끄러짐, 얼굴·텍스트 가림, 형태, 정착, 루프 연결을 확인합니다.

## 사용 예시

```text
애니메이션 모션 디렉터로 고양이가 무거운 상자를 드는 5초 모션을 만들어줘.
4:5 픽셀아트로 하고, 모션 스타일은 질문으로 함께 정해줘.
```

```text
브랜드 로고의 2초 등장 모션을 설계해줘. 고급스럽지만 느리지 않게.
로고 변형·바운스·화면 흔들림은 피하고, 추가 질문 없이 추천 방향으로 진행해줘.
```

```text
실사 백호가 눈밭에 착지하는 6초 AI 영상 프롬프트를 작성해줘.
고정 카메라에서 묵직하고 자연스럽게. 지금은 생성하지 마세요.
```

## 구성

| 파일 | 역할 |
|---|---|
| [SKILL.md](SKILL.md) | 핵심 작업 흐름과 범위 판단 |
| [style-intake.md](references/style-intake.md) | 쉬운 질문과 답변을 설계로 바꾸는 방법 |
| [principles-and-profiles.md](references/principles-and-profiles.md) | 12원칙, 분야별 프로필, 물리 구현 주의점과 출처 |
| [motion-recipes.md](references/motion-recipes.md) | 물체 들기·점프·로고·UI·영상 프롬프트 설계 예시 |
| [quality-review.md](references/quality-review.md) | 검수 방법, 증상별 수정 방향, A/B 비교 기준 |
| [agents/openai.yaml](agents/openai.yaml) | 스킬 표시 이름과 기본 호출 문구 |

## 적용 방법

스킬을 지원하는 에이전트에서는 이 저장소의 내용을 `motion-principles-director` 폴더에 넣어 사용하세요. 에이전트의 스킬 설치 방식에 따라 등록하면 됩니다.

- **Codex**: 사용자 스킬 디렉터리의 `motion-principles-director` 폴더에 `SKILL.md`, `references/`, `agents/`, `assets/`를 함께 배치합니다.
- **다른 스킬 지원 에이전트**: 해당 제품의 설치 방식에 따라 스킬 폴더를 등록합니다.
- **문서로 활용**: [SKILL.md](SKILL.md)를 읽고 해당하는 참고 자료와 함께 작업 지침으로 전달할 수 있습니다.

에이전트에서 지원하는 경우 `$motion-principles-director`로 호출할 수 있습니다. 실제 구현·렌더링·영상 생성에는 각 환경에서 사용 가능한 도구와 모델이 필요합니다.

## 설계 원칙과 검증 범위

- 애니메이션 원칙은 모든 작업에 동일하게 넣지 않고 목적·재질·가독성에 맞춰 선택합니다.
- 예시의 프레임 수·시간 배분·물리 수치는 보편적인 최적값이 아닙니다.
- 영상 모델에 전달한 시간·프레임 지시는 확정 제어와 구분합니다.
- 실제 재생을 하지 않았다면 설계·코드 검토와 재생 검수를 구분해 보고합니다.
- 마스코트 스타일 질문, 절제된 로고 설계, 실사 동물 영상 프롬프트의 응답 흐름을 확인했습니다. 이 확인은 렌더링된 영상 품질의 벤치마크가 아닙니다.

## English overview

An agent skill that turns animation principles into an actionable workflow:

**Intent → key poses → timing → implementation → playback review → targeted revision.**

It asks a few plain-language questions when style is unclear, respects existing constraints, and adapts to character animation, motion graphics, typography, logos, UI motion and pixel art. It distinguishes deterministic code, keyframe workflows and generative-video prompting. Numerical examples are starting points, not universal rules or guarantees.

## 참고 자료

- [Disney Animation — Animation](https://www.disneyanimation.com/process/animation/)
- [IBM Design Language — Classic principles](https://www.ibm.com/design/language/animation/classic-principles/)

구체적인 출처와 확인 범위는 [principles-and-profiles.md](references/principles-and-profiles.md)에 정리했습니다.
