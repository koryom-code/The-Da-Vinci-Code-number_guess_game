# 다빈치 코드 · 숫자 추리 게임 (교실용)

태블릿·PC 브라우저에서 바로 실행되는 단일 HTML 앱.  
**혼자 연습**(컴퓨터 대전)은 아무 설정 없이 바로 동작하고, **온라인 대전**(방 코드로 2~4명 실시간)은 아래 Firebase 설정을 한 번만 해 주면 됨.

## 1. 기능
- 시작 화면: 닉네임 / 모드(혼자 연습·온라인 대전) / 방식(개인전·팀전 2대2) / 인원(2·3·4명) / 컴퓨터(쉬움·보통) / 시간(15초·25초) / 규칙 보기
- 규칙 그대로 구현: 26장 타일, 시작 시 색 고르기(2~3명 4장·4명 3장), 자동 정렬(같은 수는 검정 왼쪽), 조커 자리 선택, 맞히면 한 번 더/멈추기, 틀리면 뽑은 타일 공개, 더미 소진 시 자기 타일 공개, 팀전(팀원 숫자 공유), 방금 한 추측 하나만 표시, 나온 숫자 보기, 시간 초과 = 틀림 처리
- 온라인 대전: 방 만들기 → 4자리 코드 → 친구가 코드로 입장 → 방장이 방식·시간 정하고 시작

## 2. GitHub Pages 올리기
1. 저장소에 `index.html` 업로드(덮어쓰기)
2. Settings → Pages → Branch `main` / root → Save
3. `https://아이디.github.io/저장소이름/` 으로 접속

## 3. 온라인 대전용 Firebase 설정 (약 10분, 무료)
1. https://console.firebase.google.com 접속 → **프로젝트 추가** (이름 자유, Google 애널리틱스는 꺼도 됨)
2. 왼쪽 메뉴 **빌드 → Realtime Database → 데이터베이스 만들기**
   - 위치: `asia-southeast1 (싱가포르)` 권장
   - 보안 규칙: **테스트 모드로 시작**
3. Realtime Database 화면의 **규칙** 탭에서 아래 내용으로 바꾸고 **게시**  
   (테스트 모드는 30일 뒤 자동으로 막히므로 수업용 규칙으로 교체)
   ```json
   {
     "rules": {
       "rooms": {
         ".read": true,
         ".write": true
       }
     }
   }
   ```
4. 왼쪽 위 **톱니(프로젝트 설정) → 일반 → 내 앱 → 웹 앱 추가(</>)** → 앱 이름 입력 → 등록  
   화면에 나오는 `firebaseConfig` 값 중 `apiKey`, `authDomain`, `projectId` 를 복사
5. `databaseURL` 은 Realtime Database 화면 상단에 표시되는 주소  
   (예: `https://프로젝트ID-default-rtdb.asia-southeast1.firebasedatabase.app`)
6. `index.html` 을 메모장 등으로 열어 맨 위의 `FIREBASE_CONFIG` 네 값을 붙여넣고 저장
   ```js
   const FIREBASE_CONFIG = {
     apiKey: "AIza....",
     authDomain: "xxxx.firebaseapp.com",
     databaseURL: "https://xxxx-default-rtdb.asia-southeast1.firebasedatabase.app",
     projectId: "xxxx"
   };
   ```
7. GitHub 저장소에 `index.html` 다시 업로드 → 1~2분 뒤 반영

## 4. 수업 운영 팁
- 모둠장이 **방 만들기** → 코드를 모둠원에게 알려 줌 → 모두 입장하면 방장이 **시작**
- 팀전은 정확히 4명이 들어와야 시작됨(입장 순서대로 A팀·B팀이 번갈아 배정되어 팀원이 맞은편에 앉는 구조)
- 중간에 누군가 응답이 없으면 시간 초과로 자동 진행되므로 수업이 멈추지 않음
- 혼자 연습은 인터넷 없이도 동작하므로 규칙 익히기에 활용

## 5. 주의 사항
- 위 규칙은 `rooms` 아래를 누구나 읽고 쓸 수 있게 하는 **수업 전용 설정**임. 닉네임 외 개인정보를 입력하지 않도록 지도할 것
- 끝난 방 데이터는 자동 삭제되지 않음(용량은 매우 작음). 가끔 Firebase 콘솔에서 `rooms` 노드를 삭제하면 깨끗해짐
- 온라인 대전은 `gstatic.com`(Firebase SDK)과 `firebasedatabase.app` 접속이 가능해야 함. 학교 망에서 막혀 있으면 전산 담당자에게 허용 요청
- 게임 상태가 모든 참가자 기기에 공유되는 구조이므로, 개발자 도구를 열면 남의 타일을 볼 수는 있음(수업용 간이 구현)
