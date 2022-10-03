# 기술적 고려 사항
* Slice 무한스크롤 기능 구현 필요
* 동적 쿼리 사용에 대한 필요성 확인
* 리팩토링에 유리한 솔루션 강구

# 기술적 대안
* JPA 활용한 무한스크롤, JPQL, Native Query, QueryDSL

# 기술적 의사결정
1. 유지보수에 유리함
2. 에러 발생 시 JPQSL의 경우 String 형태의 개발자의 의존적이지만 QeuryDSL은 Type-check가 직접적으로 확인이 가능함
<img width="300" src="https://user-images.githubusercontent.com/107388110/193530234-8b9d7278-f0d4-42d1-bbda-2d6414b29927.png">
<img src="https://user-images.githubusercontent.com/107388110/193530248-b13a4fd4-eb14-4c56-af34-f2290902fd88.png">

3. Runtime Error가 아닌 Compile 단계에서 에러를 처리할 수 있어서 후속 조치에 대한 risk 방지가 용이함

# 도입 이후 이슈 사항
* JPQL 혹은 Native query를 사용하는 경우 Service단에 여러개의 다수의 메서드를 생성하고 요구함
* 우리 서비스의 Process 객체를 enum을 활용한 방식으로 parameter를 받아서 구현해야하는데(객체+함수)
만약 QueryDSL을 사용하는 경우 Process 전체를 조회할 때 복잡한 동적 쿼리에 대한 직접적인 처리가 수행이 가능.


# 해결과정
* Service단에서 구현해야하는 복잡한 로직들을 QueryDSL 구현체 내에서 직접 처리를 하여 service단에 부담을 덜어주고 결과값만 사용할 수 있었다.

<img src="https://user-images.githubusercontent.com/107388110/193541009-a1f7e31f-d610-46ea-8bb6-e13d40e66291.PNG">

