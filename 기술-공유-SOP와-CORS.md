# CORS 에러는 사실 SOP 위반 문제이다.

## SOP란?

Same Origin Policy의 약자로, 동일 출처의 요청의 응답만 읽어올 수 있도록 하는 정책이다.

이는 클라이언트 사이드 웹 서비스 보안에서 중요한 요소인데, 이유는 다음과 같다.

<br/>

> 👿 악의적 목적을 가진 웹 사이트를 접속했을 때, 해당 사이트에서 자바스크립트를 이용하여 다른 웹 사이트로 요청을 보낼 수 있다.

> ⚠️ 이때 현재 브라우저에 저장되어 있는 쿠키 정보가 함께 전송되기 때문에, SNS의 경우 자동 로그인이 설정되어 있다면 게시글 추가, 삭제, 조회 등 어떠한 요청이든 보낼 수 있게 된다.

<br/>

이러한 문제를 해결하기 위해 같은 Origin일 경우에만 허용을 하도록 하는 정책이 SOP이다.

여기서 같은 Origin 이란? protocol, host, port 번호가 모두 동일한 경우 같은 Origin 이라고 한다.

<img src="https://user-images.githubusercontent.com/44913775/208280807-0943a346-ec4c-4685-a86b-a565a95d36e8.png" width="600px" />

출처 : https://velog.io/@rokwon_k/Web-CORS

하지만 무턱대고 모든 외부 요청을 막아버리면 문제가 되게 된다.

`<img>` `<style>` `<script>` 처럼 다른 웹 페이지의 리소스를 가져다 사용하는 것은 매우 흔한 일이기 때문이다.

그래서, SOP를 완화하기 위해 cors정책이 등장하게 되었다.

## CORS

cors는 cross origin resource sharing의 약자로, 다른 출처의 자원 공유를 허락할지, 허락하지 않을지 결정하는 개념이다.

1. 클라이언트에서 Cross Origin(교차 출처 or 다른 출처)의 응답을 받아들일 수 있도록, CORS와 관련된 HTTP 헤더를 추가하여 전송한다.<br/>이를 사전 요청(CORS preflight)<sup><a id="rfn_1" href="#fn_1">[1]<a/></sup>이라고 부르는데 일반적인 상황에서는 브라우저에서 자동으로 발생된다.

2. 서버에서는 정해진 규칙에 맞게 응답 헤더에 `Access-Control-Allow-`로 시작하는 필드를 추가해 보내준다.

이때, 서버에서 응답 헤더에 CORS관련 필드를 함께 보내주지 않을 경우 브라우저에서 SOP위반으로 CORS에러를 발생시키는 것이다.

<img src="https://user-images.githubusercontent.com/44913775/208281705-b12c3eb0-e02c-49b4-9b9e-38a7a5b5750c.png" width="600px" />

출처 : https://velog.io/@sonwj0915/CORS%EC%99%80-Proxy%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%98%EC%97%AC-%ED%95%B4%EA%B2%B0%ED%95%98%EA%B8%B0

### 해결책

**1. 서버에서 모든 요청에 대한 cors관련 필드를 자동으로 붙여준다.**

예로, express의 경우 cors미들웨어를 설치하게 되면 헤더에 응답 헤더에 cors관련 필드를 자동으로 붙여준다.

하지만 이 방법은 보안상 좋지 못하다.

**2. 프론트엔드 프록시 서버 이용**

브라우저에서의 요청을 바로 백엔드 서버로 보내는 것이 아니라, 프록시 서버 설정이 있는 프론트엔드 서버로 보내어, 프록시 서버가 백엔드 서버로 다시 요청하게 만든다.<br/>
(해당 경우에는 Origin이 동일하다.)

서버간의 요청은 Origin의 동일 여부를 따지지 않으므로 cors에러가 발생하지 않는다.

<img src="https://user-images.githubusercontent.com/44913775/208281727-b5f7e2e8-cefa-4297-9dd9-a2adac11cbc3.png" width="600px" />

출처 : https://velog.io/@sonwj0915/CORS%EC%99%80-Proxy%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%98%EC%97%AC-%ED%95%B4%EA%B2%B0%ED%95%98%EA%B8%B0

## 정리

프론트엔드 개발 중 골칫덩이인 cors는 sop를 완화하기 위한 해결책이었다.

클라이언트 사이드 보안을 위한 존재이므로 투정부리지 말자.

## 각주

<a id="fn_1" href="#rfn_1">[1]</a>: OPTIONS 메소드를 가진 HTTP 요청을 먼저 전달하여 웹 리소스를 요청해도 되는지를 묻는 것을 말한다.