![자료구조 분류](http://cfile25.uf.tistory.com/image/23202B4C53FDC5600C74C3)
![array](http://2.bp.blogspot.com/-R51P_y52vCM/TdE2DRCLt6I/AAAAAAAAAG4/yoPfEOLIhso/s1600/one_diamentional-array.gif)
### 배열Array이란
선형자료구조인 리스트List의 구현방식 중 하나. 다른 하나는 연결리스트(링크드리스트)이다. 
자료구조 중 가장 단순한 형태로, **같은 타입**의 변수 여러개를 **순서대로** 한 묶음으로 묶는다. 따라서 배열은 index와 그 index에 해당하는 데이터로 구성된다(그리고 데이터의 타입). 

### 무어시 좋은가
- 하나의 데이터만을 담는 **변수**에 비해 많은 데이터를 담을 수 있다는 장점이 있다.  
- index를 가지고 접근할 수 있기 때문에, 배열에 담긴 특정 데이터에 접근할 때 별도의 과정 없이 바로 접근할 수 있다.(random access가 가능하다)

### 무어시 별로인가
- 배열은 원칙적으로 선언할 때 크기를 지정해주어야 한다. 그리고 지정된 크기는 이후에 바꿀 수 없다. 따라서 배열의 크기보다 데이터가 커지는 경우는 넘치는 데이터를 저장할 수 없는 문제가 있다. = 가변적인 데이터를 담기에는 적절하지 못하다.
- 삽입/삭제 등의 작업이 이루어질 때 인덱스 전체를 미루거나 당겨야 하기 때문에 비효율적이다. 

```java
//Java에서의 array
int[] numbers = new int[10];
```

```javascript
//Javascript에서의 array
var numbers = [];
var numbers = new Array();
```

하지만 Javascript에서는 이러한 룰들이 다 무시된닿ㅎㅎㅎㅎ 데이터 타입도 여러개가 섞일 수 있고, 크기도 얼마든지 가변적으로 사용할 수 있다. 