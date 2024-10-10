# 📌 Github Message Convention
## 1. 커밋 메시지 포맷
- 커밋 메시지는 다음과 같은 형식을 따른다.

```php
<타입>: <작업내용>
<본문>
```
## 2. 타입
- `feat`: 새로운 기능 추가
- `fix`: 버그 수정
- `docs`: 문서 수정
- `style`: 코드 스타일 (공백, 포맷팅 등) 변경, 기능 변화 없음
- `refactor`: 코드 리팩토링 (기능 추가나 버그 수정 없음)
- `perf`: 성능 개선
- `test`: 테스트 추가 또는 수정
- `chore`: 기타 변경 사항 (빌드 작업, 패키지 매니저 설정 등)

## 3. 예시
- 기능 추가: `feat: Add user authentication feature`
- 버그 수정: `fix: Resolve crashing issue on user login`
- 문서 수정: `docs: Update README with installation instructions`
- 코드 스타일 수정: `style: Improve code formatting in main.py`
- 리팩토링: `refactor: Simplify the logic for user input validation`
- 성능 개선: `style: Improve code formatting in main.py`
- 테스트 추가: `test: Add unit tests for weather recommendation logic`
- 기타: `chore: Update package.json dependencies`

# 📌 Branch 
## 1. 브랜치 구조
```css
main
└── develop
    ├── [각자의 영어 이름으로 된 기능 브랜치]
    └── ...
```
- **main 브랜치**
    - 프로덕션 환경에 배포되는 안정적인 코드가 포함됩니다.
    - 모든 기능이 통합되고 테스트된 후에만 이 브랜치로 병합됩니다.
- **develop 브랜치**
    - 현재 개발 중인 모든 기능이 통합되는 브랜치입니다.
    - 기능이 완성되면 각자의 기능 브랜치에서 develop 브랜치로 병합합니다.
    - 이 브랜치에서 버그 수정 및 새로운 기능 개발을 진행합니다.
- **기능 브랜치**
    - 각 팀원은 자신의 깃허브 이름을 포함하는 기능 브랜치를 생성합니다. (예시: `feature-M1nkyu`)
    - **이 브랜치에서 개인의 작업을 독립적으로 진행**하며, 작업이 완료되면 develop 브랜치로 병합합니다.
    - 주의 사항: main 브랜치가 아닌 develop 브랜치를 source로 지정하여 브랜치를 분기해야 합니다.
