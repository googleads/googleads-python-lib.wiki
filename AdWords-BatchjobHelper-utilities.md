# Overview

If you use the [BatchJobService](https://developers.google.com/adwords/api/docs/reference/latest/BatchJobService)
in the AdWords API, you should probably use the `BatchJobHelper` utility found
in [adwords.py](https://github.com/googleads/googleads-python-lib/blob/master/googleads/adwords.py).
This utility handles the following interactions with Google Cloud Storage for you
transparently:

* Uploading operations for a given `BatchJob`, either incrementally or via a
  single method call.

* Parsing the results of a completed `BatchJob`, transforming it into a
  dictionary object.

For more information about the utility, check out the [Batch Processing Guide](https://developers.google.com/adwords/api/docs/guides/batch-jobs),
as well as the [code examples](https://developers.google.com/adwords/api/docs/guides/batch-jobs#code_examples)
at the end of the guide.


# Key Objects

## BatchJobHelper

* Provides the `UploadOperations` method for uploading batch job operations in
  a single request.

* Provides the `GetIncrementalUploadHelper` method for handling incremental
  uploads.

* Provides the `ParseResponse` method to parse the contents of the response.

## IncrementalUploader

* Stores state information of the uploads for a given `BatchJob`.

* Primarily intended to be used for *incremental* uploads.

* You can serialize and deserialize an IncrementalUploader instance with the
  `Dump` and `Load` methods respectively, so you can more easily stop and
  resume uploading operations for a `BatchJob`.