📌 Descripción General
Este proceso ejecuta un trabajo de streaming con PySpark, que:

Se conecta a un clúster de Kafka en Confluent Cloud usando SASL_SSL.

Lee mensajes de un tópico Kafka (Pagos) en formato JSON.

Parsea los mensajes usando un esquema predefinido.

Renombra el campo Id a _id (para compatibilidad con MongoDB).

Inserta los datos de manera continua en una colección de MongoDB Atlas.

🛠️ Requisitos
Python 3.x

Apache Spark 3.4.x

PySpark

Acceso a:

Kafka (Confluent Cloud con autenticación SASL)

MongoDB Atlas (usuario con permisos de escritura)

Librerías incluidas en spark.jars.packages:

spark-sql-kafka-0-10_2.12

mongo-spark-connector_2.12

⚙️ Estructura del Proyecto

project
├── config.json         # Configuración de Kafka y MongoDB
├── kafka_to_mongo.py   # Script de PySpark Streaming
└── requirements.txt    # (Opcional) dependencias del proyecto

🧪 Esquema del Mensaje Kafka

{
  "Id": 1,
  "ClienteId": "C001",
  "Monto": 150.75,
  "FechaPago": "2025-05-06T14:35:00",
  "MetodoPago": "Transferencia",
  "Estado": "Confirmado"
}

✅ Notas
El campo Id es renombrado a _id para que MongoDB lo utilice como clave primaria.

El modo de salida es append ya que los datos se insertan como nuevas filas.

El checkpointLocation es obligatorio para operaciones de streaming con escritura.
