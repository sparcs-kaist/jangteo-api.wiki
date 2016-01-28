#Getting started
##Setting up node.js with nvm in OS X

**npm과 brew의 nvm은 더 이상 지원되지 않으므로 주의한다.**

다음 커맨드를 터미널에서 실행한다.

```shell
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.30.1/install.sh | bash
```

Node.js 4.2.6을 설치하고 이용하도록 설정한다.

```shell
nvm install 4.2.6
nvm use 4.2.6
```

Node.js 4.2.6를 default로 하고 싶다면 다음 커맨드를 이용한다.

```shell
nvm alias default 4.2.6
```

##Setting up node.js with nvm in Windows

[공식 사이트](https://nodejs.org/ko/)에서 4.2.6 LTS 버전을 설치한다.

##Deploying jangteo-api to localhost

- jangteo-api는 loopback.io로 만들어진 api server이다. strongloop를 설치해야한다.
```shell
npm install -g strongloop
```
- 글로벌로 설치하는 것이 찝찝하다면 [nodeenv](https://github.com/ekalinin/nodeenv)를 이용해보자.
- [jangteo-api](https://github.com/sparcs-kaist/jangteo-api/)를 clone받는다.
```shell
git clone https://github.com/sparcs-kaist/jangteo-api.git && cd jangteo-api
```
- dependency를 설치한다.
```shell
npm install
```
- 띄워보자.
```shell
slc run
```
- http://localhost:3000에 들어가면 아래와 같이 서버가 켜진 시간과 uptime이 JSON response로 온다.
```json
{"started":"2016-01-06T05:00:15.254Z","uptime":15.661}
```
- http://localhost:3000/explorer/에서 구현된 모델을 열람할 수 있다.