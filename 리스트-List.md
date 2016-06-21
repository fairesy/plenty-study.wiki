#### 정의    
       
리스트는 배열의 한계를 극뽁하기 위해 만들어진 자바 내장 자료형이다.     
(리스트는 언어별로 자료형이 다르기 때문에 자바를 기준으로 ArrayList로 알아본다.)
java.util.list 라이브러리에서 나오는 친구들이 있음.
    
import java.util.ArrayList;    
import java.util.LinkedList;    
import java.util.List;    
import java.util.Stack;    
import java.util.Vector;   
     
List listA = new ArrayList();   
List listB = new LinkedList();    
List listC = new Vector();    
List listD = new Stack();    



#### 왜 쓰는거니        
    
정의가 곧 이유 아니겟늬

#### 장단점    
    
앞서 배열의 한계를 극복하기 위해서 라고 했는데, 
먼저 크기를 정해야 하는 배열과는 달리, 리스트는 자유롭게 크기를 설정할 수 있다는 장점이 있다. 

#### 특성    
    
add    (arraylist 추가)
get    (특정 인덱스 값을 추출한다)
size    (arraylist의 사이즈를 int로 갖고 온다)
contains     (특정 단어가 있으면 true, 없으면 false를 가져온다.)
remove    (객체 또는 인덱스로 값을 지정하여 지운다)
    
구현으로 확인하는게 젤 좋으다.    
우선 복붙 하겠음    
    
```java
import java.util.ArrayList;
public class TestList {
    public static void main(String[] args) {
        ArrayList<String> pitches = new ArrayList<String>();
        pitches.add("138");
        pitches.add("129");
        pitches.add("142");

        System.out.println(pitches.get(1));
        System.out.println(pitches.size());
        System.out.println(pitches.contains("142"));

        System.out.println(pitches.remove("129"));
        System.out.println(pitches.size());
        System.out.println(pitches.remove(0));
    }
}
```    

선언할 때 우선 List로 하고 객체 생성때 자유롭게 바꿀 수 있다는 얘기적인 얘기