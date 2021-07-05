# 의사결정나무란?

​	결정 트리는 의사 결정 규칙과 그 결과들을 트리 구조로 도식화한 의사 결정 지원 도구의 일종입니다. 즉 스무고개 방식으로 구조화되는 것입니다.

![](https://blog.kakaocdn.net/dn/wlH1u/btqwWZI9Xen/kFJDjGSFJAPxhyatC3Xhs0/img.png)

# 의사결정 나무의 원리

​	EDA 를 통해 data를 살펴보면 각 행(row) 들은 피쳐들을 갖고 있습니다. 이 중 하나의 피쳐를 정해서 해당 피쳐의 값에 대해 **특정한 하나의 값**을 정한다면, 이를 기준으로 모든 행(row) 들을 두 개의 **노드(node)** 로 분류(Binary decision rule. 이진분할) 할 수 있습니다.

​	만약 특정하게 2개를 정한다면 삼진분할이 되는 것입니다. 대표적인 의사결정나무인 **CART 의사결정 나무** 는 이진분할을 사용합니다. 앞으로 CART 의사결정나무에 맞춰 설명을 이어나가겠습니다.

​	자 그럼, 파생된 두 개의 노드에 대해서 또 다시 새로운 피쳐의 특정한 값을 정하고 분류를 진행합니다. 그리고 이 과정을 반복하게 되면 모든 data 가 피쳐의 값에 따라 분류가 되며 이것이 의사결정 나무의 원리입니다.

​	특정한 값을 정하는 의사결정 나무의 대원칙은 **"한쪽 방향으로 쏠리도록"** 입니다. 분류될 때는 공평하게 비슷한 양으로 나뉘도록 값을 정하는 것이 아니라, "한쪽 방향으로 쏠리도록" 하는 피쳐의 값을 찾는 것이며, 이는 **불순도(Impurity)**와 **향상도(Goodness of spliit)**를 계산해 찾아냅니다.



# 의사결정나무 구조

- Graph Model
- 구성요소
  - 뿌리노드 (root node)
  - 중간노드 (intermediate node)
  - 최종노드 (terminal node)



# CART 의사결정나무

- Breiman, Friedman, etc. 1984
- Binary decision rule
- 연속형 변수 부등호 활용
- 범주형 변수 부분집합 활용
- Divide-and-conquer approach
- Greedy search using impurity measure
- 한 번에 변수 한개씩 (One variable at a time)



## ➡️ [불순도 & 향상도](https://github.com/pyohamen/Im-Being-Data-Scientist/wiki/%EB%B6%88%EC%88%9C%EB%8F%84,-%ED%96%A5%EC%83%81%EB%8F%84)

