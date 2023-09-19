# Template
## 서식
```
[Type] Title
- Description
```
## 설명
- 타입: 아래 표를 활용하여 정확한 카테고리를 선택한다. <br />
- 제목: 최대 50글자 이내로 작성한다. <br />
- 상세 설명: 기능 및 진행 내용을 상세하게 기술한다. <br />
## 타입 구분
타입 | 설명 | 예시
-- | -- | --
feat | 새로운 기능 추가 | Feat: Add Key mapping
fix | 버그 수정 | Fix: Handle null pointer exception
refactor | 코드 리팩토링 | Refactor: Improve code structure
markup | 마크업 (HTML) 변경 | Markup: Update index.html
design | 사용자 UI 디자인 변경 | Design: Update button styles
comment | 필요한 주석 추가 및 변경 | Comment: Add comments to explain logic
style | 코드 형식, 세미콜론 추가 등 스타일 변경 | Style: Format code according to style guide
docs | 문서 수정 | Docs: Update README with new instructions
test | 테스트 코드 추가, 수정, 삭제 | Test: Add unit tests for authentication
init | 초기 생성 | Init: Create new project
rename | 파일 혹은 폴더명 수정 또는 이동 작업 | Rename: Rename utils.py to helpers.py
remove | 파일 삭제 | Remove: Delete obsolete file
sync | 팀원들과 동기화 | Sync: Pull and Merge
deploy | 배포 | Deploy: Build

# Tip
## 작업 중간에 develop 브랜치 업데이트 시 동기화 방법
1. `git stash`
2. `git switch develop`
3. `git pull upstream develop`
4. `git switch <작업 branch>`
5. `git stash pop`
6. `git merge develop`