Some tools are configured to write to s3 with no option to configure the [storageclass](https://aws.amazon.com/s3/storage-classes/). This middleware will let those tools use the proxy with default or no storageclass and the proxy will write to the proxied s3 with a target storageclass.

Here is an example configuration used by a tools that do not support storageClass for writing to aws S3 using the standard-ia class.

Create the s3proxy.properties file 
```
s3proxy.storage-class-blobstore=STANDARD_IA
s3proxy.endpoint=http://127.0.0.1:8080
s3proxy.authorization=aws-v2-or-v4
s3proxy.identity=local-identity
s3proxy.credential=local-credential
jclouds.provider=aws-s3
jclouds.identity=AKIAXXXXXXXXXXXXXXXXXX
jclouds.credential=YYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYY
```

Start the s3proxy service
```
./s3proxy --properties s3proxy.properties
```

You'll see at the beginning of the logs the corresponding mapping 
```
Using storage class override backend
Configuration storage class: STANDARD_IA
Mapping storage storage class to: STANDARD_IA
```

Then with this configuration you can run this test 
```
export AWS_ACCESS_KEY_ID=local-identity
export AWS_SECRET_ACCESS_KEY=local-credential
echo "put me in test" > test.txt
aws s3 --endpoint-url http://127.0.0.1:8080 cp test.txt s3://mcourcy-testia/test.txt
aws  s3api head-object --endpoint-url http://127.0.0.1:8080 --bucket mcourcy-testia --key test.txt
```

The output
```
{
    "LastModified": "2024-07-21T17:00:44+00:00",
    "ContentLength": 15,
    "ETag": "\"a99a4b4b9e8204c1489f9f37dd21ec1f\"",
    "ContentEncoding": "",
    "ContentType": "text/plain",
    "Metadata": {},
    "StorageClass": "STANDARD_IA"
}
```

Shows that the object has been created to the target storage class. 

The mapping between JCloud tier and S3 storage class is outlined here 

| Cloud Tier | S3 Storage class |
|------------|------------------|
| STANDARD   | STANDARD         |
| INFREQUENT | STANDARD_IA      |
| ARCHIVE    | DEEP_ARCHIVE     |
