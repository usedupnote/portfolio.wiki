
# 시스템 정보

## 기술 스택

- Front-End 개발: Next.js, TypeScript, Zustand, SCSS(SASS)
- 빌드 도구: Turbopack
- Back-End: Google Firebase
- Database: Google Firebase, Notion API

## 개발 환경

- 통합 개발 환경(IDE): Visual Studio Code
- 코드 버전 관리: Git, GitHub
- 협업/기록 도구: Notion
- UI 디자인 도구: Figma


## 디렉토리 아키텍쳐

### Feature-Sliced Design (FSD)

프로젝트는 FSD 아키텍처를 따릅니다. UI는 다양한 컴포넌트로 구성되어 있으며, 각 컴포넌트는 독립적으로 작동하고 재사용 가능합니다. 컴포넌트의 상태 관리는 React의 내장 상태 관리 기능 또는 Zustand와 같은 상태 관리 라이브러리를 사용합니다. 컴포넌트는 SCSS를 사용하여 스타일링되며, TypeScript를 사용하여 정적 타입 검사를 수행합니다.

빌드 및 배포
프로젝트는 Turbopack를 사용하여 빠른 개발 환경을 제공하며, 빌드 및 배포를 자동화합니다. 빌드된 결과물은 정적 파일 형태로 생성되어 CDN 또는 호스팅 서비스(vercel)를 통해 배포됩니다.

## 문서화

프로젝트의 문서화는 GitHub 저장소의 위키와 Notion을 활용하여 관리됩니다. 위키에는 프로젝트의 개발 가이드, 컴포넌트 문서, 팀의 작업 흐름, Rulebooks(Git, Branch, Pull Request) 등이 포함되어 있어 팀 내에서의 지식 공유와 협업을 돕습니다.