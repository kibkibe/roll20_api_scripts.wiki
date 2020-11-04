github에서 배포중인 스크립트를 Roll20에 실제로 적용하는 방법을 안내드립니다.

ㅤ
1. [API 스크립트 설정 화면으로 들어가기](#API-스크립트-설정-화면으로-들어가기)
2. [코드 붙여넣기](#코드-붙여넣기)
3. [여러 스크립트의 코드를 한 곳에 저장하기](#여러-스크립트의-코드를-한-곳에-저장하기)

ㅤ
## API 스크립트 설정 화면으로 들어가기
ㅤ


![](https://github.com/kibkibe/roll20_api_scripts/blob/master/wiki_image/1_1_1.png)

게임방의 대문에 해당하는 화면에서 [설정] 버튼을 클릭한 뒤 [API 스크립트] 메뉴를 선택합니다. (이 메뉴를 사용하려면 Pro 멤버십 구독이 필요합니다.)

ㅤ


ㅤ

![](https://github.com/kibkibe/roll20_api_scripts/blob/master/wiki_image/1_1_2.png)

스크립트 설정 화면으로 진입할 수 있습니다. 각 버튼과 탭의 기능은 아래와 같습니다.
* Script Library: Roll20에서 공식적으로 배포하는 스크립트를 가져올 수 있는 탭입니다.
* Restart API Sandbox: 게임방의 API 동작을 수행하는 샌드박스를 재시작합니다.
간단히 말해서 재붓입니다.
* API Output Console: 샌드박스 서버의 상태 메시지나 코드에서 출력하는 로그가 표시되는 영역입니다.


ㅤ


ㅤ
## 코드 붙여넣기
ㅤ


![](https://github.com/kibkibe/roll20_api_scripts/blob/master/wiki_image/1_2_1.png)

[배포페이지](https://github.com/kibkibe/roll20_api_scripts)에서 사용하고자 하는 스크립트를 선택합니다.

ㅤ


ㅤ

![](https://github.com/kibkibe/roll20_api_scripts/blob/master/wiki_image/1_2_2.png)

코드 본문을 선택한 후 클립보드에 복사합니다.
코드의 시작 부분과 끝 부분이 주석으로 표시되어 있으므로 참고해서 영역을 설정하시면 됩니다.

ㅤ


ㅤ

![](https://github.com/kibkibe/roll20_api_scripts/blob/master/wiki_image/1_2_3.png)

Roll20 API Script 화면으로 돌아가서 복사한 코드를 붙여넣고 [Save Script] 버튼으로 저장합니다.
기존에 만들어진 .js 파일이 없는 경우 상단의 New Script 탭을 선택해서 적절한 파일명을 넣고 새 파일을 생성하시면 됩니다.


ㅤ


ㅤ
## 여러 스크립트의 코드를 한 곳에 저장하기
![](https://github.com/kibkibe/roll20_api_scripts/blob/master/wiki_image/1_3_1.png)

Roll20에서 게임방을 복제해도 API 스크립트는 복사대상에 포함되지 않아 직접 코드를 옮겨넣어야 합니다. 이 때 여러개의 스크립트를 개별 .js 파일로 관리하면 게임방을 생성할 때 마다 옮겨야 하는 파일의 갯수가 많아져 불편할 수 있습니다. 따라서 하나의 .js 파일에 코드를 쭉 이어붙여서 단일한 파일로 관리하시는 것을 추천드립니다. 예시화면처럼 주석을 포함해서 붙여넣기 하시면 각 코드 구획이 어느 스크립트에 해당하는지도 쉽게 구분할 수 있습니다.
