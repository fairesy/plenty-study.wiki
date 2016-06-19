스택은 영어로 '더미', '쌓아올림'을 뜻한다.

그림으로 그리면 다음과 같다. 

![stack](http://cfile6.uf.tistory.com/image/115B034250844B3F283C88)

얘의 특성은 LIFO라는 점이다. 제일 먼저들어가는 애가 가장 늦게 나오고, 제일 늦게 들어가는 애가 가장 빨리 나온다는 것.    
그리고 활동반경은 TOP이다. 여기를 기준으로 대부분의 동작이 진행된다. 한쪽에서만 일어나는 것인것.      
여기서 TOP은 가장 위의 데이터를 가리키는 애다.     

[동작목록]

(1) 삽입 (PUSH) - Top의 값이 1 증가, 새로운 데이터가 가장 위에 삽입된다.    
(2) 삭제, 추출 (POP) - Top이 가리키고 있는 데이터를 삭제하고, top의 값이 1 감소된다.     
(3) 읽기 (PEEK) - Top이 가리키고 있는 데이터를 읽어온다. 

JAVA에서는 구현방법이 2가지가 있다. 

 (1) 배열을 이용한 구현 

![stack in array](http://www.cs.uwec.edu/~stevende/cs245/labs/lab04-StackQDS/stackQds_files/image004.gif)

Code-
```java
public class ArrayStack {
	private int top;
	private int maxSize;
	private Object[] stackArray;

	// 배열 스택 생성, 스택의 최대 크기로 생성
	public ArrayStack(int maxSize) {

		this.maxSize = maxSize;
		this.stackArray = new Object[maxSize];
		this.top = -1;
	}

	// 스택이 비어있는지 체크
	public boolean empty() {
		return (top == -1);
	}

	// 스택이 꽉찼는지 체크
	public boolean full() {
		return (top == maxSize - 1);
	}

	// 스택에 item 입력
	public void push(Object item) {

		if (full())
			throw new ArrayIndexOutOfBoundsException((top + 1) + ">=" + maxSize);

		stackArray[++top] = item;
	}

	// 스택의 가장 위의 데이터 반환
	public Object peek() {

		if (empty())
			throw new ArrayIndexOutOfBoundsException(top);

		return stackArray[top];
	}

	// 스택의 가장 위의 데이터 제거
	public Object pop() {

		Object item = peek();

		top--;

		return item;
	}
}
```
 (2) 연결 리스트를 이용한 구현

![stack in linked list](http://flylib.com/books/2/264/1/html/2/images/fig19-2.jpg)

```java
public class ListStack {
	private Node top;

	// 노드 class 단순연결리스트와 같다.
	private class Node {

		private Object data;
		private Node nextNode;

		Node(Object data) {
			this.data = data;
			this.nextNode = null;
		}
	}

	// 생성자, stack이 비어있으므로 top은 null이다.
	public ListStack() {
		this.top = null;
	}

	// 스택이 비어있는지 확인
	public boolean empty() {
		return (top == null);
	}

	// item 을 스택의 top에 넣는다.
	public void push(Object item) {

		Node newNode = new Node(item);
		newNode.nextNode = top;
		top = newNode;

	}

	// top 노드의 데이터를 반환한다.
	public Object peek() {
		if (empty())
			throw new ArrayIndexOutOfBoundsException();
		return top.data;
	}

	// top 노드를 스택에서 제거한다.
	public Object pop() {

		Object item = peek();
		top = top.nextNode;
		return item;
	}
}
```

왜 쓰니?
쓰는 데는 다음과 같다고 한다. 
(1) 역순 문자열 만들기
(2) 시스템 스택 (확실히 OS내에선 여러 번 쓰는 듯 하다)
(3) 수식의 후위 표기법 전환
(4) 괄호 검사 (), {}, [] (를 넣어놓고, )가 나올때까지 POP을 안하는 것. 문장완료후 스택에 뭐가 있으면 오류.

요래서 쓴다고 한다. 

장단점
스택 자체의 장단점 보다는, 스택을 구현할 때 array, linked list로 사용할 때의 장단점이 있음.    
(스택은 프로그래밍 언어에서 따로 구현하고 있지 않기 때문에 스택 자체의 장단점을 따지기 어려움)
배열로 하면 - 용량이 제한되지만 구현이 비교적 간단함    
연결 리스트로 하면 - 용량이 자유롭지만 구현이 귀차늠(비교적 복잡함)    

참고

http://muckycode.blogspot.kr/2015/01/stack.html
http://warmz.tistory.com/entry/%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0-%EC%8A%A4%ED%83%9DStack-%EB%A7%81%ED%81%AC%EB%93%9C%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EA%B8%B0%EB%B0%98
http://djeong.kunsan.ac.kr/teaching/07.01.spring.DataStructure/07-Stack.pdf