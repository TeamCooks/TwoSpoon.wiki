## Commit Convention

```jsx
[type]: [subject] - [Issue #num]

[body]
```

[type] : commit의 타입

[subject] : commit의 제목

[body] : commit의 내용

[Issue] : 이슈 연결

- 제목과 본문은 한 줄을 띄워 분리합니다
- 제목은 간략하게 간추립니다 (기왕이면 `50자`이내)
- 제목 첫 글자는 대문자
- 제목 끝에 `.`금지

### type 종류

[좋은 git 커밋 메시지를 작성하기 위한 8가지 약속](https://djkeh.github.io/articles/How-to-write-a-git-commit-message-kor/)

### Issue #num

```jsx
- Issue #13    # 평소 커밋시 사용 - 기능에 해당하는 이슈에 연결 

- Close #14    # 이슈를 닫을 때 (일반 개발 이슈)
- Fix #15    # 이슈를 닫을 때 (버그 픽스 이슈)
- Resolve #16    # 문의나 요청 사항 대응
```
해당 구문이 commit에 들어가면 github이 자동으로 인식해 이슈를 종료합니다.