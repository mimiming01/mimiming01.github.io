# Data & Note

자료조사 비교 리포트, 정책·시장 요약, AI 실무 활용 기록을 정리하는 개인 아카이브입니다.

- 사이트: <https://mimiming01.github.io>
- 저장소: <https://github.com/mimiming01/mimiming01.github.io>

## 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 첫 화면 (아카이브 소개와 다룰 주제 안내) |
| `style.css` | 전체 스타일 |
| `_config.yml` | 사이트 이름·설명 같은 기본 설정 |
| `favicon.svg` | 브라우저 탭 아이콘 |

## 사이트 이름 바꾸기

`_config.yml`의 `title` 한 줄만 고치면 브라우저 탭 제목과 첫 화면 제목이 함께 바뀝니다.

```yaml
title: "원하는 이름"
```

## 미리보기

별도 빌드 없이 `index.html`을 브라우저로 열어도 대부분 그대로 보입니다.
GitHub에 푸시하면 GitHub Pages(Jekyll)가 `_config.yml`의 값을 채워 자동으로 배포합니다.
