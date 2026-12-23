# 박은일 (Eunil Park)
### 게임 클라이언트 프로그래머 (C++ 13년)
게임플레이, 자체엔진 라이브, 엔진 통합 및 SDK, 콘솔

![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white)
![Unreal](https://img.shields.io/badge/Unreal_Engine-0E1128?logo=unrealengine&logoColor=white)
![Unity](https://img.shields.io/badge/Unity-000000?logo=unity&logoColor=white)
![Cocos2d-x](https://img.shields.io/badge/Cocos2d--x-55C2E1?logoColor=white)
![Platforms](https://img.shields.io/badge/Windows,_macOS,_Linux,_Console,_iOS,_Android-444444)

포트폴리오 사이트: [souleid.github.io](https://souleid.github.io)

## Summary
13년째 게임 클라이언트를 만들고 있습니다.
게임로프트에서 사내엔진(C++) 3D 슈팅의 멀티플레이 모드와 레이드 보스, 적 AI를 구현했고,
제페토에서 자체엔진(i3Engine) 기반 3D 온라인 FPS 포인트블랭크의 12개국 라이브를 맡았습니다.
엔씨소프트에서는 5년 동안 전사 라이브 타이틀이 쓰는 C++ 업데이트 SDK를 맡았고, Unreal/Unity 플러그인과 샘플을 개발했습니다. 콘솔(PlayStation, Nintendo)은 SDK 적용과 출시 전 단계 빌드까지 진행했습니다.
지금은 팀스파르타에서 언리얼 튜터로 일하며, UE5 C++로 다시 게임플레이를 만들고 있습니다.
**어떻게 협업할 것인가를 치열하게 고민하는 개발자**입니다.

## Core Focus
- Gameplay Programming in C++ (boss attacks, multiplayer modes, enemy AI, in-game UI)
- Unreal Engine 5 C++ (Plugin/Module, Component/Subsystem, AnimNotifyState, Replication)
- Live Service on Proprietary Engines (i3Engine 3D FPS, 12 countries)
- Engine Integration & Platforms (Unreal/Unity plugins, PlayStation, Nintendo, Windows, macOS, Linux, iOS, Android)
- Memory & Crash Debugging (Unreal binnedmalloc, engine and SDK boundary design)

## Projects (Personal)

### [TelegraphKit](https://github.com/souleid/TelegraphKitDemo) - UE5 C++ 보스/적 공격 예고 플러그인
- 공격 범위를 바닥에 미리 보여 주고, 표시가 끝나는 순간 범위 안의 대상을 판정
- 바닥 데칼과 피격 판정이 같은 도형 데이터(FTelegraphShape)를 읽어서 보인 범위와 맞는 범위가 어긋나지 않음
- 몽타주 AnimNotifyState로 경고 구간 설정, Tick 없이 머티리얼이 채움 진행도 계산, 데칼 풀과 동시 표시 상한

### [PartKit](https://github.com/souleid/PartKit) - UE5 C++ 부위 판정, 피격 반동, 부위 파괴 플러그인 (개발 중)
- 데미지, 반동, 파괴가 모두 부위 맵 에셋 하나를 읽어서 맞은 부위와 떨어지는 부위가 어긋나지 않음
- 직접 만든 애님 노드로 피격 반동 처리, 화면에 그려진 포즈에서 부위를 잘라 강체 조각으로 분리
- 서버 권위 구조로 설계 (데미지는 서버, 파괴 상태는 복제)

### BossFightDemo - 두 플러그인을 합친 UE 5.8 보스전 데모
- AI 에이전트와 함께 구현하고, 구조 결정과 검증은 직접 진행
- Unreal Insights로 첫 공격 예고 때 게임 스레드가 멈추는 원인을 찾아 로딩을 게임 시작 때로 옮김 (전투 중 비용 29.49ms에서 0.47ms로 감소)
- 자동화 테스트 23건 명령줄 실행, 모두 통과

### [UnityToastSample](https://github.com/souleid/UnityToastSample) - JNI 기반 네이티브 샘플
- Unity와 Android JNI 통신 테스트용 샘플
- iOS Toast 구현 예정, 모바일 WebView 기능도 추가 테스트 (GamePackageManager by NHN)

### [ObjetLibrary](https://souleid.github.io/Unity/ObjetLibrary) - 3D 도서관 + 미니게임 (Unity 6.2)
- Unity AI 활용한 아파트 미니 도서관 자료 검색용 3D 메타버스
- 할로윈 맞이 유령 피하기 미니게임 요소 추가
- 스프링 카메라, 버추얼 패드 등 구현 / 실제 도서 리스트 입출력 시스템 추가 예정 (Backend 필요)

### [Grand Prix of Tennis Professionals](https://souleid.github.io/Unity/GTP) - 2D 반응형 인지 게임 (Unity 6.2)
- 상대의 샷 조합을 예측해 받아치는 반응형 인지 게임
- UI 연출은 DOTween 등을 사용하지 않고 직접 구현
- 타겟 플랫폼: WebGL, PC, Android, iOS

## Contact
- Email: souleid@gmail.com
- LinkedIn: [linkedin.com/in/eunil-park-kor](https://www.linkedin.com/in/eunil-park-kor)
- GitHub: [github.com/souleid](https://github.com/souleid)
