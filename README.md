# ROS2 과제1

## 1. talker.py

### 기능
- `Int32` 타입의 메시지를 생성한다.
- `random.randint(0,100)`을 이용하여 0~100 사이의 난수를 생성한다.
- 생성된 값을 `/topic`으로 1초마다 Publish한다.


### 분석
`talker.py`는 Publisher 노드이다. `create_timer()`를 이용하여 1초마다 `publish_number()` 함수를 실행하며, 생성된 난수를 `Int32` 메시지에 저장하여 `/topic` 토픽으로 전송한다. 이를 통해 Publisher가 지속적으로 데이터를 송신하는 과정을 확인할 수 있었다.

---

## 2. listener.py

### 기능
- `/topic`을 Subscribe한다.
- Publisher가 보낸 `Int32` 데이터를 출력한다.


### 분석
`listener.py`는 Subscriber 노드이다. `/topic`을 구독하여 Publisher가 보낸 데이터를 수신한다. 새로운 메시지가 도착할 때마다 Callback 함수가 자동으로 실행되어 데이터를 출력하며 Publisher와 Subscriber 간의 통신이 정상적으로 이루어짐을 확인하였다.

---

## 3. talker2.py

### 기능
- `String` 타입 메시지를 생성한다.
- `"Now data is xx"` 형태의 문자열을 만들어 `/topic2`로 Publish한다.


### 분석
`talker2.py`는 문자열 데이터를 송신하는 Publisher 노드이다. 난수를 문자열과 함께 조합하여 `/topic2` 토픽으로 전송한다. 이를 통해 ROS2에서 문자열(String) 메시지를 사용하는 방법을 확인하였다.

---

## 4. listener2.py

### 기능
- `/topic2`를 Subscribe한다.
- 문자열 데이터를 출력한다.


### 분석
`listener2.py`는 `/topic2`를 구독하여 `String` 메시지를 수신하는 Subscriber 노드이다. Publisher에서 전송한 문자열을 Callback 함수에서 출력하며 문자열 데이터의 송수신이 정상적으로 이루어짐을 확인하였다.

---

## 5. agent.py

### 기능
- `/topic`과 `/topic2`를 동시에 Subscribe한다.
- 정수형과 문자열 데이터를 모두 출력한다.


### 분석
`agent.py`는 하나의 노드에서 두 개의 Topic을 동시에 구독하는 Subscriber 노드이다. `/topic`에서는 `Int32` 데이터를, `/topic2`에서는 `String` 데이터를 각각 Callback 함수로 처리한다. 이를 통해 하나의 노드가 여러 Topic을 동시에 처리할 수 있음을 확인하였다.

---

## 6. total.launch.py

### 기능
- `talker`
- `talker2`
- `agent`

세 개의 노드를 한 번에 실행한다.

### 실행 명령

```bash
ros2 launch sub_pub_pkg total.launch.py
```


### 분석
`total.launch.py`는 Launch 파일을 이용하여 여러 개의 노드를 동시에 실행한다. 기존에는 각각의 노드를 `ros2 run` 명령으로 실행해야 했지만, Launch 파일을 사용하면 하나의 명령만으로 모든 노드를 실행할 수 있어 편리하다. 실행 결과 Publisher와 Subscriber 간의 통신이 정상적으로 이루어지는 것을 확인하였다.

---

## 실습 결과

이번 실습에서는 ROS2의 Publisher와 Subscriber 구조를 이용하여 정수형(Int32)과 문자열(String) 데이터를 송수신하는 방법을 학습하였다. 또한 하나의 노드에서 여러 Topic을 동시에 구독하는 방법과 Launch 파일을 이용하여 여러 노드를 한 번에 실행하는 방법을 익혔다. 이를 통해 ROS2 노드 간의 통신 구조와 Launch 시스템의 사용 방법을 이해할 수 있었다.


# ROS2 Advanced 과제2

## 1. matrix1d_talker.py & matrix1d_listener.py (문제 1)

### 기능
- **`matrix1d_talker.py`**: 1초마다 길이가 1~100인 1차원 배열을 생성한다. 배열의 각 원소는 1~100 사이의 랜덤 정수이며, `std_msgs/msg/Int32MultiArray` 타입으로 `/matrix_1d` 토픽에 Publish한다.
- **`matrix1d_listener.py`**: `/matrix_1d` 토픽을 Subscribe하여 1차원 배열 데이터를 수신하고, `numpy` 없이 `math` 라이브러리만 사용하여 배열의 합, 평균, 분산, 표준편차를 계산하여 출력한다.

### 분석
`Int32MultiArray` 메시지를 이용하여 1차원 배열 데이터를 Publisher와 Subscriber 사이에서 송수신하는 방법을 확인하였다. Subscriber에서는 `sum()` 함수와 반복문, `math.sqrt()`를 이용하여 합, 평균, 분산, 표준편차를 계산하였으며, `numpy`를 사용하지 않고도 통계값을 계산할 수 있음을 확인하였다.

---

## 2. matrix2d_talker.py & matrix2d_listener.py (문제 2)

### 기능
- **`matrix2d_talker.py`**: 1초마다 랜덤한 행(row)과 열(col) 크기의 2차원 배열을 생성하고, 이를 1차원으로 Flatten하여 `Int32MultiArray`의 `data`에 저장한다. 행과 열 정보는 `layout.dim`에 저장한 뒤 `/matrix_2d` 토픽으로 Publish한다.
- **`matrix2d_listener.py`**: `/matrix_2d` 토픽을 Subscribe하여 `layout.dim`에 저장된 행과 열 정보를 이용해 1차원 배열을 원래의 2차원 배열로 복원한다. 이후 `math` 라이브러리를 사용하여 합, 평균, 분산, 표준편차를 계산하여 출력한다.

### 분석
`Int32MultiArray`는 2차원 배열을 직접 저장할 수 없으므로, 2차원 배열을 1차원 배열(flatten)로 변환하여 전송하였다. 또한 `layout.dim`에 행과 열 정보를 함께 저장하여 Subscriber가 이를 이용해 원래의 2차원 배열 형태로 복원할 수 있음을 확인하였다. 복원된 배열을 이용하여 합, 평균, 분산, 표준편차를 계산하였다.

---

## 3. talker3.py & listener3.py (문제 3)

### 기능
- **`talker3.py`**: 1초마다 0~100 사이의 난수를 생성하여 `"Now data is N"` 형식의 문자열을 `/topic2` 토픽으로 Publish한다. 생성된 값이 100이면 타이머를 종료하고 노드를 자동으로 종료한다.
- **`listener3.py`**: `/topic2` 토픽을 Subscribe하여 문자열에서 정수 값을 추출한 뒤, 지정된 우선순위(소수 → 피보나치 수 → 홀수/짝수)에 따라 판별 결과를 출력한다.

### 분석
Publisher에서 문자열 형태로 전송한 데이터를 Subscriber에서 문자열 슬라이싱을 이용하여 정수로 변환하였다. 변환한 값을 소수, 피보나치 수, 홀수 또는 짝수 순서로 판별하여 출력하도록 구현하였다. 또한 Publisher에서는 특정 조건(100 생성)을 만족하면 타이머를 해제하고 노드를 종료하여 조건에 따른 노드 제어 방법을 확인하였다.

---

## 4. calculator.py (문제 4)

### 기능
- `cal_request` 토픽의 `String` 메시지(예: `"1 * 5"`)를 Subscribe한다.
- 입력된 문자열을 공백을 기준으로 분리하여 피연산자와 연산자를 추출한다.
- `+`, `-`, `*` 연산을 수행한 후 `"1 * 5 = 5"` 형식의 문자열을 생성하여 `cal_result` 토픽으로 Publish하고 화면에도 출력한다.
- 지원하지 않는 연산자가 입력되면 오류 메시지를 출력하고 요청을 무시한다.

### 분석
하나의 노드에서 Subscriber와 Publisher 기능을 동시에 수행하도록 구현하였다. 수신한 문자열을 분석하여 연산을 수행한 뒤 결과를 다시 다른 토픽으로 Publish하는 과정을 확인하였다. 또한 잘못된 연산자나 입력 형식에 대해서는 예외 처리를 수행하여 노드가 종료되지 않고 계속 동작하도록 구현하였다.

---

## 5. updowngame.py (문제 5)

### 기능
- 노드 실행 시 1~100 사이의 랜덤한 정답을 생성한다.
- `user_question` 토픽의 `Int32` 메시지를 Subscribe하여 입력값과 정답을 비교한다.
- 입력값이 정답보다 작으면 `"UP"`, 크면 `"DOWN"`, 같으면 `"WIN"`을 출력한다.
- 입력값이 범위를 벗어나면 안내 메시지를 출력하며 시도 횟수는 차감하지 않는다.
- 정답을 맞추거나 유효한 시도를 5회 모두 사용하면 `"FAILED"`를 출력하고 노드를 종료한다.


- # ROS2 Advanced 과제3

## 1. 개요 및 패키지 생성 (문제 1)
`colcon_ws/src` 경로에 `ament_python` 빌드 타입의 `camera_pkg` 패키지를 생성하고, ROS2 및 영상 처리에 필요한 필수 의존성(`rclpy`, `std_msgs`, `sensor_msgs`)을 설정하였다.

---

## 2. 각 문제별 기능 및 분석 (문제 2 ~ 문제 7)

### ① camera_publisher.py (문제 2: 영상 송출 노드)
- **기능**: OpenCV `VideoCapture(0)`를 통해 카메라 프레임을 읽어와 `640x480` 크기로 Resize 후 JPEG 타입으로 압축(`imencode`)한다. 압축 데이터를 `sensor_msgs/msg/CompressedImage` 타입의 `/camera` 토픽으로 0.03초 주기(~33 FPS)마다 Publish한다. 노드 종료 시 카메라 자원(`cap.release()`)을 해제한다.
- **분석**: 고용량의 Uncompressed Image 데이터를 대역폭 부담 없이 네트워크로 전송하기 위해 JPEG 압축을 거쳐 `tobytes()` 형태로 직렬화하여 전송하는 방식을 검증하였다.

### ② camera_subscriber.py (문제 3: 영상 수신 노드)
- **기능**: `/camera` 토픽을 Subscribe하여 수신된 바이트 데이터를 `np.frombuffer`와 `cv2.imdecode`로 복원한 뒤 `cv2.imshow('video')`로 화면에 출력한다. 'q' 키 입력 시 모든 OpenCV 창을 닫고 노드를 종료한다.
- **분석**: CompressedImage 토픽의 바이트 시퀀스를 다시 OpenCV BGR 이미지 Matrix 형태로 역직렬화 및 디코딩하여 실시간 영상 스트리밍을 구현하였다.

### ③ traffic_light.py (문제 4: 신호등 미션 노드)
- **기능**: 수신된 영상에 `cv2.GaussianBlur`를 적용하고 HSV 색공간으로 변환한다. Red 영역(H: 0~10, 160~180)과 Green 영역(H: 35~85)을 Slicing(`inRange`)하여 이진 마스크 영상을 생성한다. 마스크 내 흰색 픽셀 수가 임계값(500px) 이상일 때 "RED Detected" 또는 "Green Detected" 로그를 출력하며 각각의 이진 영상을 화면에 표시한다.
- **분석**: 조명 노이즈 감소를 위한 가우시안 블러링과 조명 변화에 강인한 HSV 색공간 Slicing을 조합하여 색상 기반 물체 검출 메커니즘을 구현하였다.

### ④ rl_detection1.py & rl_detection2.py (문제 5: 교차로 미션 노드)
- **기능 및 분석**:
  - **`rl_detection1.py` (ROI 분할 기법)**: 이미지를 좌/우 2개의 관심 영역(ROI)으로 분할한 후 각 영역의 색상/채도 유효 픽셀 밀도를 비교하여 "detected: Left" 또는 "detected: Right"를 출력한다.
  - **`rl_detection2.py` (Canny Edge + Centroid 기법)**: Canny 에지 검출 후 이미지 모멘트(`cv2.moments`)를 통해 에지 픽셀 질량의 무게중심(Centroid $C_x, C_y$)을 산출한다. 무게중심 X좌표가 화면 중앙 기준으로 좌측/우측에 치우쳐 있는지 판별한다.
  - **분석**: 공간 분할(ROI) 방식과 에지 기하학적 분포(Moments)라는 서로 다른 알고리즘을 적용해 특징점 위치 추적을 성공적으로 구현하였다.

### ⑤ level_detection1.py & level_detection2.py (문제 6: 차단바 미션 노드)
- **기능 및 분석**:
  - **`level_detection1.py` (허프 직선 변환 각도 분석)**: Canny 에지 처리 후 `cv2.HoughLinesP`로 직선 성분들을 추출하고, 기울기 각도(`arctan2`)를 계산한다. 수평선(0°~30°) 우세 시 "detected: Close", 수직선(60°~90°) 우세 시 "detected: Open"을 출력한다.
  - **`level_detection2.py` (Bounding Box 종횡비 분석)**: 차단바 색상 마스킹 후 `cv2.findContours`로 최대 객체를 추출하여 Bounding Box의 종횡비(Aspect Ratio = Width / Height)를 계산한다. Ratio > 1.2 시 "Close", Ratio < 0.8 시 "Open"으로 판별한다.
  - **분석**: 직선 검출의 기하학적 각도 분석 기법과 윤곽선 Bounding Box의 외형 종횡비 분석 기법을 비교 검증하였다.

### ⑥ hsv_trackbar.py (문제 7: 트랙바 노드)
- **기능**: `cv2.createTrackbar`를 활용해 `H_Min/Max`, `S_Min/Max`, `V_Min/Max` 조절창을 제공한다. 슬라이더 조작에 따라 실시간으로 HSV Slicing 마스킹을 수행하고 원본 영상(`video`)과 필터링 영상(`hsv_video`)을 동시 출력한다.
- **분석**: 동적으로 HSV 임계값을 튜닝할 수 있는 GUI 인터페이스 노드를 작성하여 환경 변화에 유연하게 대응할 수 있는 파라미터 추출 환경을 구축하였다.

---

## 3. 과제 해결에 사용한 cv2 주요 기능 정리

| 함수명 | 설명 및 활용 |
| :--- | :--- |
| **`cv2.VideoCapture()`** | 카메라 장치(Device index 0)에 접근하여 실시간 영상 프레임을 캡처 |
| **`cv2.resize()`** | 수신/송출 프레임의 크기를 규격화된 해상도(`640x480`)로 변경 |
| **`cv2.imencode()` / `cv2.imdecode()`** | 메모리 상의 BGR 이미지를 JPEG 형식 등으로 압축 직렬화하거나, 바이트 배열을 이미지로 역직렬화 |
| **`cv2.imshow()` / `cv2.waitKey()`** | 이미지 Matrix를 화면 창에 출력하고 키보드 입력 이벤트를 대기 처리 |
| **`cv2.GaussianBlur()`** | 이미지 고주파 노이즈를 제거하여 색상 및 에지 검출 정확도를 향상 |
| **`cv2.cvtColor()`** | BGR 색공간을 HSV, GRAYSCALE 등으로 변환 |
| **`cv2.inRange()`** | 지정한 하한(Lower) ~ 상한(Upper) 범위 내의 HSV 픽셀만 추출하여 이진 마스크 생성 |
| **`cv2.countNonZero()`** | 이진 영상(Mask)에서 0이 아닌 흰색 픽셀의 총 개수를 반환 |
| **`cv2.Canny()`** | 이미지 내 명암 변화율이 큰 경계선(Edge)을 추출 |
| **`cv2.HoughLinesP()`** | 확률적 허프 변환을 이용해 에지 이미지로부터 직선의 시작점과 끝점 좌표 추출 |
| **`cv2.findContours()` / `cv2.boundingRect()`** | 이진화 이미지에서 외곽선 윤곽을 추적하고 최소 외접 사각형(Bounding Box) 좌표 산출 |
| **`cv2.moments()`** | 이진화/에지 이미지의 픽셀 기하학적 순간 모멘트를 계산하여 무게중심($C_x, C_y$) 도출 |
| **`cv2.createTrackbar()` / `cv2.getTrackbarPos()`** | GUI 창에 슬라이더 트랙바를 생성하고 현재 트랙바 설정값을 실시간 읽어옴 |

---

## 4. 파이썬 객체 지향 개념 및 ROS2 코드 분석 해설

### (1) 객체란 무엇인가?
- **개념**: 현실 세계의 사물이나 개념을 컴퓨터 프로그램 상의 데이터(속성, Attribute)와 기능(메서드, Method)으로 묶어서 표현한 실체(Instance)이다.
- **ROS2에서의 관점**: 노드 하나하나가 '노드 객체'가 되며, 이 노드 객체 내부에는 토픽 이름, 타이머, Publisher/Subscriber 등의 속성과 메시지 처리 Callback 함수라는 메서드가 포함된다.

### (2) 객체를 만드는 방법
- **클래스(Class) 정의**: 객체를 만들기 위한 틀(설계도)을 작성한다.
- **인스턴스화(Instantiation)**: 클래스 이름에 소괄호를 붙여 호출함으로써 메모리 상에 실제 객체를 생성한다.
  ```python
  # 클래스 정의 (설계도)
  class CameraPublisher(Node): ...

  # 객체 생성 (실체)
  node = CameraPublisher()

### 분석
ROS2 토픽 통신을 이용하여 사용자 입력에 따라 상태가 변경되는 업다운 게임을 구현하였다. 입력값의 유효성을 먼저 검사하여 잘못된 입력은 시도 횟수에서 제외하도록 하였으며, 정답을 맞추거나 최대 시도 횟수를 초과한 경우 `rclpy.shutdown()`을 호출하여 노드를 안전하게 종료하도록 구현하였다.

### (3) \_\_init\_\_의 역할
- **생성자(Constructor) 메서드**: 객체가 메모리에 생성될 때 파이썬 인터프리터에 의해 **자동으로 가장 먼저 실행되는 초기화 함수**이다.
- **역할**: 객체의 초기 상태(멤버 변수 및 속성)를 설정하고 초기 등록 작업을 수행한다.
- **ROS2 활용**: `super().__init__('node_name')`으로 부모 노드를 초기화한 후, Publisher/Subscriber 선언, 타이머 설정, 변수 초기화 등을 수행한다.

### (4) self의 역할과 관계 (self, 객체, class)
- **`self`의 역할**: 클래스 내부 메서드에서 **현재 실행 중인 인스턴스(객체) 자신을 가리키는 첫 번째 매개변수**이다.
- **상호 관계**:
  - **Class**: 객체를 생성하기 위한 **설계도 (붕어빵 틀)**
  - **객체 (Object / Instance)**: Class에 의해 메모리에 할당된 **실체 (붕어빵)**
  - **self**: 생성된 개별 객체가 자기 자신의 속성 및 메서드에 접근할 수 있도록 도와주는 **자기 참조 변수 (이정표)**

### (5) \_\_name\_\_ == '\_\_main\_\_'의 역할
- **역할**: 해당 파이썬 스크립트 파일이 **터미널에서 직접 실행된 것인지**, 아니면 **다른 스크립트 파일에 import되어 모듈로 불러와진 것인지 구분**하는 구문이다.
- **원리**: 직접 실행할 경우 파이썬 내장 변수인 `__name__`에 `'__main__'` 문자열이 자동으로 저장된다.
- **ROS2 활용**: `ros2 run` 명령어로 해당 스크립트를 직접 실행할 때만 `main()` 함수가 진입 및 실행되도록 보장한다.

### (6) class 내부 def vs class 외부 def (메서드와 함수의 차이)
- **클래스 외부 `def` (함수, Function)**: 클래스에 속하지 않고 전역 영역에 독립적으로 존재하며, 입력 인자만을 가지고 독립적인 로직을 수행한다. (예: `def main():`, `def nothing(x):`)
- **클래스 내부 `def` (메서드, Method)**: 클래스 내부에 선언되어 첫 번째 매개변수로 반드시 `self`를 받으며, 객체의 속성 데이터를 읽거나 변경할 수 있다. (예: `def publish_frame(self):`, `def callback(self, msg):`)

### (7) 메서드를 사용(호출)하는 방법
- **객체 내부에서의 호출**: `self.메서드명()` 형식으로 호출한다.
- **객체 외부에서의 호출**: `객체변수명.메서드명()` 형식으로 호출한다.
  ```python
  # 1. 클래스 내부 메서드 간 호출
  self.red_detector(frame)

  # 2. 외부에서 객체 메서드 호출
  node.destroy_node()

  ### (8) 기타 핵심 개념: 상속(Inheritance) 및 super()
- **상속(Inheritance)**: 기존 클래스(부모 클래스)의 기능과 속성을 물려받아 새로운 클래스(자식 클래스)를 구현하는 재사용 기법이다.
- **`super()`**: 부모 클래스의 메서드를 자식 클래스에서 명시적으로 호출할 때 사용한다.
  ```python
  # Node(부모) 클래스를 상속받아 CameraSubscriber(자식) 클래스 정의
  class CameraSubscriber(Node):
      def __init__(self):
          # 부모 클래스의 생성자를 호출하여 'camera_subscriber' 노드로 기본 초기화 수행
          super().__init__('camera_subscriber')
