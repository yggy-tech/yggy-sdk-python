# GetDocumentEnrichment200ResponseRecordsInnerAclPrincipalsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** | user, group, role, service or other | 
**id** | **str** |  | 
**display_name** | **str** |  | [optional] 
**email** | **str** |  | [optional] 
**rights** | **List[str]** |  | 
**inherited** | **bool** |  | [optional] 

## Example

```python
from yggy.models.get_document_enrichment200_response_records_inner_acl_principals_inner import GetDocumentEnrichment200ResponseRecordsInnerAclPrincipalsInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetDocumentEnrichment200ResponseRecordsInnerAclPrincipalsInner from a JSON string
get_document_enrichment200_response_records_inner_acl_principals_inner_instance = GetDocumentEnrichment200ResponseRecordsInnerAclPrincipalsInner.from_json(json)
# print the JSON string representation of the object
print(GetDocumentEnrichment200ResponseRecordsInnerAclPrincipalsInner.to_json())

# convert the object into a dict
get_document_enrichment200_response_records_inner_acl_principals_inner_dict = get_document_enrichment200_response_records_inner_acl_principals_inner_instance.to_dict()
# create an instance of GetDocumentEnrichment200ResponseRecordsInnerAclPrincipalsInner from a dict
get_document_enrichment200_response_records_inner_acl_principals_inner_from_dict = GetDocumentEnrichment200ResponseRecordsInnerAclPrincipalsInner.from_dict(get_document_enrichment200_response_records_inner_acl_principals_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


