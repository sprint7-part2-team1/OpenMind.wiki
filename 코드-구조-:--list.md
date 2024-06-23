
# Pages - List

<img width="1503" alt="스크린샷 2024-06-24 오전 1 27 09" src="https://github.com/sprint7-part2-team1/OpenMind/assets/118425946/fffbed1e-664f-43ce-905c-0ba4f8eb2112">

```
ListPages
 ├─ List.jsx
 ├─ ListCard..jsx
 ├─ ListCardItem.jsx
 └─ ListModal.jsx
```
---
# 핵심 기능

1. api 호출 후, 질문순, 최신순 order조정 후   input.value가 존재한다면 필터링으로 페이지 네이션
2. 현재 사용자가 머물러있는 페이지네이션의 값 저장 후, 뒤로가기 시, 기존에 active됬었던 페이지 다시보여주기

현재 오픈마인드 서버는, 생성된 아이템들에 관련해서 정렬된 호출을 지원하지 않았습니다. 따라서 이용자에게 편리한 서비스경험을 제공하기 위해 모든 데이터를 호출한다음 가공해서 렌더링 시키는 방향으로 진행하였습니다.

기존의 정렬인 이름순과 최신순에서 → 이름순과 질문순 으로 정렬조건을 변경했고, 아이템들이 많아지면, 추가적인 페이지네이션만으로는 한계가 존재한다고 생각해, 검색기능을 추가적으로 구현하였습니다.

---

# List

List컴포넌트에서는 URL쿼리 초기 상태를 설정하고,  검색어, 정렬, 리마운트, 모달창 의 상태를 관리했습니다.

사용자가 List페이지에서 페이지네이션을 통해 페이지를 이동하거나, 정렬 옵션을 변경하거나, input의 값을 입력하는 모든 부분을 URL에 즉각적인 반영을 했습니다. 

서버에서 데이터를 호출하면 아이템들은 반드시 최신순의 순서대로 호출되기 때문에, 최신순을 위한 정렬부분과, 재랜더링을 위한 상태관리를 하나로 통일했습니다.

---

# ListCard

ListCard는 아이템들을의 목록을 페이지네이션하여 보여주는 역할의 컴포넌트입니다.

불필요한 헤더의 버튼과 이미지들의 재렌더링을 방지하기위해 아이템들의 호출은 LIstCard내에서 진행하였습니다.

ListCard에서는 react-js-pagination 라이브러리를 사용하여 페이지네이션을 구현하였습니다.

데이터 리스트 상태, 현재 페이지 번호, 몇개의 아이템을 보여줄지를 상태로 관리하고, 그 상태들을 통하여 현재 페이지에 표시될 아이템들을 계산하는 코드를 작성했습니다. 

```jsx
  const indexOfLastItem = currentPageState * itemsPerPage;
  const indexOfFirstItem = indexOfLastItem - itemsPerPage;
  const currentItems = filteredItems.slice(indexOfFirstItem, indexOfLastItem);
```

이렇게 배열에 인덱스에 해당하는 아이템의 번호들만을 추출하여 현재 페이지에 표시했습니다. 

또한 정렬순서에서 input의 value가 존재한다면 그에 맞게 페이지네이션을 동작하기 위하여, 정렬기준에 안에서 serchvalue를 필터링한 배열들을 다뤘습니다.

이렇게 관리한 상태와 정렬된 아이템들을 페이지네이션 라이브러리를 통해, 각각의 페이지에 해당하는 아이템들을 배치하여 렌더링하였습니다.

---

# ListCardItem

해당 컴포넌트는, Listcard에서 현재의 currentItem을 

```jsx
          {currentItems.map((item) => (
            <ListCardItem key={item.id} {...item} />
          ))}
```

map 함수를 통해 각각의 item들 배치했고, 클릭시 해당 아이템의 Individual 피드로 이동시키는 기능을 구현했습니다.

---

# ListModal

리스트 모달 컴포넌트는, 아이디 생성시에 생기는 고유의 Id를  다루기 위하여 생성하였습니다.

사용자는 여러 아이디를 익명으로 만들 수 있기 떄문에, 생성되는 Id들을 로컬스토리지에 배열로 저장하여, Id들의 각각의 Answer페이지로 이동 및 Id삭제 기능을 구현하였습니다.


작성 | 이윤재 [@yoooonbong](https://github.com/clyde-yoon) 