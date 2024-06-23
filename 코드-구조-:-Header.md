# Header component
<img width="446" alt="스크린샷 2024-06-24 오전 1 41 43" src="https://github.com/sprint7-part2-team1/OpenMind/assets/118425946/deb726bf-1fad-4d3d-8f2b-f675c5597ff9">



# 카카오톡 공유기능 간단 설명

Kakao Developers 로그인 후 애플리케이션 등록

![스크린샷 2024-06-23 오후 6.37.38.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/620dfcf1-3f07-405d-b826-45869bf33e57/333c1ce3-6d8b-4b1d-9d7f-ed9ade0f174d/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-06-23_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_6.37.38.png)

JavaScript 앱 키 발급

![스크린샷 2024-06-23 오후 6.37.55.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/620dfcf1-3f07-405d-b826-45869bf33e57/e70fb75f-8925-4cf6-9565-3cfb71cef9e5/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-06-23_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_6.37.55.png)

```html
<head>
<meta charset="UTF-8" />
<meta property="og:type" content="website" />
<meta property="og:title" content="Open Mind" />
<meta property="og:image" content="/src/assets/images/team1.jpg" />
<meta property="og:description" content="궁금한 내용을 물어보세요!" />
<script src="https://developers.kakao.com/sdk/js/kakao.js"></script> //앱키
<title>오픈마인드</title>
</head>
```

우선 index.html에 카카오 SDK 스크립트를 추가합니다.

```jsx
import React, { useEffect } from 'react';
import ReactDOM from 'react-dom/client';
import App from './App.jsx';
import './global.css';

function KakaoInit() {
  useEffect(() => {
    if (window.Kakao) {
      if (!window.Kakao.isInitialized()) {
        window.Kakao.init('Your AppKey');
      }
    }
  }, []);

  return null;
}

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <KakaoInit />
    <App />
  </React.StrictMode>
);

```

카카오 SDK를 초기화하려면 다음과 같이 SDK를 초기화 하는 코드를 작성해야 합니다.

이 코드는 애플리케이션이 실행될 때 한 번 실행되어야 합니다.

```jsx
import { useState } from 'react';
import Toast from './Toast';
import styles from './ShareLink.module.css';

function ShareLink() {
  const url = window.location.href;
  const [toastMessage, setToastMessage] = useState('');

  const copyToClipboard = () => {
    navigator.clipboard.writeText(url);
    setToastMessage('URL이 복사되었습니다.');
  };

  const closeToast = () => {
    setToastMessage('');
  };

  const shareKakaoTalk = () => {
    window.Kakao.Link.sendDefault({
      objectType: 'feed',
      content: {
        title: '오픈마인드',
        description: '궁금한 내용을 물어보세요!',
        imageUrl: 'src/assets/images/team1.jpg',
        link: {
          webUrl: url,
          mobileWebUrl: url,
        },
      },
      buttons: [
        {
          title: '답변하러 가기',
          link: {
            webUrl: url,
            mobileWebUrl: url,
          },
        },
      ],
    });
  };

  const shareFacebook = () => {
    window.open(`https://www.facebook.com/sharer/sharer.php?u=${url}`);
  };

  return (
    <div>
      <div className={styles.shareBox}>
        <button className={styles.linkImg} onClick={copyToClipboard} />
        <button className={styles.kakaoImg} onClick={shareKakaoTalk} />
        <button className={styles.facebookImg} onClick={shareFacebook} />
      </div>

      {toastMessage && (
        <Toast message={toastMessage} duration={5000} onClose={closeToast} />
      )}
    </div>
  );
}

export default ShareLink;

```

컴포넌트를 작성하여 카카오톡 공유 기능을 구현합니다.

작성 | 홍준기 [@Oh_hong](https://github.com/Oh-hong) 