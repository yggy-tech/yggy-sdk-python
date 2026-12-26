# PushEnrichment200ResponseResultsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**index** | **int** | Position of the record in the request. | 
**status** | **str** | &#x60;attached&#x60;: stored for the documents in &#x60;documentIds&#x60;, at most 20 per hash or path. &#x60;pending&#x60;: no document matches yet; the record attaches when a file with this hash or connection and path arrives, within 30 days. &#x60;rejected&#x60;: see &#x60;reason&#x60;. | 
**document_ids** | **List[str]** |  | [optional] 
**reason** | **str** | Set with &#x60;rejected&#x60;. | [optional] 

## Example

```python
from yggy.models.push_enrichment200_response_results_inner import PushEnrichment200ResponseResultsInner

# TODO update the JSON string below
json = "{}"
# create an instance of PushEnrichment200ResponseResultsInner from a JSON string
push_enrichment200_response_results_inner_instance = PushEnrichment200ResponseResultsInner.from_json(json)
# print the JSON string representation of the object
print(PushEnrichment200ResponseResultsInner.to_json())

# convert the object into a dict
push_enrichment200_response_results_inner_dict = push_enrichment200_response_results_inner_instance.to_dict()
# create an instance of PushEnrichment200ResponseResultsInner from a dict
push_enrichment200_response_results_inner_from_dict = PushEnrichment200ResponseResultsInner.from_dict(push_enrichment200_response_results_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


