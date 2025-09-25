# Atma(자동 tune)할 때 문제가 생기는 경우 <br>
* 증상 : 3분이상 atma가 진행됨. <br>

<br>
* 추정원인 <br>
- salt 농도가 많이 높을 경우( 예> 3M NaCl 등) <br>
- pH가 극단적인 상황 (예> 3M KOH 등 )<br>
<== 이온의 농도가 높을 경우 dip이 바닥이 닫지 않음 
<br>
- 19F실험에서 'atma'를 할 경우 가끔 tune모터의 헛도는 경우 <br>
<== coarse가 제대로 맞춰져 있지않거나 software 오류로 인해 헛도는 경우가 간혹 발생. <br>
<br>
** 방치할 경우 tune motor가 고장남 (예상수리기간 : 5개월 이상) 

'atma'가 3분이상 소요될 경우에는 명령어창에서 'stop'을 입력한 후 관리자에게 연락하고 <br>
 또는 수동으로 tune('atmm')을 시도할 수 있음 <br>
<img width="485" height="426" alt="image" src="https://github.com/user-attachments/assets/cc553fb6-71a7-40e1-a5e3-576c84a5fe3a" />
<br>
// topspin 버전 3.6.5 일 때 나오는 화면이며, <br>
그 이전 버전은 좀 단순한 화면구성이기는 하나 조정방법은 비슷함. <br>

* 방법 : dip을 빨간 선 중앙으로 맞추고 가능한 바닥까지 되도록 맞춘다. <br>
- Tuning : 좌 우  <br>
- Matching : 위 아래 <br>

<br>
* 주의 사항 <br>
- 바닥에 닿을 필요는 없고, 각 tune/match 게이지가 양끝 극단에 가지 않도록 주의한다. <br>
- 방향 아이콘을 클릭했을 때, 반응이 느린 편인데 너무 반복적으로 누르지 않도로 주의. <br>
이미 클릭한 행동을 멈추고 싶으면 방향키들 중앙의 stop을 눌러 멈출 수 있음 <br>
- wobble display를 켜서 빨간 점이 가능한 중앙에 가깝게 오도록 조정해도 됨. <br>




