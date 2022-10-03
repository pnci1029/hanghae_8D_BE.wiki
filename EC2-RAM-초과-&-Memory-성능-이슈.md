# 이슈 사항
* 서비스를 배포하는 과정에서 build 한 프로젝트가 반복해서 다운되는 이슈 발생

# 문제 도출 과정
1. git action에 잘못된 프로젝트인가? -> ❌
2. Jasypt 복호화가 실패하였는가? -> ❌
3. EC2 Codedeploy, git action 빌드 프로젝트 내용 확인 -> ❌
4. Linux 환경에서 log를 통한 확인을 위해 프로젝트를 직접 빌드함 <\n>
-> Error message 확인('No space left on device')

# 해결과정
* Linux 내 디스크 블록 상태 확인(메모리 부족)
<img src="hhttps://user-images.githubusercontent.com/107388110/193516208-f71f9fba-b4a2-4252-8c62-72cff33953c8.png">
<br />
* 8G -> 32G 볼륨 사이즈 증가
<img src="https://user-images.githubusercontent.com/107388110/193516169-208e252d-8028-49cf-a509-d21ba99081f6.png">
<img src="https://user-images.githubusercontent.com/107388110/193516183-20c37b99-4188-46c8-a3ae-78afc1033fb5.png">
<img src="https://user-images.githubusercontent.com/107388110/193516201-3e449d8f-bead-47a7-b7e9-fa2517f56728.png">

