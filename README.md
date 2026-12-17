# Status

C++ 콘솔 과제: 스탯 상태창. 시작할 때 HP·MP·공격력·방어력을 입력받고(각각 50 초과) HP/MP 포션을 5개씩 준 뒤, 메뉴에서 HP·MP·공격력·방어력 올리기, 현재 능력치 보기, 레벨업을 고른다. `StatManager`(`statmanager.h/.cpp`)가 스탯과 메뉴를 관리한다.

## 실행

- Visual Studio 2022: 새 빈 C++ 프로젝트에 세 파일을 추가하고 `Ctrl+F5` (저장소에 프로젝트 파일은 없다).
- 명령줄: `g++ -std=c++17 status.cpp statmanager.cpp -o status && ./status`

## 참고

- 소스는 CP949(EUC-KR)로 저장돼 있다. UTF-8로 열면 한글 주석과 출력이 깨진다.
