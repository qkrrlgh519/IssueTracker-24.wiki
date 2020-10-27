# 1. 리액트를 왜 쓰는가?

### 1. React.createClass → Class → Hooks 변화 (클래스 → 함수형)

### 2. 사용자 인터페이스를 만들기 위한 JavaScript 라이브러리

- 라이브러리라기 보다는 프레임워크 같다.

### 3. 그래서 왜 쓰는가?

- 사용자 인터페이스(화면) 을 편리하게 만들기 위해서
- SPAs : 화면 깜빡임 없이 자연스럽게 넘어간다.
- 모바일 화면으로 봤을 떄도 상당히 자연스럽다. (앱과 비슷한 느낌)
- UI / UX를 향상시킬 수 있다. (웹 보다 앱이 UX가 좋은데 그거를 웹에도 구현할 수 있게 해준다.)
- 데이터 처리를 쉽게 할 수 있다. (페이스북이 리액트를 만든 이유, 페이스북같이 큰 사이트에서는 데이터와 화면을 일치시키는 것이 많이 어려워서 리액트를 만들었다.)
- 재활용 가능한 웹 컴포넌트 (중복되는 게 엄청 많다. 퍼블리싱을 할떄 템플릿 엔진을 쓰지 않으면 중복이 정말 많이 발생한다. 그래서 유지보수도 어렵다.)

### 4. 정리

- UX가 좋아진다. (웹에서 앱과 같은 UX를 만들 수 있다.)
- 데이터와 화면을 일치시키는 게 매우 좋아진다.
- 재사용가능한 컴포넌트로 중복되는 요소들을 하나로 묶어줄 수 있다. (유지보수도 좋아진다.)

### 5. 컴포넌트로 만드는 사고방식을 정립하는 것이 중요하다.

<br/>

# 2. 첫 리액트 컴포넌트

- 리액트는 기본적으로 자바스크립트이다. 그래서 js 파일이다.

### 1. #root에 리액트를 넣을 것이다.

- id="root'인 div 태그 하나가 필요하다.
- 리액트가 라이브러리 또는 프레임 워크이기 때문에 기존의 스크립트를 조금 작성해야한다.

```html
<script crossorigin src="https://unpkg.com/react@16/umd/react.development.js'></script>
<script crossorigin src="https://unpkg.com/react-dom@16/umd/react-dom.development.js'></script>
```

- 첫 번째 스크립트 (react) : react가 동작하는 핵심적인 코드
- 두 번째 스크립트 (react-dom) : react 코드를 web에 붙여주는 역할을 하는 코드
- 실제 배포할 때는 첫 번째 스크립트의 "react.development.js"를 "react.production.js"로 바꾸면 된다.

### 2. 컴포넌트 생성

```jsx
const e = React.createElement;
class LikeButton extends React.Component{
	constructor(props){
		super(props);
	}
	
	render(){
		return e("button", "null", "Like); //<button>Like</button>
	}
}
...
ReactDOM.render(e(LikeButton), document.querySelector("#root"));
```

- React 안에 Component가 들어있어서 그거를 상속해서 컴포넌트를 생성한다.
- constructor에 대한 설명은 생략
- render는 컴포넌트를 어떻게 화면에 표시할 것인지 결정해주는 메서드
- 위의 class 코드는 저런 컴포넌트를 만들겠다고 정의한 것이다.
- ReactDOM은 정의한 컴포넌트를 실제로 구현한다. 즉, 실제로 렌더링 해주는 것이다.
- ReactDOM의 render함수를 이용해서 element를 생성한다.

<br/>

# 3. HTML 속성과 상태 (state)

- 기본적으로 react는 컴포넌트들을 렌더링 할 root가 1개 필요하다.

### 1. button에 onClick 달기

```jsx
...
render() {
	e('button', { onClick: () => {console.log("Clicked");}}, 'Like');
	//<button onClick="() => {console.log("Clicked")}" type="submit">Like</button>
}
```

- html 속성들을 객체 형식으로 e 함수의 2번째 인자로 적어주는 것이다.
- html 속성을 JavaScipt로 표현할 때는 camel case로 표현해야한다.

### 2. 컴포넌트의 강점 : 상태 (state)

- 상태는 바뀌는 부분, 바뀔 수 있는 부분이다.
- ex) Like : Liked
- 상태는 constructor 안에 적어준다.

```jsx
...
constructor(props){
	super(props);
	this.state = {
		liked: false,
	}
}
return e(
	"button",
	{onClicked: () => {this.setState({liked: true})}, type:'submit'},
	this.state.liked === true ? "Liked" : "Like",
);
```

- 리액트 개발에 도움이 되는 plugin이 있다.
- 3번째 인자는 content 부분이다.

### 3. 정말 놀랍게 생각해야 할 것은 상태가 바뀌면 화면이 저절로 바뀐다는 것이다.

- 원래는 직접 바꿔줬어야 한다.
- 근데 리액트는 생성자 안에 넣어준 상태를 바꾸면 알아서 text가 바뀐다.
- 상태를 데이터라고 생각하고, render하는 부분을 화면이라고 가정한다면 리액트가 데이터와 화면을 일치시켜주는 것이다.
- jQuery도 써보고 react도 써보면 react가 얼마나 좋은지 알게 될 것이다.

<br/>

# 4. JSX와 바벨(babel)

### 1. JSX

- render 안의 코드가 정말 비효율적이라는 것을 개발자들이 깨닫고 새로운 해답을 만들었다.
- 위의 코드를 개선해서 태그를 쓰는 방식으로 배려를 해줬다.

```jsx
render() {
	return 
		<button
			onClick={() => {this.setState({liked: true})}}>
			{this.state.liked === true ? 'Liked' : 'Like'}
		</button>;
]
...
ReactDOM.render(<LikeButton />, document.querySelector('#root'));
```

- 그런데 JavaScript에서 이렇게 HTML 태그를 쓴다는 게 말이 안된다. 여기서 문제가 발생한다.
- 그래서 이것을 지원해주는 문법이 있는데 그 문법을 지원해주기 위해서는 바벨을 써야한다.
- 바벨이란 최신 문법과 실험적인 문법을 JavaScript에서 쓸 수 있게 해주는 도구이다.

### 2. 바벨(babel)

```html
<script src="http://unpkg.com/babel-standalone@6/babel.min.js"></script>
```

- 위의 한 줄을 추가해주고, script 태그에 type="text/babel">을 추가해준다.

```html
<script type="text/babel">
	...
</script>
```

- 이러면 JavaScript 안에서 html 태그 문법을 쓸 수 있게 된다.

### 3. JSX (2) (JS + XML)

- JavaScript 안에 HTML을 사용하는 문법을 얘기한다.
- javascript와 xml이다. html 보다는 xml에 더 가깝다.
- JSX는 닫는 괄호를 꼭 해줘야 한다. (이런 특성 떄문에 html 보다는 xml이다.)

```jsx
<button
	onClick={() => {this.setState({liked: true})}}>
	{this.state.liked === true ? 'Liked' : 'Like'}
</button>;
```

- context 부분에 중괄호로 감싸주면 그 안에서 JavaScript를 쓸 수 있다.

### 4. babel (2)

- babel이 JSX 문법을 createElement 문법으로 바꿔주는 거다.

### 5. Component

```jsx
 ReactDOM.render(<div><LikeButton /><LikeButton /><LikeButton /></div>);
```

- 컴포넌트이기 때문에 위와 같이 코드를 작성해도 그 안의 내용물들이 그대로 똑같이 복사가 되서 이렇게 원하는 갯수만큼 만들어줄 수 있다.
- 컴포넌트의 장점!!

```jsx
ReactDOM.readner(<div>
	<button onClick={onClick}>Like</button>
	<button onClick={onClick}>Like</button>
	<button onClick={onClick}>Like</button>
	<button onClick={onClick}>Like</button>
</div>);
```

- 원래는 이렇게 했어야 했던 것이다. 예전에는 각각의 하나를 다 바꿔줘야 했었다. 이것이 바로 재사용성이다.
- 같은 컴포넌트라도 내용이 조금씩 다른데 이런 부분이 재사용성이다.

<br/>

# 5. 첫 번째 Q&A

### 1. JSX는 다 createElement라고 보면된다. babel이 바꿔주기 때문에 우리는 편하게 쓸 수 있다.

### 2. state는 무엇일까?

- 변하는 부분과 안 변하는 부분을 구별해봐라
- 변하는 부분은 다 state로 만든다고 보면 된다. 즉, 바뀌는 부분

<br/>

# 6. 구구단 리액트로 만들기

### 1. 바뀌는 것을 구별해서 state인 것을 알아내는 것이 정말 중요하다.

- 즉 바뀌는 부분을 state로!!

### 2. render 함수의 return의 style 차이

- return (); 이렇게 괄호를 해주면 태그의 위치가 정렬이 된다.

### 3. tag 사이의 contents에 {}를 넣으면 이 안에는 JavaScript 코드를 쓸 수 있다.

### 4. 안 바뀌는 내용들은 HTML tag로 넣어도된다.

- JSX는 xml이기때문에 꼭 닫는 tag를 넣어야 한다.

### 5. <input value={this.state.value} ... />

- 원래는 input에 값을 쳤을 때, 자동으로 쳐지면 편하긴 한데 그러면 지금 내가 뭘 치고 있는지 관리하기도 힘들기 때문에 state로 관리하는 것이다.

<br/>

# 7. 클래스 메서드

### 1. 기본 이벤트 핸들러

- onChange, onClick, onSubmit, onLoad, inInput, onBlur

### 2. JSX와 JavaScript를 혼용해서 쓰지마라

- 따로 함수로 분리해서 가져와서 써라

### 3. 정리

- 변할 것들을 다 state로 만들어준다.
- 변할 것들 위치에 state를 잘 넣어준다.
- input은 value를 state로 관리해서 직접 value를 바꿔줘라 (이제부터 변하는 부분은 개발자가 완전히 컨트롤 하는 것이다.)
- 바뀔 부분을 개발자가 정확히 컨트롤 해줘야 한다.
- 컴포넌트를 재사용해서 <GuGuDan /> <GuGuDan /> <GuGuDan /> 이렇게 같은 컴포넌트를 여러번 작성하면 각각의 컴포넌트는 자신만의 state를 가진다. 이럼으로써 중복을 엄청 제거했다.

<br/>

# 8. Fragment와 기타 팁들

### 1. 왜 <div>로 한번 감싸줬는가?

- 안 감싸주면 에러가 발생한다
- react의 단점인데 제일 상단에 #root로 감싸준 것처럼 컴포넌트도 항상 div로 감싸줬어야 했다.
- 이 단점으로 인해서 발생하는 문제는 쓸데없는 div가 하나 감싸고 있다. 실제 css를 적용할 때 방해가 된다.

### 2. 개선이 되었다. <> </> 빈 태그로 감싸주면된다.

- 이거는 babel이 처리를 못해줘서 일단 보류

### 3. 다른 개선법 <React.Fragment> 태그로 감싸준다.

- <React.Fragment> </React.Fragment>

### 4. () 그룹 연산자

- 있으나 마나 하는데 우선순위를 높이는 장점이 있다.

### 5. onSubmit, onChange 같이 직접 만든 함수는 Arrow Function을 써야한다.

- this가 달라진다.

### 6. constructor가 없어도 동일하게 동작한다.

<br/>

# 9. 함수형 setState

### 1. setState

```jsx
this.setSTate({
	result: '정답: ' + this.state.value,
	first: Math.ceil(Math.random() * 9),
	second: Math.ceil(Math.random() * 9),
	value: '',
});
```

- setState에 바꾸고 싶은 state를 넣으면 되는데
- 현재 경우는 현재 값 즉, this.state.value를 쓰고 있다.

### 2. setState에 함수를 넣고 return을 한다.

- 많이 쓰이니까 잘 알아둬야한다.

```jsx
this.setSTate((prevState) => {
	return {
		result: '정답: ' + prevState.value,
		first: Math.ceil(Math.random() * 9),
		second: Math.ceil(Math.random() * 9),
		value: '',
	};
});
```

- 함수를 넣으면 좋은 점이 이전 state값을 가져올 수 있다.
- prevState는 바꾸기 이전의 state값이 들어있다.

### 3. counter 예제

- 버튼 클릭시 1씩 올린다.

```jsx
this.setState({
	value: this.state.value + 1,
});
this.setState({
	value: this.state.value + 1,
});
this.setState({
	value: this.state.value + 1,
});
```

- setState를 연달아 쓸 수 있다.

### 4. setState는 비동기이다.

- 그래서 예상과 다르게 동작할 수 있다.

### 5. [원칙] 예전 state값으로 새로운 state값을 만들 떄 함수를 리턴해주는 함수를 쓰자.

```jsx
this.setState((prevState) => {
	return {
		value: prevState.value + 1
	};
});
```

<br/>

# 10. ref

- 리액트가 알아서 컴포넌트들의 값을 update해주는데 우리가 input 태그에 focus를 쓰고 싶다.
- 리액트 안에서 리액트가 이 화면을 컨트롤 할 수 있게 해주는 게 좋다.
- 리액트가 화면을 만들어 준다고 생각을 하고 개발자는 데이터만 바꿔주는 것이다.
- 즉, 리액트를 믿고 개발자는 데이터만 조작하는 것이다.
- 그래서 document 이런거 쓰지 않는다.

### 1. input에 focus를 하고 싶다.

```jsx
input;
...
<input ref={(c) => { this.input = c; }}
...
this.input.focus();
```

- ref를 써서 함수를 하나 넣어준다. (아무거나 넣어도 상관 X)
- 딱히 이해는 필요 없고, 외우면 된다.

### 2. DOM에 직접 접근을 하고 싶다면 ref를 이용해서 접근을 할 수 있다.

### 3. state를 바꿨을 때 일어나는 현상

- 중요한 것은 setState 함수를 호출할 때 render 함수가 재실행되는 구나를 알아야 한다.
- 이게 중요한 이유는 render를 너무 많이하면 느려진다. 그래서 나중에 성능 최적화할 때 정말 중요하다.
- 그래서 render 함수 안에 함수를 직접 구현하면 성능이 많이 떨어진다. render를 할때마다 그 함수를 계속 생성하는 게 되니까 그래서 함수를 따로 분리해야하는 것이다.

### 4. 함수를 바깥으로 빼는 이유는 render가 너무 자주 실행되기 때문이다.