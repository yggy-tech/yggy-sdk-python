# PushEnrichmentRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**records** | [**List[PushEnrichmentRequestRecordsInner]**](PushEnrichmentRequestRecordsInner.md) | One to 100 records. | 

## Example

```python
from yggy.models.push_enrichment_request import PushEnrichmentRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PushEnrichmentRequest from a JSON string
push_enrichment_request_instance = PushEnrichmentRequest.from_json(json)
# print the JSON string representation of the object
print(PushEnrichmentRequest.to_json())

# convert the object into a dict
push_enrichment_request_dict = push_enrichment_request_instance.to_dict()
# create an instance of PushEnrichmentRequest from a dict
push_enrichment_request_from_dict = PushEnrichmentRequest.from_dict(push_enrichment_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


