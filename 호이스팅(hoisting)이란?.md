호이스팅이란?    
인터프리터가 코드를 실행하기 전에 함수, 변수, 클래스 또는 임포트의 선언문을 해당 범위의 맨 위로 끌어올리는 것처럼 보이는 현상을 뜻함    
(출처:https://developer.mozilla.org/ko/docs/Glossary/Hoisting)

var는 선언, 초기화가 동시에 이루어지고,      
let, const는 선언 단계만 호이스팅 되기 때문에 실행 결과가 달라진다. 
※ 선언 → 초기화 → 할당 과정을 거침


```
console.log(name1) // undefined 출력 
var name1 = ‘자몽’ 

console.log(name2) // ReferenceError 에러출력
let name2 = ‘자몽’; 
```

자바스크립트 엔진은 코드가 로드될 때 실행 컨텍스트를 생성하고 그 안에 선언된 변수, 함수를 실행 컨텍스트 최상단으로 호이스팅합니다. 이러한 범위를 렉스컬 스코프라 합니다. (출처: [자바스크립트는 왜 프로토타입을 선택했을까](https://medium.com/@limsungmook/%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8%EB%8A%94-%EC%99%9C-%ED%94%84%EB%A1%9C%ED%86%A0%ED%83%80%EC%9E%85%EC%9D%84-%EC%84%A0%ED%83%9D%ED%96%88%EC%9D%84%EA%B9%8C-997f985adb42))




### 참고자료      
[자바스크립트는 왜 프로토타입을 선택했을까](https://medium.com/@limsungmook/%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8%EB%8A%94-%EC%99%9C-%ED%94%84%EB%A1%9C%ED%86%A0%ED%83%80%EC%9E%85%EC%9D%84-%EC%84%A0%ED%83%9D%ED%96%88%EC%9D%84%EA%B9%8C-997f985adb42)       
[프론트엔드 면접 문제 은행](https://velog.io/@wkahd01/%ED%94%84%EB%A1%A0%ED%8A%B8%EC%97%94%EB%93%9C-%EB%A9%B4%EC%A0%91-%EB%AC%B8%EC%A0%9C-%EC%9D%80%ED%96%89-HTML-%EC%A7%88%EB%AC%B8-%EB%8B%B5%EB%B3%80)     
https://github.com/baeharam/Must-Know-About-Frontend/blob/main/Notes/javascript/hoisting.md       
https://developer.mozilla.org/ko/docs/Glossary/Hoisting       
  