 - StorageのフォルダをVMインスタンスにDL
```
$ gsutil -m cp -R gs://{BUCKETNAME} ./{LOCALFOLDERNAME}
```
 - VMインスタンスのフォルダをStorageへアップロード
```
$ gsutil -m cp -R ./{LOCALFOLDERNAME} gs://{BUCKETNAME}
```