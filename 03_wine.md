## 🍷 Wine 데이터셋
- 데이터셋: scikit-learn load_wine
- 문제 유형: 다중 클래스 분류 (3 classes)
- 입력 feature 수: 13
- 용도: Flask 예측 페이지 입력 테스트용 정상 예시값

### Feature 목록
No | Feature
-- | --
1 | alcohol
2 | malic_acid
3 | ash
4 | alcalinity_of_ash
5 | magnesium
6 | total_phenols
7 | flavanoids
8 | nonflavanoid_phenols
9 | proanthocyanins
10 | color_intensity
11 | hue
12 | od280/od315_of_diluted_wines
13 | proline

### 🟢 예시 1: Class 0 (확률 높음)
```
alcohol                         : 13.2
malic_acid                      : 1.78
ash                             : 2.14
alcalinity_of_ash               : 11.2
magnesium                       : 100
total_phenols                   : 2.65
flavanoids                      : 2.76
nonflavanoid_phenols            : 0.26
proanthocyanins                 : 1.28
color_intensity                 : 4.38
hue                             : 1.05
od280/od315_of_diluted_wines    : 3.40
proline                         : 1050
```

### 🟡 예시 2: Class 1 (중간 타입)
```
alcohol                         : 12.4
malic_acid                      : 1.90
ash                             : 2.30
alcalinity_of_ash               : 20.0
magnesium                       : 95
total_phenols                   : 2.10
flavanoids                      : 2.10
nonflavanoid_phenols            : 0.37
proanthocyanins                 : 1.46
color_intensity                 : 3.20
hue                             : 1.02
od280/od315_of_diluted_wines    : 2.75
proline                         : 500
```

### 🔴 예시 3: Class 2 (확률 높음)
```
alcohol                         : 13.0
malic_acid                      : 3.0
ash                             : 2.4
alcalinity_of_ash               : 21.0
magnesium                       : 100
total_phenols                   : 1.6
flavanoids                      : 0.6
nonflavanoid_phenols            : 0.6
proanthocyanins                 : 0.8
color_intensity                 : 10.0
hue                             : 0.65
od280/od315_of_diluted_wines    : 1.6
proline                         : 450
```

### 🧠 참고 (왜 이런 값들이 나오는가)

Class 0 : flavanoids, proline, total_phenols ↑

Class 1 : 전반적으로 평균값

Class 2
- color_intensity ↑
- flavanoids, hue ↓

<img width="1309" height="805" alt="image" src="https://github.com/user-attachments/assets/f2badfe9-2e0c-4cef-8b0b-9602d1ba81d8" />
