\# CITYFLOW — Smart Urban Mobility and Traffic Analysis



A Big Data project for analyzing urban traffic patterns and mobility conditions using Hadoop, Apache Spark, and Machine Learning.



\## 1. Project Overview



CityFlow is a Big Data project designed to process and analyze urban traffic and mobility data. The project focuses on identifying traffic congestion patterns based on geographical locations, time periods, weather conditions, and traffic incidents.



The project implements a Big Data processing pipeline using Docker, Hadoop Distributed File System (HDFS), and Apache Spark. The processed dataset is also used to develop a traffic congestion classification model using Multinomial Logistic Regression.



\*\*Dataset note:\*\* The dataset used in this project is simulated data and does not represent direct measurements from actual traffic sensors.



\## 2. Project Objectives



\- Implement a Big Data environment using Hadoop and Apache Spark.

\- Store and process traffic datasets using HDFS.

\- Perform data preprocessing and quality validation.

\- Analyze traffic patterns based on spatial and temporal dimensions.

\- Examine traffic conditions associated with weather and road incidents.

\- Develop a Machine Learning model to classify traffic congestion levels.



\## 3. Technologies Used



| Technology | Purpose |

|---|---|

| Docker \& Docker Compose | Containerized project environment |

| Apache Hadoop 3.4.3 | Distributed storage infrastructure |

| HDFS | Dataset storage |

| Apache Spark 3.5.6 | Data processing and analysis |

| Spark MLlib | Machine Learning implementation |

| Python | Data processing and analysis scripts |

| Parquet | Processed dataset storage |

| Git \& GitHub | Version control and project documentation |



\## 4. Dataset Overview



\*\*Dataset:\*\* `smart\_city\_traffic\_mobility.csv`



| Attribute | Description |

|---|---|

| Total records | 204,000 |

| Total columns | 47 |

| Data period | January 1 – March 26, 2026 |

| City zones | 6 |

| Road segments | 94 |

| Intersections | 100 |

| Target variable | `congestion\_level` |



The target variable represents four traffic congestion categories:



\- Low

\- Moderate

\- High

\- Severe



\## 5. System Architecture and Data Processing Flow



The project follows this processing pipeline:



```text

Source Dataset (CSV)

&#x20;       |

&#x20;       v

&#x20;  Hadoop HDFS

&#x20;       |

&#x20;       v

&#x20;Apache Spark

&#x20;       |

&#x20;       v

&#x20;Data Preprocessing

&#x20;       |

&#x20;       v

&#x20;Quality Validation

&#x20;       |

&#x20;       v

&#x20;Processed Dataset (Parquet)

&#x20;       |

&#x20;       +----------------------+

&#x20;       |                      |

&#x20;       v                      v

&#x20;Traffic Analysis       Machine Learning

&#x20;       |                      |

&#x20;       v                      v

&#x20;Analysis Results       Model Evaluation

```



The project environment is containerized using Docker Compose. Apache Spark is executed in local mode using `local\[2]`.



\## 6. Data Preprocessing and Quality Validation



The preprocessing stage includes:



\- Reading the raw dataset from HDFS.

\- Checking missing values.

\- Checking duplicate records.

\- Trimming unnecessary whitespace in string columns.

\- Removing duplicate records when present.

\- Converting the cleaned dataset into Parquet format.

\- Verifying the processed dataset.



\*\*Quality validation results:\*\*



| Validation | Result |

|---|---:|

| Total records | 204,000 |

| Total columns | 47 |

| Missing values | 0 |

| Duplicate records | 0 |

| Records removed | 0 |



The processed dataset is stored in HDFS at:



`/cityflow/processed/cityflow\_clean`



\## 7. Traffic Data Analysis



Three main analyses were conducted using Apache Spark.



\### 7.1 Spatial Analysis



Analyzes traffic conditions based on:



\- City zones.

\- Road types.

\- Average vehicle count.

\- Average vehicle speed.

\- Percentage of High and Severe congestion.



\### 7.2 Temporal Analysis



Analyzes traffic patterns based on:



\- Hourly traffic conditions.

\- Peak periods.

\- Weekday and weekend comparisons.

\- Average vehicle count, speed, and waiting time.



One of the findings is that the Midday period recorded 100% High and Severe congestion within its aggregated records.



\### 7.3 Weather and Incident Analysis



Examines traffic conditions associated with:



\- Weather conditions.

\- Accidents.

\- Road construction.



For example, records with accidents showed an average speed of 29.21 and an average waiting time of 63.06, compared with 42.50 and 11.12 respectively in records without accidents.



These findings indicate associations in the dataset and should not be interpreted as proof of causation.



\## 8. Machine Learning



The project applies \*\*Multinomial Logistic Regression\*\* using Apache Spark MLlib to classify traffic congestion levels.



| Configuration | Value |

|---|---|

| Algorithm | Multinomial Logistic Regression |

| Dataset size | 204,000 records |

| Training data | 163,167 records |

| Testing data | 40,833 records |

| Target variable | `congestion\_level` |



\### Model Evaluation Results



| Metric | Score |

|---|---:|

| Accuracy | 94.71% |

| Weighted Precision | 94.50% |

| Weighted Recall | 94.71% |

| Weighted F1-Score | 94.42% |

| Macro F1-Score | 87.42% |



The model achieved 94.71% accuracy. However, performance varied across congestion categories, with the Moderate class having a lower recall than the other classes.



The trained model was saved in HDFS at:



`/cityflow/models/logistic\_regression`



\## 9. Project Structure



```text

CityFlow-BigData/

│

├── dataset/

│   └── smart\_city\_traffic\_mobility.csv

│

├── dokumentasi/

│   ├── dokumentasi dataset anggota1 - 139.pdf

│   ├── dokumentasi kasar anggota2- 166.docx

│   └── dokumentasi kasar anggota3 - 153.txt

│

├── hadoop/

│   └── conf/

│       ├── core-site.xml

│       ├── hdfs-site.xml

│       ├── mapred-site.xml

│       └── yarn-site.xml

│

├── output/

│   ├── CityFlow\_Clean\_Parquet\_Member3.zip

│   └── member3/

│       └── cityflow\_clean/

│

├── scripts/

│

├── spark/

│   └── app/

│       ├── analysis\_1\_spatial.py

│       ├── analysis\_2\_temporal.py

│       ├── analysis\_3\_weather\_incident.py

│       ├── export\_for\_member3.py

│       ├── inspect\_schema.py

│       ├── member3\_ml.py

│       ├── preprocessing.py

│       ├── quality\_check.py

│       ├── test\_hdfs.py

│       └── verify\_parquet.py

│

├── docker-compose.yml

└── README.md

```



\## 10. Team Contributions



The project was developed collaboratively by three members.



\### Member 1 — Dataset and Research Preparation (Ata Annisa'i Azka - 24051204139)



\- Dataset preparation and research.

\- Background and problem identification.

\- Project objectives and references.

\- Research introduction and documentation.



\### Member 2 — Big Data Infrastructure and Data Processing (Stefi Febianova - 24051204166)



\- Docker environment setup.

\- Hadoop and HDFS configuration.

\- Apache Spark setup and execution.

\- Dataset ingestion and preprocessing.

\- Data quality validation.

\- Parquet conversion and verification.

\- Spatial, temporal, weather, and incident analysis.



\### Member 3 — Machine Learning and Model Evaluation (AidaRotila - 24051204153)



\- Machine Learning implementation using Spark MLlib.

\- Multinomial Logistic Regression development.

\- Model training and testing.

\- Performance evaluation.

\- Model storage in HDFS.



All members contributed collaboratively to the final project report, research article, documentation, and presentation.



\## 11. Repository



GitHub Repository:



https://github.com/Stefi-Febianova/CityFlow-BigData



\## 12. Notes and Limitations



\- The dataset is simulated and should not be considered direct real-world traffic sensor data.

\- Traffic analysis results describe patterns and associations within the available dataset.

\- The Machine Learning model's performance is based on the dataset and evaluation procedure used in this project.

\- The Docker Compose environment uses local Spark execution with `local\[2]`.



\---



\*\*CityFlow — Big Data Final Project\*\*



Group 3

