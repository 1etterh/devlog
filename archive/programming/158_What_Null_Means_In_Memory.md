---
title: null은 주소는 있는데 값이 없는 것인가, 주소가 없는 것인가
type: archive
tags: [archive, null, reference, pointer, memory]
draft: true
---

## 둘 다 아니다

null은 **"변수는 메모리에 있고, 그 변수에 '아무 객체도 가리키지 않음'이라는 값이 들어 있는 상태"**다.

- "주소는 있는데 값 할당이 안 된 것" ❌ — 변수에는 값이 **할당돼 있다**. 그 값이 null일 뿐이다
- "주소가 없는 것" ❌ — 변수 자신의 메모리(스택 칸·필드 칸)는 **있다**. 없는 건 **가리킬 대상(객체)**이다

```mermaid
flowchart LR
    subgraph 스택["변수 칸 (메모리 있음)"]
        a["a = 0x7f3c (참조)"]
        b["b = null"]
    end
    subgraph 힙["힙"]
        obj["객체 { ... }"]
    end
    a --> obj
    b -.->|가리키는 곳 없음| X(( ))
```

`String b = null;` 이면

1. `b`라는 변수 칸은 스택에 생긴다 (주소 있음)
2. 그 칸에 들어간 값이 "대상 없음"을 뜻하는 특수 값이다 (보통 내부적으로 0)
3. `b.length()`처럼 대상을 따라가려 하면 갈 곳이 없어 `NullPointerException`

## 헷갈리는 세 상태 구분

| 상태 | 변수 칸 | 칸에 든 값 | 예 (Java) |
|---|---|---|---|
| 선언 안 됨 | 없음 | — | 컴파일 에러 (`cannot find symbol`) |
| 선언만, 초기화 안 됨 | 있음 | 정해지지 않음 | 지역 변수 → 읽으면 컴파일 에러 (`might not have been initialized`) |
| `null` 대입 | 있음 | "대상 없음" 값 | `String s = null;` |
| 객체 참조 대입 | 있음 | 객체 위치 | `String s = "hi";` |

참고로 Java **필드**(멤버 변수)는 초기화 안 해도 자동으로 `null`이 들어간다. 지역 변수만 "값 없음" 상태를 컴파일러가 막는다.

## 언어별로 보면

| 언어 | null의 정체 | 접근 시 |
|---|---|---|
| C / C++ | `NULL`·`nullptr` = 보통 주소 0. 0번지는 OS가 매핑하지 않아 "유효한 객체가 절대 없는 주소"로 약속 | 세그폴트 (정의되지 않은 동작) |
| Java / C# | 참조 변수에 들어가는 "대상 없음" 값. 실제 비트는 JVM 구현 몫(보통 0) | `NullPointerException` |
| JavaScript | `null` = 의도적으로 "비어 있음"을 넣은 값. 별도로 `undefined` = 값을 안 넣음 | `TypeError: Cannot read properties of null` |
| Kotlin / TS(strict) | 타입에 `?`/`\| null`이 있어야 null 대입 가능 | 컴파일 단계에서 막음 |

JS는 질문의 두 경우를 아예 둘로 나눠 놓은 셈이다:
- `undefined` ≈ "칸은 있는데 값을 안 넣음"
- `null` ≈ "칸에 '없음'이라는 값을 일부러 넣음"

## 정리

null은 **주소가 없는 게 아니라 "갈 곳이 없다"는 값**이다. C에서는 그 값이 실제로 "0번지"라는 주소 숫자이고, Java·JS에서는 언어가 그 숫자를 숨기고 "대상 없음"이라는 개념으로만 보여 준다.
