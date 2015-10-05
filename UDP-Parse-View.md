
![](https://github.com/gdijaejung/MotionSimulator/blob/master/Doc/udp%20parse%20view.png)

- 게임으로부터 모션 정보를 입력 받아 파싱하고, 가공하는 역할을 한다. Dirt3의 경우 모션입력이 UDP를 통해 들어오므로, 적당한 포트를 열어 모션정보를 수집해야 한다.
- UDP로 받은 정보 중, 최종적으로 도출 할 roll, pitch, yaw, heave 값을 결정한다.
- Port 에디트
    - UDP Server 포트
- Server Start 버튼
    - 버튼을 누르면 UDP Server를 실행한다.
- Protocol Command Editor
    - UDP로부터 들어오는 바이너리 정보를 분석하는 규칙을 설정한다.
    - 문법
        - # : 한 줄 주석
        - (byte count), (type)
        - byte count : 바이트 개수
        - type
            -  bool(1byte), int(2~4byte), uint(2~4byte), float(4byte), double(8byte)
- Mixing Command Editor
    - Protocol Command Editor로부터 파싱된 정보를 추가적으로 계산을 해야할 때, 쓰인다.
    - Protocol Command Editor로부터 파싱된 정보는 $1 ~ $n 순서대로 접근 할 수 있다.
    - 변수선언은 접두사 $를 시작으로해서 알파벳만으로 한정한다.
    - +-*/() 등의 간단한 산술 연산이 가능하다.
    - 이 곳에서 선언된 변수들은 다른 곳에서 사용할 수 있다.
- Symbol List
    - 실시간으로 변수의 값을 확인할 수 있다.
- Parameter Setting
    - 최종적으로 선택된 roll, pitch, yaw, heave가 udp_roll, udp_pitch, udp_yaw, udp_heave가 된다.
    - 심볼과 산술 연산이 가능하다.
    - Roll, Pitch, Yaw, Heave 값을 설정하면 3DView 화면에 모델이 반응한다.
        - [[3D View]]
