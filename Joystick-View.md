![](https://github.com/gdijaejung/MotionSimulator/blob/master/Doc/joystick%20view.png)

### JoyStick View
- Logitech Extreme 3D Pro 입력을 받아 roll, pitch, yaw, heave를 표현한다.
- 기본 조이스틱 값 범위는 다음과 같다.
    - yaw : -128~ +127
    - pitch : -512 ~ 512
    - roll : -512 ~ 512
    - heave : -128 ~ 127
- Joystick MotionWave Modulator 스크립트
    - [[MotionWave Modulator]]
- 최종적으로 계산된 값은 joystick_roll, joystick_pitch, joystick_yaw, joystick_heave 에 저장된다.
- Record 버튼을 눌러 조이스틱으로 만들어진 MotionWave를 저장할 수 있다.

### VITCON 모션 보드 Version.1 을 조이스틱으로 제어 할 때.

```
# joystick

yaw_proportion = 0.5
pitch_proportion = 0.5
roll_proportion = 0.5
heave_proportion = 0.5

spline_enable = 0

yaw_c1 = 0
yaw_c2 = 2
yaw_c3 = 256

pitch_c1 = 0
pitch_c2 = 0.5
pitch_c3 = 256

roll_c1 = 0
roll_c2 = 0.5
roll_c3 = 256

heave_c1 = 0
heave_c2 = 2
heave_c3 = 256

spline_plot_sampling_rate = 10
spline_interpolation_rate = 10

yaw_recover_enable = 0
yaw_max_difference_enable = 0
pitch_recover_enable = 0
pitch_max_difference_enable = 0
roll_recover_enable = 0
roll_max_difference_enable = 0
heave_recover_enable = 0
heave_max_difference_enable = 0
```

- Vitcon 모션보드 Version.1은 roll,pitch,yaw,heave값이 0~512 사이 값으로 표현된다.
- Logitech Extreme 3D Pro 의 기본 입력값에 맞춰 c1,c2,c3 값을 변경해준다.

