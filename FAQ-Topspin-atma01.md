* AVNEO400, AV500, AVHD400 공통

1. 1H에서 atma가 되지 않을 때 <br>
* 증상 : tune하는 시간이 3분이상 걸림 <br>
* 원인1 : salt 농도가 너무 높거나, pH가 극단적일 때 <br>
* 대책1 : stop명령어 강제 정지 후, 수동으로 tune을 해야함 (명령어 atmm) <br><br>

* 증상 : atma하면 에러창이 뜨면서 작동하지 않음<br>
* 원인1 : console과의 network trouble<br>
* 대책1 : console rebooting이 필요하니 관리자에 연락 <br><br>

2. 13C 등 heteronuclei에서 atma가 되지 않을 때 <br>
* 증상 : atma하면 pulse관련 에러가 뜸 <br>
* 원인 : 해당 핵종의 pulsewidth/power가 제대로 설정되지 않음 (topspin 3.6.0 이상에서만 발생) <br>
* 대책 : getprosol을 하고 다시 atma 실행 <br><br>

3. 19F에서 atma가 되지 않을 때 <br>
* 증상 : atma하면 시간이 3분이상 걸림 <br>
* 원인 : probe hardware 문제 <br>
* 대책 : 수동으로 tune을 조정하거나 NMR manager에게 연락<br><br>

4. paramagnetic 물질의 농도가 높거나 (>5mM) salt농도가 높을 때, pH가 강산성/강염기일때<br>
* 증상 : atma하면 시간이 3분이상 걸림 <br>
* 원인 : Noise가 심해서 tuning dip이 일정 threshold이하로 내려가지 않음 <br>
* 대책 : 수동으로 tune을 조정해야 함. (atma 금지) <br><br>

________________________
 수동으로 tune 조정하는 방법은 아래링크 또는 NMR manager에게 문의 <br>
<a href="Manual-Bruker-Atmm"> Manual Tune</a> 