# Github Message Convention
## 1. 커밋 메시지 포맷
- 커밋 메시지는 다음과 같은 형식을 따른다.

```php
<타입>: <작업내용>
<본문>
```
## 2. 타입
- feat: 새로운 기능 추가
- fix: 버그 수정
- docs: 문서 수정
- style: 코드 스타일 (공백, 포맷팅 등) 변경, 기능 변화 없음
- refactor: 코드 리팩토링 (기능 추가나 버그 수정 없음)
- perf: 성능 개선
- test: 테스트 추가 또는 수정
- chore: 기타 변경 사항 (빌드 작업, 패키지 매니저 설정 등)

## 3. 예시
- 기능 추가: `feat: Add user authentication feature`
- 버그 수정: `fix: Resolve crashing issue on user login`
- 문서 수정: `docs: Update README with installation instructions`
- 코드 스타일 수정: `style: Improve code formatting in main.py`
- 리팩토링: `refactor: Simplify the logic for user input validation`
- 성능 개선: `style: Improve code formatting in main.py`
- 테스트 추가: `test: Add unit tests for weather recommendation logic`
- 기타: `chore: Update package.json dependencies`
