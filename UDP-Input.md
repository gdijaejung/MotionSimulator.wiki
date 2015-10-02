![](https://github.com/gdijaejung/MotionSimulator/blob/master/Doc/udp%20parse.png)

- Port 에디트
    - UDP Server 포트
- Server Start 버튼
    - 버튼을 누르면 UDP Server를 실행한다.
- Protocol Command Editor
    - UDP로부터 들어오는 Binary정보를 분석하는 규칙을 설정한다.
    - 문법
        - <byte count>, <type>
        - byte count : 바이트 개수
        - type
            -  bool(1byte), int(2~4byte), uint(2~4byte), float(4byte), double(8byte)


