The Structured APIs are a
tool for manipulating all sorts of data, from unstructured log files to semi-structured CSV files
and highly structured Parquet files. These APIs refer to three core types of distributed collection
APIs:
Datasets
DataFrames
SQL tables and views

# Overview of Structured Spark Types
Spark is effectively a programming language of its own. Internally, Spark uses an engine called
Catalyst that maintains its own type information through the planning and processing of work. In
doing so, this opens up a wide variety of execution optimizations that make significant
differences. 

# DataFrames Versus Datasets
In essence, within the Structured APIs, there are two more APIs, the “untyped” DataFrames and
the “typed” Datasets. To say that DataFrames are untyped is aslightly inaccurate; they have
types, but Spark maintains them completely and only checks whether those types line up to those
specified in the schema at runtime. Datasets, on the other hand, check whether types conform to
the specification at compile time. Datasets are only available to Java Virtual Machine (JVM)–
based languages (Scala and Java) and we specify types with case classes or Java beans.

 What you need to know is that when you’re using DataFrames, you’re taking advantage of Spark’s
optimized internal format. This format applies the same efficiency gains to all of Spark’s
language APIs. 

#Rows
A row is nothing more than a record of data. Each record in a DataFrame must be of type Row, as
we can see when we collect the following DataFrames. 

# Spark Types
```scala
To work with the correct Scala types, use the following:
import org.apache.spark.sql.types._
val b = ByteType

To work with the correct Java types, you should use the factory methods in the following
package:
import org.apache.spark.sql.types.DataTypes;
ByteType x = DataTypes.ByteType;

Python types at times have certain requirements, which you can see listed in Table 4-1, as do
Scala and Java, which you can see listed in Tables 4-2 and 4-3, respectively. To work with the
correct Python types, use the following:
from pyspark.sql.types import *
b = ByteType()
```

# Overview of Structured API Execution

![image](https://user-images.githubusercontent.com/65204048/103126799-7754c080-46b5-11eb-88c4-f25fc876ac8e.png)


![image](https://user-images.githubusercontent.com/65204048/103126816-83d91900-46b5-11eb-9dee-459ca9ef2922.png)


![image](https://user-images.githubusercontent.com/65204048/103126828-92bfcb80-46b5-11eb-9bab-81f931b7d3f7.png)











