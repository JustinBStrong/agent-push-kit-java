# EventsApi

All URIs are relative to *https://api.chatdna.co/agent-push-kit/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getEvent**](EventsApi.md#getEvent) | **GET** /organizations/{organizationId}/events/{eventId} | Get one event including metadata |
| [**getEventWithHttpInfo**](EventsApi.md#getEventWithHttpInfo) | **GET** /organizations/{organizationId}/events/{eventId} | Get one event including metadata |
| [**listEvents**](EventsApi.md#listEvents) | **GET** /organizations/{organizationId}/events | List a paginated inbox |
| [**listEventsWithHttpInfo**](EventsApi.md#listEventsWithHttpInfo) | **GET** /organizations/{organizationId}/events | List a paginated inbox |
| [**listNotificationTypes**](EventsApi.md#listNotificationTypes) | **GET** /organizations/{organizationId}/types | List distinct notification types |
| [**listNotificationTypesWithHttpInfo**](EventsApi.md#listNotificationTypesWithHttpInfo) | **GET** /organizations/{organizationId}/types | List distinct notification types |
| [**listServices**](EventsApi.md#listServices) | **GET** /organizations/{organizationId}/services | List services discovered from ingested events |
| [**listServicesWithHttpInfo**](EventsApi.md#listServicesWithHttpInfo) | **GET** /organizations/{organizationId}/services | List services discovered from ingested events |
| [**searchEvents**](EventsApi.md#searchEvents) | **POST** /organizations/{organizationId}/events/search | Search events with a validated Boolean filter tree |
| [**searchEventsWithHttpInfo**](EventsApi.md#searchEventsWithHttpInfo) | **POST** /organizations/{organizationId}/events/search | Search events with a validated Boolean filter tree |
| [**sendEvent**](EventsApi.md#sendEvent) | **POST** /events | Send an event using an application ingestion key |
| [**sendEventWithHttpInfo**](EventsApi.md#sendEventWithHttpInfo) | **POST** /events | Send an event using an application ingestion key |
| [**sendEventAsUser**](EventsApi.md#sendEventAsUser) | **POST** /organizations/{organizationId}/events | Send an event as an authenticated user or agent |
| [**sendEventAsUserWithHttpInfo**](EventsApi.md#sendEventAsUserWithHttpInfo) | **POST** /organizations/{organizationId}/events | Send an event as an authenticated user or agent |



## getEvent

> EventDetail getEvent(organizationId, eventId)

Get one event including metadata

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.EventsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        EventsApi apiInstance = new EventsApi(defaultClient);
        String organizationId = "organizationId_example"; // String | 
        String eventId = "eventId_example"; // String | 
        try {
            EventDetail result = apiInstance.getEvent(organizationId, eventId);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling EventsApi#getEvent");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | **String**|  | |
| **eventId** | **String**|  | |

### Return type

[**EventDetail**](EventDetail.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Event |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |

## getEventWithHttpInfo

> ApiResponse<EventDetail> getEventWithHttpInfo(organizationId, eventId)

Get one event including metadata

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.EventsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        EventsApi apiInstance = new EventsApi(defaultClient);
        String organizationId = "organizationId_example"; // String | 
        String eventId = "eventId_example"; // String | 
        try {
            ApiResponse<EventDetail> response = apiInstance.getEventWithHttpInfo(organizationId, eventId);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling EventsApi#getEvent");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | **String**|  | |
| **eventId** | **String**|  | |

### Return type

ApiResponse<[**EventDetail**](EventDetail.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Event |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |


## listEvents

> EventPage listEvents(organizationId, service, type, search, cursor, limit)

List a paginated inbox

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.EventsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        EventsApi apiInstance = new EventsApi(defaultClient);
        String organizationId = "organizationId_example"; // String | 
        String service = "service_example"; // String | 
        String type = "type_example"; // String | 
        String search = "search_example"; // String | 
        String cursor = "cursor_example"; // String | 
        Integer limit = 50; // Integer | 
        try {
            EventPage result = apiInstance.listEvents(organizationId, service, type, search, cursor, limit);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling EventsApi#listEvents");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | **String**|  | |
| **service** | **String**|  | [optional] |
| **type** | **String**|  | [optional] |
| **search** | **String**|  | [optional] |
| **cursor** | **String**|  | [optional] |
| **limit** | **Integer**|  | [optional] [default to 50] |

### Return type

[**EventPage**](EventPage.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Event page |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |

## listEventsWithHttpInfo

> ApiResponse<EventPage> listEventsWithHttpInfo(organizationId, service, type, search, cursor, limit)

List a paginated inbox

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.EventsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        EventsApi apiInstance = new EventsApi(defaultClient);
        String organizationId = "organizationId_example"; // String | 
        String service = "service_example"; // String | 
        String type = "type_example"; // String | 
        String search = "search_example"; // String | 
        String cursor = "cursor_example"; // String | 
        Integer limit = 50; // Integer | 
        try {
            ApiResponse<EventPage> response = apiInstance.listEventsWithHttpInfo(organizationId, service, type, search, cursor, limit);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling EventsApi#listEvents");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | **String**|  | |
| **service** | **String**|  | [optional] |
| **type** | **String**|  | [optional] |
| **search** | **String**|  | [optional] |
| **cursor** | **String**|  | [optional] |
| **limit** | **Integer**|  | [optional] [default to 50] |

### Return type

ApiResponse<[**EventPage**](EventPage.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Event page |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |


## listNotificationTypes

> List<String> listNotificationTypes(organizationId, serviceId)

List distinct notification types

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.EventsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        EventsApi apiInstance = new EventsApi(defaultClient);
        String organizationId = "organizationId_example"; // String | 
        String serviceId = "serviceId_example"; // String | Optionally restrict types to one service ID.
        try {
            List<String> result = apiInstance.listNotificationTypes(organizationId, serviceId);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling EventsApi#listNotificationTypes");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | **String**|  | |
| **serviceId** | **String**| Optionally restrict types to one service ID. | [optional] |

### Return type

**List&lt;String&gt;**


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Notification types |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |

## listNotificationTypesWithHttpInfo

> ApiResponse<List<String>> listNotificationTypesWithHttpInfo(organizationId, serviceId)

List distinct notification types

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.EventsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        EventsApi apiInstance = new EventsApi(defaultClient);
        String organizationId = "organizationId_example"; // String | 
        String serviceId = "serviceId_example"; // String | Optionally restrict types to one service ID.
        try {
            ApiResponse<List<String>> response = apiInstance.listNotificationTypesWithHttpInfo(organizationId, serviceId);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling EventsApi#listNotificationTypes");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | **String**|  | |
| **serviceId** | **String**| Optionally restrict types to one service ID. | [optional] |

### Return type

ApiResponse<**List&lt;String&gt;**>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Notification types |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |


## listServices

> List<Service> listServices(organizationId)

List services discovered from ingested events

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.EventsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        EventsApi apiInstance = new EventsApi(defaultClient);
        String organizationId = "organizationId_example"; // String | 
        try {
            List<Service> result = apiInstance.listServices(organizationId);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling EventsApi#listServices");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | **String**|  | |

### Return type

[**List&lt;Service&gt;**](Service.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Services |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |

## listServicesWithHttpInfo

> ApiResponse<List<Service>> listServicesWithHttpInfo(organizationId)

List services discovered from ingested events

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.EventsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        EventsApi apiInstance = new EventsApi(defaultClient);
        String organizationId = "organizationId_example"; // String | 
        try {
            ApiResponse<List<Service>> response = apiInstance.listServicesWithHttpInfo(organizationId);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling EventsApi#listServices");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | **String**|  | |

### Return type

ApiResponse<[**List&lt;Service&gt;**](Service.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Services |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |


## searchEvents

> EventPage searchEvents(organizationId, searchEventsInput)

Search events with a validated Boolean filter tree

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.EventsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        EventsApi apiInstance = new EventsApi(defaultClient);
        String organizationId = "organizationId_example"; // String | 
        SearchEventsInput searchEventsInput = new SearchEventsInput(); // SearchEventsInput | 
        try {
            EventPage result = apiInstance.searchEvents(organizationId, searchEventsInput);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling EventsApi#searchEvents");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | **String**|  | |
| **searchEventsInput** | [**SearchEventsInput**](SearchEventsInput.md)|  | |

### Return type

[**EventPage**](EventPage.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Event page |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |

## searchEventsWithHttpInfo

> ApiResponse<EventPage> searchEventsWithHttpInfo(organizationId, searchEventsInput)

Search events with a validated Boolean filter tree

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.EventsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        EventsApi apiInstance = new EventsApi(defaultClient);
        String organizationId = "organizationId_example"; // String | 
        SearchEventsInput searchEventsInput = new SearchEventsInput(); // SearchEventsInput | 
        try {
            ApiResponse<EventPage> response = apiInstance.searchEventsWithHttpInfo(organizationId, searchEventsInput);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling EventsApi#searchEvents");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | **String**|  | |
| **searchEventsInput** | [**SearchEventsInput**](SearchEventsInput.md)|  | |

### Return type

ApiResponse<[**EventPage**](EventPage.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Event page |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |


## sendEvent

> IngestionResult sendEvent(sendEventInput)

Send an event using an application ingestion key

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.EventsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: OrganizationApiKey
        HttpBearerAuth OrganizationApiKey = (HttpBearerAuth) defaultClient.getAuthentication("OrganizationApiKey");
        OrganizationApiKey.setBearerToken("BEARER TOKEN");

        EventsApi apiInstance = new EventsApi(defaultClient);
        SendEventInput sendEventInput = new SendEventInput(); // SendEventInput | 
        try {
            IngestionResult result = apiInstance.sendEvent(sendEventInput);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling EventsApi#sendEvent");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **sendEventInput** | [**SendEventInput**](SendEventInput.md)|  | |

### Return type

[**IngestionResult**](IngestionResult.md)


### Authorization

[OrganizationApiKey](../README.md#OrganizationApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Event stored and push delivery attempted |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |

## sendEventWithHttpInfo

> ApiResponse<IngestionResult> sendEventWithHttpInfo(sendEventInput)

Send an event using an application ingestion key

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.EventsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: OrganizationApiKey
        HttpBearerAuth OrganizationApiKey = (HttpBearerAuth) defaultClient.getAuthentication("OrganizationApiKey");
        OrganizationApiKey.setBearerToken("BEARER TOKEN");

        EventsApi apiInstance = new EventsApi(defaultClient);
        SendEventInput sendEventInput = new SendEventInput(); // SendEventInput | 
        try {
            ApiResponse<IngestionResult> response = apiInstance.sendEventWithHttpInfo(sendEventInput);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling EventsApi#sendEvent");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **sendEventInput** | [**SendEventInput**](SendEventInput.md)|  | |

### Return type

ApiResponse<[**IngestionResult**](IngestionResult.md)>


### Authorization

[OrganizationApiKey](../README.md#OrganizationApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Event stored and push delivery attempted |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |


## sendEventAsUser

> IngestionResult sendEventAsUser(organizationId, sendEventInput)

Send an event as an authenticated user or agent

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.EventsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        EventsApi apiInstance = new EventsApi(defaultClient);
        String organizationId = "organizationId_example"; // String | 
        SendEventInput sendEventInput = new SendEventInput(); // SendEventInput | 
        try {
            IngestionResult result = apiInstance.sendEventAsUser(organizationId, sendEventInput);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling EventsApi#sendEventAsUser");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | **String**|  | |
| **sendEventInput** | [**SendEventInput**](SendEventInput.md)|  | |

### Return type

[**IngestionResult**](IngestionResult.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Event stored and push delivery attempted |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |

## sendEventAsUserWithHttpInfo

> ApiResponse<IngestionResult> sendEventAsUserWithHttpInfo(organizationId, sendEventInput)

Send an event as an authenticated user or agent

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.EventsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        EventsApi apiInstance = new EventsApi(defaultClient);
        String organizationId = "organizationId_example"; // String | 
        SendEventInput sendEventInput = new SendEventInput(); // SendEventInput | 
        try {
            ApiResponse<IngestionResult> response = apiInstance.sendEventAsUserWithHttpInfo(organizationId, sendEventInput);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling EventsApi#sendEventAsUser");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **organizationId** | **String**|  | |
| **sendEventInput** | [**SendEventInput**](SendEventInput.md)|  | |

### Return type

ApiResponse<[**IngestionResult**](IngestionResult.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Event stored and push delivery attempted |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |

