# DevicesApi

All URIs are relative to *https://api.chatdna.co/agent-push-kit/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getWebPushConfiguration**](DevicesApi.md#getWebPushConfiguration) | **GET** /web-push/configuration | Get browser push availability and its public VAPID key |
| [**getWebPushConfigurationWithHttpInfo**](DevicesApi.md#getWebPushConfigurationWithHttpInfo) | **GET** /web-push/configuration | Get browser push availability and its public VAPID key |
| [**registerDevice**](DevicesApi.md#registerDevice) | **POST** /devices | Register or refresh an APNs device |
| [**registerDeviceWithHttpInfo**](DevicesApi.md#registerDeviceWithHttpInfo) | **POST** /devices | Register or refresh an APNs device |
| [**registerWebPushSubscription**](DevicesApi.md#registerWebPushSubscription) | **POST** /web-push/subscriptions | Register or refresh a browser push subscription |
| [**registerWebPushSubscriptionWithHttpInfo**](DevicesApi.md#registerWebPushSubscriptionWithHttpInfo) | **POST** /web-push/subscriptions | Register or refresh a browser push subscription |
| [**removeDevice**](DevicesApi.md#removeDevice) | **DELETE** /devices/{installationId} | Disable push delivery to one installation |
| [**removeDeviceWithHttpInfo**](DevicesApi.md#removeDeviceWithHttpInfo) | **DELETE** /devices/{installationId} | Disable push delivery to one installation |
| [**removeWebPushSubscription**](DevicesApi.md#removeWebPushSubscription) | **DELETE** /web-push/subscriptions/{subscriptionId} | Disable a browser push subscription |
| [**removeWebPushSubscriptionWithHttpInfo**](DevicesApi.md#removeWebPushSubscriptionWithHttpInfo) | **DELETE** /web-push/subscriptions/{subscriptionId} | Disable a browser push subscription |



## getWebPushConfiguration

> WebPushConfiguration getWebPushConfiguration()

Get browser push availability and its public VAPID key

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.DevicesApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        DevicesApi apiInstance = new DevicesApi(defaultClient);
        try {
            WebPushConfiguration result = apiInstance.getWebPushConfiguration();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling DevicesApi#getWebPushConfiguration");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**WebPushConfiguration**](WebPushConfiguration.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Browser push configuration |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |

## getWebPushConfigurationWithHttpInfo

> ApiResponse<WebPushConfiguration> getWebPushConfigurationWithHttpInfo()

Get browser push availability and its public VAPID key

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.DevicesApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        DevicesApi apiInstance = new DevicesApi(defaultClient);
        try {
            ApiResponse<WebPushConfiguration> response = apiInstance.getWebPushConfigurationWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling DevicesApi#getWebPushConfiguration");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

ApiResponse<[**WebPushConfiguration**](WebPushConfiguration.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Browser push configuration |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |


## registerDevice

> Device registerDevice(registerDeviceInput)

Register or refresh an APNs device

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.DevicesApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        DevicesApi apiInstance = new DevicesApi(defaultClient);
        RegisterDeviceInput registerDeviceInput = new RegisterDeviceInput(); // RegisterDeviceInput | 
        try {
            Device result = apiInstance.registerDevice(registerDeviceInput);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling DevicesApi#registerDevice");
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
| **registerDeviceInput** | [**RegisterDeviceInput**](RegisterDeviceInput.md)|  | |

### Return type

[**Device**](Device.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Device registered |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |

## registerDeviceWithHttpInfo

> ApiResponse<Device> registerDeviceWithHttpInfo(registerDeviceInput)

Register or refresh an APNs device

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.DevicesApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        DevicesApi apiInstance = new DevicesApi(defaultClient);
        RegisterDeviceInput registerDeviceInput = new RegisterDeviceInput(); // RegisterDeviceInput | 
        try {
            ApiResponse<Device> response = apiInstance.registerDeviceWithHttpInfo(registerDeviceInput);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling DevicesApi#registerDevice");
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
| **registerDeviceInput** | [**RegisterDeviceInput**](RegisterDeviceInput.md)|  | |

### Return type

ApiResponse<[**Device**](Device.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Device registered |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |


## registerWebPushSubscription

> WebPushSubscription registerWebPushSubscription(registerWebPushSubscriptionInput)

Register or refresh a browser push subscription

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.DevicesApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        DevicesApi apiInstance = new DevicesApi(defaultClient);
        RegisterWebPushSubscriptionInput registerWebPushSubscriptionInput = new RegisterWebPushSubscriptionInput(); // RegisterWebPushSubscriptionInput | 
        try {
            WebPushSubscription result = apiInstance.registerWebPushSubscription(registerWebPushSubscriptionInput);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling DevicesApi#registerWebPushSubscription");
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
| **registerWebPushSubscriptionInput** | [**RegisterWebPushSubscriptionInput**](RegisterWebPushSubscriptionInput.md)|  | |

### Return type

[**WebPushSubscription**](WebPushSubscription.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Browser subscription registered |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |

## registerWebPushSubscriptionWithHttpInfo

> ApiResponse<WebPushSubscription> registerWebPushSubscriptionWithHttpInfo(registerWebPushSubscriptionInput)

Register or refresh a browser push subscription

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.DevicesApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        DevicesApi apiInstance = new DevicesApi(defaultClient);
        RegisterWebPushSubscriptionInput registerWebPushSubscriptionInput = new RegisterWebPushSubscriptionInput(); // RegisterWebPushSubscriptionInput | 
        try {
            ApiResponse<WebPushSubscription> response = apiInstance.registerWebPushSubscriptionWithHttpInfo(registerWebPushSubscriptionInput);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling DevicesApi#registerWebPushSubscription");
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
| **registerWebPushSubscriptionInput** | [**RegisterWebPushSubscriptionInput**](RegisterWebPushSubscriptionInput.md)|  | |

### Return type

ApiResponse<[**WebPushSubscription**](WebPushSubscription.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Browser subscription registered |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |


## removeDevice

> DisabledResponse removeDevice(installationId)

Disable push delivery to one installation

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.DevicesApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        DevicesApi apiInstance = new DevicesApi(defaultClient);
        String installationId = "installationId_example"; // String | 
        try {
            DisabledResponse result = apiInstance.removeDevice(installationId);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling DevicesApi#removeDevice");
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
| **installationId** | **String**|  | |

### Return type

[**DisabledResponse**](DisabledResponse.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Device disabled |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |

## removeDeviceWithHttpInfo

> ApiResponse<DisabledResponse> removeDeviceWithHttpInfo(installationId)

Disable push delivery to one installation

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.DevicesApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        DevicesApi apiInstance = new DevicesApi(defaultClient);
        String installationId = "installationId_example"; // String | 
        try {
            ApiResponse<DisabledResponse> response = apiInstance.removeDeviceWithHttpInfo(installationId);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling DevicesApi#removeDevice");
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
| **installationId** | **String**|  | |

### Return type

ApiResponse<[**DisabledResponse**](DisabledResponse.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Device disabled |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |


## removeWebPushSubscription

> DisabledResponse removeWebPushSubscription(subscriptionId)

Disable a browser push subscription

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.DevicesApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        DevicesApi apiInstance = new DevicesApi(defaultClient);
        String subscriptionId = "subscriptionId_example"; // String | 
        try {
            DisabledResponse result = apiInstance.removeWebPushSubscription(subscriptionId);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling DevicesApi#removeWebPushSubscription");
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
| **subscriptionId** | **String**|  | |

### Return type

[**DisabledResponse**](DisabledResponse.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Browser subscription disabled |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |

## removeWebPushSubscriptionWithHttpInfo

> ApiResponse<DisabledResponse> removeWebPushSubscriptionWithHttpInfo(subscriptionId)

Disable a browser push subscription

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.DevicesApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        DevicesApi apiInstance = new DevicesApi(defaultClient);
        String subscriptionId = "subscriptionId_example"; // String | 
        try {
            ApiResponse<DisabledResponse> response = apiInstance.removeWebPushSubscriptionWithHttpInfo(subscriptionId);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling DevicesApi#removeWebPushSubscription");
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
| **subscriptionId** | **String**|  | |

### Return type

ApiResponse<[**DisabledResponse**](DisabledResponse.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Browser subscription disabled |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |

