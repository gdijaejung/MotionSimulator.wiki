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
- 최종 계산 결과는 다음과 같다. (대략적인 계산 법이다.)
    - roll = (new_roll - old_roll) * roll_proportion
    - pitch = (new_pitch - old_pitch) * pitch_proportion 
    - yaw = (new_yaw - old_yaw) * yaw_proportion 
    - heave = (new_heave - old_heave) * heave_proportion 
    - out_roll = roll * roll * roll_c1 + roll * roll_c2 + roll_c3
    - out_pitch = pitch * pitch * pitch_c1 + pitch * pitch_c2 + pitch_c3
    - out_yaw = yaw * yaw * yaw_c1 + yaw * yaw_c2 + yaw_c3
    - out_heave = heave * heave * heave_c1 + heave * heave_c2 + heave_c3
- 예외상황 처리
    - recover
        - 특정 값으로 복원하는 역할
        - 모션 동작은 절대값이 아니라 변화 값에의해 사람이 인식하므로, 최대 변화를 줄 수 있는 중간 값으로 복원해야 한다.
        - yaw_recover_enable : 활성화 여부 설정
        - yaw_recover_target : 복원 될 목표값
        - yaw_recover_proportion : 복원 속도, 현재 값과 목표 값의 차의 비율만큼 복원된다.
    - difference 
        - 변화량이 클때, 최대치를 정해주는 역할
        - yaw_max_difference_enable : 최대 변화량 체크 여부 설정
        - yaw_max_difference : 허용 가능한 최대 변화량
        - yaw_range : 값이 표현하는 범위 (최대 변화량을 넘어갈 경우, 대부분 max값 제한에의한 문제이기 때문에 값을 재가공해야 한다.)
    - spline
        - 입력으로 들어온 값을 스플라인 곡선으로 변조하는 역할을 한다. 스플라인 특성상, 지연이 불가피하다. 아직 연구중인 상태라 사용하면 안된다.
        - spline_enable : 스플라인 곡선 적용 여부 설정
        - spline_plot_sampling_rate : 전체 값의 등분 비율
        - spline_interpolation_rate : 선택된 영역의 등분 비율

