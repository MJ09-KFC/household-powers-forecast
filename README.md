# 家庭用电量指数平滑预测模型

## 📌 项目简介
本项目基于 Python 实现 Holt-Winters 三次指数平滑模型，对家庭用电量时间序列数据进行清洗、分析与预测，捕捉用电数据的趋势性与周度周期性规律，为用电管理与负荷预测提供数据支撑。

## 📊 项目可视化成果
### 1. 家庭用电量每日趋势
![用电量时序趋势](images/daily_power_trend.png)

### 2. 时间序列分解（趋势/季节/残差）
![时序分解](images/time_series_decompose.png)

### 3. 模型拟合值与真实值对比
![拟合效果对比](images/model_fit_compare.png)

### 4. 未来14天用电量预测结果
![14天预测结果](images/14day_power_forecast.png)

## 🧮 模型评估指标
- 模型 AIC：-307.08
- 模型 BIC：-271.90
（指标数值越小，模型拟合效果越好）

## 🛠️ 运行环境与依赖
- Python 3.x
- 依赖库：`pandas`、`matplotlib`、`statsmodels`

## 🚀 运行说明
1.  安装依赖：`pip install pandas matplotlib statsmodels`
2.  将 `household_power_consumption.csv` 数据集放入项目目录
3.  运行 `household_power_forecast.py` 脚本，即可生成分析结果与预测图片
