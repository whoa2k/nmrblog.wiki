# * 현상 : 스펙트럼이 반대로 뒤집혀서 보일 때 <br>
* 이유 : <br>
apk 명령어는 스펙트럼 내에서 가장 큰 peak를 positive방향으로 자동조정하는데, <br>
water peak이 강하게 suppression이 되면 negative 방향으로 강하게 남게되어 <br>
전체 스펙트럼을 반대로 뒤집어 버릴 수 있음 <br>

* 해결 방법 // topspin에서 
- (아이콘) Topspin에서 Process 아이콘 클릭 <br>
<img width="636" height="416" alt="image" src="https://github.com/user-attachments/assets/2d822309-0ca8-4999-b850-e34f623e86a2" />
<br>
--> Adjust Phase 클릭 <br>
<img width="627" height="416" alt="image" src="https://github.com/user-attachments/assets/b39ea2c1-52b1-4597-917b-2d2a38f1b70d" />

--> 중간 위치에 180 아이콘을 클릭 <br>
<img width="627" height="325" alt="image" src="https://github.com/user-attachments/assets/5cbb649b-9e0c-4499-a05a-01371b0b18ac" />

--> 저장 아이콘을 클릭 <br>
<img width="344" height="115" alt="image" src="https://github.com/user-attachments/assets/d42a934a-51b0-4072-aafa-091e9064eb92" />

- (명령어) topspin 명령어 창에서 --> .ph --> .ph180 --> .sret  <br>


* 해결방법 // Mnova에서 <br>
- Processing --> Manual Correction (Shift+P) <br>
<img width="257" height="187" alt="image" src="https://github.com/user-attachments/assets/3b51459d-273b-490a-b358-2cf0e72116e7" /><br>
--> "+180" 아이콘을 클릭 <br>
<img width="353" height="327" alt="image" src="https://github.com/user-attachments/assets/f8834e89-c02d-4acf-962d-841a492430f8" /><br>

