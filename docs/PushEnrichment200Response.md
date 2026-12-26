# PushEnrichment200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**results** | [**List[PushEnrichment200ResponseResultsInner]**](PushEnrichment200ResponseResultsInner.md) |  | 

## Example

```python
from yggy.models.push_enrichment200_response import PushEnrichment200Response

# TODO update the JSON string below
json = "{}"
# create an instance of PushEnrichment200Response from a JSON string
push_enrichment200_response_instance = PushEnrichment200Response.from_json(json)
# print the JSON string representation of the object
print(PushEnrichment200Response.to_json())

# convert the object into a dict
push_enrichment200_response_dict = push_enrichment200_response_instance.to_dict()
# create an instance of PushEnrichment200Response from a dict
push_enrichment200_response_from_dict = PushEnrichment200Response.from_dict(push_enrichment200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


