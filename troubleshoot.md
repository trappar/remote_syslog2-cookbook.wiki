### HTTP Request Returned 403 Forbidden

Change the `download_file` URL to point to a place where you have permission, since Github can deny your direct download from it. So, change the following option on your custom `attributes` file:

```
node['remote_syslog2']['install']['download_file'] = 'http://mydomain.com/papertrail/remote_syslog_XXX_YYY.tar.gz'
```

A good idea is upload it to AWS S3 and make it public to be possible the download.