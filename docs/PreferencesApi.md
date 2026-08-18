# PreferencesApi

All URIs are relative to *https://api.chatdna.co/agent-push-kit/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**listPreferences**](PreferencesApi.md#listPreferences) | **GET** /organizations/{organizationId}/preferences | List service defaults and exact-type overrides |
| [**listPreferencesWithHttpInfo**](PreferencesApi.md#listPreferencesWithHttpInfo) | **GET** /organizations/{organizationId}/preferences | List service defaults and exact-type overrides |
| [**removeTypePreference**](PreferencesApi.md#removeTypePreference) | **DELETE** /services/{serviceId}/types/{type}/preference | Remove an exact-type override so it inherits the service default |
| [**removeTypePreferenceWithHttpInfo**](PreferencesApi.md#removeTypePreferenceWithHttpInfo) | **DELETE** /services/{serviceId}/types/{type}/preference | Remove an exact-type override so it inherits the service default |
| [**setServicePreference**](PreferencesApi.md#setServicePreference) | **PUT** /services/{serviceId}/preference | Enable or disable pushes for a service by default |
| [**setServicePreferenceWithHttpInfo**](PreferencesApi.md#setServicePreferenceWithHttpInfo) | **PUT** /services/{serviceId}/preference | Enable or disable pushes for a service by default |
| [**setTypePreference**](PreferencesApi.md#setTypePreference) | **PUT** /services/{serviceId}/types/{type}/preference | Override push delivery for one exact notification type |
| [**setTypePreferenceWithHttpInfo**](PreferencesApi.md#setTypePreferenceWithHttpInfo) | **PUT** /services/{serviceId}/types/{type}/preference | Override push delivery for one exact notification type |



## listPreferences

> List<ServicePreference> listPreferences(organizationId)

List service defaults and exact-type overrides

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.PreferencesApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        PreferencesApi apiInstance = new PreferencesApi(defaultClient);
        String organizationId = "organizationId_example"; // String | 
        try {
            List<ServicePreference> result = apiInstance.listPreferences(organizationId);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling PreferencesApi#listPreferences");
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

[**List&lt;ServicePreference&gt;**](ServicePreference.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Preferences |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |

## listPreferencesWithHttpInfo

> ApiResponse<List<ServicePreference>> listPreferencesWithHttpInfo(organizationId)

List service defaults and exact-type overrides

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.PreferencesApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        PreferencesApi apiInstance = new PreferencesApi(defaultClient);
        String organizationId = "organizationId_example"; // String | 
        try {
            ApiResponse<List<ServicePreference>> response = apiInstance.listPreferencesWithHttpInfo(organizationId);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling PreferencesApi#listPreferences");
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

ApiResponse<[**List&lt;ServicePreference&gt;**](ServicePreference.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Preferences |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |


## removeTypePreference

> InheritedResponse removeTypePreference(serviceId, type)

Remove an exact-type override so it inherits the service default

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.PreferencesApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        PreferencesApi apiInstance = new PreferencesApi(defaultClient);
        String serviceId = "serviceId_example"; // String | 
        String type = "type_example"; // String | 
        try {
            InheritedResponse result = apiInstance.removeTypePreference(serviceId, type);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling PreferencesApi#removeTypePreference");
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
| **serviceId** | **String**|  | |
| **type** | **String**|  | |

### Return type

[**InheritedResponse**](InheritedResponse.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Override removed |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |

## removeTypePreferenceWithHttpInfo

> ApiResponse<InheritedResponse> removeTypePreferenceWithHttpInfo(serviceId, type)

Remove an exact-type override so it inherits the service default

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.PreferencesApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        PreferencesApi apiInstance = new PreferencesApi(defaultClient);
        String serviceId = "serviceId_example"; // String | 
        String type = "type_example"; // String | 
        try {
            ApiResponse<InheritedResponse> response = apiInstance.removeTypePreferenceWithHttpInfo(serviceId, type);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling PreferencesApi#removeTypePreference");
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
| **serviceId** | **String**|  | |
| **type** | **String**|  | |

### Return type

ApiResponse<[**InheritedResponse**](InheritedResponse.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Override removed |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |


## setServicePreference

> PreferenceRecord setServicePreference(serviceId, setEnabledInput)

Enable or disable pushes for a service by default

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.PreferencesApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        PreferencesApi apiInstance = new PreferencesApi(defaultClient);
        String serviceId = "serviceId_example"; // String | 
        SetEnabledInput setEnabledInput = new SetEnabledInput(); // SetEnabledInput | 
        try {
            PreferenceRecord result = apiInstance.setServicePreference(serviceId, setEnabledInput);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling PreferencesApi#setServicePreference");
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
| **serviceId** | **String**|  | |
| **setEnabledInput** | [**SetEnabledInput**](SetEnabledInput.md)|  | |

### Return type

[**PreferenceRecord**](PreferenceRecord.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Preference saved |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |

## setServicePreferenceWithHttpInfo

> ApiResponse<PreferenceRecord> setServicePreferenceWithHttpInfo(serviceId, setEnabledInput)

Enable or disable pushes for a service by default

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.PreferencesApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        PreferencesApi apiInstance = new PreferencesApi(defaultClient);
        String serviceId = "serviceId_example"; // String | 
        SetEnabledInput setEnabledInput = new SetEnabledInput(); // SetEnabledInput | 
        try {
            ApiResponse<PreferenceRecord> response = apiInstance.setServicePreferenceWithHttpInfo(serviceId, setEnabledInput);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling PreferencesApi#setServicePreference");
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
| **serviceId** | **String**|  | |
| **setEnabledInput** | [**SetEnabledInput**](SetEnabledInput.md)|  | |

### Return type

ApiResponse<[**PreferenceRecord**](PreferenceRecord.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Preference saved |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |


## setTypePreference

> PreferenceRecord setTypePreference(serviceId, type, setEnabledInput)

Override push delivery for one exact notification type

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.PreferencesApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        PreferencesApi apiInstance = new PreferencesApi(defaultClient);
        String serviceId = "serviceId_example"; // String | 
        String type = "type_example"; // String | 
        SetEnabledInput setEnabledInput = new SetEnabledInput(); // SetEnabledInput | 
        try {
            PreferenceRecord result = apiInstance.setTypePreference(serviceId, type, setEnabledInput);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling PreferencesApi#setTypePreference");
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
| **serviceId** | **String**|  | |
| **type** | **String**|  | |
| **setEnabledInput** | [**SetEnabledInput**](SetEnabledInput.md)|  | |

### Return type

[**PreferenceRecord**](PreferenceRecord.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Preference saved |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |

## setTypePreferenceWithHttpInfo

> ApiResponse<PreferenceRecord> setTypePreferenceWithHttpInfo(serviceId, type, setEnabledInput)

Override push delivery for one exact notification type

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.PreferencesApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        PreferencesApi apiInstance = new PreferencesApi(defaultClient);
        String serviceId = "serviceId_example"; // String | 
        String type = "type_example"; // String | 
        SetEnabledInput setEnabledInput = new SetEnabledInput(); // SetEnabledInput | 
        try {
            ApiResponse<PreferenceRecord> response = apiInstance.setTypePreferenceWithHttpInfo(serviceId, type, setEnabledInput);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling PreferencesApi#setTypePreference");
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
| **serviceId** | **String**|  | |
| **type** | **String**|  | |
| **setEnabledInput** | [**SetEnabledInput**](SetEnabledInput.md)|  | |

### Return type

ApiResponse<[**PreferenceRecord**](PreferenceRecord.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Preference saved |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |

