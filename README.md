### Hi! There 👋

[신지연](https://jiyeon0320.github.io)의 블로그입니다. **Astro**로 만들고 글은 **Markdown**으로 씁니다.

## 스택

- [Astro](https://astro.build) — 정적 사이트 생성 (SSG)
- Content Collections — `content/blog/*.md`
- Shiki — 코드 하이라이팅
- GitHub Pages — GitHub Actions로 자동 배포

## 개발

```bash
npm install
npm run dev        # http://localhost:4321
npm run build      # dist/ 로 정적 빌드
npm run preview    # 빌드 결과 미리보기
```

## 글쓰기

저장소의 `content/`를 Obsidian Vault로 엽니다. `drafts/`에서 초안을 쓰고,
발행할 글은 `blog/`로 옮겨 커밋한 뒤 `main`에 push 하면 자동 배포됩니다.
자세한 설정은 [OBSIDIAN.md](./OBSIDIAN.md)를 참고하세요.

## 구조

```
content/             # Obsidian Vault
  blog/              # 발행 글 (md)
  drafts/            # 로컬 초안
src/
  content.config.ts  # frontmatter 스키마
  layouts/           # 공통 레이아웃
  components/        # Header, Footer
  pages/             # index(목록), blog/[...slug], about
  styles/global.css
```

## 앞으로 (TODO)

- [ ] 포스트 페이징
- [ ] 해시태그별 필터
- [ ] About(이력) 내용 채우기
- [ ] 댓글 / 좋아요 / 공유
