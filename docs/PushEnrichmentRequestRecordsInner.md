# PushEnrichmentRequestRecordsInner

`subject` takes exactly one of `documentId`, `sha256`, or `connectionId` with `sourcePath`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_schema** | **str** |  | 
**subject** | [**PushEnrichmentRequestRecordsInnerSubject**](PushEnrichmentRequestRecordsInnerSubject.md) |  | 
**producer** | [**PushEnrichmentRequestRecordsInnerProducer**](PushEnrichmentRequestRecordsInnerProducer.md) |  | 
**labels** | [**List[PushEnrichmentRequestRecordsInnerLabelsInner]**](PushEnrichmentRequestRecordsInnerLabelsInner.md) |  | [optional] 
**pii** | [**PushEnrichmentRequestRecordsInnerPii**](PushEnrichmentRequestRecordsInnerPii.md) |  | [optional] 
**acl** | [**PushEnrichmentRequestRecordsInnerAcl**](PushEnrichmentRequestRecordsInnerAcl.md) |  | [optional] 
**extra** | [**Dict[str, PushEnrichmentRequestRecordsInnerExtraValue]**](PushEnrichmentRequestRecordsInnerExtraValue.md) |  | [optional] 

## Example

```python
from yggy.models.push_enrichment_request_records_inner import PushEnrichmentRequestRecordsInner

# TODO update the JSON string below
json = "{}"
# create an instance of PushEnrichmentRequestRecordsInner from a JSON string
push_enrichment_request_records_inner_instance = PushEnrichmentRequestRecordsInner.from_json(json)
# print the JSON string representation of the object
print(PushEnrichmentRequestRecordsInner.to_json())

# convert the object into a dict
push_enrichment_request_records_inner_dict = push_enrichment_request_records_inner_instance.to_dict()
# create an instance of PushEnrichmentRequestRecordsInner from a dict
push_enrichment_request_records_inner_from_dict = PushEnrichmentRequestRecordsInner.from_dict(push_enrichment_request_records_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


