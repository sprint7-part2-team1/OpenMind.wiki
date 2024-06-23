# 모달창
<img width="880" alt="스크린샷 2024-06-24 오전 1 37 31" src="https://github.com/sprint7-part2-team1/OpenMind/assets/118425946/22404478-d85e-4a61-8404-17468803e3b6">



## 핵심 기능
- 질문 작성 후 전송 시 해당 유저 피드로 질문 전송
    - 질문 보내기 버튼 또는 Enter 시 전송 후 창 닫기
- 모달창 제외한 부분 클릭 시 모달창 닫기
- esc 키로 모달창 닫기

## 코드 구조 정리

저는 portal을 사용해서 모달창을 구현하였습니다.

**Portal을 사용한 이유**

리액트는 부모 컴포넌트가 렌더링 되면 자식 컴포넌트가 렌더링 되는 tree 구조를 가지고 있습니다. 이런 Tree 구조는 부모-자식 관계를 가지고 있어 DOM 계층 구조에 영향을 미치게 됩니다. 하지만 리액트 포탈을 사용하면 독립적인 위치에서 렌더링하기 때문에 편리하게 사용이 가능합니다. 

대표적인 예로 스타일링이 간편합니다. `overflow: hidden, z-index` 와 같은 속성을 부모 컴포넌트에 영향을 받지 않도록 할 수 있습니다.

또한 modal이 독립적이지 않고 부모의 DOM노드 안에서 렌더링 되는 것이 의미적인 관점이나 간결한 HTMl 구조를 갖췄는지의 관점으로 보면 별로 좋지 않다고 합니다. 

기본적으로 모달은 페이지 위에 표시되는 오버레이이기 때문입니다. 모달은 전체페이지에 대한 오버레이이기 때문에 당연히 다른 모든 것의 위에 있습니다. 그래서 모달이 만약 다른 HTML 코드 안에 중첩되어 있다면, 기술적으로는 스타일링 덕분에 작동할지 몰라도 좋은 구조가 아니게 됩니다.

이러한 여러 이유들 때문에 portal을 사용하여 모달을 구현하게 되었습니다.

```jsx
<body>
    <div id="root"></div>
    <div id="portal-root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
```

모달이 렌더링 될 위치를 만들어줍니다. 
모달이 최상단에 위치하도록 root 옆에 넣어주었습니다.

```jsx
import ReactDOM from 'react-dom';
import Modal from '../modal/Modal';

const portalRoot = document.getElementById('portal-root');
```

모달 컴포넌트를 portal 시킬곳에 idnex.html의 id가 portal-root인 div 요소로 연결한다는 코드를 넣어주었습니다.

```jsx
import useModal from '../modal/useModal';

const { isOpen, openModal, closeModal } = useModal();

//useModal.jsx
function useModal() {
  const [isOpen, setIsOpen] = useState(false);
  const openModal = () => setIsOpen(true);
  const closeModal = () => setIsOpen(false);

  return {
    isOpen,
    openModal,
    closeModal,
  };
```

모달을 열고 닫을 수 있는 useState 훅을 만들어주었습니다.

```jsx
// modalForm.jsx
useEffect(() => {
  contentButtonOnOff();
}, [content]);

const handleKeyDown = (e) => {
  if (e.key === 'Enter' && !e.shiftKey) {
    if (e.nativeEvent.isComposing === false) {
      e.preventDefault();
      handleSubmit(e);
    }
  }
}

// modal.jsx
useEffect(() => {
  const escKeyModalClose = (e) => {
    if (e.key === 'Escape') {
      onClose();
    }
  };
  window.addEventListener('keydown', escKeyModalClose);
  return () => window.removeEventListener('keydown', escKeyModalClose);
}, [onClose]);
```

사용자 편의성 개선을 위해 esc키를 누르면 모달창이 닫히고, 질문보내기 버튼을 누르거나 엔터를 누르면 질문을 전송한 뒤 모달창을 닫도록 했습니다.

작성 | 이소망 [@somang](https://github.com/som0301) 