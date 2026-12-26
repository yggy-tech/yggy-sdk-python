# GetDocumentEnrichment200ResponseRecordsInnerAcl


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_system** | **str** |  | 
**everyone** | **bool** |  | 
**captured_at** | **str** |  | 
**principal_count** | **int** |  | 
**principals** | [**List[GetDocumentEnrichment200ResponseRecordsInnerAclPrincipalsInner]**](GetDocumentEnrichment200ResponseRecordsInnerAclPrincipalsInner.md) |  | 
**principals_truncated** | **bool** | More principals than returned; page with principalOffset. | 
**principals_hidden** | **bool** | The caller lacks &#x60;sourceAccess:read&#x60;: &#x60;principals&#x60; is empty, &#x60;principalCount&#x60; stays. | 

## Example

```python
from yggy.models.get_document_enrichment200_response_records_inner_acl import GetDocumentEnrichment200ResponseRecordsInnerAcl

# TODO update the JSON string below
json = "{}"
# create an instance of GetDocumentEnrichment200ResponseRecordsInnerAcl from a JSON string
get_document_enrichment200_response_records_inner_acl_instance = GetDocumentEnrichment200ResponseRecordsInnerAcl.from_json(json)
# print the JSON string representation of the object
print(GetDocumentEnrichment200ResponseRecordsInnerAcl.to_json())

# convert the object into a dict
get_document_enrichment200_response_records_inner_acl_dict = get_document_enrichment200_response_records_inner_acl_instance.to_dict()
# create an instance of GetDocumentEnrichment200ResponseRecordsInnerAcl from a dict
get_document_enrichment200_response_records_inner_acl_from_dict = GetDocumentEnrichment200ResponseRecordsInnerAcl.from_dict(get_document_enrichment200_response_records_inner_acl_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


