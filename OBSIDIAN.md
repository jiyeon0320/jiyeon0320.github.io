# Obsidian으로 글쓰기

저장소 최상위의 `content/`를 Obsidian Vault로 사용합니다.
Vault의 `blog/`에는 발행할 글을, `drafts/`에는 작성 중인 글을 둡니다.
Astro는 `blog/`의 글을 읽고, `drafts/`와 Vault 설정은 로컬에 보관됩니다.

## 1. vault 열기

Obsidian → **Open folder as vault** → 이 저장소의 `content` 폴더 선택.

## 2. 권장 설정 (Settings → Files and links)

| 설정 | 값 | 이유 |
| --- | --- | --- |
| New link format | **Relative path to file** | Markdown에서 첨부파일을 상대 경로로 참조 |
| Use Wikilinks | **OFF** | 표준 Markdown 링크와 이미지 문법 사용 |
| Default location for new attachments | **Same folder as current file** | 이미지가 글 옆에 저장됨 |

## 3. frontmatter (= Obsidian Properties)

발행할 글 맨 위에 아래 형식이 필요합니다. 옵시디언에서는 "Properties"로 보입니다.

```yaml
---
title: '글 제목'              # 필수
description: '한 줄 요약'       # 필수
pubDate: 2026-05-27           # 필수 (작성일)
updatedDate: 2026-05-28       # 선택 (수정일)
tags: ['blog', 'astro']       # 선택 (해시태그)
---
```

> 필수 항목이 빠지거나 형식이 틀리면 `npm run build`가 에러로 알려줍니다.

## 4. 글끼리 연결

- `blog/first-post.md`는 사이트의 `/blog/first-post/`에 발행됩니다.
  발행한 글을 수정할 때 파일 이름과 `blog/` 안의 위치를 유지하면 주소가 유지됩니다.
- 양쪽에서 발행된 웹페이지를 열려면 전체 URL을 사용합니다.
  `[첫 글 보기](https://jiyeon0320.github.io/blog/first-post/)`
- **규칙:** 파일 이름은 소문자 + 하이픈(kebab-case)으로. (`내 글.md`처럼
  띄어쓰기/대문자가 들어가면 URL이 지저분해집니다.)

> 옵시디언에서 로컬 노트를 여는 `[[위키링크]]`와 상대 `.md` 링크는
> 현재 빌드에서 블로그 주소로 자동 변환되지 않습니다.

## 5. 이미지

이미지는 글과 같은 폴더에 두고 표준 마크다운 문법으로 넣습니다:

```markdown
![설명 텍스트](./photo.png)
```

이미지와 함께 발행할 때는 글과 이미지의 상대 경로를 유지한 채 `blog/`로 옮깁니다.

## 6. 발행

1. 옵시디언에서 `drafts/`의 완성된 글을 `blog/`로 옮깁니다.
2. 글과 첨부파일을 Git에 추가하고 커밋합니다.
3. `main`에 push하면 GitHub Actions가 GitHub Pages에 배포합니다.

이미 발행된 글은 `blog/`에서 바로 열어 수정하고, 같은 방식으로 커밋하고 push합니다.

## 로컬에서 미리보기

```bash
npm run dev      # http://localhost:4321 에서 확인
```
