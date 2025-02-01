### 기능명세
1. 파라미터로 String 배열이 필요함.
2. 라디오버튼 형태로 아이템 리스트 중 하나만 선택되어야 하고 체크된 아이템엔 체크표시(V) 가 있음.
3. 전체에 8 의 round 값이 있음.
4. 아이템 사이에 구분선이 있음.
5. 제목이 있음.
6. 그림자 효과가 있음.

### UI 설계
state -> checkedIndex : Int = 0

1. 전체를 Column 으로 묶음
   - round = 8 , shadow(elevation = 4.dp, spotColor = Color(0x40000000), ambientColor = Color(0x40000000))
   - Title 생성 Text(text = title)
2. String 배열의 길이 만큼 아이템을 생성
   - forEachIndexed 사용.
   - if(index == checkedIndex) 면 체크표시가 나옴.
   - 구분선 추가
3. 마지막 인덱스의 아이템의 경우에는 구분선이 없음.
4. 그림자 효과 추가
