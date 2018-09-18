# Overview

The client library includes a ReportDownloader utility for the AdWords API. This page
describes the options it offers for processing report results.

For examples of how to construct and issue report requests, see the following
example directory: `/examples/adwords/v201605/reporting`

## Download report contents as a string

Use the approach below to download a report's contents as a string with
embedded newlines. With this approach, you will hold the entire contents of the
report in memory, so this is not the best option for large reports. Instead,
consider downloading to a file or processing the report contents as a stream.


```
report_downloader.DownloadReportAsString(report_definition)
```


## Download report contents to a file

Use the approach below to download a report's contents to a file.


```
with open(filename, 'w') as handler:
  report_downloader.DownloadReport(report_definition, handler)
```


## Process the report contents as a stream

Use the approach below to process a report's contents as a stream. This
is useful if the report output is extremely large and you do not want to hold
the entire contents in memory.


```
# The chunk size used for the report download.
CHUNK_SIZE = 16 * 1024

stream = report_downloader.DownloadReportAsStream(report_definition)

try:
  while True:
    chunk = stream_data.read(CHUNK_SIZE)
    if not chunk: break
    # Process the chunk of report contents...
finally:
  report_data.close()
  stream_data.close()
```

**Note:** Keep in mind what format you requested when working with the response.
For example, gzipped formats such as `GZIPPED_CSV` and `GZIPPED_XML` should be
saved in binary mode.