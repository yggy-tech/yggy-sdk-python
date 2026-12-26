# ListEnrichmentServices200ResponseServicesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**producer** | **str** |  | 
**documents** | **int** |  | 
**last_received_at** | **str** |  | 

## Example

```python
from yggy.models.list_enrichment_services200_response_services_inner import ListEnrichmentServices200ResponseServicesInner

# TODO update the JSON string below
json = "{}"
# create an instance of ListEnrichmentServices200ResponseServicesInner from a JSON string
list_enrichment_services200_response_services_inner_instance = ListEnrichmentServices200ResponseServicesInner.from_json(json)
# print the JSON string representation of the object
print(ListEnrichmentServices200ResponseServicesInner.to_json())

# convert the object into a dict
list_enrichment_services200_response_services_inner_dict = list_enrichment_services200_response_services_inner_instance.to_dict()
# create an instance of ListEnrichmentServices200ResponseServicesInner from a dict
list_enrichment_services200_response_services_inner_from_dict = ListEnrichmentServices200ResponseServicesInner.from_dict(list_enrichment_services200_response_services_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


