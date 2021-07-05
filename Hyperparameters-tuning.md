# 정지규칙이 왜 필요하지?

​	향상도를 기준으로 의사결정나무를 만들어가면 주어진 학습 데이터에 완벽하게 들어맞는 의사결정나무가 생성됩니다. 이렇게 되면 과적합(overfitting)이 발생할 뿐더러, 해석이 어렵습니다. 따라서 학습을 하다가 특정 시점에서 멈추는 정지규칙(Stopping Criteria)를 소개하겠습니다.



# 최대깊이 (max_depth)

​	최대로 내려갈 수 있는 depth 입니다. 뿌리 노드로부터 내려갈 수 있는 깊이를 지정하며 작을수록 트리는 작아지게 됩니다.

![max_depth = 2](https://miro.medium.com/max/1374/1*EZ3frgwkWVabF9kdn022qg.png)



# 최소 노드크기 (min_samples_split)

​	노드를 분할하기 위한 데이터 수 입니다. 해당 노드에 이 값보다 적은 확률변수 수가 있다면 stop. 작을수록 트리는 커지게 됩니다.

![min_samples_split = 2](https://mblogthumb-phinf.pstatic.net/20160317_118/genesis717_1458205804408y2JpT_PNG/%BD%BA%C5%A9%B8%B0%BC%A6_2016-03-17_%BF%C0%C8%C4_6.07.43.png?type=w2)



# 최소 향상도 (min_impurity_decrease)

​	노드를 분할하기 위한 최소 향상도 입니다. 향상도가 설정값 이하라면 더 이상 분할하지 않습니다. 작을수록 트리는 커집니다.



# 비용복잡도 (Cost-complexity) 함수

![f1]

- |T|: 최종노드의 개수
- 𝛼: 패널티 계수 (트리가 커지는 것에 대한 패널티를 사용자가 정함)
  - 각 𝛼 값마다, 가장 Cost 를 적게 하는 트리 T 가 존재함
- 𝛼=0 이라면, 최대크기의 트리가 가장 선호됨 (0.5 면 뿌리노드)

![](https://scikit-learn.org/stable/_images/sphx_glr_plot_cost_complexity_pruning_003.png)

​	𝛼 값이 작으면 train 데이터에 대해서는 정확도가 높지만, test 데이터에 대해서는 정확도가 낮을 수 밖에 없습니다. 모든 𝛼 값을 비교해보면 최적의 𝛼 값을 관찰할 수 있습니다. 이러한 최적의 𝛼 값은 교차타당성(Cross-Validation) 을 통해 찾을 수 있습니다. 뒤에서 이에 대해 다루도록 하겠습니다.



# 하이퍼파라미터 튜닝

​	이처럼 정지규칙들을 종합적으로 고려해 최적의 조건값들을 설정할 수 있으며 이를 하이퍼파라미터 튜닝이라고 합니다.





[f1]: http://chart.apis.google.com/chart?cht=tx&chl=Cost_\alpha(T)=Impurity(T)+\alpha|T|