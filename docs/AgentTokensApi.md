# AgentTokensApi

All URIs are relative to *https://api.chatdna.co/agent-push-kit/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**callMcp**](AgentTokensApi.md#callMcp) | **POST** /mcp | Connect through stateless MCP Streamable HTTP |
| [**callMcpWithHttpInfo**](AgentTokensApi.md#callMcpWithHttpInfo) | **POST** /mcp | Connect through stateless MCP Streamable HTTP |
| [**createAgentToken**](AgentTokensApi.md#createAgentToken) | **POST** /agent-tokens | Create a named non-expiring agent token |
| [**createAgentTokenWithHttpInfo**](AgentTokensApi.md#createAgentTokenWithHttpInfo) | **POST** /agent-tokens | Create a named non-expiring agent token |
| [**listAgentTokens**](AgentTokensApi.md#listAgentTokens) | **GET** /agent-tokens | List agent access tokens without their secrets |
| [**listAgentTokensWithHttpInfo**](AgentTokensApi.md#listAgentTokensWithHttpInfo) | **GET** /agent-tokens | List agent access tokens without their secrets |
| [**revokeAgentToken**](AgentTokensApi.md#revokeAgentToken) | **DELETE** /agent-tokens/{tokenId} | Revoke one of the current user&#39;s agent tokens |
| [**revokeAgentTokenWithHttpInfo**](AgentTokensApi.md#revokeAgentTokenWithHttpInfo) | **DELETE** /agent-tokens/{tokenId} | Revoke one of the current user&#39;s agent tokens |



## callMcp

> void callMcp(requestBody)

Connect through stateless MCP Streamable HTTP

This endpoint accepts only an &#x60;apt_&#x60; agent access token.

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AgentTokensApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: AgentToken
        HttpBearerAuth AgentToken = (HttpBearerAuth) defaultClient.getAuthentication("AgentToken");
        AgentToken.setBearerToken("BEARER TOKEN");

        AgentTokensApi apiInstance = new AgentTokensApi(defaultClient);
        Map<String, Object> requestBody = null; // Map<String, Object> | 
        try {
            apiInstance.callMcp(requestBody);
        } catch (ApiException e) {
            System.err.println("Exception when calling AgentTokensApi#callMcp");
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
| **requestBody** | [**Map&lt;String, Object&gt;**](Object.md)|  | |

### Return type


null (empty response body)

### Authorization

[AgentToken](../README.md#AgentToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | MCP JSON-RPC or SSE response |  -  |
| **202** | MCP notification accepted |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |

## callMcpWithHttpInfo

> ApiResponse<Void> callMcpWithHttpInfo(requestBody)

Connect through stateless MCP Streamable HTTP

This endpoint accepts only an &#x60;apt_&#x60; agent access token.

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AgentTokensApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: AgentToken
        HttpBearerAuth AgentToken = (HttpBearerAuth) defaultClient.getAuthentication("AgentToken");
        AgentToken.setBearerToken("BEARER TOKEN");

        AgentTokensApi apiInstance = new AgentTokensApi(defaultClient);
        Map<String, Object> requestBody = null; // Map<String, Object> | 
        try {
            ApiResponse<Void> response = apiInstance.callMcpWithHttpInfo(requestBody);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
        } catch (ApiException e) {
            System.err.println("Exception when calling AgentTokensApi#callMcp");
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
| **requestBody** | [**Map&lt;String, Object&gt;**](Object.md)|  | |

### Return type


ApiResponse<Void>

### Authorization

[AgentToken](../README.md#AgentToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | MCP JSON-RPC or SSE response |  -  |
| **202** | MCP notification accepted |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |


## createAgentToken

> AgentTokenCreated createAgentToken(createAgentTokenInput)

Create a named non-expiring agent token

The raw &#x60;apt_&#x60; token is shown once. Store it before dismissing the response.

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AgentTokensApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        AgentTokensApi apiInstance = new AgentTokensApi(defaultClient);
        CreateAgentTokenInput createAgentTokenInput = new CreateAgentTokenInput(); // CreateAgentTokenInput | 
        try {
            AgentTokenCreated result = apiInstance.createAgentToken(createAgentTokenInput);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AgentTokensApi#createAgentToken");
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
| **createAgentTokenInput** | [**CreateAgentTokenInput**](CreateAgentTokenInput.md)|  | |

### Return type

[**AgentTokenCreated**](AgentTokenCreated.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Token created |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |

## createAgentTokenWithHttpInfo

> ApiResponse<AgentTokenCreated> createAgentTokenWithHttpInfo(createAgentTokenInput)

Create a named non-expiring agent token

The raw &#x60;apt_&#x60; token is shown once. Store it before dismissing the response.

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AgentTokensApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        AgentTokensApi apiInstance = new AgentTokensApi(defaultClient);
        CreateAgentTokenInput createAgentTokenInput = new CreateAgentTokenInput(); // CreateAgentTokenInput | 
        try {
            ApiResponse<AgentTokenCreated> response = apiInstance.createAgentTokenWithHttpInfo(createAgentTokenInput);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling AgentTokensApi#createAgentToken");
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
| **createAgentTokenInput** | [**CreateAgentTokenInput**](CreateAgentTokenInput.md)|  | |

### Return type

ApiResponse<[**AgentTokenCreated**](AgentTokenCreated.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Token created |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |


## listAgentTokens

> List<AgentToken> listAgentTokens()

List agent access tokens without their secrets

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AgentTokensApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        AgentTokensApi apiInstance = new AgentTokensApi(defaultClient);
        try {
            List<AgentToken> result = apiInstance.listAgentTokens();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AgentTokensApi#listAgentTokens");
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

[**List&lt;AgentToken&gt;**](AgentToken.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Agent tokens |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |

## listAgentTokensWithHttpInfo

> ApiResponse<List<AgentToken>> listAgentTokensWithHttpInfo()

List agent access tokens without their secrets

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AgentTokensApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        AgentTokensApi apiInstance = new AgentTokensApi(defaultClient);
        try {
            ApiResponse<List<AgentToken>> response = apiInstance.listAgentTokensWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling AgentTokensApi#listAgentTokens");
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

ApiResponse<[**List&lt;AgentToken&gt;**](AgentToken.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Agent tokens |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |


## revokeAgentToken

> RevokedResponse revokeAgentToken(tokenId)

Revoke one of the current user&#39;s agent tokens

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AgentTokensApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        AgentTokensApi apiInstance = new AgentTokensApi(defaultClient);
        String tokenId = "tokenId_example"; // String | 
        try {
            RevokedResponse result = apiInstance.revokeAgentToken(tokenId);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AgentTokensApi#revokeAgentToken");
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
| **tokenId** | **String**|  | |

### Return type

[**RevokedResponse**](RevokedResponse.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Revoked or already absent |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |

## revokeAgentTokenWithHttpInfo

> ApiResponse<RevokedResponse> revokeAgentTokenWithHttpInfo(tokenId)

Revoke one of the current user&#39;s agent tokens

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AgentTokensApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        AgentTokensApi apiInstance = new AgentTokensApi(defaultClient);
        String tokenId = "tokenId_example"; // String | 
        try {
            ApiResponse<RevokedResponse> response = apiInstance.revokeAgentTokenWithHttpInfo(tokenId);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling AgentTokensApi#revokeAgentToken");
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
| **tokenId** | **String**|  | |

### Return type

ApiResponse<[**RevokedResponse**](RevokedResponse.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Revoked or already absent |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |

