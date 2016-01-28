# Create new test

## Testing is important!

테스팅은 중요하다. 그래서 [mocha.js](https://github.com/mochajs/mocha)를 연동해놨다.

## Install mocha.js

다음을 이용하여 mocha를 global로 설치한다.
```shell
npm install -g mocha
```

## How we test?

프로젝트의 홈 디렉토리에서 `mocha`를 쳐보자!

## How we create test?

[예제](https://github.com/sparcs-kaist/jangteo-api/blob/71d99af/test/test.js)를 참고하자.

프로젝트의 `test/`디렉토리에 파일을 하나 만들고, should를 require한다.
```javascript
var should = require('should')
```

테스트 하고싶은 모듈을 골라 require하고, 아래와 같이 unit test를 짜보자.

```javascript
describe('something', function() {
  it('should work like that', function() {
    (some_function()).should.not.be.equal(42);
  }
}
```

assertion은 [should.js](https://github.com/shouldjs/should.js)의 문법을 따라서 작성하면 된다.
