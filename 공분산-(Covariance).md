# 공분산 (Covariance)

쌍으로 주어진 두 확률변수 (X, Y) 의 관계를 표현하는 척도로서, 매우 큰 음수라면 두 변수는 반비례 관계이며 평균으로부터 많이 퍼져있음을 의미한다.

![f1]

Ex) X: 광고비, Y: 매출액

| xi   | yi   | xi-x_bar | yi-y_bar | (xi-x_bar)(yi-y_bar) |
| ---- | ---- | -------- | -------- | -------------------- |
| 5    | 16   | -5.0     | -9.0     | 45.0                 |
| 6    | 19   | -4.0     | -6.0     | 24.0                 |
| 7    | 18   | -3.0     | -7.0     | 21.0                 |
| 8    | 20   | -2.0     | -5.0     | 10.0                 |
| 9    | 24   | -1.0     | -1.0     | 1.0                  |
| 11   | 26   | 1.0      | 1.0      | 1.0                  |
| 12   | 30   | 2.0      | 5.0      | 10.0                 |
| 13   | 32   | 3.0      | 7.0      | 21.0                 |
| 14   | 31   | 4.0      | 6.0      | 24.0                 |
| 15   | 34   | 5.0      | 9.0      | 45.0                 |

![f2]

이처럼 공분산이 양수라면 두 변수는 양의 선형적 관계이고, 공분산이 음수라면 두 변수는 음의 선형적 관계임을 알 수 있다. 다만, 절대값의 크기가 기울기를 의미하지는 않고, 그저 평균을 기준으로 퍼져 있는 정도를 의미한다. 

# 공분산과 분산

이름에서 알 수 있듯이 공분산은 분산으로부터 파생된 척도이다. 이를 보기 위해 특수한 경우로서 X 와 X 의 공분산을 고려하면,

![f3]

가 되어 결국 X 의 분산임을 알 수 있다.

# 표본공분산 (Sample covariance)

이제 (X, Y) 의 2차원 모집단 분포로부터 임의추출된 크기가 n 인 표본을 생각해보자. 이 때 표본공분산은 다음과 같이 정의된다.

![f4]

여기서 n 이 아닌 n-1 로 나누는 이유는 자유도 때문이다.









[f1]: http://chart.apis.google.com/chart?cht=tx&chl=Cov(X,Y)=\sigma_{xy}=E(X-\mu_{x})(Y-\mu_{y})


$$
Cov(X,Y)=\sigma_{xy}=E(X-\mu_{x})(Y-\mu_{y})
$$

[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\bar{x}=10,\bar{y}=25,\sum_{i=1}^{10}(x_i-\bar{x})(y_i-\bar{y})=202


$$
\bar{x}=10,\bar{y}=25,\sum_{i=1}^{10}(x_i-\bar{x})(y_i-\bar{y})=202
$$

[f3]:http://chart.apis.google.com/chart?cht=tx&chl=Cov(X,X)=\sigma_{xx}=E(X-\mu_{x})(X-\mu_{x})=E(X-\mu_x)^2=Var(X)=\sigma^2_x


$$
Cov(X,X)=\sigma_{xx}=E(X-\mu_{x})(X-\mu_{x})=E[(X-\mu_x)^2]=Var(X)=\sigma^2_x
$$

[f4]:http://chart.apis.google.com/chart?cht=tx&chl=\hat{\sigma}_{xy}=s_{xy}=\frac{\sum_{i=1}^n(x_i-\bar{x})(y_i-\bar{y})}{n-1}


$$
\hat{\sigma}_{xy}=s_{xy}=\frac{\sum_{i=1}^n(x_i-\bar{x})(y_i-\bar{y})}{n-1}
$$
