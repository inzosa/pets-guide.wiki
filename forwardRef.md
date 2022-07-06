html 엘리먼트에 접근하기 위해서 처음에 useRef를 사용해서 자식컴포넌트에 props로 넘겨주는데 계속해서 오류가 났다.
(Warning: Input: `ref` is not a prop. Trying to access it will result in `undefined` being returned. If you need to access the same value within the child component, you should pass it as a different prop.)

위와 같은 오류가 뜨는데 ref는 prop이 아니라서 undefined로 설정이 되버림
그래서 ref 대신에 ref1 이런식으로 prop을 넘겨줘야 하는데 보기도 불편하고 개인적으로 useRef를 쓴다는 느낌을 안받음.

그래서 사용한게 forwardRef() 함수를 사용했습니다.
ref를 받는 자식컴포넌트 함수를 forwardRef() 함수로 감싸주면 문제가 해결된다.