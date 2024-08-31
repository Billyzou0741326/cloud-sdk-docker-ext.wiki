# Source Code

cloud-sdk source code can be obtained from the official distribution at `gs://cloud-sdk-release/google-cloud-cli-CLOUD_SDK_VERSION-linux-ARCH.tar.gz`.

| Release Version | Arch   | Path to gs (linux)                                                   |
|-----------------|--------|----------------------------------------------------------------------|
| 490.0.0         | x86_64 | gs://cloud-sdk-release/google-cloud-cli-490.0.0-linux-x86_64.tar.gz  |
| 490.0.0         | x86    | gs://cloud-sdk-release/google-cloud-cli-490.0.0-linux-x86.tar.gz     |
| 490.0.0         | arm    | gs://cloud-sdk-release/google-cloud-cli-490.0.0-linux-arm.tar.gz     |

To get the list of distributions available, use `gsutil ls`:

```
gsutil ls gs://cloud-sdk-release/
```

Download a specific version:

```
gsutil cp gs://cloud-sdk-release/google-cloud-cli-490.0.0-linux-x86_64.tar.gz .
```

Extract the distribution:

```
tar xvzf google-cloud-cli-490.0.0-linux-x86_64.tar.gz
```

The source code is included.