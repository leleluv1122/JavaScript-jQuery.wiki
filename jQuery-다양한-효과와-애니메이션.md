# 효과 및 애니메이션 메서드 
 문자 객체를 보이게 했다가 안 보이게 하려면 스타일(CSS)의 display 속성을 이용해야 한다.

## 효과 메서드
 효과(Effect) 메서드에는 선택한 요소를 역동적으로 숨겼다가 보이게 만드는 기능을 가진 메서드가 있다.

 **효과 메서드 종류**
  - 숨김 
    - hide() : 요소를 숨긴다.
    - fadeOut() : 요소가 점점 투명해지면서 사라진다.
    - slideUp() : 요소가 위로 접히며 숨겨진다.
  - 노출
    - show() : 숨겨진 요소가 노출된다.
    - fadeIn() : 숨겨진 요소가 점점 선명해진다.
    - slideDown() : 숨겨진 요소가 아래로 펼쳐진다.
  - 노출, 숨김
    - toggle() : hide(), show() 효과를 적용한다.
    - fadeToggle() : fadeIn(), fadeOut() 효과를 적용한다.
    - slideToggle() : slideUp(), slideDown() 효과를 적용한다.
    - fadeTo() : 지정한 투명도를 적용한다.

### 효과 메서드의 기본형
 효과 메서드는 효과 소요 시간, 가속도, 콜백 함수를 인자값으로 전달할 수 있다.
```
$("요소 선택").효과 메서드(효과 소요 시간, 가속도, 콜백 함수);

1. 효과 소요 시간
 방법1: "slow", "normal", "fast"
 방법2: 1.000(1초), 500(0.5초)

2. 가속도
 방법1: "swing" 시작과 끝은 느리게, 중간은 빠른 속도로 움직인다. 
 방법2: "linear" 일정한 속도로 움직인다.

3. 콜백함수
 노출과 숨김효과가 끝난 후 실행할 함수 / 생략 가능

$("#box").slideUp(2000, "linear", function() {
   alert("hello");
});
```

### fadeTo() 메서드
```
$("요소 선택").fadeTo(효과 소요 시간, 투명도, 콜백 함수);
```

## 동작을 불어넣는 애니메이션 메서드
 애니메이션 메서드를 적용하면 스타일을 적용한 요소를 움직이게 할 수 있다.

### animate() 메서드
 animate() 메서드를 이용하면 선택한 요소에 다양한 동작(motion) 효과를 적용할 수 있다. 예를 들어 요소를 앞으로 이동시키거나 점차 커지게 하는 등 다양한 동작을 적용할 수 있다.

```java
$("요소 선택").animate({스타일 속성}, 적용 시간, 가속도, 콜백 함수)
```

ex
```html
<script>
$(function(){
	$(".btn1").on("click", function( ) {
		$(".txt1").animate({
			marginLeft:"500px",
			fontSize:"30px"
		},
		2000, "linear", function( ) {
			alert("모션 완료!"); 
		});
	});
</script>
<style>
	.txt1{background-color: aqua;}
</style>
```