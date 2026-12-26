# ListDocuments200ResponseDocumentsInnerDuplicatesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**document_id** | **str** |  | 
**title** | **str** |  | 
**source_path** | **str** |  | 
**connection** | [**ListDocuments200ResponseDocumentsInnerDuplicatesInnerConnection**](ListDocuments200ResponseDocumentsInnerDuplicatesInnerConnection.md) |  | 
**linked_at** | **str** |  | 

## Example

```python
from yggy.models.list_documents200_response_documents_inner_duplicates_inner import ListDocuments200ResponseDocumentsInnerDuplicatesInner

# TODO update the JSON string below
json = "{}"
# create an instance of ListDocuments200ResponseDocumentsInnerDuplicatesInner from a JSON string
list_documents200_response_documents_inner_duplicates_inner_instance = ListDocuments200ResponseDocumentsInnerDuplicatesInner.from_json(json)
# print the JSON string representation of the object
print(ListDocuments200ResponseDocumentsInnerDuplicatesInner.to_json())

# convert the object into a dict
list_documents200_response_documents_inner_duplicates_inner_dict = list_documents200_response_documents_inner_duplicates_inner_instance.to_dict()
# create an instance of ListDocuments200ResponseDocumentsInnerDuplicatesInner from a dict
list_documents200_response_documents_inner_duplicates_inner_from_dict = ListDocuments200ResponseDocumentsInnerDuplicatesInner.from_dict(list_documents200_response_documents_inner_duplicates_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


