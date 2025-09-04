Varian 및 Agilent NMR에서 gradient shimming할 때 주의 사항 

1. 시료의 부피는 반드시 600ul 이상 이어야 한다. (권장은 700 ul) <br>
그 이하일 경우 gradient shim은 제대로 작동하지 않는다. <br>

2.  Z2~ Z7의 수치가 -10,000 ~ 10,000 인지 확인한다. <br>
절대값이 10,000 이상일 경우에는 Read default shims를 클릭한 후 다시 gradient shimming을 한다. <br>
(default shim이 오래되었으면, 최근에 찍은 데이터 중 shim이 좋은 데이터를 open한 후 Read shims from pars 를 클릭) <br>
<img width="419" height="158" alt="image" src="https://github.com/user-attachments/assets/a2fb1dd5-0d98-43da-93cc-5b12f4de127d" />

3. 시료가 600ul 미만이나 Gradient Shim이 계속 제대로 작동하지 않으면 <br>
명령 창에서 “gmapsys”를 입력한다. 
<img width="470" height="165" alt="image" src="https://github.com/user-attachments/assets/6f93e92a-23f5-4869-9aec-c4ebc8913ed1" />

 
4. Shim Used 를 4 또는 5로 설정한다. <br> 
- peak 하단부의 linewidth가 넓을 때는 5로 설정하기를 권장 <br>
- Shim이 계속 헛돌 때는 4로 설정하기를 권장 <br>

5. Window Size를 24~28로 조정한다. <br>
- 보통 기본값은 32~36정도 <br>
- 부피가 적을수록 작은 수치를 입력하되, 20미만으로는 설정하지 말 것 <br>

6. Gradient Autoshim on Z 를 클릭하고, <br>
위쪽 log message 를 확인한다. <br>
- converged로 뜨면서 Gradient on Z done라고 되면서 완료되면 정상 <br>
- Display Fit을 확인했을 때, 
a. 빨간 선과 dot이 잘 일치하면 정상 <br>
b. 빨간 선과 dot이 한쪽 말단에서 안맞으면<br>
시료를 빼서 위치를 다시 조정하고 다시 시도 <br>
c. 빨간 선과 dot이 양쪽 말단에서 안맞으면<br>
window size를 좀 더 줄여서 다시 시도 <br>
d. 빨간 선과 dot이 전체영역에서 안맞으면 <br>
시료가 불균일하게 만들어졌을 수 있음 --> 시료 다시 제작 <br>
e. 빨간 선과 dot이 전체영역에서 안맞으면 통신이 안좋을 수 있음. <br>
--> 리눅스 터미널에서 su acqproc 치고 vnmrj에서 상태가 inactive되는지 확인 <br>
--> 다시 su acqproc하여 상태가 idle로 돌아오는지 확인 <br> --> 다시 gmapsys 시도 

7. gradient shimming 이 끝나면 “Quit Gradient Autoshim”을 클릭한다. 

8. Shimming이 끝난후에 Z2~ Z7의 수치가 -10,000 ~ 10,000 인지 확인한다. <br>
절대값이 10,000 이상일 경우에는 Read default shims를 클릭한 후 다시 gradient shimming을 시도하되, <br>
shim used를 3 또는 4로 설정하고 다시 시도. 

9. 여전히 문제가 있을 경우에는 Read default shims를 클릭후 수동으로 Z1, Z2를 맞춘 후 실험한다. 

10. 계속 Lock status가 ‘not regulate인 경우’ Power와 Gain을 증가시켜 Lock level이 40 에서 60사이가 되도록 조절한다. <br>
Gain이 Power보다 커야 하며, Gain – power의 차이가 4에서 10 이내가 되도록 유지하며 Lock level을 40~60 사이로 조정한다. 
