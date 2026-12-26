# GetDocumentEnrichment200ResponseRecordsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**producer** | [**GetDocumentEnrichment200ResponseRecordsInnerProducer**](GetDocumentEnrichment200ResponseRecordsInnerProducer.md) |  | 
**var_schema** | **str** |  | 
**document_version** | **int** |  | 
**labels** | [**List[GetDocumentEnrichment200ResponseRecordsInnerLabelsInner]**](GetDocumentEnrichment200ResponseRecordsInnerLabelsInner.md) |  | 
**pii** | [**List[GetDocumentEnrichment200ResponseRecordsInnerPiiInner]**](GetDocumentEnrichment200ResponseRecordsInnerPiiInner.md) |  | 
**acl** | [**GetDocumentEnrichment200ResponseRecordsInnerAcl**](GetDocumentEnrichment200ResponseRecordsInnerAcl.md) |  | 
**extra** | [**Dict[str, GetDocumentEnrichment200ResponseRecordsInnerExtraValue]**](GetDocumentEnrichment200ResponseRecordsInnerExtraValue.md) |  | 
**received_at** | **str** |  | 

## Example

```python
from yggy.models.get_document_enrichment200_response_records_inner import GetDocumentEnrichment200ResponseRecordsInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetDocumentEnrichment200ResponseRecordsInner from a JSON string
get_document_enrichment200_response_records_inner_instance = GetDocumentEnrichment200ResponseRecordsInner.from_json(json)
# print the JSON string representation of the object
print(GetDocumentEnrichment200ResponseRecordsInner.to_json())

# convert the object into a dict
get_document_enrichment200_response_records_inner_dict = get_document_enrichment200_response_records_inner_instance.to_dict()
# create an instance of GetDocumentEnrichment200ResponseRecordsInner from a dict
get_document_enrichment200_response_records_inner_from_dict = GetDocumentEnrichment200ResponseRecordsInner.from_dict(get_document_enrichment200_response_records_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


