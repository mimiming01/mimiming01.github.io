# Data & Note

자료조사 비교 리포트, 정책·시장 요약, AI 실무 활용 기록을 정리하는 개인 아카이브입니다.

- 사이트: <https://mimiming01.github.io>
- 저장소: <https://github.com/mimiming01/mimiming01.github.io>

## 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 첫 화면 (아카이브 소개, 게시된 글 목록, 다룰 주제 안내) |
| `posts/` | 개별 글 (예: `document-structure-principles.html`) |
| `style.css` | 전체 스타일 (첫 화면 + 글 본문) |
| `_config.yml` | 사이트 이름·설명 같은 기본 설정 |
| `favicon.svg` | 브라우저 탭 아이콘 |

## 글 추가하기

1. `posts/` 안에 글 파일을 만듭니다. 첫 줄에 `---` 두 줄(프런트 매터)을 넣으면 Jekyll이 `{{ site.title }}` 같은 값을 채워 배포합니다.
2. 본문 스타일은 `style.css`의 `Article` 구간 클래스를 그대로 씁니다: `.post-hero`, `.post-title`, `.post-deck`, `.post-body`, `.summary`, `.toc`, `.rule`, `.ex`, `table.cmp`, `.checklist`.
3. `index.html`의 `게시된 글` 목록(`.post-list`)에 카드를 하나 추가하고 글 주소를 연결합니다.

## 사이트 이름 바꾸기

`_config.yml`의 `title` 한 줄만 고치면 브라우저 탭 제목과 첫 화면 제목이 함께 바뀝니다.

```yaml
title: "원하는 이름"
```

## 미리보기

별도 빌드 없이 `index.html`을 브라우저로 열어도 대부분 그대로 보입니다.
GitHub에 푸시하면 GitHub Pages(Jekyll)가 `_config.yml`의 값을 채워 자동으로 배포합니다.
