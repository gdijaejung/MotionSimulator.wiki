```
plot1 = 0, 0, 0, 0, 0
string1 = %f;
name1 = Yaw
linewidth1 = 2

plot2 = 0, 0, 0, 0, 0
string2 = %*f; %f;
name2 = Pitch
linewidth2 = 2

plot3 = 0, 0, 0, 0, 0
string3 = %*f; %*f; %f;
name3 = Roll
linewidth3 = 2

plot4 = 0, 0, 0, 0, 0
string4 = %*f; %*f; %*f; %f;
name4 = Heave
linewidth4 = 2
```

- 그래프는 plot1 ~ 9까지 사용가능 하다.
- plot(n) = 0, 0, 0, 0, 0 은 그래프의 옵션을 뜻한다. 일단 모두 0으로 설정하자.
- string(n) = 그래프 입력에서, 특정 값을 선택하는 파라메터 sscanf() 함수와 인자가 같다.
- name(n) = 그래프 이름, 그래프 상단 중간에 문자열이 출력된다.
- linewidth(n) = 그래프 라인 굵기
