# 환이의 야구 & IT 노트

`https://parknohwan.github.io` — KIA 타이거즈 야구 소식과 IT·AI 트렌드를 매일 정리하는 Jekyll 기반 GitHub Pages 블로그입니다.

## 구조

- `_posts/` — 날짜별 글 (`YYYY-MM-DD-slug.md`)
- `assets/images/YYYY-MM-DD/` — 글에 사용하는 이미지
- `about.md` (`/about/`), `privacy.md` (`/privacy/`) — 고정 페이지
- `_layouts/`, `_includes/`, `assets/css/style.css` — 레이아웃과 스타일
- `_config.yml` — 사이트 설정 (`google_adsense_id`에 게시자 ID를 넣으면 광고 코드가 자동 삽입됩니다)

## 새 글 발행

`_posts/`에 프론트매터(`layout: post`, `title`, `date`, `categories`, `tags`, `description`, `image`)와 함께 Markdown 파일을 추가하고 `main` 브랜치에 푸시하면 GitHub Pages가 자동으로 빌드합니다.
