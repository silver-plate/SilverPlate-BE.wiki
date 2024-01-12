## 기존 방식
1. RestTemplate 
- Spring 3.0 부터 지원
- RESTful 형식을 지원
- 멀티 스레드 방식
- Blocking I/O기반의 동기 방식 API

2. WebClient 
- Spring 5.0 부터 지원
- 싱글 스레드 방식
- Non-Blocking 방식, 동기/비동기 모두 지원
- 리액티브 기반

## RestClient 사용 이점
- WebClient와 유사한 방식으로 message converters, request factories 등 사용할 수 있으며, 추가적으로 RestTemplate에 있는 방식들도 그대로 가져와서 사용할 수 있다는 이점이 있으며, WebClient에 가장 큰 아쉬운 점인 webflux에 대한 의존성이 있어야 한다는 점이 사라지고, 추가할 의존성이 없게 되는 이점을 가장 높게 보고 있습니다.

## 사용 방법 (현재 내용 위주)
```java
RestClient restClient1 = RestClient.create();
RestClient restClient2 = RestClient.create(restTemplate);
RestClient restClient3 = RestClient.builder()
                .baseUrl("<https://www.naver.com>")
                .build();
```
RestClient에서는 기존의 방식이었던 RestTemplate 방식을 그대로 넘겨받을 수 있으며, 그 외적으로도 RestClient 관련 기능을 추가할 수 있습니다. 

```java
RestClient restClient = RestClient.create();

String result = restClient.get()
  .uri("https://example.com")
  .retrieve()
  .body(String.class);
```
아주 간단한 방식으로 GET 요청을 받아올 수 있습니다.


```java 
RestClient restClient = RestClient.create(restTemplate);

restClient.get()
    .uri("http://openapi.foodsafetykorea.go.kr/api/{keyId}/{serviceId}/json/{startIdx}/{endIdx}" ,keyId , serviceId,startIdx,endIdx)
    .retrieve()
    .body(String.class);
```

그러한 내용을 바탕으로 RestTemplateConfig에서 설정 값을 받은 restTemplate을 통해 RestClient에 RestTemplate에서 타임 아웃을 설정하고, RestClient에 간단한 방식으로 데이터를 받아오고 ObjectMapper를 통해 프로젝트에서 json 코드를 추출해서 데이터를 수집하고 있습니다.


참고자료 
- https://spring.io/blog/2023/07/13/new-in-spring-6-1-restclient (RestClient 공식 문서)
- https://mangkyu.tistory.com/303 (RestClient 관련 블로그 내용)
- https://oliveyoung.tech/blog/2022-11-10/oliveyoung-discovery-premium-webclient (WebClient 관련 올리브영 기술 블로그)

