```
# 중요!!
develop branch로 이동!!!!
git switch develop

# 0. requirements.txt 설치 (이미 한번 진행했었다면 하지 않아도 괜찮음)
pip install -r requirements.txt

# 1. 최신 상태 업데이트
git pull origin develop

# 2. 브랜치 업데이트
git fetch origin

# 2.1 브랜치 확인 (해도 되고 안해도 됨)
git branch -a

# 3. 테스트용 브랜치 생성 및 이동(둘중에 하나 선택해서 진행)

3-1. git switch -c {테스트용 브랜치 이름} {테스트할 브랜치 이름}
# 예시:  git switch -c pr-100 origin/feature/100-check

3-2. git fetch origin pull/{pr 번호}/head:{테스트용 브랜치 이름}
# 예시: git fetch origin pull/23/head:pr-23
-> 해당 브랜치로 이동
# 예시: git switch pr-23

# 4. 요청사항 확인 

# 5. 확인 후 테스트용 브랜치 삭제
git switch develop
git branch -d {브랜치 이름}

※ 강제 삭제 방법: git branch -D {브랜치 이름}
# 예시: git branch -D pr-23

# 6. 요청사항 정상 확인 후 merge commit 작성 형식
merge: {해당 브랜치 이름(이슈번호 앞에 # 붙여야 함)} -> develop

# 예시: merge: feature/#99-example -> develop
```