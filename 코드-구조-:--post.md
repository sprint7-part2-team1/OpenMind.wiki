# 개별 피드 페이지
<img width="1506" alt="스크린샷 2024-06-24 오전 1 35 50" src="https://github.com/sprint7-part2-team1/OpenMind/assets/118425946/3081021d-034e-4528-969e-76670cee4dc8">




# 무한스크롤 구현

무한스크롤을 구현하는데 보편적으로 2가지 방법이 있는데

첫 번째는 스크롤 이벤트를 이용하는 방법

전체 페이지 Height ≤ 현재 화면에 보이는 Height + 내가 이때까지 스크롤 내린 Height

라면 스크롤이 바닥에 닿았다고 판단하는 경우

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/30324c21-502f-44b0-a124-4af0f8a59b50/390c931a-d613-426b-a0ad-145931123b9d/Untitled.png)

 두 번째는 **Intersection Observer API 라이브러리를 이용하는 방법**

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/30324c21-502f-44b0-a124-4af0f8a59b50/aeeb9e48-bcd9-4662-858d-afb4fa4d069c/Untitled.png)

하단에 Observer 타겟 요소를 깔아놓고 사용자가 스크롤을 내리다 뷰포트에 타겟 요소가 들어오면 추가로 데이터를 불러오는 형식

이렇게 두 가지 방법이 있는데 처음 scroll 이벤트를 이용한 방법은 “scroll 이벤트가 발생할 때 마다” 같은 과도한 이벤트가 발생하기 때문에 성능 저하로 이어질 수 있기에 Observer를 이용한 방법을 채택했습니다.

구현 과정은

```jsx
const { ref, inView } = useInView({
    threshold: 1,
    triggerOnce: false,
  });
```

useInview 훅을 사용하여 하단에 깔아둔 타겟 요소를 지정할 ref , 뷰포트에 타겟 요소가 들어왔는지 체크해줄 inView  , 타겟 요소의 노출이 얼마만큼 보이면 콜백함수를 실행할 지 값은 0 ~ 1 까지 있다 ( 1이면 100% 보였을 때 ) , triggerOnce는 true, false 값이 있는데 true 일 때는 뷰포트에 타겟 요소가 들어왔을 때 콜백함수를 한번만 실행, false는 반대로 타겟 요소가 들어올 때 마다 콜백함수를 실행하겠단 의미이다.

false 로 지정한 이유는 타겟 요소가 뷰포트에 들어오면 loadMore 함수 호출을 통해 offset 값을 증가시켜서 새로운 데이터를 받아오는데 이 과정에서 타겟요소는 하단으로 다시 밀리게 되고 나중에 다시 뷰포트에 들어왔을 때 인식을 시키기 위함으로 false 값을 지정해줬다.

```
const loadMoreQuestions = () => {
    setOffset((prevOffset) => prevOffset + limit);
  };
```

```jsx
const loadMore = useCallback(() => {
    if (!isLoading && inView) {
      loadMoreQuestions();
    }
  }, [isLoading, inView, loadMoreQuestions]);

  useEffect(() => {
    loadMore();
  }, [inView]);
```

```jsx
return questionCount === 0 ? (
    <NoQuestion />
  ) : (
    <div className={styles.container}>
      <div className={styles.header}>
        <Messages className={styles.icon} />
        <span>{questionCount}개의 질문이 있습니다</span>
      </div>
      {questions.map((data) => (
        <FeedCard
          key={data.id}
          pageType={pageType}
          questionData={data}
          userInfo={userInfo}
          onCountUpdate={handleCountUpdate}
          onAnswerUpdate={handleAnswerUpdate}
        />
      ))}
      <div ref={ref} className={styles.loadMoreTrigger} />     // Observer 타겟 div
    </div>
  );
```

전체적인 동작 과정을 설명하자면

### 동작 설명

1. **초기 상태**:
    - 페이지가 처음 로드될 때, 특정 요소(예: `div ref={ref}`)는 뷰포트에 보이지 않는다.
2. **스크롤 다운**:
    - 사용자가 페이지를 아래로 스크롤한다.
    - 특정 요소가 뷰포트에 들어오게 된다
3. **콜백 실행**:
    - `threshold: 1` 설정으로 인해 특정 요소가 완전히 뷰포트에 들어오면 `inView`가 `true`로 변경된다.
    - `inView`가 `true`로 변경되면, `useEffect`에서 `loadMore` 함수가 호출된다
    - `loadMore` 함수는 `loadMoreQuestions` 함수를 호출하여 새로운 데이터를 로드한다
4. **추가 데이터 로드**:
    - 새로운 데이터가 로드되어 페이지에 추가된다.
5. **반복적 동작**:
    - 사용자가 계속해서 스크롤하면, 특정 요소는 뷰포트에서 나갔다가 다시 들어올 수 있게 된다
    - `triggerOnce: false` 설정으로 인해, 특정 요소가 뷰포트에 들어올 때마다 `inView`가 `true`로 설정되어 콜백이 반복적으로 실행된다
    - 따라서 `loadMoreQuestions` 함수가 반복적으로 호출되어 새로운 데이터를 지속적으로 로드

# 구현하면서 아쉬웠던 점

무한스크롤 구현과정에서 문제점이 두 가지가 있었는데 첫 번째는 첫 데이터 호출 시 중복된 값이 불러져 반복되는 ( limit 4 일 때 4개 데이터가 2번 씩 반복됨 ) 현상과 하단 타겟 요소에 스크롤이 닿으면 limit 값이 4인데 데이터가 8개 12개 씩 우르르 불러와지는 현상이었다.

우르르 불러와지는 현상을 고치려고 useEffect에서 호출 부분을 손대니 무한 호출이 일어나 서버가 망가지고 냅두면 무한호출이 발생했다.  그래서 리액트에서는 의존성 배열에 상태와 관련된 모든 것을 넣는게 권장되지만  loadMore 함수를 의존성 배열에서 제거하니 무한호출은 해결이 되었다. 마지막으로 첫 호출 시 중복되어서 나타나는 현상은 stricMode를 지우면 해결이 되었는데 이 방법은 좋은 방법이 아닌 것 같아서 

```jsx
 const [isMounted, setIsMounted] = useState(false);
  const limit = 4;

  useEffect(() => {
    if (isMounted) {
      loadQuestions();
    }

    setIsMounted(true);
  }, [subjectId, offset, isMounted]);
```

첫 마운트를 판별할 state를 만들고 처음 mount 될 때 load를 못하도록 강제로 막아서 해결했다. 사실 이것도 좋은 방법이 아니고 왜 정상적으로 작동하는지 잘 이해가 안된다.. 프로젝트가 끝나고 나서 혼자 다시 구현을 해봐야겠다.

작성 | 임창기 [@Chanxxi](https://github.com/ChanxxiWrld) 