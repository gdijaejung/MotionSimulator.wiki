### MotionWave Modulator Script

```
yaw_proportion = 1
pitch_proportion = 1
roll_proportion = 1
heave_proportion = 1

yaw_recover_enable = 1
yaw_max_difference_enable = 1
yaw_recover_target = 0
yaw_recover_proportion = 0.02
yaw_max_difference = 3.1415
yaw_limit = 6.283
yaw_x2_proportion = 0.1
yaw_x2_limit = 1

pitch_recover_enable = 1
pitch_max_difference_enable = 1
pitch_recover_target = 0
pitch_recover_proportion = 0.01
pitch_max_difference = 3.1415
pitch_limit = 6.283
pitch_max_difference_proportion = 0.2

roll_recover_enable = 1
roll_max_difference_enable = 1
roll_recover_target = 0
roll_recover_proportion = 0.01
roll_max_difference = 3.1415
roll_limit = 6.283
roll_max_difference_proportion = 0.2

heave_recover_enable = 1
heave_max_difference_enable = 0
heave_recover_target = 0
heave_recover_proportion = 0.01
heave_max_difference = 100000
heave_limit = 1000000
heave_max_difference_proportion = 0.2

spline_enable = 0

yaw_c1 = 0
yaw_c2 = 1
yaw_c3 = 0

pitch_c1 = 0
pitch_c2 = 1
pitch_c3 = 0

roll_c1 = 0
roll_c2 = 1
roll_c3 = 0

heave_c1 = 0
heave_c2 = 0
heave_c3 = 0

spline_plot_sampling_rate = 10
spline_interpolation_rate = 10
```

- 입력은 roll, pitch, yaw, heave 다.
- 최종 계산 결과는 다음과 같다.
    - roll = (new_roll - old_roll) * roll_proportion
    - pitch = (new_pitch - old_pitch) * pitch_proportion 
    - yaw = (new_yaw - old_yaw) * yaw_proportion 
    - heave = (new_heave - old_heave) * heave_proportion 
    - out_roll = roll * roll * roll_c1 + roll * roll_c2 + roll_c3
    - out_pitch = pitch * pitch * pitch_c1 + pitch * pitch_c2 + pitch_c3
    - out_yaw = yaw * yaw * yaw_c1 + yaw * yaw_c2 + yaw_c3
    - out_heave = heave * heave * heave_c1 + heave * heave_c2 + heave_c3
- 예외상황 처리
    - recover, difference, 
