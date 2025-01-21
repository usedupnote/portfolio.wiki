# Pull Request RuleBook

## Pull Request Rule

- 수정된 내용을 빠지지 않고 작성합니다.
- Pull Request의 총 길이는 1000줄로 제한합니다. (리뷰어의 에너지가 리소스로 소모된다는 것을 인지하고 작성합니다.)
  - 단, 환경 설정과 CSV와 같은 리뷰가 필요하지 않은 파일은 제외합니다.
  - 1000줄을 초과할 경우, Pull Request를 기능 단위로 나누어 작성하거나 리뷰어와 협의 후 진행합니다.
- Pull Request는 리뷰어에 의해 리뷰된 후, GitHub Actions을 통해 CI/CD를 진행하고, 성공 시 Pull Request를 완료합니다.
  - 코드 리뷰는 전체 관련 인원의 1/3 이상을 기본으로 하되, Branch protection rules에 따릅니다.
  - GitHub Actions에서 CI/CD 실패 시 원인을 분석하고 수정한 뒤 다시 요청합니다.


## Form

- pull request message 작성 시, `PULL_REQUEST_TEMPLATE.md` 양식에 맞춰서 작성합니다.

```
Title
---
## Work Description

- [ ] 작업 내용1
- [x] 작업 내용2

## Share

- 고민과 질문

## Related issue

- Closes #

```

각 이름에 대한 설명을 아래를 따릅니다.


### [Title]

- 변경된 사항의 핵심 내용을 **한 줄로 간단히 설명**합니다.

### [Work Description]

- 작업 내용과 작업 진행 여부를 체크박스 형태로 작성합니다.

### [Share]

- 각 변경 사항에 대해, 어떠한 변경이 있었는지 상세하게 작성합니다.
  - 코드 변경 사유를 작성합니다.
  - 장애, 위험 발견 사항을 작성합니다.
  - 테스트 계획 또는 완료 사항을 작성합니다.
  - 이번 코드를 작성하면서 생겼던 고민과 질문을 작성합니다.
  - 리뷰어가 집중했으면 하는 사항을 작성합니다.
    - 집중 리뷰 포인트를 코드 단위로 명확히 지정하거나 하이라이트합니다.
    - 관련 스크린샷 첨부합니다.


### [Related issue]

- 닫으려는 issue 번호를 `Closes #`와 함께 지정합니다.
  - 닫으려는 issue가 develop 브렌치로 병합된다면, 자동으로 close됩니다.

```
Closes #1
```


### [예시]

```
회원가입 기능 추가  
---  
## Work Description  

- [x] 회원가입 폼 개발  
- [x] 서버와 회원가입 데이터 연동  
- [ ] 이메일 인증 구현  

## Share  

[회원가입 폼 개발]
- 반응형 회원가입 폼 구현
- 필수 입력 필드에 대한 유효성 검사 추가

[서버와 회원가입 데이터 연동]
- Axios를 이용해 백엔드 API와 연동
- 성공/실패 시 사용자에게 적절한 알림 메시지를 제공

[이메일 인증 구현]
- 인증 토큰을 포함한 이메일 발송 로직을 백엔드와 협의 중
- 리뷰어의 의견을 듣고 싶습니다: `src/components/RegisterForm.tsx`

## Related issue  

- Closes #1
```