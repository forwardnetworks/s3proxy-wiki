Some storage backends do not support all the features of S3:

* Atmos does not support multi-part upload
* Azure limits container names to 63 characters and restricts character set to lowercase alphanumeric and dash
* Azure and Google do not allow arbitrary list markers, partially emulated by mapping the last key to the opaque marker
* Azure and Google do not return ETag as an MD5 hash, instead returning opaque data
* filesystem does not atomically replace objects
* filesystem does not support object metadata on Mac OS X, see [JDK-8030048](https://bugs.openjdk.java.net/browse/JDK-8030048)
* Swift does not support Content-Language headers
* Swift does not support deleting user metadata keys, only replacing them
* Swift exposes multipart upload parts as regular keys