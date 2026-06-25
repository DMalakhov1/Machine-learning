# Machine Learning — проекты по классическому ML

Репозиторий с учебными проектами по классическому машинному обучению на табличных данных. Внутри собраны задачи регрессии и классификации: предсказание цены бриллиантов, оценка веса ослов, диагностика диабета по медицинским признакам и прогноз почасовой оплаты труда.

Фокус репозитория — показать полный ML-пайплайн: EDA, очистку данных, обработку числовых и категориальных признаков, построение `Pipeline` / `ColumnTransformer`, подбор моделей, оценку качества и подготовку итоговых предсказаний.

## Проекты

| Проект                     | Задача                                    |                                   Данные | Метрика                      | Основные методы                                                                          |
| -------------------------- | ----------------------------------------- | ---------------------------------------: | ---------------------------- | ---------------------------------------------------------------------------------------- |
| [`Diamonds`](./Diamonds)   | Предсказание цены бриллианта              |  train: 40 455 строк, test: 13 485 строк | MSE / IQR MSE                | KNN, Ridge, Lasso, ElasticNet, SVR, feature engineering, preprocessing pipelines         |
| [`Donkeys`](./Donkeys)     | Оценка веса осла по физическим параметрам |       train: 380 строк, test: 164 строки | MSE                          | Lasso, Ridge, SVR, VotingRegressor, StackingRegressor, polynomial features               |
| [`RF_AND_GB`](./RF_AND_GB) | Классификация преддиабета / диабета       | train: 47 363 строки, test: 23 329 строк | custom classification metric | RandomForestClassifier, GradientBoostingClassifier, VotingClassifier, feature selection  |
| [`wage`](./wage)           | Предсказание почасовой оплаты             |       train: 400 строк, test: 134 строки | MSE                          | Linear Regression, Ridge, Lasso, ElasticNet, SVR, KNN, GradientBoosting, VotingRegressor |
