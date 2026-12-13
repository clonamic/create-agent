# clonamic-create-agent

에이전트 파이프라인을 그래프로 그린 뒤 한국어 설계 문서로 내보내는 플러그인이다. 코드는 만들지 않는다.

## 왜 만들었나

에이전트 자동화는 여러 기능이 맞물리는 파이프라인이라 설계가 결과를 좌우한다. 글로만 적으면 전체 흐름이 한눈에 들어오지 않고, 나중에 그 문서만 보고 같은 결과를 재현하기도 어렵다. 흐름을 눈으로 보면서 다듬고, 문서만 읽고도 바로 구현할 수 있는 설계를 남기려고 만들었다.

## 기능

- 설계 편집기: 로컬 웹 화면에서 에이전트와 내부 단계를 그래프로 보면서 고친다.
- 대화 설계: AI와 대화하면서 그래프를 그리고 각 입력 칸을 채운다.
- 설계 검토: 검토 챗봇이 설계를 점검하고 근거를 붙여 수정안을 제안한다.
- 문서 내보내기: 구현 방식에 묶이지 않는 한국어 설계 문서를 만든다.

## 장점

- 구현하는 사람이나 AI가 문서만 보고 바로 시작할 수 있도록 단계마다 입력·처리·출력을 정리한다.
- 특정 프레임워크 용어를 쓰지 않아서 구현 도구를 나중에 골라도 된다.
- 로컬 환경에서 바로 돌아가므로 별도 서버가 필요 없다.

## 사용법

- Claude Code: `/plugin marketplace add clonamic/create-agent` 후 `/plugin install clonamic-create-agent@clonamic-create-agent`
- Codex: `codex plugin marketplace add clonamic/create-agent` 후 `codex plugin add clonamic-create-agent@clonamic-create-agent`
- Grok: `grok plugin install https://github.com/clonamic/create-agent --trust`
- Antigravity: `git clone --depth 1 https://github.com/clonamic/create-agent /tmp/clonamic-create-agent && agy plugin install /tmp/clonamic-create-agent`

설치한 뒤 명령 뒤에 프로젝트 이름이나 만들고 싶은 에이전트를 적어 실행한다.

```text
/clonamic-create-agent 고객 문의 분류 자동화
```

## 버전 기록

- v0.5.0: Antigravity 지원, 저장소를 clonamic/create-agent로 옮김, clonamic-korean은 의존성 대신 필요할 때 설치
- v0.4.0: 저장 병합, 초안 내보내기 추가
- v0.2.0: 세부 단계 설계, 수정 카드, 검토 화면 추가
- v0.1.0: 그래프 편집기와 설계 문서 내보내기 추가
