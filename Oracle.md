##TABLE 목록

### 회원정보
- 회원정보를 저장하기 위한 테이블
#### 컬럼설명
|컬럼명|컬럼정보|TYPE|정보|
|---|---|---|---|
|ID|고객의 아이디|VARCHAR2|기본키|
|PW|고객의 비밀번호|VARCHAR2|NOT NULL|
|NAME|고객의 이름|VARCHAR2|NOT NULL|
|MONEY|고객이 가지고있는 돈의 여부|NUMBER|NULL허용|

![회원정보 테이블](https://github.com/simwh123/enjoy/assets/160683556/99d472c3-78c9-49f3-b279-58e97400a6a3)

### 상품
- 관리자가 상품을 등록하면 그 정보를 저장하기 위한 테이블
#### 컬럼설명
|컬럼명|컬럼정보|TYPE|정보|
|---|---|---|---|
|NO|상품의 고유번호|NUMBER|기본키|
|NAME|상품의 이름|VARCHAR2|NOT NULL|
|PRICE|상품의 가격|NUMBER|NOT NULL|

![상품 테이블](https://github.com/simwh123/enjoy/assets/160683556/b5416073-a02f-429b-a4f9-a169f8d0012c)

### 장바구니
- 고객이 장바구니에 넣은 정보를 저장하기 위한 테이블
#### 컬럼설명
|컬럼명|컬럼정보|TYPE|정보|
|---|---|---|---|
|US|고객의 아이디|VARCHAR2|NOT NULL|
|NAME|상품의 이름|VARCHAR2|NOT NULL|
|PRICE|상품의 가격|NUMBER|NOT NULL|
|ONE|장바구니에 담은 상품의 수량|NUMBER|0보다 큰 값|
|TWO|장바구니에 담긴 상품의 총 가격|NUMBER|0보다 큰 값|

![장바구니 테이블](https://github.com/simwh123/enjoy/assets/160683556/7d64a06c-3f9c-48a9-9b2d-680e897c42d3)

### 구매리스트
- 관리자가 고객이 구매한 정보와 수량을 보기 위한 테이블
#### 컬럼설명
|컬럼명|컬럼정보|TYPE|정보|
|---|---|---|---|
|ID|고객의 아이디|VARCHAR2|NOT NULL|
|ITEMNAME|상품의 이름|VARCHAR2|NOT NULL|
|SELLNUM|상품 구매 수량|NUMBER|NOT NULL|


![고객 구매리스트 테이블](https://github.com/simwh123/enjoy/assets/160683556/dece776b-5c90-4d02-b275-9b6026b3775f)
