# ROS2 Publisher / Subscriber 실습

## 1. talker.py

### 기능
- `Int32` 타입의 메시지를 생성한다.
- `random.randint(0,100)`을 이용하여 0~100 사이의 난수를 생성한다.
- 생성된 값을 `/topic`으로 1초마다 Publish한다.

### 실행 결과

```
Published: 25
Published: 80
Published: 61
Published: 7
```

### 분석
`talker.py`는 Publisher 노드이다. `create_timer()`를 이용하여 1초마다 `publish_number()` 함수를 실행하며, 생성된 난수를 `Int32` 메시지에 저장하여 `/topic` 토픽으로 전송한다. 이를 통해 Publisher가 지속적으로 데이터를 송신하는 과정을 확인할 수 있었다.

---

## 2. listener.py

### 기능
- `/topic`을 Subscribe한다.
- Publisher가 보낸 `Int32` 데이터를 출력한다.

### 실행 결과

```
Subscribed: 25
Subscribed: 80
Subscribed: 61
Subscribed: 7
```

### 분석
`listener.py`는 Subscriber 노드이다. `/topic`을 구독하여 Publisher가 보낸 데이터를 수신한다. 새로운 메시지가 도착할 때마다 Callback 함수가 자동으로 실행되어 데이터를 출력하며 Publisher와 Subscriber 간의 통신이 정상적으로 이루어짐을 확인하였다.

---

## 3. talker2.py

### 기능
- `String` 타입 메시지를 생성한다.
- `"Now data is xx"` 형태의 문자열을 만들어 `/topic2`로 Publish한다.

### 실행 결과

```
Published: Now data is 18
Published: Now data is 90
Published: Now data is 41
```

### 분석
`talker2.py`는 문자열 데이터를 송신하는 Publisher 노드이다. 난수를 문자열과 함께 조합하여 `/topic2` 토픽으로 전송한다. 이를 통해 ROS2에서 문자열(String) 메시지를 사용하는 방법을 확인하였다.

---

## 4. listener2.py

### 기능
- `/topic2`를 Subscribe한다.
- 문자열 데이터를 출력한다.

### 실행 결과

```
Subscribed: Now data is 18
Subscribed: Now data is 90
Subscribed: Now data is 41
```

### 분석
`listener2.py`는 `/topic2`를 구독하여 `String` 메시지를 수신하는 Subscriber 노드이다. Publisher에서 전송한 문자열을 Callback 함수에서 출력하며 문자열 데이터의 송수신이 정상적으로 이루어짐을 확인하였다.

---

## 5. agent.py

### 기능
- `/topic`과 `/topic2`를 동시에 Subscribe한다.
- 정수형과 문자열 데이터를 모두 출력한다.

### 실행 결과

```
Int32 : 25
String : Now data is 18

Int32 : 80
String : Now data is 90
```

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

### 실행 결과

```
Published: 25
Published: Now data is 18
Int32 : 25
String : Now data is 18

Published: 80
Published: Now data is 90
Int32 : 80
String : Now data is 90
```

### 분석
`total.launch.py`는 Launch 파일을 이용하여 여러 개의 노드를 동시에 실행한다. 기존에는 각각의 노드를 `ros2 run` 명령으로 실행해야 했지만, Launch 파일을 사용하면 하나의 명령만으로 모든 노드를 실행할 수 있어 편리하다. 실행 결과 Publisher와 Subscriber 간의 통신이 정상적으로 이루어지는 것을 확인하였다.

---

## 실습 결과

이번 실습에서는 ROS2의 Publisher와 Subscriber 구조를 이용하여 정수형(Int32)과 문자열(String) 데이터를 송수신하는 방법을 학습하였다. 또한 하나의 노드에서 여러 Topic을 동시에 구독하는 방법과 Launch 파일을 이용하여 여러 노드를 한 번에 실행하는 방법을 익혔다. 이를 통해 ROS2 노드 간의 통신 구조와 Launch 시스템의 사용 방법을 이해할 수 있었다.
