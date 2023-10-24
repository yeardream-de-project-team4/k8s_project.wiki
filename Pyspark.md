### pyspark 를 통한 ML 서비스 구현

## 1. Local Test
***

필요 모듈 

***

```
from pyspark.sql import SparkSession
from pyspark.sql.functions import lit
from pyspark.sql.functions import when
from pyspark.ml.classification import LogisticRegression
from pyspark.ml.feature import VectorAssembler
from pyspark.sql.functions import when
from pyspark.ml.evaluation import BinaryClassificationEvaluator
from pyspark.sql import Row


```

SparkSession 설정 -> Local Test 기 때문에, K8s에서 사용 시 재설정 필요

***


```
spark = SparkSession.builder \
    .master("local") \
    .appName("Airline EDA") \
    .config("spark.driver.bindAddress", "127.0.0.1") \
    .getOrCreate()
```

Data Frame -> csv 파일 경로 추후에 minio로 변경

***


```
# 헤더와 스키마 자동 추론 옵션 추가
df = spark.read \
    .option("header", "true") \
    .option("inferSchema", "true") \
    .csv("./2008.csv")

```

결측치 처리 -> Na 값 , None 값이 String 형식으로 저장돼있어서, Spark의 when으로 결측치 대체 ( replace 역할 )
실제 데이터의 크기가 너무 크다면, 로컬 환경에서는 전처리 과정에서도 Out of memory 등 리소스 부족 문제가 발생할 수 있지만,
Spark에선 분산 병렬 처리를 지원하기에 대규모의 데이터에서의 전처리도 가능하다. ( Spark를 사용하는 이유 ) 

***


```

# 결측치를 0으로 채우기
df = df.fillna(0)

# "CarrierDelay" 컬럼의 "NA" 값을 0으로 대체
df = df.withColumn("CarrierDelay", when(df["CarrierDelay"] == "NA", 0).otherwise(df["CarrierDelay"]))

# "WeatherDelay" 컬럼의 "NA" 값을 0으로 대체
df = df.withColumn("WeatherDelay", when(df["WeatherDelay"] == "NA", 0).otherwise(df["WeatherDelay"]))

# "NASDelay" 컬럼의 "NA" 값을 0으로 대체
df = df.withColumn("NASDelay", when(df["NASDelay"] == "NA", 0).otherwise(df["NASDelay"]))

# "SecurityDelay" 컬럼의 "NA" 값을 0으로 대체
df = df.withColumn("SecurityDelay", when(df["SecurityDelay"] == "NA", 0).otherwise(df["SecurityDelay"]))

# "LateAircraftDelay" 컬럼의 "NA" 값을 0으로 대체
df = df.withColumn("LateAircraftDelay", when(df["LateAircraftDelay"] == "NA", 0).otherwise(df["LateAircraftDelay"]))

# CancellationCode 컬럼의 None 값을 0 으로 대체

df = df.withColumn("CancellationCode", when(df["CancellationCode"] == "None", 0 ).otherwise(df["CancellationCode"]))
```

Schema 확인

***


```
df.printSchema()
```

모델 학습

***

```
 'ArrDelay'가 10분 이상인 경우 1(지연), 그렇지 않으면 0(정시)로 설정한 새로운 열 'label' 생성
df = df.withColumn("label", when(df["ArrDelay"] >= 10, 1).otherwise(0))

# 데이터의 피처 열 이름들을 리스트에 저장합니다.
feature_columns = ["Year", "Month", "DayofMonth", "DayOfWeek", 
                   "CRSDepTime", "CRSArrTime", 
                   "FlightNum", "Distance"]



# VectorAssembler를 사용하여 피처 열들을 단일 벡터 열로 결합합니다.
assembler = VectorAssembler(inputCols=feature_columns, outputCol="features")
data = assembler.transform(df)

# 로지스틱 회귀 모델 정의
lr = LogisticRegression(featuresCol="features", labelCol="label")

# 모델 학습
model = lr.fit(data)

# 예측
predictions = model.transform(data)

predictions.select("label", "prediction", "probability").show()


evaluator = BinaryClassificationEvaluator()
accuracy = evaluator.evaluate(predictions)

print("Accuracy: ", accuracy) 
```

사용자 입력 받기 

***

```
# 예시 데이터 ( flask 에서 클라이언트가 입력 한 데이터들 )
user_input = {"Year": 2008, "Month": 1, "DayofMonth": 3, "DayOfWeek": 4,
              "CRSDepTime": 1520, "CRSArrTime":1620,
              "FlightNum":714,"Distance":303}

# Row 객체로 변환
user_row = Row(**user_input)

# DataFrame 생성
user_df = spark.createDataFrame([user_row])

# 피처 벡터 생성
user_data = assembler.transform(user_df)

# 예측 생성
user_prediction = model.transform(user_data)

# 지연될 확률 추출 및 출력
delay_probability = user_prediction.select("probability").rdd.map(lambda x: x[0][1]).collect()[0]
print(f"해당 항공의 지연 확률은 : {delay_probability * 100:.2f} % 입니다.")
```
