# PushEnrichmentRequestRecordsInnerPii


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**findings** | [**List[PushEnrichmentRequestRecordsInnerPiiFindingsInner]**](PushEnrichmentRequestRecordsInnerPiiFindingsInner.md) |  | [optional] [default to []]

## Example

```python
from yggy.models.push_enrichment_request_records_inner_pii import PushEnrichmentRequestRecordsInnerPii

# TODO update the JSON string below
json = "{}"
# create an instance of PushEnrichmentRequestRecordsInnerPii from a JSON string
push_enrichment_request_records_inner_pii_instance = PushEnrichmentRequestRecordsInnerPii.from_json(json)
# print the JSON string representation of the object
print(PushEnrichmentRequestRecordsInnerPii.to_json())

# convert the object into a dict
push_enrichment_request_records_inner_pii_dict = push_enrichment_request_records_inner_pii_instance.to_dict()
# create an instance of PushEnrichmentRequestRecordsInnerPii from a dict
push_enrichment_request_records_inner_pii_from_dict = PushEnrichmentRequestRecordsInnerPii.from_dict(push_enrichment_request_records_inner_pii_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


