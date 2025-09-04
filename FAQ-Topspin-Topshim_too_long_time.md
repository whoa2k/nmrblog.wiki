Topshim이 너무 오래 걸릴 때 

- 장비 : Bruker NMR

Deuterated Solvent에 녹인 시료의 경우에는 보통 topshim을 이용하여 자동으로 shim을 보정한다. 

보통은 3분내에 topshim이 끝나지만, 그 이상 시간이 걸리거나 topshim 에러가 발생할 때는 아래와 같이 문제를 해결 시도해 본다. 

* standard shim을 다시 불러오기 
1. 명령어 창에서 stop 을 입력하여 계속 돌아가고 있는 topshim을 멈춘다. 
2. 명렁어 창에서 rsh 를 입력하여 관리자가 저장해놓은 shim 리스트를 확인한다. 
<img width="460" height="285" alt="image" src="https://github.com/user-attachments/assets/f927599a-1f27-4cf4-927f-225456c12095" />

3. 두번째 Date 탭을 클릭하여 최신날짜 순으로 정렬한 후, 최신 날짜의 파일을 선택한 후 Read를 클릭한다. 
(이름이 날짜로 적혀 있는 파일로 선택하면 됨) 

* Shim 진행상황 확인하면서 문제 파악하기 
1. 명령어 창에서 topshim gui를 입력하여 Graphic User Interface를 연다.   
<img width="253" height="479" alt="image" src="https://github.com/user-attachments/assets/60acd69a-6153-43ff-97fb-01881a7795be" />
    
2. 창에서 2번째 탭인 report를 클릭한다. 
3. 명령어 창에서 topshim 을 입력하여  report 창에 뜨는 메세지를 확인한다. 
<img width="436" height="399" alt="image" src="https://github.com/user-attachments/assets/ef326b3a-61be-488a-bb56-8bf92ea3bcfe" />
    
4. 에러메세지에 따라 대응방법이 다름
    1. echo time must be reduced 
        1. 원인 1: 시료가 제대로 섞여있지 않은 경우 
            1. 해결 방법 1: 시료를 꺼내서 다시 잘 섞어주고 다시 시도 
        2. 원인 2 :  methanl/acetone처럼 visocity 가 낮은 용액인 경우
            1. 해결방법 2 : 명령어 창에서 topshim convcomp 를 시도 
        3. 원인 3 : paramagnetic한 metal ion의 농도가 높을 경우 
            1. 해결방법 3 : topshim convcomp를 시도하거나, 그냥 기다리거나 manual로 shim을 조정
    2. too many points lost during fit , not enough vaild points, S/N is too low 
        1. 원인 1: paramagnetic한 metal ion의 농도가 높을 경우 
        2. 원인 2: co-solvent 사용시 deuterated solvent의 비율이 너무 낮을 경우 
        3. 원인 3: viscosity가 너무 높을 경우 
        4. 해결방법 : 시료를 다시 만들거나, manual로 shim을 조정 

5. topshim report 결과 
- topspin 버전 : 3.6.5 이상 일 때 
    1. Lineshape quality factor : 
        1. 일반적인 유기물질의 경우 1.0 이하면 나쁘지 않으며, 2.0이상이면 문제가 있는 상황 
        2. 유기금속/무기 물질의 경우에는 paramagnetic 물질로 인해 line broadening이 일어나 큰 값으로 나올 수 있으니 
           QF보다는 실제 spectrum의 peak shape으로 판단해야 함