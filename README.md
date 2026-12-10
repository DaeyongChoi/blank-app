# 광명 착한소비 지도

광명시의 공정무역가게, 착한가격업소, 사회적경제기업 및 사회적기업을 찾아볼 수 있는 모바일 우선 지도 웹앱입니다.

## 실행 및 배포
저장소의 Settings → Pages → Deploy from a branch → main → /(root)를 선택하세요. 저장 후 제공되는 GitHub Pages URL에서 확인할 수 있습니다. 별도 빌드 과정은 없습니다.

## 기능
- 유형별 필터와 가게명·주소 검색
- 지도 마커 및 가게 상세정보
- 전화번호가 확인된 경우 전화 연결
- 네이버지도 길찾기 링크
- 사용자 위치 기반 지도 이동

## 데이터 정확성 안내
초기 버전은 기능 검증용 시드 데이터를 포함합니다. 모든 항목의 최신 인증 상태, 주소, 전화번호, 영업 여부가 일괄 검증된 완성 명부는 아닙니다. 주소와 전화번호가 확인되지 않은 항목은 임의로 채우지 말고 공식 자료를 대조해 보완하세요.

운영 전 필수 작업:
1. 공정무역가게의 현재 인증 상태와 전체 명단 확인
2. 착한가격업소 최신 명단, 주소 및 전화번호 대조
3. 사회적경제기업과 사회적기업의 등록 상태 및 사업장 정보 확인
4. 중복, 폐업·이전, 위치 좌표 검수
5. 데이터 출처와 최종 확인일 기록

## 권장 데이터 구조
실서비스에서는 데이터를 별도 JSON 파일로 관리하는 것을 권장합니다.

```json
{
  "id": "unique-id",
  "name": "사업장명",
  "categories": ["공정무역가게"],
  "address": "도로명주소",
  "phone": "대표 전화번호",
  "description": "소개",
  "hours": "영업시간",
  "latitude": 37.0,
  "longitude": 126.0,
  "sourceUrl": "공식 확인 URL",
  "verifiedAt": "YYYY-MM-DD"
}
```

## 출처
- 광명시 공정무역가게 안내: https://www.gm.go.kr/pt/user/bbs/BD_selectBbs.do?q_bbsCode=2032&q_bbscttSn=20261024190803862
- 광명시 착한가격업소 안내: https://www.gm.go.kr/pt/user/bbs/BD_selectBbsList.do?q_bbsCode=2302
- 광명시 사회적기업 안내: https://www.gm.go.kr/pt/partInfo/re/socialEnterpriseCenter/socialEnterprise/social/list.do

지도 타일 및 주소 검색은 OpenStreetMap과 Nominatim 등 외부 서비스에 의존합니다. 운영 규모가 커지면 서비스별 사용 정책과 제한을 확인하세요.

## 라이선스
코드는 MIT 라이선스를 적용할 수 있습니다. 사업장 명단, 상표, 사진 등 제3자 자료의 재사용은 원 출처의 이용 조건을 따릅니다.
