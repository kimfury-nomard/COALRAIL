# COALRAIL

**석탄이 한 삽 남았다. 빙하를 넘으려면 더 빨리 달려야 하고, 뒷칸 승객들은 추위에 떨고 있다. 어디에 넣을까?**

![눈 덮인 해안과 침엽수림 사이로 달리는 27호 증기기관차 개미호](coast.png)

**Unity 6 · C# · 1~4인 로컬 협동 · 개발 중**

COALRAIL is a first-person co-op game about running a steam train. Pass coal between players, keep passengers warm and pick a route together. This repository showcases the game. The [Splitcheck screenshot inspector](https://github.com/kimfury-nomard/splitscreen-check) is a separate MIT-licensed project.

## 한 열차, 네 개의 시점

증기기관차 **개미호**는 사막에서 출발해 세 곳을 거쳐 개미의 땅으로 향합니다. 승무원들은 투표로 경유지를 고릅니다. 지금은 푸른 숲, 황무지, 설원, 바위안개 군도, 은하계, 피폭 지대가 후보입니다.

석탄은 맨 뒤에 있고 화로는 맨 앞에 있습니다. 그 사이에 승객 16명이 탈 수 있는 객차 두 칸이 있습니다. 혼자라면 객차를 가로질러 직접 나르고, 여럿이라면 동료가 던진 석탄을 빈 삽으로 받아 넘깁니다. 마지막 주자가 화로에 석탄을 넣으면 열차가 속도를 냅니다.

![4인 분할 화면에서 각자 다른 방향을 살피며 객차 안을 이동하는 승무원들](four-players.png)

## 설원에서 달라지는 석탄의 쓰임

빙하 절벽을 넘으려면 **이륙할 때 시속 80km**를 확보해야 합니다. 일단 바퀴가 선로를 떠나면 화로에 석탄을 넣어도 궤도는 바뀌지 않습니다. 그렇다고 화로에만 석탄을 쓰면 두 객차의 난로가 식습니다. 추위에 승객이 다치면 역에서 받는 운임도 줄어듭니다.

<p align="center">
  <img src="heating.png" alt="설원에서 앞뒤 객차가 모두 25도로 회복된 모습" width="49%">
  <img src="window-raid.png" alt="옆 열차에서 판자를 걸치고 창문으로 다가오는 강도단" width="49%">
</p>

강도 열차가 따라붙으면 창가를 지킬 사람도 필요합니다. 사수가 엄호하는 사이 침입조가 두 열차 사이에 판자를 놓고 넘어옵니다. 객차 기둥 뒤에서 사선을 피하며 승객을 보호하세요.

## 2026년 12월 19일 개발 기록

**객차 개조** · 역에서 공금을 모아 일반 좌석을 방탄 덧문이 달린 2인실로 바꿀 수 있습니다. 덧문은 총알을 막지만 복도 창은 여전히 열려 있습니다. 첫 객차에는 다 같이 들을 음반을 골라 올리는 턴테이블도 생겼습니다.

<p align="center">
  <img src="compartment.png" alt="탁자를 사이에 두고 승객 두 명이 마주 앉은 개조 객실" width="49%">
  <img src="record-player.png" alt="첫 객차의 공용 턴테이블과 음반 진열대" width="49%">
</p>

**속도감과 착지** · 시속 80km로 달려도 창밖 빙벽이 너무 천천히 지나갔습니다. 같은 시간 동안 선로는 약 200m 움직였는데 빙벽은 46m만 움직였습니다. 두 지형에 같은 이동 거리를 적용하고, 경사로 끝에서 열차가 갑자기 가속하던 문제도 수정했습니다. 이제 기관차부터 후미까지 각 칸의 바퀴가 차례로 착지합니다.

<details>
<summary>검증 방법과 이전 화면 보기</summary>

Unity 6000.3.28f1 플레이 모드에서 같은 구간을 약 9초간 비교했습니다. 수정 후 선로와 빙벽이 모두 199.63m 이동했습니다. 4인 화면은 한 PC에서 가상 입력으로 확인했습니다.

위의 4인 캡처를 [Splitcheck](https://github.com/kimfury-nomard/splitscreen-check)로 다시 검사했습니다. 각 화면의 가장자리를 5%씩 제외한 864 × 486 영역 네 곳에서 단색 화면과 완전히 같은 화면은 발견되지 않았습니다. 이 검사는 한 장면의 픽셀을 비교합니다.

[사막 노을](sunset.png) · [개조 전 객차](carriage.png) · [창가 습격](ambush.png) · [4인 교전](split-screen.png)

</details>

---

이 저장소에는 게임 소개와 개발 중 촬영한 화면만 공개합니다. 게임 소스 코드와 실행 파일은 포함하지 않습니다.
