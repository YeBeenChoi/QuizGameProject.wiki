### **Quiz Game Project**
---

### **Overview**
이 프로젝트는 Java 소켓 프로그래밍을 활용하여 클라이언트-서버 기반의 텍스트 퀴즈 게임을 구현한 것입니다. 서버는 퀴즈 질문을 저장하고 클라이언트와 통신하며, 클라이언트는 질문에 응답하여 점수를 획득합니다.

- **기능**:
  1. 클라이언트는 서버에 연결하여 퀴즈를 진행.
  2. 서버는 질문을 전송하고 클라이언트의 답변을 평가.
  3. 최종 점수를 클라이언트에 전달.

---

### **Features**
- **Client-Server Architecture**: Java 소켓을 사용한 네트워크 기반 통신.
- **Custom Protocol**: ASCII 기반의 간단한 통신 프로토콜 정의.
- **Extendability**: 질문과 정답은 쉽게 수정 및 추가 가능.
- **Multi-client Support (Optional)**: 스레드를 활용하여 여러 클라이언트 동시 처리 가능.

---

### **Contents**
- [1. Protocol](#protocol)
- [2. Architecture](#architecture)
- [3. How to Run](#how-to-run)
- [4. Sample Outputs](#sample-outputs)
- [5. Future Enhancements](#future-enhancements)

---

## **2. Protocol**

### **Communication Protocol**
서버와 클라이언트 간 통신은 ASCII 기반의 텍스트 명령을 사용합니다. 각 명령은 명확한 역할을 가지고 있으며, 순차적으로 실행됩니다.

1. **Client Request**
   - 클라이언트는 서버에 요청을 보냅니다.
   - 사용 가능한 명령:
     ```
     START                  // 퀴즈 시작 요청
     ANSWER:<value>         // 질문에 대한 답변 전송
     END                    // 퀴즈 종료 요청
     ```

2. **Server Response**
   - 서버는 클라이언트의 요청에 응답합니다.
   - 응답 형식:
     ```
     QUESTION:<question_text>  // 질문 전달
     FEEDBACK:<Correct/Incorrect>  // 응답 결과
     SCORE:<final_score>           // 최종 점수
     ```

---

### **Protocol Example**
- **시작**:
  ```
  Client: START
  Server: QUESTION:What is 2 + 2?
  ```

- **응답 및 피드백**:
  ```
  Client: ANSWER:4
  Server: FEEDBACK:Correct
  ```

- **퀴즈 종료**:
  ```
  Client: END
  Server: SCORE:3
  ```

---

## **3. Architecture**

### **System Design**
클라이언트-서버 모델은 아래와 같은 구조로 설계되었습니다.

```
+-------------+              +-------------+
|   Client    |<-----------> |   Server    |
+-------------+              +-------------+
       |                           |
  Connect to Server         Wait for Client
       |                           |
Receive Questions         Send Questions
       |                           |
Send Answers        Evaluate Answers & Feedback
       |                           |
 Get Final Score          Send Final Score
```

### **Code Flow**
1. 서버가 실행되어 클라이언트 요청 대기.
2. 클라이언트가 서버에 연결하여 퀴즈 세션 시작.
3. 질문-응답-평가 과정 반복.
4. 최종 점수를 클라이언트에 전송 후 연결 종료.

---

## **4. How to Run**

### **Server**
1. 서버 코드를 컴파일:
   ```bash
   javac QuizServer.java
   ```
2. 서버 실행:
   ```bash
   java QuizServer
   ```

### **Client**
1. 클라이언트 코드를 컴파일:
   ```bash
   javac QuizClient.java
   ```
2. 클라이언트 실행:
   ```bash
   java QuizClient
   ```

### **Connection Details**
- **기본값**:
  - IP 주소: `localhost`
  - 포트 번호: `1234`
- **서버 정보 파일**(`server_info.dat`):
  - 클라이언트는 이 파일에서 서버의 IP와 포트 정보를 읽습니다.
  - 예:
    ```
    127.0.0.1
    1234
    ```

---

## **5. Sample Outputs**

### **Server Console**
```
Server started on port 1234
Waiting for a client...
Client connected: /127.0.0.1
Quiz session completed for client.
```

### **Client Console**
```
Connected to server at 127.0.0.1:1234
What is 2 + 2?
Your answer: 4
Correct!

Capital of France?
Your answer: Paris
Correct!

5 x 6?
Your answer: 35
Incorrect!

Final Score: 2
```

---

## **6. Future Enhancements**
- **다중 클라이언트 지원**:
  - 스레드풀(ThreadPool)을 사용하여 여러 클라이언트를 동시에 처리.
- **UI 추가**:
  - 텍스트 기반에서 GUI 기반으로 확장.
- **데이터베이스 연동**:
  - 퀴즈 데이터를 데이터베이스에 저장하여 더 많은 질문 제공.
- **네트워크 암호화**:
  - 통신 내용을 암호화하여 보안 강화.
