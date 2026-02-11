Connecter DVC à MinIO

Ajouter le remote :
dvc remote add -d minio s3://linbart-data


Configurer endpoint :
dvc remote modify minio endpointurl http://localhost:9000


Ajouter credentials :

dvc remote modify minio access_key_id minio
dvc remote modify minio secret_access_key minio@dmin
