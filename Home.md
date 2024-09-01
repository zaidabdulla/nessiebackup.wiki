Welcome to Dremio Setup Home

**Nessie Catalog Setup:**

* General-->URL: http://10.2.172.4:19120/api/v2
![image](https://github.com/user-attachments/assets/dd970222-84f0-4916-a7b9-c038bb4a65e6)
* Storage:
![image](https://github.com/user-attachments/assets/a6dc99ea-cfb0-4e31-b0bb-f8b7ef0a0c1c)


**Object Storage- Minio:**
* General:
![image](https://github.com/user-attachments/assets/f9a93474-6dd4-4821-8ecb-dca88fec8f5c)
* Advance Option:
![image](https://github.com/user-attachments/assets/864940f8-9cd0-41f7-a721-f03a66ef3e44)

**Postgresql Connect [if needed]:**
![image](https://github.com/user-attachments/assets/a973dc7f-d9b4-4b17-b9e2-05c806b21b46)

############################################################################################################################
spark-sql \
  --packages org.apache.iceberg:iceberg-spark-runtime-3.3_2.12:1.3.1,org.projectnessie.nessie-integrations:nessie-spark-extensions-3.3_2.12:0.59.0,software.amazon.awssdk:bundle:2.17.178,software.amazon.awssdk:url-connection-client:2.17.178 \
  --conf spark.sql.extensions=org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions,org.projectnessie.spark.extensions.NessieSparkSessionExtensions \
  --conf spark.sql.catalog.nessie=org.apache.iceberg.spark.SparkCatalog \
  --conf spark.sql.catalog.nessie.warehouse=s3://EXAMPLE \
  --conf spark.sql.catalog.nessie.catalog-impl=org.apache.iceberg.nessie.NessieCatalog \
  --conf spark.sql.catalog.nessie.io-impl=org.apache.iceberg.io.ResolvingFileIO \
  --conf spark.sql.catalog.nessie.uri=http://localhost:19120/api/v1 \
  --conf spark.sql.catalog.nessie.ref=main \
  --conf spark.sql.catalog.nessie.cache-enabled=false
