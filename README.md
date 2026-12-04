<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Modak&size=40&pause=3000&color=F7F4AF&center=true&width=500&height=80&lines=Hello%2C+I'm+MoonSun+!!" />
</p>

<div align="center">

**기능 구현에서 시작해, 게임의 구조와 협업을 고민하는 게임 프로그래머 문선민입니다.**

자체 엔진과 상용 엔진 프로젝트를 경험하며 다양한 게임 시스템을 구현해 왔습니다.<br>
최근에는 확장 가능한 구조와 팀의 개발 효율을 높이는 환경에 관심을 가지고 있습니다.

<br>

<a href="https://app.notion.com/p/39c0793d9c9c80528fa8f32fa1293cc6?source=copy_link"><img src="https://img.shields.io/badge/Portfolio-000000?style=flat-square&logo=notion&logoColor=white"></a>
<a href="https://www.youtube.com/channel/UCep8VHRp4iU4-VxC-OksyIw"><img src="https://img.shields.io/badge/YouTube-FF0000?style=flat-square&logo=youtube&logoColor=white"></a>
<a href="https://tjsalsdl0602.tistory.com"><img src="https://img.shields.io/badge/Tistory-000000?style=flat-square&logo=tistory&logoColor=white"></a>

</div>

<br>

<h2>🛠 Tech Stack</h2>

<h4>Languages</h4>
<p>
<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"> <img src="https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white"> <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white">
</p>

<h4>Game Engines & Graphics</h4>
<p>
<img src="https://img.shields.io/badge/Unreal%20Engine%205-0E1128?style=flat-square&logo=unrealengine&logoColor=white"> <img src="https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white"> <img src="https://img.shields.io/badge/Custom%20Engine-555555?style=flat-square"> <img src="https://img.shields.io/badge/DirectX%2011-0078D4?style=flat-square&logo=windows&logoColor=white">
</p>

<h4>Libraries & Frameworks</h4>
<p>
<img src="https://img.shields.io/badge/PhysX%205-76B900?style=flat-square&logo=nvidia&logoColor=white"> <img src="https://img.shields.io/badge/Assimp-47848F?style=flat-square"> <img src="https://img.shields.io/badge/Dear%20ImGui-1E1E1E?style=flat-square">
</p>

<h4>Development & Debugging</h4>
<p>
<img src="https://img.shields.io/badge/Visual%20Studio-5C2D91?style=flat-square&logo=visualstudio&logoColor=white"> <img src="https://img.shields.io/badge/RenderDoc-2C2C2C?style=flat-square"> <img src="https://img.shields.io/badge/PhysX%20Visual%20Debugger-76B900?style=flat-square&logo=nvidia&logoColor=white"> <img src="https://img.shields.io/badge/Unreal%20Insights-0E1128?style=flat-square&logo=unrealengine&logoColor=white">
</p>

<h4>AI-Assisted Development</h4>
<p>
<img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white"> <img src="https://img.shields.io/badge/Codex-412991?style=flat-square&logo=openai&logoColor=white">
</p>

<h4>Version Control & Collaboration</h4>
<p>
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"> <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"> <img src="https://img.shields.io/badge/SVN-809CC9?style=flat-square&logo=subversion&logoColor=white"> <img src="https://img.shields.io/badge/Notion-000000?style=flat-square&logo=notion&logoColor=white"> <img src="https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white">
</p>

<br>

<h2>🚀 Main Projects</h2>

<h3>⚔️ RE Volition | Unreal Engine 5</h3>

<b>3D Time-Leap Soulslike Action</b> · 2026.04 – · 기획 2 / 개발 2 / 아트 2

<p>
<img src="https://img.shields.io/badge/Frame--based%20Combat-555555?style=flat-square"> <img src="https://img.shields.io/badge/Slate%20Editor%20Tool-555555?style=flat-square"> <img src="https://img.shields.io/badge/Data%20Pipeline-555555?style=flat-square"> <img src="https://img.shields.io/badge/Snapshot%20Time--Leap%20Save-555555?style=flat-square"> <img src="https://img.shields.io/badge/Level%20Streaming-555555?style=flat-square"> <img src="https://img.shields.io/badge/Enemy%20AI-555555?style=flat-square">
</p>

<img src="./images/re_volition_frame_editor.gif" width="100%">

- **프레임 기반 전투 판정** : 노티파이 방식에서 몽타주 섹션·프레임 구간 데이터로 판정을 분리하고, 공격·패링 우선순위 처리
- **Slate 기반 Frame Data Editor** : 애니메이션을 재생하며 판정 범위를 Gizmo로 직접 편집하는 전용 에디터 (AI 협업, 2일 완성)
- **Google Sheets → CSV → DataTable 파이프라인** : 시트 26개를 명령 한 번으로 동기화하고, 바뀐 테이블만 Reimport
- **스냅샷 기반 타임리프 & 세이브** : Meta / Core / Snapshot 3계층 세이브와 스냅샷 스택 기반 되감기
- **지역 스트리밍** : Persistent 월드 기반 지역 로드와 OpenLevel 없는 타임리프 복귀
- **Enemy AI** : AI Perception · Behavior Tree 기반 순찰·추적·수색·전투, 강인도·그로기·패링 연동

<a href="https://github.com/Definition-0-Studio/TearVolition"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"></a> <a href="https://youtu.be/eMXzF7C-BR8"><img src="https://img.shields.io/badge/YouTube-FF0000?style=flat-square&logo=youtube&logoColor=white"></a>

<br><br>

<h3>🍚 제사상 | Custom Engine (C++ / DirectX 11)</h3>

<b>3D Horror Stealth Adventure</b> · 2026.01 – 2026.02 (4주) · 기획 2 / 개발 4 / 아트 2

<p>
<img src="https://img.shields.io/badge/PhysX%20Physics-555555?style=flat-square"> <img src="https://img.shields.io/badge/Grid%2FA*%20Pathfinding-555555?style=flat-square"> <img src="https://img.shields.io/badge/Agent%2FVision%20AI-555555?style=flat-square"> <img src="https://img.shields.io/badge/Skeletal%20Animation-555555?style=flat-square">
</p>

<img src="./images/jesasang_debug.png" width="100%">

- **PhysX 5 통합** : 엔진(cm) ↔ PhysX(m) 변환을 한 계층에서만 처리해, 팀원이 Component만 붙여 물리를 사용하도록 설계
- **60Hz 고정 스텝** : Accumulator 기반 Fixed Step, 프레임 누적 최대 0.1초 제한으로 Spiral of Death 방지
- **Collider 기반 Grid · A\*** : 물리 충돌체에서 이동 불가 Cell 자동 생성, 4방향 A* 경로를 CCT 이동으로 연결
- **Vision · 귀신 몬스터 FSM** : 거리 → FOV → Raycast 시야 판정, 순찰 → 감지 → 추적 → 수색 → 복귀
- **스켈레탈 애니메이션** : Assimp 기반 FBX 로드, 캐릭터별 Animator와 TRS 블렌딩

<a href="https://github.com/MoonSun-v/JesaSang"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"></a> <a href="https://www.youtube.com/watch?v=hZEPvJ4rWcA"><img src="https://img.shields.io/badge/YouTube-FF0000?style=flat-square&logo=youtube&logoColor=white"></a>

<br><br>

<h2>🎮 Other Projects</h2>

| Project | Description | Engine | Links |
|:--|:--|:--:|:--:|
| 🎡 **Midnight Carnival** | 기업 뉴작(NEWJAK) 협업 4면 XR 실감 미디어 콘텐츠<br>센서 입력 기반 다면 XR 게임 시스템 구현 · **SIGGRAPH Asia 2024 전시** | Unity 3D | [GitHub](https://github.com/wooj22/MidnightCarnival) · [YouTube](https://youtu.be/dZFhkruPCQc) |
| 👻 **Eclipse** | 2D 자체 엔진 액션 플랫포머<br>플레이어 전투 액션 및 애니메이션 확장 기능 구현 | Custom Engine | [GitHub](https://github.com/wooj22/Eclipse) · [YouTube](https://youtu.be/dFa4xu31QbA) |
| 🕑 **What Happened Happens** | 과거 행동을 복제해 푸는 2D 퍼즐 플랫포머<br>행동 기록·재생 기반 패러독스 시스템 구현 | Unity 2D | [GitHub](https://github.com/What-Happened-Happens/GameInjae-1Q-Mini-Project) · [YouTube](https://youtu.be/9qdqB6nUaSA) |
| 🎨 **모아모아 그림도장** | 발달장애 아동을 위한 터치 기반 미술치료 기능성 게임<br>드로잉·스크래치 게임과 검사 기록 데이터 시스템 구현 | Unity 2D<br>(Android) | [GitHub](https://github.com/MoonSun-v/DrawDraw) · [YouTube](https://youtu.be/18rbEXWTzVA) |
| 🏋️ **홈트 몬스터 헌터** | AI 모션 인식 기반 홈트레이닝 RPG<br>운동 기록과 몬스터 수집·성장 시스템 구현 | Unity 2D | [GitHub](https://github.com/Heojihyang/HT-MonsterHunter) · [YouTube](https://youtu.be/UMVamGF9ch4) |

<details>
<summary><b>📚 Study Projects</b></summary>
<br>

| Project | Description | Links |
|:--|:--|:--:|
| **D2D Engine** | 게임 엔진 구조 학습을 위한 Direct2D 기반 2D 자체 엔진 | [GitHub](https://github.com/MoonSun-v/D2DEngine) · [YouTube](https://youtu.be/axdFFKUTKoA) |
| **D3D Programming** | DirectX 11 기반 렌더링 학습 프로젝트 | [GitHub](https://github.com/MoonSun-v/D3DProgramming) · [YouTube](https://youtu.be/xtnE_WCVTy0) |
| **Naruto vs Sasuke** | C++ · Win32 GDI 기반 2인용 대전 액션 게임 | [GitHub](https://github.com/MoonSun-v/Naruto_Fight_Game) · [YouTube](https://youtu.be/AYwUJ745av8) |
| **EscapeSeabed** | Unity 2D 플랫포머 게임 | [GitHub](https://github.com/MoonSun-v/EscapeSeabed) · [YouTube](https://youtu.be/3ppGH5UdQGQ) |
| **CountDown Tetris** | 테트리스 게임 | [GitHub](https://github.com/MoonSun-v/Programming_Q1/tree/main/CountDownTetris) · [YouTube](https://youtu.be/0RWdbtRxVFY) |

</details>

<br>

<h2>🏆 Exhibitions & Publications</h2>

<h4>Exhibitions</h4>

- **2024.12** · SIGGRAPH Asia 2024 (Tokyo) 전시 — *Midnight Carnival*
- **2024** · 현대백화점 중동점 'FUTURE GROUND' 전시 — *Midnight Carnival*
- **2024.08** · KGDCon 2024 쇼케이스 전시 — *홈트 몬스터 헌터*

<h4>Publications</h4>

- **2025.03** · 한국정보통신학회논문지 (JKIICE) — *발달장애아의 시지각 능력 향상 및 소근육 발달을 위한 미술치료 게임 시스템*
- **2025.02** · 멀티미디어학회 논문지 (제1저자) — *XR 기술을 활용한 4면 테마파크 실감 미디어 콘텐츠 개발 연구*
- **2024.11** · 국제문화기술진흥원 (JCCT) — *미디어 파이프 기술을 이용한 홈트레이닝용 피트니스 게임*

<h4>Activities</h4>

- **2024.09 – 2025.01** · 문화체육관광부 / 한국콘텐츠진흥원 '2024 콘텐츠원캠퍼스' — 뉴작(NEWJAK) 기업 협업 XR 콘텐츠 프로그래머
- 모아모아 그림도장 저작권 등록 · 새중앙상담센터 게이미피케이션 프로그램으로 활용

<br>

<h2>🎓 Education & Certifications</h2>

- **2025.03 – 2027.02** · 게임인재원 (수료 예정)
- **2020.03 – 2026.08** · 서울여자대학교 디지털미디어학과 · 소프트웨어융합학과 공학사

<p>
<img src="https://img.shields.io/badge/정보처리기사-2023-555555?style=flat-square"> <img src="https://img.shields.io/badge/SQLD-2022-555555?style=flat-square"> <img src="https://img.shields.io/badge/인터넷윤리지도사-2021-555555?style=flat-square">
</p>
