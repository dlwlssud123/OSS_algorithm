# [Conceptualization] OSS Algorithm Visualizer

## 1. Business purpose
### 1.1 Project background
알고리즘과 자료구조는 컴퓨터 과학의 핵심 기반이지만, 그 동작 원리가 추상적이기 때문에 학습자가 내부 로직을 직관적으로 이해하기에 진입장벽이 높다. 기존의 정적인 텍스트나 이미지는 데이터의 유동적인 변화를 보여주지 못하며, 학습자는 코드와 실행 결과 사이의 간극을 좁히는 데 어려움을 겪는다.

### 1.2 Goal
- **실시간 시각화**: 알고리즘의 각 단계(Step)를 시각적인 애니메이션으로 구현하여 학습 효과를 극대화한다.
- **상호작용성**: 사용자가 입력 데이터를 직접 설정하고, 실행 속도 조절 및 단계별 탐색(Step-by-step)을 가능하게 한다.
- **확장 가능한 구조**: 새로운 알고리즘을 손쉽게 추가할 수 있도록 강력한 객체지향 설계를 적용한다.

---

## 2. System context diagram
시스템은 고성능 연산을 처리하는 Java 백엔드 엔진과 브라우저 기반의 Canvas 렌더링 프런트엔드로 구성된다.

```mermaid
graph LR
    User((User)) <--> Web[Web Frontend (Canvas API)]
    Web <--> Bridge{WebSocket}
    Bridge <--> Engine[Java Algorithm Engine]
```

- **Java Algorithm Engine**: 실제 알고리즘 로직을 수행하며, 상태 변화가 발생할 때마다 데이터 스냅샷을 생성한다.
- **WebSocket**: 엔진에서 생성된 단계별 상태 데이터를 실시간으로 프런트엔드에 스트리밍한다.
- **Web Frontend**: Canvas API를 사용하여 전달받은 데이터를 고해상도 애니메이션으로 렌더링한다.

---

## 3. Use case list
### 3.1 알고리즘 선택 및 설정
- **Actor**: 사용자
- **Description**: Sorter(정렬), Searcher(탐색) 등 다양한 알고리즘 카테고리 중 하나를 선택하고, 배열 크기나 초기 데이터 등을 설정한다.

### 3.2 시각화 제어
- **Actor**: 사용자
- **Description**: 알고리즘 실행을 시작, 일시 정지하거나 특정 단계로 이동(Step-back/forward)한다.

### 3.3 실시간 상태 모니터링
- **Actor**: 사용자
- **Description**: 알고리즘 실행 중 변수 값의 변화, 메모리 상태, 현재 실행 중인 코드 라인을 실시간으로 확인한다.

---

## 4. Concept of operation
### 4.1 Step-by-Step State Capture
알고리즘이 수행되는 동안 특정 비교(Comparison)나 스왑(Swap) 연산이 발생하면, 엔진은 현재 데이터의 상태를 JSON 형태로 캡슐화한다. 이 스냅샷은 WebSocket을 통해 지연 없이 프런트엔드로 전송된다.

### 4.2 Canvas Rendering Logic
프런트엔드는 수신된 각 스냅샷을 큐(Queue)에 저장하고, 설정된 재생 속도에 맞춰 Canvas 위에 막대 그래프나 노드 형태로 드로잉하여 부드러운 애니메이션 효과를 연출한다.

---

## 5. Technical Architecture & Design
### 5.1 Tech Stack
- **Backend Core**: Java 17 (OOP focused)
- **Communication**: WebSocket (STOMP or JSR 356)
- **Frontend**: JavaScript/TypeScript, HTML5 Canvas API
- **Tools**: Gradle, JUnit 5 (for logic validation)

### 5.2 OOP Design Points
- **Strategy Pattern (전략 패턴)**: 
    - `SortStrategy` 인터페이스를 정의하고 `BubbleSort`, `QuickSort` 등을 구체 클래스로 구현한다. 런타임에 사용자의 선택에 따라 알고리즘을 동적으로 교체할 수 있는 유연성을 확보한다.
- **Interface Driven Design**: 
    - `Sorter`, `Searcher`와 같은 인터페이스를 통해 알고리즘의 공통 행위를 추상화하여, 새로운 알고리즘 추가 시 기존 엔진 코드를 수정할 필요가 없는 개폐 원칙(OCP)을 준수한다.
- **Abstraction (추상화)**: 
    - `BaseAlgorithm` 추상 클래스를 사용하여 상태 기록(Logging), 단계 생성(Step generation) 등 모든 알고리즘이 공유하는 공통 로직을 캡슐화하고 코드 재사용성을 극대화한다.

---

## 6. Glossary
- **Canvas API**: 웹 브라우저에서 2D 그래픽을 프로그래밍 방식으로 그릴 수 있는 HTML5 기술.
- **WebSocket**: 서버와 클라이언트 간의 양방향 실시간 통신을 위한 프로토콜.
- **Interface**: 객체가 수행해야 하는 행위를 정의하는 추상 타입.

---

## 7. References
- Java Design Patterns: Strategy Pattern
- MDN Web Docs: Canvas API
- WebSocket Protocol (RFC 6455)
