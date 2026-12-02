---
title: JavaScript heap은 Java 메모리 구조와 비슷한가
type: archive
tags: [archive, js_heap, v8, jvm, garbage_collection, generational_gc, memory]
draft: true
---

큰 틀은 거의 같습니다. 둘 다 "객체는 heap에, 호출 정보는 스택에" 두고, heap을 **새 객체 영역과 오래된 객체 영역으로 나눠** 따로 정리하는 세대별 GC를 씁니다. 다만 무엇이 heap 안에 있고 밖에 있는지가 다릅니다. 아래는 Chrome의 엔진(V8)과 Java의 HotSpot 기준입니다.

## 닮은 점

| | V8 (JavaScript) | HotSpot (Java) |
| --- | --- | --- |
| 새 객체 영역 | New space (절반 두 개를 번갈아 씀) | Young (Eden + Survivor 2개) |
| 오래된 객체 영역 | Old space | Old |
| 큰 객체 | Large object space (따로 둠) | G1의 Humongous 영역 |
| 새 영역 정리 | Scavenge (살아남은 것만 복사) | Minor GC (살아남은 것만 복사) |
| 전체 정리 | Mark-Sweep-Compact | Major/Full GC (Mark-Sweep-Compact 계열) |
| 승격 | 새 영역 정리에서 살아남으면 Old로 | 같음 |
| 스택 | 호출 프레임과 지역 변수 | 같음 |

"대부분의 객체는 금방 죽는다"는 같은 가정 위에 서 있어서 구조가 비슷합니다. 새 영역은 작게 두고 자주, 빠르게 정리하고, 오래된 영역은 가끔 정리합니다.

## 다른 점

| | V8 (JavaScript) | HotSpot (Java) |
| --- | --- | --- |
| 클래스 정보 | 객체 모양 정보(hidden class)가 heap 안에 있음 | Metaspace (heap 밖 네이티브 메모리) |
| 컴파일된 코드 | Code space (heap의 일부) | Code Cache (heap 밖) |
| 숫자 | 작은 정수만 값 그대로, 그 밖의 숫자는 heap 객체가 될 수 있음 | 기본형은 필드나 스택에 값 그대로 |
| heap의 단위 | 탭 · 워커마다 heap이 따로 (스레드 하나가 heap 하나를 씀) | 프로세스에 heap 하나를 모든 스레드가 공유 |
| 크기 설정 | 기본 상한이 정해져 있고 보통 건드리지 않음 | `-Xms` · `-Xmx`로 직접 정함 |
| GC 선택 | 엔진에 내장된 한 가지 | G1 · ZGC · Parallel 등에서 고름 |
| 멈춤 방식 | 실행 스레드가 하나라 멈춤이 곧 화면 멈춤 → 잘게 나누고 다른 스레드에서 병행 | 여러 스레드를 한꺼번에 멈춤, 수집기에 따라 병행 |

## heap 밖 메모리

앞서 "DOM은 JS heap에 안 잡힌다"고 한 것은 Java의 heap 밖 메모리와 같은 자리입니다.

| 브라우저 | Java에서 비슷한 것 |
| --- | --- |
| DOM 요소 · 스타일 · 레이아웃 (렌더링 엔진이 관리) | JNI로 잡은 네이티브 메모리 |
| `ArrayBuffer`의 실제 바이트 | `DirectByteBuffer` |
| 캔버스 픽셀 버퍼, 이미지 디코딩 결과 | 네이티브 라이브러리가 잡은 메모리 |

Java에서 "heap은 여유 있는데 프로세스 메모리는 큰" 상황이 생기는 것과, JS heap은 96MB인데 탭 메모리는 345MB였던 것이 같은 종류의 현상입니다.

## 정리

- 세대별 heap + 복사 방식의 새 영역 정리 + 표시 후 정리하는 전체 정리라는 뼈대는 같다
- Java는 클래스 정보와 컴파일된 코드를 heap 밖에 두고, V8은 heap 안에 둔다
- V8은 탭 · 워커마다 heap이 따로이고 실행 스레드가 하나라, GC 멈춤을 줄이는 데 더 공을 들인다
- 두 쪽 모두 heap 값만으로는 프로세스 전체 메모리를 알 수 없다

V8의 영역 구성(공간 이름과 개수)은 버전에 따라 바뀌어 왔습니다. 위 표는 큰 구분만 적은 것입니다.
