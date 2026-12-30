# GetDocumentEnrichment200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**document_id** | **str** |  | 
**records** | [**List[GetDocumentEnrichment200ResponseRecordsInner]**](GetDocumentEnrichment200ResponseRecordsInner.md) |  | 

## Example

```python
from yggy.models.get_document_enrichment200_response import GetDocumentEnrichment200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetDocumentEnrichment200Response from a JSON string
get_document_enrichment200_response_instance = GetDocumentEnrichment200Response.from_json(json)
# print the JSON string representation of the object
print(GetDocumentEnrichment200Response.to_json())

# convert the object into a dict
get_document_enrichment200_response_dict = get_document_enrichment200_response_instance.to_dict()
# create an instance of GetDocumentEnrichment200Response from a dict
get_document_enrichment200_response_from_dict = GetDocumentEnrichment200Response.from_dict(get_document_enrichment200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


