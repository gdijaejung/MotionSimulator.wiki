![](https://github.com/gdijaejung/MotionSimulator/blob/master/Doc/motion%20output%20view.png)

### Motion Output View
- Mixing View에서 최종적으로 계산된 roll, pitch, yaw, heave 값을 모션장치로 보내는 역할을 한다.
     - Vitcon 모션보드 Version.1에서는 각각의 roll, pitch, yaw, heave 값의 범위는 0~512 다.
- COM Port
    - 모션 장치와 시리얼 통신을 할 포트를 설정한다.
- Baud Rate
    - Serial Baud Rate 설정
- Start 버튼
    - 통신 연결/끊기 선택
- Start Send Motion
    - 이 버튼이 체크 된 경우에만, 모션정보를 시리얼 통신으로 내보낸다.
- Servo On 버튼
    - 모션 장치를 켠다.
- Servo Off 버튼
    - 모션 장치를 끈다.
- Emergency 버튼
    - 비상 정지 버튼
- Origin 버튼
    - 개발용 버튼 (사용되지 않음)
- Start 버튼
    - 모션 장치가 본격적으로 움직이기 시작한다. 시리얼 통신을 통해 받은 정보대로 움직인다.
- Stop 버튼
    - 모션 장치가 작동을 멈추고, 기본위치로 돌아온다.
- Input/Output 창
    - 시리얼 통신을 통해 보내는 정보와 받는 정보를 출력한다.
- 그래프
    - roll, pitch, yaw, heave 값을 그래프로 표현한다.

