# PushEnrichmentRequestRecordsInnerAclPrincipalsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** |  | 
**id** | **str** |  | 
**display_name** | **str** |  | [optional] 
**email** | **str** |  | [optional] 
**rights** | **List[str]** |  | [optional] [default to []]
**inherited** | **bool** |  | [optional] 

## Example

```python
from yggy.models.push_enrichment_request_records_inner_acl_principals_inner import PushEnrichmentRequestRecordsInnerAclPrincipalsInner

# TODO update the JSON string below
json = "{}"
# create an instance of PushEnrichmentRequestRecordsInnerAclPrincipalsInner from a JSON string
push_enrichment_request_records_inner_acl_principals_inner_instance = PushEnrichmentRequestRecordsInnerAclPrincipalsInner.from_json(json)
# print the JSON string representation of the object
print(PushEnrichmentRequestRecordsInnerAclPrincipalsInner.to_json())

# convert the object into a dict
push_enrichment_request_records_inner_acl_principals_inner_dict = push_enrichment_request_records_inner_acl_principals_inner_instance.to_dict()
# create an instance of PushEnrichmentRequestRecordsInnerAclPrincipalsInner from a dict
push_enrichment_request_records_inner_acl_principals_inner_from_dict = PushEnrichmentRequestRecordsInnerAclPrincipalsInner.from_dict(push_enrichment_request_records_inner_acl_principals_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


