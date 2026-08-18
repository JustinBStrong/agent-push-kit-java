# HealthApi

All URIs are relative to *https://api.chatdna.co/agent-push-kit/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getHealth**](HealthApi.md#getHealth) | **GET** /health | Check Agent Push Kit API health |
| [**getHealthWithHttpInfo**](HealthApi.md#getHealthWithHttpInfo) | **GET** /health | Check Agent Push Kit API health |



## getHealth

> HealthResponse getHealth()

Check Agent Push Kit API health

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.HealthApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");

        HealthApi apiInstance = new HealthApi(defaultClient);
        try {
            HealthResponse result = apiInstance.getHealth();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling HealthApi#getHealth");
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

[**HealthResponse**](HealthResponse.md)


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Healthy |  -  |

## getHealthWithHttpInfo

> ApiResponse<HealthResponse> getHealthWithHttpInfo()

Check Agent Push Kit API health

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.HealthApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");

        HealthApi apiInstance = new HealthApi(defaultClient);
        try {
            ApiResponse<HealthResponse> response = apiInstance.getHealthWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling HealthApi#getHealth");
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

ApiResponse<[**HealthResponse**](HealthResponse.md)>


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Healthy |  -  |

