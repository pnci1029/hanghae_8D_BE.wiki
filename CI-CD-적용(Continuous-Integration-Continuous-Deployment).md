# 기술적 고려 사항
* 프론트 협업 시 서버를 매번 내렸다가 올려야하는 비효율적인 상황이 발생
* 서비스 배포 시 매 버전 업데이트마다 User experience 예방 

# 기술적 대안
* Jenkins, Travis CI, git action

# 기술적 의사결정
* git action
1. 빌드 과정을 확인 용이
2. github에서 바로 사용이 편리함

# 도입 이후 이슈 사항
* Jasypt로 암호화한 application properties/yml을 git action 사용 시 Linux 환경 내 프로젝트에서는 복호화 할 수 없는 이슈 발생


# 해결과정
* Linux 환경 내 config 파일 경로에 복호화 할 수 있는 암호를 입력하고 저장해서 해결


