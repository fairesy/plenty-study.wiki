#### 정의
![queue](http://cfile28.uf.tistory.com/image/2170CA4D557A86B117B3F7)    
**큐 Queue**는 데이터의 삽입이 한쪽 끝(뒤 rear)에서 이루어지고, 삭제는 다른 쪽 끝(앞 front)에서 이루어지는 리스트이다. 가장 흔히 가게의 카운터 앞에서 사람들이 한 줄로 서서 기다리는 걸 생각하면 된다. 먼저 온 사람이 먼저 일을 본다. 즉, 큐는 선입선출(FIFO, First In First Out) 리스트이다. 같은 말로 후입후출(LILO, Last In Last Out)이라 부르기도 한다. 

#### 왜 쓰니?
데이터의 순서를 유지해야 할 때에 유용하게 쓰일 수 있다. 우선순위가 같은 작업들을 순서대로 처리해야 한다거나(자바스크립트 이벤트 큐도..), 매표소의 줄처럼 먼저 온 순서대로 서비스를 받는 어떤 모델을 구현한다거나 하는 상황들. 

#### 장단점

#### 특성
큐의 주된 연산에는 
- EnQueue : 큐의 끝rear 에 데이터 삽입
- DeQueue : 큐의 앞front 에서 데이터 삭제     

가 있다. 

- 데이터를 읽는 peek 연산도 있다. 

빈 큐에서 Dequeue를 하려고 하면 **underflow** 예외가, 꽉 찬 큐에 EnQueue하려고 하면 **overflow** 예외가 난다. 

#### and 구현
- **배열**로 구현    
스택처럼 배열로 큐를 구현할 수 있다. 하지만 다음과 같은 문제가 있다. 
![Imgur](http://i.imgur.com/8HrQVnI.png)    
즉, rear가 움직이지 않기 때문에 한번 가득찬 큐는 dequeue를 반복하면 큐의 앞공간이 비는데도 그 공간을 사용할 수 없게 된다. 

이러한 문제를 해결하기 위해 보통 **원형 배열**로 구현한다. 

- **원형 배열**로 구현 : **Circular Queue** 
```java
public class ArrayQueue {
  private int front;
  private int rear;
  private int capacity;
  private int [] array;

  //가장 처음에는 front, rear 모두 -1을 가리켜서 큐가 비어있다는 것을 나타낸다. 
  private ArrayQueue (int size){
    capacity = size;
    front = -1;
    rear = -1;
    array = new int[size];
  }

  public static ArrayQueue createQueue(int size){
    return new ArrayQueue(size);
  }

  public boolean isEmpty(){
    return (front == -1);
  }

  public boolean isFull(){
    return ((rear+1)%capacity == front);
  }

  public int getQueueSize(){
    return ((capacity-front+rear+1)%capacity);
  }

  public void enQueue(int data){
    if(isFull()){
      throw new QueueOverflowException("Queue Overflow");
    }else{
        rear = (rear+1)%capacity;
        array[rear] = data;
        if(front == -1){
          front = rear;
        }
    }
  }

  public int deQueue(){
    int data = null;
    if(isEmpty()){
      throw new EmptyQueueException("Queue underflow");
    }else{
      data = array[front];
      if(front == rear){
        front = rear - 1;
      }else{
        front = (front+1)%capacity;
      }
    }
    return data;
  }
}
```

- 연결 리스트로 구현

#### 우선순위 큐
  

#### 참고
http://www.logonluv.com/2015/02/datastructure-queue.html
