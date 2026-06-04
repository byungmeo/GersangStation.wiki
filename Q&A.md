# 👀 Q&A 한 눈에 보기
## 앱 실행
### [Q. 바탕화면에 바로가기는 못만드나요?](https://github.com/byungmeo/GersangStation/wiki/%EA%B1%B0%EC%83%81-%EC%8A%A4%ED%85%8C%EC%9D%B4%EC%85%98-2.0-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%84%A4%EB%AA%85%EC%84%9C#%EB%B0%94%EB%A1%9C%EA%B0%80%EA%B8%B0-%EC%83%9D%EC%84%B1-%EB%B0%8F-%EA%B4%80%EB%A6%AC%EC%9E%90-%EA%B6%8C%ED%95%9C-%EC%8B%A4%ED%96%89)
## 계정
### [Q. 계정 불러오기에 계속 실패합니다(자격 증명 저장소 오류)](#자격-증명-저장소-오류)
## 다클라 생성
### [Q. 다클라 생성이 안됩니다](#관리자-권한으로-실행)

***

# 😢 해결 방법을 찾을 수 없으신가요?
## 문의용 디스코드 채널
[![](https://dcbadge.limes.pink/api/server/kjgB2eKb)](https://discord.gg/kjgB2eKb)<br>
## 카카오톡 오픈톡방
[![https://www.naver.com/](https://img.shields.io/badge/kakaotalk-ffcd00.svg?style=for-the-badge&logo=kakaotalk&logoColor=000000)](https://open.kakao.com/o/sXJQ1qPd)

***

# 📚 Q&A
## 관리자 권한으로 실행
### 앱 실행 방식 및 윈도우 계정 권한에 따른 기능표
<img width="892" height="289" alt="제목 없음" src="https://github.com/user-attachments/assets/e1ab2594-c4f9-49f0-a5b7-9c0789bde35a" />

### 방법 1. 앱 바로가기 생성 및 우클릭 - 관리자 권한 실행
<img width="399" height="206" alt="image" src="https://github.com/user-attachments/assets/01173a71-1db9-4bf4-881a-27654ead2a8b" /><br>
```Windows + R``` 키를 눌러 실행 창을 여신 후 ```shell:AppsFolder```를 입력하여 확인을 누르세요.<br><br>
<img width="765" height="397" alt="image" src="https://github.com/user-attachments/assets/78cb2fe5-97ee-4e09-a710-3fb22bf6d321" /><br>
앱을 검색하셔서 찾으신 후 ```우클릭 - 바로 가기 만들기```<br><br>
<img width="352" height="133" alt="image" src="https://github.com/user-attachments/assets/ad4e6503-0234-4f7d-814f-716b9ec5d6bb" /><br>
경고 창이 뜨면 '예'를 눌러주세요.<br><br>
<img width="287" height="201" alt="image" src="https://github.com/user-attachments/assets/66c58c4b-c8ab-415e-a5d5-3a6af38b8158" /><br>
바탕화면에 생성된 바로가기를 우클릭 하여 관리자 권한으로 실행하시면 됩니다.

### 방법 2. 앱 검색 또는 시작 메뉴 - 관리자 권한 실행
<img width="381" height="401" alt="image" src="https://github.com/user-attachments/assets/eacdfa4e-e6f9-4105-9631-169b4f5725af" /><br>
<img width="773" height="537" alt="image" src="https://github.com/user-attachments/assets/c55e2380-9c10-41d9-a0c0-891c1c7fd274" /><br>
<img width="515" height="541" alt="image" src="https://github.com/user-attachments/assets/87000f0d-a2fd-4f7f-a819-c9e0c469f789" /><br>

### 방법 3. 윈도우 계정 관리자 승격 (일부 기능 사용 제한)
<img width="356" height="235" alt="image" src="https://github.com/user-attachments/assets/262a19a5-23a1-4f34-9ee3-cb3ea954a065" /><br>
윈도우 검색창에 ```netplwiz```를 검색한 후 열어주세요.<br><br>
<img width="465" height="518" alt="image" src="https://github.com/user-attachments/assets/ccec935d-cc3a-43ed-b744-a435de5c0a1c" /><br>
자신이 접속 중인 윈도우 계정에 해당하는 그룹 선택 후 속성을 눌러주세요. (이름은 다 다를 수 있습니다)<br><br>
<img width="471" height="518" alt="image" src="https://github.com/user-attachments/assets/5c27a007-2bf1-49eb-90bc-47f56d09572b" /><br>
그룹 등록 탭에서 관리자를 선택한 후 적용을 누르세요.<br><br>
※ 유의 사항: 마우스 가두기, 창 전환 기능은 이 방법 만으로는 활성화 할 수 없습니다.

### 방법 4. UAC(사용자 계정 컨트롤) 비활성화
<strong>⚠️ 이 방법 사용 시 모든 프로그램이 관리자 권한으로 실행되기 때문에 악성 프로그램에 취약해져 권장하지 않습니다.</strong><br><br>
<img width="399" height="206" alt="image" src="https://github.com/user-attachments/assets/21486050-5a23-43a6-a136-6c152e3b62e8" /><br>
```Windows + R``` 키를 누르신 뒤 ```regedit``` 을 입력하시고 엔터를 눌러주세요.<br><br>
<img width="762" height="482" alt="image" src="https://github.com/user-attachments/assets/cf0db011-c2ed-43cc-8a66-582119f2e24e" /><br>
주소창에 ```컴퓨터\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System``` 를 복사-붙여넣기 하신 뒤 엔터를 눌러주세요.<br><br>
<img width="514" height="325" alt="image" src="https://github.com/user-attachments/assets/a786d0e3-2efe-429e-a8f6-05cb19064d87" /><br>
```EnableLUA```를 더블클릭 하신 뒤 값을 ```0```으로 바꾸시고 확인을 누르시면 끝입니다.<br><br>
<img width="429" height="185" alt="image" src="https://github.com/user-attachments/assets/4379eea0-9d01-429a-90f1-07cfa7502b45" /><br>
만약, ```EnableLUA```를 찾으실 수 없다면 ```우클릭 - 새로 만들기(N) - DWORD 32비트 값(D)```를 눌러 새로운 값을 생성해주세요.<br><br>
<img width="108" height="29" alt="image" src="https://github.com/user-attachments/assets/bca7d7e1-a21e-42fc-a152-931ba33b02ba" /><br>
이름을 ```EnableLUA```로 설정하시고 더블클릭 후 값을 ```0```으로 바꾸시면 됩니다.

## 자격 증명 저장소 오류
<img width="363" height="238" alt="image" src="https://github.com/user-attachments/assets/eb05f549-2c61-4e62-acae-817fecd19861" /><br>
윈도우 검색창에 ```서비스```를 입력하신 후 실행해주세요.<br><br>
<img width="422" height="240" alt="image" src="https://github.com/user-attachments/assets/9cde5d46-fefb-407a-807f-79834875764d" /><br>
```Credential Manager```를 찾은 후 ```우클릭 - 속성```<br><br>
<img width="463" height="526" alt="image" src="https://github.com/user-attachments/assets/0a9deb49-c7d3-4e9e-8308-e926062a1a7b" /><br>
시작 유형을 ```수동```으로 설정 후 시작 버튼을 눌러 실행하시고 적용 버튼을 눌러주세요. (이미 실행 중인 경우 중지 후 시작)