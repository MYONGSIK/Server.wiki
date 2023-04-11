## 문제 상황

> 해당 이슈는 운영 중에 장애 발생으로 이어진 것은 아닙니다.

명식이의 다음 추가 기능으로 "명지대학교 기준 근처 가게를 지도에서 보여주기" 작업 중에 있습니다. 아래 사진과 같이 노출하기 위해서는 가게의 위도와 경도 데이터가 필요로 합니다.

<img width="381" alt="이슈  지도 연결 화면" src="https://user-images.githubusercontent.com/61505572/231087076-324ff780-3ec5-43b7-b9af-424ccf492905.png">

> 해당 사진은 AOS 측에서 기능 구현이 완료된 모습이며, 사용자에게 업데이트 되지 않았습니다.

명식이 운영 디비에서 관리하는 가게 테이블에는 아래와 같은 데이터가 있습니다. ( 아래 데이터는 필자가 임의로 넣은 값입니다. )

|store_id|store_code|store_name|store_address|store_campus|store_category|store_contact|store_distance|store_url_address|
|-|-|-|-|-|-|-|-|-|
|1|1234567|베가보쌈|서울시 서대문구 거북골로 ..|SEOUL|음식점|02-1234-5678|100|https://myongsik.com|

여기에 nullable = true 인 위도와 경도 컬럼을 추가한 뒤, DTO에도 nullable = true인 채로 추가하였습니다.

|store_id|store_code|store_name|store_address|store_campus|store_category|store_contact|store_distance|store_url_address|store_latitude|store_longitude|
|-|-|-|-|-|-|-|-|-|-|-|
|1|1234567|베가보쌈|서울시 서대문구 거북골로 ..|SEOUL|음식점|02-1234-5678|100|https://myongsik.com|null|null|

null을 허용한 이유는 프론트엔드와 동시에 업데이트가 이루어질 수 없기 때문입니다. 이미 프론트엔드 측에서 사용하고 있는 API에 null을 허용하지 않은 변수를 DTO에 추가하면, 유효성 검사에서 오류가 발생합니다. 디비 역시 nullable = false 인 컬럼을 추가할 경우, insert 쿼리문 발생 시점에서 오류가 발생합니다. 

서버 측에서 사용자가 사용 중인 API에 오류가 발생하지 않도록 처리를 한 뒤, 운영 디비 상에서의 컬럼 추가와 어플리케이션 코드에서의 변수 추가에 따른 로직 수정을 하여 배포까지 완료된 상태입니다. 프론트엔드 측에서 업데이트가 이루어지면 찜꽁(scrap)을 할 경우, 가게의 위도와 경도 데이터까지 포함하여 서버로 전달될 예정입니다. 

단, 아직 업데이트가 이루어지지 않았기 때문에 다음과 같은 처리가 필요합니다.
업데이트 완료 이전에 사용자가 운영 디비에 저장되지 않은 `새로운` 가게를 찜꽁하는 경우와 기존에 운영 디비에 저장된 가게 데이터에 대해, 위도 경도 값을 update 해야 합니다.

## 문제 원인 파악 및 해결 과정

기존 운영 디비에 가게 테이블에는 아래와 같이 위도와 경도 값이 null인 데이터가 약 90개가 있습니다. 
|store_id|store_code|store_name|store_address|store_campus|store_category|store_contact|store_distance|store_url_address|store_latitude|store_longitude|
|-|-|-|-|-|-|-|-|-|-|-|
|1|1234567|베가보쌈|서울시 서대문구 거북골로 ..|SEOUL|음식점|02-1234-5678|100|https://myongsik.com|null|null|

해당 데이터들의 위도와 경도 값을 찾아서 update 하는 방법에 대해 PM님들과 고민하였습니다.

1. 가게 테이블에 저장된 90여 개의 데이터의 위도와 경도 데이터를 하나하나 찾아서 update 한다.
2. Chat GPT를 이용해 가게의 위도와 경도 데이터를 찾아서 update 쿼리문 작성을 요구한다.
3. 서버 측에서 카카오맵 API와 통신하여 가게명으로 가게 데이터를 조회한 뒤, 위도와 경도 데이터를 update 한다.

위의 3가지 방식 중 3번으로 진행하였습니다.
> 3번이 필자가 제시한 아이디어이자, 필자가 작성한 로직입니다. 아이디어 도출부터 로직 완성까지 대략 3시간? 걸린 것 같습니다.

1번을 채택하지 않은 이유는 코드화 하여 처리할 수 있을 거 같다는 생각이 가장 먼저 들었기 때문입니다. <br/>
2번을 채택하지 않은 이유는 카카오맵에서 제공하는 가게의 위도와 경도 데이터랑 ChatGPT를 통해 얻은 가게의 위도와 경도 데이터 사이에 오차가 있기 때문입니다. ( 네이버 지도, 구글 지도, 카카오 지도 사이의 위도 경도 데이터가 미묘하게 다릅니다. )

따라서! 3번 방식으로 로직을 구성하였습니다.

<img width="1027" alt="image" src="https://user-images.githubusercontent.com/61505572/231126714-2e8eb197-52a9-4f71-acc4-c8cb27075f11.png">

프론트엔드 측에서 카카오맵 API 사용을 위해 쓰는 key 값을 공유 받아 서버에서도 해당 key로 kakao api에 REST API 요청을 합니다. 
해당 로직은 카카오 oauth 구현에서 착안한 것입니다.

가게 데이터 조회를 위해서는 명지대학교를 기준으로 특정 keyword 값을 갖는 데이터를 조회하는 API를 호출해야 합니다.
운영 DB에 저장된 가게 데이터 전체를 조회한 뒤, for 문으로 가게의 이름을 keyword로 하여 url을 구성하여 GET 요청을 보냅니다. Gson 라이브러리를 이용해 응답 객체를 파싱해서 가게 데이터의 위도와 경도 값을 update 해줍니다.

로직 작성에서 마주했던 이슈는 아래와 같습니다.

1. url encoding

가게명이 한글로 되어 있고, 띄어쓰기가 포함되어 있는 경우가 있다보니 encoding 이슈가 발생했습니다. 이는 아래 코드를 추가함으로써 해결하였습니다.

```` bash
String pass = URLEncoder.encode(store.getName(), "UTF-8");

String host = "https://dapi.kakao.com/v2/local/search/keyword?query=" + pass;
````

2. 요청 url param 부족

처음에 위와 같이 keyword 만을 보내면 조회가 될 거라 생각했습니다. 하지만 특정 지점을 기준으로 반경 몇 m 이내에 가게를 조회하는 API 이기 때문에 지점에 대한 정보도 param으로 명시해야 했습니다. 이는 아래 코드를 추가함으로써 해결하였습니다.

```` bash
String pass = URLEncoder.encode(store.getName(), "UTF-8");

String host = "https://dapi.kakao.com/v2/local/search/keyword?query=" + pass + "&category_group_code=FD6%2C%20CE7&x=127.18758354347&y=37.224650469991&radius=3000&page=2&size=15&sort=distance";
````

3. 캠퍼스 구분

가게 데이터에는 캠퍼스를 구분하는 컬럼이 있습니다. 2번에서 마주했던 이슈와 비슷한 이유로 발생한 이슈로, 특정 지점이 명지대학교 인문 캠퍼스인지 자연 캠퍼스인지에 따라 조회되는 데이터가 달라집니다. 따라서 카카오맵 API로 조회하려는 가게 데이터가 인문 캠퍼스 기준인지 자연 캠퍼스 기준인지를 구분하는 로직이 필요했습니다. 이는 아래 코드를 추가함으로써 해결하였습니다.

```` bash
String pass = URLEncoder.encode(store.getName(), "UTF-8");

String host = store.getCampus() == CampusType.YONGIN ? "https://dapi.kakao.com/v2/local/search/keyword?query=" + pass + "&category_group_code=FD6%2C%20CE7&x=127.18758354347&y=37.224650469991&radius=3000&page=2&size=15&sort=distance" : "https://dapi.kakao.com/v2/local/search/keyword?query=" + pass + "&category_group_code=FD6%2C%20CE7&x=126.923460283882&y=37.5803504797164&radius=3000&page=2&size=15&sort=distance";
````

4. 폐업한 가게

운영 DB에 저장된 가게 중 폐업한 가게가 있었습니다. 해당 데이터는 카카오맵에서 삭제 처리된 리소스로 조회가 되지 않았습니다. 폐업한 가게에 대해서는 운영 DB에서 삭제하는 것으로 이슈를 해결하였습니다.

## 추후 개선 방향

이 로직을 작성하는 시점에 운영 DB에 있는 가게 테이블 데이터는 모두 위도와 경도 데이터가 null이었습니다. 따라서 가게를 조회하는 쿼리에 조회 조건을 걸지 않은 채 로직을 작성했습니다.

```` bash
List<Store> storeList = storeRepository.findAll();
    for (Store store : storeList) {
      ...
}

````

해당 로직을 호출한 시점에서 위도와 경도 데이터가 null인 데이터는 전체가 아닌 `일부` 입니다. for문을 통한 update를 함에 있어 성능 상 좋지 않기 때문에 조회 조건을 추가하였습니다.

```` bash
List<Store> storeList = storeRepository.findAllByLatitudeIsNull();
    for (Store store : storeList) {
      ...
}
````

위도와 경도는 한 번에 업데이트 되는 값이므로 위도 데이터가 null인 데이터에 대해 업데이트를 할 수 있도록 조회 조건을 걸었습니다.

해당 로직을 호출하는 API는 프론트엔드 측의 업데이트가 진행되면 삭제될 예정입니다.!!