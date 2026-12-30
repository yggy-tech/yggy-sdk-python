# PushEnrichmentRequestRecordsInnerAcl


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_system** | **str** |  | [optional] 
**everyone** | **bool** |  | [optional] 
**principals** | [**List[PushEnrichmentRequestRecordsInnerAclPrincipalsInner]**](PushEnrichmentRequestRecordsInnerAclPrincipalsInner.md) |  | [optional] [default to []]
**captured_at** | **datetime** |  | [optional] 

## Example

```python
from yggy.models.push_enrichment_request_records_inner_acl import PushEnrichmentRequestRecordsInnerAcl

# TODO update the JSON string below
json = "{}"
# create an instance of PushEnrichmentRequestRecordsInnerAcl from a JSON string
push_enrichment_request_records_inner_acl_instance = PushEnrichmentRequestRecordsInnerAcl.from_json(json)
# print the JSON string representation of the object
print(PushEnrichmentRequestRecordsInnerAcl.to_json())

# convert the object into a dict
push_enrichment_request_records_inner_acl_dict = push_enrichment_request_records_inner_acl_instance.to_dict()
# create an instance of PushEnrichmentRequestRecordsInnerAcl from a dict
push_enrichment_request_records_inner_acl_from_dict = PushEnrichmentRequestRecordsInnerAcl.from_dict(push_enrichment_request_records_inner_acl_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


