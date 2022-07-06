처음에 button, text 등의 태그에 따로 prop을 받아서 글자를 넘겨줬는데

`<Button prop='버튼' />`  

`function component Button({ prop }) {`  
   `return (`  
       `<button>{prop}</button>`  
   `)`  
`}`  

처음에 위와같이 받아서 글자들을 나타냄 하지만 children을 알고 나서는 밑에처럼 변경했습니다.

`<Button>버튼</Button>`  

`function component Button({ children }) {`  
   `return (`  
       `<button>{ children }</button>`  
   `)`  
`}`  

이런식이 많은 사람들이 사용하기도 하고, 불필요하게 prop을 따로 생성해주지 않아도 되고 보기에도 한눈에 훨씬 와닿았습니다