# Tools & Calendar 1.2.68

Windows x64 무료 배포본입니다. Calendar.exe를 직접 실행하거나 ZIP을 내려받아 압축을 푼 뒤 실행합니다. Windows용 .NET 10 Desktop Runtime(x64)이 필요합니다. 필요한 경우 앱 실행 시 표시되는 Microsoft 공식 런타임 설치 안내를 따르세요.

## 기능

- 날짜별 전체 완료, 완료 상태 실행 취소(Ctrl+Z) 및 다시 실행
- 표시 공간에 맞춘 일정 배치, 오늘 표시, 슬라이더 디자인 개선
- 설정만 기본값으로 복원
- 프로그램 시작 및 설정에서 업데이트 확인, 새 버전이 있을 때 Update와 내역 버튼 표시

- 날짜별 +숫자로 펼친 일정을 접고 다시 열어도 완료 상태가 유지됩니다.
- 입력 즉시 검색하며, 입력칸 밖을 클릭하면 편집이 종료됩니다.
- 미완료 일정은 기본 90일 범위로 표시합니다. PC 알림은 여러 개를 쌓아 표시하며 색상·투명도·소리를 설정할 수 있습니다.
- 새로 설치하면 Windows 로그인 시 자동 실행이 기본으로 켜집니다. 설정에서 끌 수 있습니다.

- 오늘 표시, 검정 기본 테마 및 사용자 지정 테마 색상, 상단 아이콘 버튼
- 사이드 패널의 캘린더 목록·미완료 일정·전체 일정 검색·다음 PC 알림, 좌우 배치·너비·높이·순서·표시 설정
- 사이드 패널 높이가 캘린더 창 높이를 따르며, 영역 사이의 손잡이와 각 목록 내부 스크롤로 크기를 조절합니다.
- 최초 연동일 이전에 종료된 네이버 일정은 PC에서 완료 표시됩니다. 오늘과 이후 일정은 직접 완료 처리하며 이전 일정의 완료도 직접 변경할 수 있습니다.
- 일정 색상 배경, 제목 왼쪽 완료 체크박스, 완료 일정 흐림 표시, 종일 일정 입력 간소화
- 자체 캘린더, 네이버 캘린더 조회·등록, 일정별 PC 알림, 메모와 완료 표시
- 자연어 일정 입력(PC 내부 해석, 입력 원문 기록 저장 없음), 하단 영역 표시 설정
- 오프라인 공휴일 및 선택형 수동 공휴일 업데이트
- PDF, 이미지 및 화면 녹화 도구 내장

## 정보 처리

- 데이터 폴더: Windows 문서의 Calendar Chat Data. 기존 1.1.40 버전의 Calendar Data와 분리됩니다.
- 연동 후 시작하거나 전체 새로고침을 할 때, 그리고 주기적으로 전체 일정을 조회합니다. 조회 시 사용자 PC에서 네이버 CalDAV 서버에 직접 연결합니다. 전체 검색은 검색어를 서버로 보내지 않고 네이버의 접근 가능한 캘린더 일정 자료를 읽어 PC 메모리에서 검색합니다. 전체 검색 결과의 임시 캐시와 검색어는 실행 중 메모리에서 관리하며, 검색 이력을 파일에 저장하지 않습니다. 반복 일정은 저장된 일정, 다음 발생 회차 및 이미 조회한 회차를 표시합니다. 새 일정은 PC에서 네이버 공식 추가 API로 직접 등록합니다.
- PC 완료 표시, PC 알림 설정, 사이드 패널 위치·크기·표시 순서와 캘린더 색상 설정은 문서의 Calendar Chat Data에 보관합니다. 자동 완료 기준일과 수동 완료·해제 상태도 PC에만 저장됩니다. 네이버에서 조회한 일정의 완료 상태, 기준일과 PC 메모는 연동 해제 시 정리됩니다.
- 로그인 인증 코드 교환과 토큰 갱신은 ddenggu.de의 인증 Worker가 중계합니다. Worker는 일정·메모·채팅 데이터 및 인증 토큰을 영구 저장하지 않습니다.
- 토큰, 네이버 ID와 앱 비밀번호는 Windows DPAPI(CurrentUser)로 암호화합니다. 일정·메모·설정 및 SQLite 백업 자체에는 별도 암호화를 적용하지 않습니다. 문서 폴더의 외부 동기화 설정에 따라 파일이 복사될 수 있습니다.
- 자연어 입력은 PC에서만 해석하며 외부 AI를 호출하지 않습니다. 일정으로 등록한 항목은 선택한 캘린더에 저장됩니다.
- 공휴일 업데이트 버튼을 누르면 holidays.hyunbin.page 또는 holidays.dist.be에서 공개 자료만 받아 PC에 저장합니다. 개인 일정이나 인증 정보는 전송하지 않습니다.
- 업무도구는 내장 실행 파일의 SHA-256을 확인한 뒤 PC에서 실행합니다. PDF, 이미지, 녹화 파일은 지정한 로컬 경로에 저장합니다.
- 프로그램 시작 시 1회와 설정에서 요청 시 ddenggu.de의 정적 업데이트 목록을 읽습니다. 서명(RSA-3072 PSS)과 SHA-256을 검사하여 사용자가 선택한 위치에 새 파일을 저장하며, 파일 교체는 사용자가 직접 수행합니다. 일정·메모·계정 데이터는 전송하지 않습니다. 서버에는 접속 IP와 요청 경로가 전달됩니다. 네이버 연결 해제 및 데이터 초기화가 제공됩니다. 웹 접속 시 IP 등 통신 정보는 서비스 제공처에서 처리할 수 있습니다.

## 검증 및 빌드

[버전별 다운로드와 SHA-256](https://ddenggu.de/calendar/download) · [이 버전의 설명](https://ddenggu.de/calendar/versions/1.2.68/) · [SHA-256 목록](SHA256SUMS.txt)

프로젝트는 .NET 10 SDK가 필요합니다. 소스 ZIP에 앱과 업무도구 소스, 내장 리소스, 라이선스 고지 및 인증 중계 Worker의 요청 처리 코드와 테스트를 포함합니다.

    dotnet publish desktop/ToolsAndCalendar/ToolsAndCalendar.csproj -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true -p:DebugType=None -p:DebugSymbols=false -o app
    dotnet publish desktop/WorkTools/WorkTools.csproj -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true -p:DebugType=None -p:DebugSymbols=false -o tools
    node --test worker/test/privacy.test.js

배포용 개인키, OAuth Client Secret, 사용자 데이터, 빌드 중간 파일은 포함하지 않습니다. Worker의 서비스 운영 설정 및 공개 안내 HTML은 별도 배포 자산이며, 실제 인증 코드 교환은 worker/src/token.js에서 확인할 수 있습니다. 제3자 구성 요소의 조건은 THIRD-PARTY-NOTICES.txt를 참고하세요.
