1.shp파일 불러오기

•국가공간정보포털에서 부산시 행정구역 경계를 받아와 QGIS에 열어주었다.

![image](https://github.com/Maxsicker/hello/assets/123224435/094f3ae2-6974-4e78-ab43-2b49eb0e4266)

•좌표계를 설정하고 streetmap을 열어 일치하는지 확인한다.

![image](https://github.com/Maxsicker/hello/assets/123224435/663586cb-b443-4e05-a360-12343321b122)

•총 객체 수는 16개,속성 테이블은 다음과 같다.

![image](https://github.com/Maxsicker/hello/assets/123224435/ef5012e7-fadc-4044-9ce8-4f17c39b0c48)

2. 영역에 대한 spreadsheet 가져오기(csv)

•공공데이터포털에서 부산시 전통사찰현황데이터를 받아왔다.

![image](https://github.com/Maxsicker/hello/assets/123224435/65f0751c-2b5c-41a8-adc4-741b90d0bc60)

•다운 받은 데이터를 QGIS에 불러온다.

![image](https://github.com/Maxsicker/hello/assets/123224435/edb35546-6108-47cf-ac67-65c629187b0d)

•객체는 36개 사찰명, 법명, 도로명주소, 전화번호, 건물동수, 면적, 등록일자, 위도, 경도, 데이터기준일자자료를 포함하고 있다.

![image](https://github.com/Maxsicker/hello/assets/123224435/b8bfee1f-7d36-4f8d-9f63-7747c3852eea)

결과는 다음과 같다.

![image](https://github.com/Maxsicker/hello/assets/123224435/be1cbbcc-484b-4e8e-853a-d4afecf8dbdf)

3. 지오레퍼런싱 수행하기

•구글 검색을 통해 부산시 행적구역 경계를 표시한 지도의 이미지 파일 찾아 사용하였다.

![부산시_지도5](https://github.com/Maxsicker/hello/assets/123224435/6ad7dcb9-7260-4d35-a4e0-c5dc673ab512)

•gcp점 10개를 찍고 지오레퍼런싱을 진행한다.

![image](https://github.com/Maxsicker/hello/assets/123224435/622c8ee7-4290-470a-be64-928d08865dc6)

결과는 다음과 같다.

![image](https://github.com/Maxsicker/hello/assets/123224435/be14f351-e642-46c3-8ff2-34c09604f595)

•GIS 부산시 행정구역 데이터와 비교해보면 지오레퍼런싱이 정밀하지 않다. gcp를 손으로 지정해 오차가 발생하고 이미지 파일의 화질이 별로 좋지 않아 결과가 비교적 부정확한 것으로 보인다.


