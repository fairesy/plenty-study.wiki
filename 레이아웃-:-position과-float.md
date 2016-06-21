#### CSS 레이아웃
CSS에서는 `position`프로퍼티를 사용해 각 요소의 위치를 제어해, 전체 문서의 레이아웃을 잡을 수 있다.    
다른 방식으로는, `float`를 사용해 배치할 수도 있다. 
>
**1 position 프로퍼티**    
  - static
  - relative
  - absolute
  - fixed    

>**2 float**

#### position : static
position값을 따로 지정하지 않을 경우, 기본 값은 **static**이다. 

#### position : relative
기본적인 흐름대로 배치하되, 오프셋 값(top, left 등)을 적용할 수 있게 된다. 즉, 
요소가 정상적인 흐름(static)에 있었을 경우의 위치를 기준으로 요소를 이동한다.     
먼저, `position : relative;`로 이 요소는 상대적인 위치를 가지게 할거다-하고 알려준 다음, 오프셋 프로퍼티(top, bottom, left, right)로 얼만큼씩 이동시킬 것인지를 정해준다. 
```css
/*위에서 20px, 왼쪽에서 20px 떨어진 곳에 위치시키겠다!*/
.relative{
  position : relative;
  top : 20px;
  left : 20px;
}
```
>오프셋 프로퍼티의 값은 px, %, em 단위로 지정한다.     

#### position : fixed
고정(fixed) 엘리먼트는 뷰포트(viewport)에 상대적으로 위치가 지정되는데, 이는 페이지가 스크롤되더라도 늘 같은 곳에 위치한다는 뜻이다. relative와 마찬가지로 오프셋 프로퍼티(top, bottom, left, right)가 사용된다.

#### position : absolute 
absolute는 뷰포트에 상대적으로 위치가 지정되는 게 아니라 가장 가까운 곳에 위치한 조상 엘리먼트에 상대적으로 위치가 지정된다는 점을 제외하면 fixed와 비슷하게 동작한다. **위치가 지정된** 가까운 부모 엘리먼트가 없을 경우, 문서 본문(document body)을 기준으로 위치가 정해지게 된다. **위치가 지정된**이라는 것은 `static`이 아닌 position값이 지정되어 있는 것을 말한다.    
보통은 기준이 되는 부모 엘리먼트에 `position : relative;`를 지정해두고, 그 안에서 각각의 자식요소들을 `position : absolute;`로 위치시킨다. 
![Imgur](http://i.imgur.com/zIHnY8K.png)

#### float
레이아웃을 잡는 데 사용하는 또 하나의 CSS 프로퍼티는 바로 float이다. 원래 float은 다음과 같이 이미지 주위를 텍스트로 감싸기 위해 만들어졌다.
![Imgur](http://i.imgur.com/zq0YLrT.png)

다단 레이아웃을 잡을 때 사용하는 경우가 많다. 박스가 주루룩 아래로 배치되는 것이 아니라 옆으로 나란히 배치되는 레이아웃. 
```css
div{
    width: 200px;
    float: left;
    border: 2px solid #FDC72F;
}
```
![Imgur](http://i.imgur.com/TIWydOB.png)

그런데 여기에서 네 번째 단락이 이상하게 위치된다. 원래 기대했던 것은 

>1 2 3     
>4 5 6    

인데, 2번째 단락이 4번째 단락이 왼쪽으로 가는 것을 막는 것이다. 이러한 문제를 해결하기 위해 일반적으로 쓰는 방법이 **clear**프로퍼티를 쓰는 것이다. 

#### clear : float 제거하기
`clear`프로퍼티로는 `left`, `right`, `both`, `auto`를 적용할 수 있다. 

`clear : left;`라고 지정할 경우, 박스의 왼쪽에 다른 요소가 위치하지 못하게 하는 효과를 얻을 수 있다. 
```css
.clear{
  clear : left;
} 
```
위의 예에서 4번째 단락에만 `float : left`를 적용할 경우, 4번째 단락 왼쪽에 다른 요소가 위치할 수 없게 되기 때문에 의도했던 레이아웃을 잡을 수 있게 된다. 
![Imgur](http://i.imgur.com/ySRyvZp.png)

같은 방식으로 박스의 오른쪽을 비우거나, 양쪽을 다 비울 수도 있다. 

#### clearfix 핵 : float 부모 요소의 문제점 해결책

clearing은 두 가지 경우에 필요하다.
- 1) float요소의 높이가 non-float요소보다 클 때
- 2) 부모 요소가 float 요소들만을 포함할 때 

2)의 경우, 부모 요소가 float 요소들만들 포함한다면 일부 브라우저는 부모 요소의 높이를 0픽셀로 처리한다...! 그래서 본문 레이아웃을 float를 사용해서 다단 레이아웃으로 잡고 그 아래에 footer가 오도록 한다고 하면 흔히 이런 문제가 생긴다. 
![Imgur](http://i.imgur.com/rvNbxh1.png)
float요소들을 가지고 있는 부모 요소의 높이 0픽셀인줄 알고 footer가 저렇게 위로 가는 것이다. 이러한 문제를 해결하기 위한 것이 **clearfix 핵**이라 불리는 방법이다.    

가장 간단하게는 부모 요소에 **overflow : auto;**를 적용한다. 
```html
<main class="clearfix">
  <div>Lorem ....</div> *6
</main>
<footer></footer>
```
```css
.clearfix{
  overflow : auto;
}
```
![Imgur](http://i.imgur.com/AgJWeD6.png)

clearing은 여러 방식으로 가능하다. 
```css
.clearfix:before, .clearfix:after { 
  content: "";
  display: table; 
}
.clearfix:after {
  clear: both; 
}
.clearfix {
  zoom: 1; /* IE6&7 */ 
}
```
이런 복잡한 방식도 있음....

혹은 이제는 별로 권장하지 않지만, float요소들 다음에 오는 요소(footer같은, 문제가 되는 요소)에 clear속성을 줘서 해결하는 방법도 있다. 
그러니까
```css
footer{
  clear:both;
}
```
로 해도 원하는 결과를 얻을 수 있다. 
다만 이건 요소들의 순서가 좀 바뀐다거나 하면 문제가 될 수 있음. 

[참고링크1](http://aboooks.tistory.com/328)
[참고링크2](https://css-tricks.com/snippets/css/clear-fix/)

#### 참고
[CSS 레이아웃을 배웁시다](http://ko.learnlayout.com/position.html)