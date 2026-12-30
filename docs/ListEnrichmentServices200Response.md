# ListEnrichmentServices200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**services** | [**List[ListEnrichmentServices200ResponseServicesInner]**](ListEnrichmentServices200ResponseServicesInner.md) |  | 

## Example

```python
from yggy.models.list_enrichment_services200_response import ListEnrichmentServices200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ListEnrichmentServices200Response from a JSON string
list_enrichment_services200_response_instance = ListEnrichmentServices200Response.from_json(json)
# print the JSON string representation of the object
print(ListEnrichmentServices200Response.to_json())

# convert the object into a dict
list_enrichment_services200_response_dict = list_enrichment_services200_response_instance.to_dict()
# create an instance of ListEnrichmentServices200Response from a dict
list_enrichment_services200_response_from_dict = ListEnrichmentServices200Response.from_dict(list_enrichment_services200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


