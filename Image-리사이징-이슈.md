# 기술적 고려 사항
* 다량의 이미지 리소스를 효율적이고 이미지의 서버 용량을 효과적으로 관리하기 위함
* 썸네일 70x70, 캐러셀 110x110 으로 기획하였지만 실제 업로드하는 이미지 파일의 크기는 3000이 넘어가는 경우가 생겨서 용량이 큰 파일의 이미지가 페이지 랜더링 속도를 저하시키는 이슈 발생(lighthouse 점수에 악영향 확인)

# 기술적 대안
* Marvin, S3 Lambda, **imgScalr**

# 기술적 의사결정
* Marvin의 압축비율이 우수하다는 reference를 확인함
* 다만 화질이 현저히 떨어지는 것을 확인하여 최종 **imgScalr**로 기술 변경

# 도입 이후 이슈 사항
* 고용량의 원본 이미지를 그대로 S3 서버에 업로드시 서버 과부하 및 과대용량 상황 발생
<img width="300" alt="originalImage" src="https://user-images.githubusercontent.com/107388110/193525615-5d6ad6eb-87e5-429a-8427-b829ecd9f089.png">
* 

# 해결과정
1. 사이즈만 리사이징을 진행하여 1/10 가량의 압축 효과 발생(**7.2MB → 699.8KB**)
2. 이미지 crop을 통해 썸네일 크기의 이미지 response(**7.2Mb → 27.7KB**)
<img width="1000" alt="resize crop" src="https://user-images.githubusercontent.com/107388110/193525911-233a0341-5373-40e3-9296-3a48b292ce3b.png">