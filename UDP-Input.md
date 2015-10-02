![](https://github.com/gdijaejung/MotionSimulator/blob/master/Doc/udp%20parse.png)

- Port 에디트
    - UDP Server 포트
- Server Start 버튼
    - 버튼을 누르면 UDP Server를 실행한다.
- Protocol Command Editor
    - UDP로부터 들어오는 바이너리 정보를 분석하는 규칙을 설정한다.
    - 문법
        - (byte count), (type)
        - byte count : 바이트 개수
        - type
            -  bool(1byte), int(2~4byte), uint(2~4byte), float(4byte), double(8byte)
- Mixing Command Editor
    - Protocol Command Editor로부터 파싱된 정보를 추가적으로 계산을 해야할 때, 쓰인다.
    - Protocol Command Editor로부터 파싱된 정보는 $1 ~ $n 순서대로 접근 할 수 있다.
    - 변수선언은 접두사 $를 시작으로해서 알파벳만으로 한정한다.
    - +-*/() 등의 간단한 산술 연산이 가능하다.


