# 기술적 고려 사항
* 일반 로그인 + 소셜 로그인


# 기술적 의사결정
* 소셜 로그인만 활용
1. 유저의 편의성을 고려
2. 유저가 많이 사용하는 대표 3사의 소셜서비스를 선정

# 도입 이후 이슈 사항
1. 각 소셜로그인 TOKEN 요구 방식들이 다른점
2. 소셜로그인에서 제공하는 해당 accessToken이 JWT형식의 accessToken으로 착각함
3. refreshToken을 재발급받아야 할 때 속도가 다른 서비스에 비해 현저히 떨어짐


# 해결과정
1. 소셜 로그인사의 API Reference를 자세히 확인하고 아래와 같이 시도함
* Naver : Naver API 허가 절차가 생각보다 까다로웠던 점(서비스 첨부 사진 및 프로젝트 개요 설명서 첨부 등)
2. response body에 담겨있는 유저의 정보를 JsonNode 형식으로 변환하여 유저 정보 획득 그 후, 유저 정보중 고유값(email)을 활용하여 JWT형식의 accessToken, refreshToken 만들어서 사용
3. redis를 활용하여 refreshToken 저장하여 속도 개선

* 하지만, 서비스 배포 이후 Linux 환경 설정을 통해 속도 문제를 해결하여 redis는 이후 서비스 특성상 활용하지 않음

<br/>
**redis 사용 시**
<img src = "https://user-images.githubusercontent.com/107388110/193568890-47366bb9-6924-40c4-93a9-fce238d08713.PNG">
<br/>
* **redis 미사용 시 **
<img src = "https://user-images.githubusercontent.com/107388110/193568908-014fbbbc-8d49-45be-a29e-035cd25da13f.png">
