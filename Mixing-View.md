![](https://github.com/gdijaejung/MotionSimulator/blob/master/Doc/mixing%20view.png)

### Mixing View
- 조이스틱, UDP, MotionWave 입력 중에 어떤 비율로 최종 roll, pitch, yaw, heave를 결정할지 지정한다.


```
#input = udp
#input = motionwave
input = joystick+udp+motionwave

mixing_input1_enable = 0
mixing_rate1_all = 0
mixing_rate1_yaw = 0
mixing_rate1_pitch = 0
mixing_rate1_roll = 0
mixing_rate1_heave = 0

mixing_input2_enable = 1
mixing_rate2_all = 1
mixing_rate2_yaw = 0
mixing_rate2_pitch = 0
mixing_rate2_roll = 0
mixing_rate2_heave = 0

mixing_input3_enable = 0
mixing_rate3_all = 0
mixing_rate3_yaw = 0
mixing_rate3_pitch = 0
mixing_rate3_roll = 0
mixing_rate3_heave = 0

mixing_bias_yaw = 0
mixing_bias_pitch = 0
mixing_bias_roll = 0
mixing_bias_heave = 0
```

### Mixing Script
- 각 입력에 대한 비율값을 설정한다. 0 ~ 1 사이 값이어야 한다.
- 문법
    - # : 한 라인 주석
    - input : 입력 종류를 지정한다.
        - joystick, udp, motionwave 중 복수의 장치를 선택할 수 있다.
    - mixing_input1_ ~ : 조이스틱
    - mixing_input2_ ~ : UDP 입력
    - mixing_input3_ ~ : 모션웨이브
    - ~_enable : 입력 On/Off 여부 지정
    - ~all : roll, pitch, yaw, heave 전체 비율을 한번에 설정 (0 ~ 1 사이값)
    - _yaw, pitch, roll, heave : 각각의 값에 비율을 적용 (0 ~ 1 사이값)
    - mixing_bias_yaw : yaw 기본 값
    - mixing_bias_pitch : pitch 기본 값
    - mixing_bias_roll : roll 기본 값
    - mixing_bias_heave : heave 기본 값
- 최종 계산식
    - all = 0 일 때
```
        roll = mixing_input1_enable * joystick_roll * mixing_rate1_roll + 
               mixing_input2_enable * udp_roll * mixing_rate2_roll + 
               mixing_input3_enable * motionwave_roll * mixing_rate3_roll + 
               mixing_bias_roll
```


- all > 0 일 때


```
        roll = mixing_input1_enable * joystick_roll * mixing_rate1_all + 
               mixing_input2_enable * udp_roll * mixing_rate2_all + 
               mixing_input3_enable * motionwave_roll * mixing_rate3_all + 
               mixing_bias_roll
```

- 나머지 yaw, pitch, heave도 같은 방식으로 계산된다.



