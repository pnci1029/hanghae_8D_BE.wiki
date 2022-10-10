# 기술적 고려 사항
* 다량의 이미지 리소스를 효율적이고 이미지의 서버 용량을 효과적으로 관리하기 위함
* 썸네일 70x70, 캐러셀 110x110 으로 기획하였지만 실제 업로드하는 이미지 파일의 크기는 3000이 넘어가는 경우가 생겨서 용량이 큰 파일의 이미지가 페이지 랜더링 속도를 저하시키는 이슈 발생(lighthouse 점수에 악영향 확인)

# 기술적 대안
* Marvin, S3 Lambda, **imgScalr**

# 기술적 의사결정
* Marvin의 압축비율이 우수하다는 reference를 확인함
* 다만 화질이 현저히 떨어지는 것을 확인하여 최종 **imgScalr**로 기술 변경

# 도입 이후 이슈 사항
1. 고용량의 원본 이미지를 그대로 S3 서버에 업로드시 서버 과부하 및 과대용량 상황 발생
<img width="300" alt="originalImage" src="https://user-images.githubusercontent.com/107388110/193525615-5d6ad6eb-87e5-429a-8427-b829ecd9f089.png">

2. 기존 Marvin 라이브러리를 사용했으나 이미지 리사이징 후 해상도 저하 및 MockMultipartFile을 return 해주지 못하는 이슈 발생

3. 100px 이하로 들어가는 캐러셀, 메인 리스트 썸네일 이미지에 원본 파일이 그대로 삽입되어 페이지 랜더링 시 시간 이슈 발생
<img width="300" src="https://user-images.githubusercontent.com/108970153/193776932-86d48758-3733-4061-b01b-6f3ee2c73108.png">

# 해결과정
1. 이미지 리사이징을 통해  서버 과부하 및 스토리지 과대용량을 해결하였고
   이미지 리사이징으로 1/10 가량의 압축 효과가 발생했습니다. (**7.2MB → 699.8KB**)
2. ImgScalr 라이브러리를 도입하여 Marvin 대비 해상도 상승이 있었고 File 형식으로 썸네일 이미지를 return 해주어 해결했습니다.
3. 이미지 crop으로 썸네일 크기의 이미지를 response 했습니다. (**7.2Mb → 27.7KB**)
<img width="1000" alt="resize crop" src="https://user-images.githubusercontent.com/107388110/193525911-233a0341-5373-40e3-9296-3a48b292ce3b.png">

![라이트하우스1](https://user-images.githubusercontent.com/81909140/194847697-f98d1e3e-81b0-4c4b-81e9-fedc2345a6bf.png)
썸네일용 이미지 Cropping 이전 LightHouse 성능지표
<br />

![라이트하우스2](https://user-images.githubusercontent.com/81909140/194847704-f099d335-6df1-425e-82ad-66bc4e38fbfe.png)
썸네일용 이미지 Cropping 이후LightHouse 성능지표
