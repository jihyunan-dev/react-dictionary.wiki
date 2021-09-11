## 중국어 단어장 계획

### 와이어프레임
<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/2e2c0643-0524-4e67-aabe-6db7ffa1a874/words.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210911%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210911T155957Z&X-Amz-Expires=86400&X-Amz-Signature=cce317af6368249f1701996dd10a97bef2d99f475fce8bffd524f09b02f57192&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22words.jpg%22" width="400px" />

### Font

- Chiness : Noto Sans CR 400/500 (구글 폰트)
- Korean : ChosunGu(눈누 웹폰트_조선일보 폰트)

### Color

- MainColor(Green) : #0A7029
- YellowGreen : #C8DF52
- Mint(연회색 계열) : #DBE8D8
- White
- Black

### Firestore 설정

- collection 명 : words
- document 구조

    { word : "——", definition: "——-", pinyin: "——", example_cn: "——", example_ko: "——", completed : false, date : "——-"}

    - 설명
        - pinyin : 병음. 병음이 중국어에만 있어서 중국어 발음 그대로 영어에서 사용.
        - date : 최신순 정렬을 위해서 사용
        - word, pinyin, definition, example_cn, example_ko 모두 input에서 받아옴
        - pinyin, example_ko는 필수x 선택o

### Redux - action

- CHANGE_MODE = "words/CHANGE_MODE"
- LOAD = "words/LOAD"
- ADD = "word/ADD"
- MODIFY = "word/MODIFY"
- COMPLETE = "word/COMPLETE"
- DELETE = "word/DELETE"

### Routing

1. Home
2. Add
3. Modify

### Components (계속 추가될 예정)

1. Home
2. Add
3. Modify
4. WordCard
5. Input
6. Button 
7. GlobalStyles

### Dependencies (추가될 수 있음)

1. react-router-dom
2. styled-components
3. styled-reset
4. firebase
5. redux
6. react-redux
7. react-icons

---

### 참고

styled-components 정리

[https://gwanwoodev.github.io/styled-components/](https://gwanwoodev.github.io/styled-components/)

styled-components 에서 반응형 만들기

[https://kim-mj.tistory.com/282](https://kim-mj.tistory.com/282)

forwardRef로 함수 컴포넌트의 ref 전달하기

[https://merrily-code.tistory.com/121](https://merrily-code.tistory.com/121)