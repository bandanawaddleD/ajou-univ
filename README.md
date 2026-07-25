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

### 분석
ROS2 토픽 통신을 이용하여 사용자 입력에 따라 상태가 변경되는 업다운 게임을 구현하였다. 입력값의 유효성을 먼저 검사하여 잘못된 입력은 시도 횟수에서 제외하도록 하였으며, 정답을 맞추거나 최대 시도 횟수를 초과한 경우 `rclpy.shutdown()`을 호출하여 노드를 안전하게 종료하도록 구현하였다.
