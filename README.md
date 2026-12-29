# Comit · 코밋

**두 사람이 같은 코드를 고치면 어떻게 하나로 합칠까요?** 코밋은 처음 팀 프로젝트를 하는 사람이 브라우저에서 코드 작성, 변경 제안, 리뷰, 병합을 차례로 연습하는 협업 공간입니다.

[코밋 열기](https://comit-psi.vercel.app/) · [프로젝트 만들기](https://comit-psi.vercel.app/project/create) · [배포 가이드](DEPLOY.md)

## 두 명이 함께 해 보기

| 1. 프로젝트 만들기 | 2. 변경 제안하기 |
| --- | --- |
| ![코드 작업 공간 예시](docs/screenshots/01-workspace.svg) | ![수정 전후 비교 예시](docs/screenshots/02-change.svg) |
| 한 명이 프로젝트를 만들고 초대 링크를 공유합니다. | 다른 한 명이 코드를 수정하고 바뀐 줄을 확인한 뒤 제출합니다. |
| **3. 리뷰 남기기** | **4. 합친 결과 확인하기** |
| ![리뷰 예시](docs/screenshots/03-review.svg) | ![병합 결과 예시](docs/screenshots/04-merged.svg) |
| 제출한 사람에게 변경 이유를 묻고 의견을 남깁니다. | 검토한 변경을 병합하고 팀 코드에 반영된 결과를 확인합니다. |

수업에서는 [클래스](app/class/create/page.tsx)를 만들고 [대시보드](components/ClassDashboard.tsx)에서 팀별 진행 과정을 살펴볼 수 있습니다.

## 로컬 실행

Node.js와 npm을 설치하고 `.env.local`에 실습용 `MONGODB_URI`와 별도의 `SESSION_SECRET`을 설정하세요. AI 리뷰에 필요한 `GEMINI_API_KEY`, `GEMINI_MODEL`과 선택 설정은 [환경변수 안내](DEPLOY.md)를 참고하세요.

```sh
npm ci
npm run dev
```

[localhost:3000](http://localhost:3000)에서 열 수 있습니다. 단위 테스트는 `npm test`, 화면 흐름 검사는 `npm run e2e`로 실행합니다.

## Comit 사용 흐름 미리보기

`docs/index.html`은 코딩 초보자가 팀 프로젝트를 만들고, 코드를 공유하고, 서로 리뷰한 뒤 병합하는 흐름을 소개하는 정적 안내 페이지입니다. `docs/screenshots/`의 화면 이미지는 실제 사용 흐름을 설명하기 위한 정적 UI 예시이며, 조작 가능한 서비스 화면은 Comit에 방문해 확인할 수 있습니다. GitHub Actions가 `main` 브랜치의 `docs/` 변경사항을 GitHub Pages에 배포합니다.

실제 서비스는 [Vercel 배포 주소](https://comit-psi.vercel.app/)에서 확인할 수 있습니다.
