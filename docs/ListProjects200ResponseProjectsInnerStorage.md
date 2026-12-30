# ListProjects200ResponseProjectsInnerStorage

Whether it is archived. Null when `isMember` is false.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **str** | &#x60;archiving&#x60; and &#x60;restoring&#x60; run in the background; anything but &#x60;active&#x60; is read-only. | 
**archived_at** | **str** | Null unless the project is archived | 
**archive_bytes** | **int** | Size of the archive; null unless archived | 
**search_incomplete** | **bool** | True after a restore while search by meaning is still being completed. The facts are already back. | 

## Example

```python
from yggy.models.list_projects200_response_projects_inner_storage import ListProjects200ResponseProjectsInnerStorage

# TODO update the JSON string below
json = "{}"
# create an instance of ListProjects200ResponseProjectsInnerStorage from a JSON string
list_projects200_response_projects_inner_storage_instance = ListProjects200ResponseProjectsInnerStorage.from_json(json)
# print the JSON string representation of the object
print(ListProjects200ResponseProjectsInnerStorage.to_json())

# convert the object into a dict
list_projects200_response_projects_inner_storage_dict = list_projects200_response_projects_inner_storage_instance.to_dict()
# create an instance of ListProjects200ResponseProjectsInnerStorage from a dict
list_projects200_response_projects_inner_storage_from_dict = ListProjects200ResponseProjectsInnerStorage.from_dict(list_projects200_response_projects_inner_storage_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


