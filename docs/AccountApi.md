# AccountApi

All URIs are relative to *https://api.chatdna.co/agent-push-kit/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**deleteCurrentAccount**](AccountApi.md#deleteCurrentAccount) | **DELETE** /me | Delete the current user and customer accounts they own |
| [**deleteCurrentAccountWithHttpInfo**](AccountApi.md#deleteCurrentAccountWithHttpInfo) | **DELETE** /me | Delete the current user and customer accounts they own |
| [**getCurrentAccount**](AccountApi.md#getCurrentAccount) | **GET** /me | Get the current user and customer accounts |
| [**getCurrentAccountWithHttpInfo**](AccountApi.md#getCurrentAccountWithHttpInfo) | **GET** /me | Get the current user and customer accounts |



## deleteCurrentAccount

> DeletedResponse deleteCurrentAccount()

Delete the current user and customer accounts they own

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AccountApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        AccountApi apiInstance = new AccountApi(defaultClient);
        try {
            DeletedResponse result = apiInstance.deleteCurrentAccount();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AccountApi#deleteCurrentAccount");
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

[**DeletedResponse**](DeletedResponse.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Deleted |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |

## deleteCurrentAccountWithHttpInfo

> ApiResponse<DeletedResponse> deleteCurrentAccountWithHttpInfo()

Delete the current user and customer accounts they own

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AccountApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        AccountApi apiInstance = new AccountApi(defaultClient);
        try {
            ApiResponse<DeletedResponse> response = apiInstance.deleteCurrentAccountWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling AccountApi#deleteCurrentAccount");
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

ApiResponse<[**DeletedResponse**](DeletedResponse.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Deleted |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |


## getCurrentAccount

> CurrentAccount getCurrentAccount()

Get the current user and customer accounts

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AccountApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        AccountApi apiInstance = new AccountApi(defaultClient);
        try {
            CurrentAccount result = apiInstance.getCurrentAccount();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AccountApi#getCurrentAccount");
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

[**CurrentAccount**](CurrentAccount.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Current account |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |

## getCurrentAccountWithHttpInfo

> ApiResponse<CurrentAccount> getCurrentAccountWithHttpInfo()

Get the current user and customer accounts

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AccountApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        AccountApi apiInstance = new AccountApi(defaultClient);
        try {
            ApiResponse<CurrentAccount> response = apiInstance.getCurrentAccountWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling AccountApi#getCurrentAccount");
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

ApiResponse<[**CurrentAccount**](CurrentAccount.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Current account |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |

