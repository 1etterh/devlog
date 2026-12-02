---
title: 싱글턴은 static 영역에 저장되는 객체인가
type: archive
tags: [archive, java, singleton, static_field, jvm_memory, heap, metaspace, spring_bean]
draft: true
---

아닙니다. 싱글턴 **객체**는 다른 객체와 똑같이 heap에 있습니다. static인 것은 객체가 아니라 그 객체를 가리키는 **참조 변수**입니다.

```java
public class Config {
    private static final Config INSTANCE = new Config();  // INSTANCE 는 참조, new Config() 가 객체
    public static Config get() { return INSTANCE; }
}
```

## 무엇이 어디에 있는가 (HotSpot, Java 8 이후)

| 대상 | 위치 |
| --- | --- |
| `new Config()`로 만든 객체 | heap (오래 살아남으므로 결국 Old 영역) |
| static 필드 `INSTANCE` (참조 값) | heap — 그 클래스를 나타내는 `Class` 객체 안 |
| 클래스 정보 (메서드, 필드 목록, 바이트코드) | Metaspace (heap 밖 네이티브 메모리) |

"static 영역"이라는 말은 JVM 명세의 메서드 영역(method area)을 가리키는 설명에서 나왔습니다. 예전 HotSpot(Java 6까지)에서는 static 변수가 PermGen이라는 별도 영역에 있어서 이 설명이 맞았습니다. Java 7에서 static 변수가 heap의 `Class` 객체로 옮겨졌고, Java 8에서 PermGen이 없어지고 클래스 정보만 Metaspace로 갔습니다. 그래서 지금은 **static 변수도 heap에 있습니다.** 어느 버전에서든 static 변수가 가리키는 객체는 heap에 있었습니다.

## 그러면 싱글턴은 왜 GC 되지 않는가

특별한 영역에 있어서가 아니라, 닿는 길이 끊기지 않아서입니다.

```
클래스 로더 → Class 객체 → static 필드 INSTANCE → 싱글턴 객체
```

GC는 출발점(root)에서 따라갈 수 있는 객체를 남깁니다. 클래스가 로드돼 있는 동안 이 길이 유지되므로 객체가 살아 있습니다. 클래스 로더가 통째로 버려지면(웹 애플리케이션 재배포 등) 싱글턴도 정리될 수 있습니다.

## 싱글턴을 만드는 방식별 위치

| 방식 | 참조를 들고 있는 곳 | 객체 위치 |
| --- | --- | --- |
| static 필드 (위 예) | `Class` 객체의 static 필드 | heap |
| enum 싱글턴 | enum 클래스의 static 필드 | heap |
| static 내부 클래스(holder) | 내부 클래스의 static 필드 (처음 쓸 때 로드) | heap |
| Spring 싱글턴 빈 | 컨테이너 안의 Map (static 아님) | heap |

Spring의 싱글턴 빈은 static과 관계가 없습니다. 컨테이너가 빈 이름과 객체를 Map에 넣어 두고 같은 것을 돌려줄 뿐입니다. 그래서 컨테이너가 둘이면 같은 클래스의 "싱글턴" 빈도 둘입니다.

## JavaScript 에서는

같은 구조입니다. 모듈 최상위 변수에 담아 둔 객체가 싱글턴 역할을 하는데, 객체는 heap에 있고 모듈 스코프가 그것을 계속 가리켜서 정리되지 않습니다. static을 위한 별도 영역은 없습니다.

```js
// config.js — 모듈은 한 번만 실행되므로 이 객체는 하나다
export const config = { ... }
```

## 정리

- 싱글턴 객체는 heap에 있다
- static인 것은 참조 변수이고, 지금의 HotSpot에서는 그 변수도 heap(`Class` 객체)에 있다
- 클래스 정보만 heap 밖(Metaspace)에 있다
- 싱글턴이 살아 있는 이유는 저장 위치가 아니라 root에서 닿는 길이 끊기지 않기 때문이다
