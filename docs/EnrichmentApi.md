# yggy.EnrichmentApi

All URIs are relative to *https://api.yggy.tech*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_document_enrichment**](EnrichmentApi.md#get_document_enrichment) | **GET** /api/v1/documents/{id}/enrichment | Read a document&#39;s enrichment
[**list_enrichment_services**](EnrichmentApi.md#list_enrichment_services) | **GET** /api/v1/enrichment/services | List enrichment services
[**push_enrichment**](EnrichmentApi.md#push_enrichment) | **PUT** /api/v1/enrichment | Send enrichment records for documents


# **get_document_enrichment**
> GetDocumentEnrichment200Response get_document_enrichment(id, principal_limit=principal_limit, principal_offset=principal_offset, x_yggy_organization_id=x_yggy_organization_id)

Read a document's enrichment

The current record from each enrichment service for the document: labels, PII types and counts, who has access in the source, and extra keys.

### Example

* Api Key Authentication (apiKeyAuth):
* Bearer Authentication (bearerAuth):

```python
import yggy
from yggy.models.get_document_enrichment200_response import GetDocumentEnrichment200Response
from yggy.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.yggy.tech
# See configuration.py for a list of all supported configuration parameters.
configuration = yggy.Configuration(
    host = "https://api.yggy.tech"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKeyAuth
configuration.api_key['apiKeyAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKeyAuth'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = yggy.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with yggy.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = yggy.EnrichmentApi(api_client)
    id = 'id_example' # str | 
    principal_limit = 56 # int |  (optional)
    principal_offset = 56 # int |  (optional)
    x_yggy_organization_id = 'x_yggy_organization_id_example' # str |  (optional)

    try:
        # Read a document's enrichment
        api_response = api_instance.get_document_enrichment(id, principal_limit=principal_limit, principal_offset=principal_offset, x_yggy_organization_id=x_yggy_organization_id)
        print("The response of EnrichmentApi->get_document_enrichment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EnrichmentApi->get_document_enrichment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **principal_limit** | **int**|  | [optional] 
 **principal_offset** | **int**|  | [optional] 
 **x_yggy_organization_id** | **str**|  | [optional] 

### Return type

[**GetDocumentEnrichment200Response**](GetDocumentEnrichment200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Enrichment |  -  |
**404** | Document not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_enrichment_services**
> ListEnrichmentServices200Response list_enrichment_services(x_yggy_organization_id=x_yggy_organization_id)

List enrichment services

Services that sent enrichment records in this organization, with document count and last delivery.

### Example

* Api Key Authentication (apiKeyAuth):
* Bearer Authentication (bearerAuth):

```python
import yggy
from yggy.models.list_enrichment_services200_response import ListEnrichmentServices200Response
from yggy.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.yggy.tech
# See configuration.py for a list of all supported configuration parameters.
configuration = yggy.Configuration(
    host = "https://api.yggy.tech"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKeyAuth
configuration.api_key['apiKeyAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKeyAuth'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = yggy.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with yggy.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = yggy.EnrichmentApi(api_client)
    x_yggy_organization_id = 'x_yggy_organization_id_example' # str |  (optional)

    try:
        # List enrichment services
        api_response = api_instance.list_enrichment_services(x_yggy_organization_id=x_yggy_organization_id)
        print("The response of EnrichmentApi->list_enrichment_services:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EnrichmentApi->list_enrichment_services: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **x_yggy_organization_id** | **str**|  | [optional] 

### Return type

[**ListEnrichmentServices200Response**](ListEnrichmentServices200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Services |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **push_enrichment**
> PushEnrichment200Response push_enrichment(push_enrichment_request, x_yggy_organization_id=x_yggy_organization_id)

Send enrichment records for documents

Stores `yggy.enrichment/v1` records from a classification, PII or permissions service. The subject is a document id, the SHA-256 of the file, or a connection id with the file's source path. A newer record from the same producer replaces the current one for that document. Only documents in projects the caller can see are matched. PII is kept as types and counts; a `mask` list is ignored. `extra` keys appear in the document's source metadata as `ext.<producer>.<key>`. Unknown fields are ignored. Needs an API key with `enrichment:write`.

### Example

* Api Key Authentication (apiKeyAuth):
* Bearer Authentication (bearerAuth):

```python
import yggy
from yggy.models.push_enrichment200_response import PushEnrichment200Response
from yggy.models.push_enrichment_request import PushEnrichmentRequest
from yggy.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.yggy.tech
# See configuration.py for a list of all supported configuration parameters.
configuration = yggy.Configuration(
    host = "https://api.yggy.tech"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: apiKeyAuth
configuration.api_key['apiKeyAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['apiKeyAuth'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = yggy.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with yggy.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = yggy.EnrichmentApi(api_client)
    push_enrichment_request = yggy.PushEnrichmentRequest() # PushEnrichmentRequest | 
    x_yggy_organization_id = 'x_yggy_organization_id_example' # str |  (optional)

    try:
        # Send enrichment records for documents
        api_response = api_instance.push_enrichment(push_enrichment_request, x_yggy_organization_id=x_yggy_organization_id)
        print("The response of EnrichmentApi->push_enrichment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EnrichmentApi->push_enrichment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **push_enrichment_request** | [**PushEnrichmentRequest**](PushEnrichmentRequest.md)|  | 
 **x_yggy_organization_id** | **str**|  | [optional] 

### Return type

[**PushEnrichment200Response**](PushEnrichment200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | One result per record, in request order |  -  |
**403** | The API key lacks enrichment:write |  -  |
**404** | Enrichment is not turned on for this organization |  -  |
**413** | Request body over 20 MB |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

