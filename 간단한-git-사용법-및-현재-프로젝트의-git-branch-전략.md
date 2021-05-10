깃 전략

일단 master 는 어느정도 동작하는 시점을 정해서 merge 한다. (릴리즈 버젼이라고 생각)

또한 dev 브렌치를 만들어서 여기에 merge 를 한다.


이 때 나는 로컬에서 내 작업에 대한 브렌치를 다시 만들고, 해당 브렌치에서 작업한다음에

dev 로의 pull request 를 한다.

리퀘스트가 다 리뷰되면 머지를 하고, 머지한다음에는 해당 브렌치를 삭제한다.

이런식으로 dev 가 진행되고 적절한 타이밍이 왔을때 master 에 합친다!!


git checkout [branch]  >>. branch 로 이동

git checkout -t origin/[branch] >> branch 를 땡겨옴

git merge [branch_target] [branch_src]   >>. src 브렌치를 target에 머지함

git branch -d [branch] branch 를 삭제