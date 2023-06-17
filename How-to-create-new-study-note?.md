## 업로드 위치

스터디 노트의 디렉토리 구조는 `_posts/${book_name}/${post}`로 이루어져있습니다.  
`post`의 파일 이름은 `YYYY-MM-DD-chapterXX`으로 통일합니다.  
[다음 예시](https://github.com/bookFriendsStudy/bookFriendsStudy.github.io/blob/main/_posts/Clean%20Architecture/2023-06-10-chapter15.markdown)를 통해 이를 확인하실 수 있습니다.  


## 업로드 방법
### Option 1. github에서 바로 업로드
1. YAML 헤더를 가진, [Markdown](https://www.markdownguide.org/basic-syntax/)으로 스터디 노트를 작성합니다.
2. 이 repository의 `Code` 탭의 스터디 노트 디렉토리에서 `Add new file`을 누른 후, 작성한 마크다운 내용을 업로드합니다.

### Option 2. local repository에 정리 후 push
1. YAML 헤더를 가진, [Markdown](https://www.markdownguide.org/basic-syntax/)으로 스터디 노트를 작성합니다.
2. 이 Repository를 fork한 후, local에서 형식에 맞게 `.markdown` 문서를 작성해주세요.
3. 작성한 post들을 `git add` 한 후, `git commit`을 통해 새로운 commit을 생성한 후, `git push`를 통해 원격 repository를 갱신합니다.

### Appendix: YAML Header

글을 작성해주실 때 각 문서의 최상단에 YAML 헤더를 작성해주셔야합니다.  
  
Example YAML:
```yaml
---
layout: post # post 타입으로 고정됩니다.
title: 16. 독립성 # 스터디 노트의 이름을 의미합니다. 챕터 번호와 이름을 적어주세요.
date: 2023-06-10 21:00:00 +0900 # 페이지에 표시될 날짜를 지정합니다. 스터디 날짜로 지정해주세요.
categories: "Clean Architecture" # 페이지 그룹을 지정합니다. 책 이름을 작성해주세요.
author: hojunee # 작성자의 GitHub ID를 작성합니다. 이를 이용해 추후 author 기능을 활성화할 예정입니다.
---
```



