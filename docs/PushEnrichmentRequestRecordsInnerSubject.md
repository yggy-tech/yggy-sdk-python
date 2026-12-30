# PushEnrichmentRequestRecordsInnerSubject


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**document_id** | **str** |  | [optional] 
**sha256** | **str** |  | [optional] 
**connection_id** | **str** |  | [optional] 
**source_path** | **str** |  | [optional] 

## Example

```python
from yggy.models.push_enrichment_request_records_inner_subject import PushEnrichmentRequestRecordsInnerSubject

# TODO update the JSON string below
json = "{}"
# create an instance of PushEnrichmentRequestRecordsInnerSubject from a JSON string
push_enrichment_request_records_inner_subject_instance = PushEnrichmentRequestRecordsInnerSubject.from_json(json)
# print the JSON string representation of the object
print(PushEnrichmentRequestRecordsInnerSubject.to_json())

# convert the object into a dict
push_enrichment_request_records_inner_subject_dict = push_enrichment_request_records_inner_subject_instance.to_dict()
# create an instance of PushEnrichmentRequestRecordsInnerSubject from a dict
push_enrichment_request_records_inner_subject_from_dict = PushEnrichmentRequestRecordsInnerSubject.from_dict(push_enrichment_request_records_inner_subject_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


