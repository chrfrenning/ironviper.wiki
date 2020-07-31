I'm designing the application to be decentralized, composed of micro-services and easy to extend through an event model. Individual components inform the system of what they do through events sent on EventGrid.



## The first event

We're using Azure Storage for ingesting files. When a new file is added to 'file-store', we have a subscription that creates a queue item in the 'extract-queue' storage queue.

Why are we transitioning from one queue to another, you may ask? We *could* have sent the event from EventGrid directly to a web service, e.g. an Azure Function to do work.

1. We want to put the item back in the queue if the operation fails
1. We want to monitor the queue and make sure we have sufficient workers to deal with the workload in reasonable time (meaning we increase the number of running containers until we can process the entire queue in <10 minutes)
1. You can still use this method - if you want to extend the system at this early stage, simply subscribe for the same event and hook it up directly to your Azure function. However, it may make more sense to read on in this doc and subscribe to the NewFile event - which happens after we've assigned id's, extracted metadata and created thumbs+previews.

__Remarks:__ This is OK for the PoC, but normally users should not have write permissions to the storage container. In the MVP, we need to 1) authenticate users and 2) authorize the upload. One way to do this can be to create an API that returns a blob destination (suggested id) with a SAS token, then let the client write to blob storage using this temporary authentication.



## Event Types

### NewFile

|Property|Value|
|---|---|
|Type|NewFile|
|Subject|*id*|
|Data|json_payload|

```
json_payload = {
    'filename' = '',
    'extension' = '',
    'pat'h = ''
}
```

### NewFolder

|Property|Value|
|---|---|
|Type|NewFolder|
|Subject|*path_to_folder*|
|Data|Nothing|