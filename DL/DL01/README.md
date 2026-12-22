# AIFFEL Campus Online Code Peer Review Templete
- 코더 : 김한웅
- 리뷰어 : 김윤지

# PRT(Peer Review Template)
- [x]  **1. 주어진 문제를 해결하는 완성된 코드가 제출되었나요?**
    - 프로젝트 1 Test MSE **2866.96**으로 기준 3,000 이하를 달성했습니다.
    - 프로젝트 2는 RMSE **3.08**이 나왔지만, 입력에 `casual`, `registered`가 포함되어 있어 데이터 누수가 있습니다(count = casual + registered). 피어 리뷰 시간에 함께 확인했고, 두 컬럼을 빼고 다시 평가하면 실제 성능을 볼 수 있습니다.
    - 과제는 `LinearRegression`을 요구하는데 `RandomForestRegressor`로 학습되어 있어, LinearRegression 결과도 함께 있으면 좋겠습니다.
    - countplot 6개와 temp, humidity 시각화는 모두 있습니다.

- [ ]  **2. 핵심 코드에 주석 또는 doc string이 잘 달려 있어 이해가 되었나요?**
    - 핵심은 `gradient` 함수와 학습 루프라고 생각합니다.
    - MSE 함수에 주석이 하나 있고, 나머지 셀에는 주석과 docstring이 거의 없어 의도를 알기 어려웠습니다. dW, db 식과 학습률 0.5를 고른 이유가 적혀 있으면 좋겠습니다.

- [x]  **3. 에러 디버깅 기록이나 새로운 시도, 추가 실험이 있나요?**
    - 학습률을 0.5로 크게 잡아 1,000번(약 0.04초) 만에 MSE 2,866을 얻은 점이 인상적이었습니다. 당뇨병 데이터가 이미 작은 값으로 스케일되어 있어 큰 학습률이 잘 통한 것 같습니다.
    - 프로젝트 2에서 특성을 늘리고 Random Forest를 시도한 것도 좋은 실험입니다. 주석 처리된 7개 특성 버전과의 비교 결과가 있으면 더 좋겠습니다.

- [ ]  **4. 회고를 잘 작성했나요?**
    - 배운 점, 아쉬운 점, 느낀 점을 적은 회고 셀은 찾지 못했습니다.

- [ ]  **5. 코드가 간결하고 효율적인가요?**
    - `model` 함수의 for문은 `X @ W + b` 한 줄로 바꿀 수 있습니다.
    - `np.random.rand`로 초기화할 때 seed가 없어 실행마다 결과가 달라질 수 있습니다.
    - 프로젝트 2 그래프 셀에 `plt.show()`가 없어 `<matplotlib.legend.Legend ...>` 텍스트가 함께 출력됩니다.
    - 프로젝트 1 그래프에 축 이름과 범례가 있으면 읽기 쉬울 것 같습니다.

# 회고(참고 링크 및 코드 개선)
```
# 리뷰어 회고
# 학습률 0.5로 1,000번 만에 수렴시킨 게 인상적이었습니다. 저는 표준화 후 0.05를 썼는데,
# 데이터 스케일에 따라 적절한 학습률이 크게 달라진다는 걸 배웠습니다.
# 또 데이터 설명을 먼저 꼼꼼히 읽어야 누수를 막을 수 있다는 걸 함께 확인했습니다.

# 참고 링크
# Kaggle Bike Sharing Demand 데이터 설명: https://www.kaggle.com/c/bike-sharing-demand/data

# 개선 제안 코드 (프로젝트 2: 누수 컬럼 제외 + LinearRegression)
from sklearn.linear_model import LinearRegression

features = ['year', 'month', 'hour', 'season', 'holiday', 'workingday',
            'weather', 'temp', 'atemp', 'humidity', 'windspeed']   # casual, registered 제외

X = train[features]
y = train['count']
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

model = LinearRegression()
model.fit(X_train, y_train)
```
