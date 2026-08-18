# CustomerAccountsApi

All URIs are relative to *https://api.chatdna.co/agent-push-kit/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**addOrganizationMember**](CustomerAccountsApi.md#addOrganizationMember) | **POST** /organizations/{organizationId}/members | Add an already-registered user to a customer account |
| [**addOrganizationMemberWithHttpInfo**](CustomerAccountsApi.md#addOrganizationMemberWithHttpInfo) | **POST** /organizations/{organizationId}/members | Add an already-registered user to a customer account |
| [**createOrganization**](CustomerAccountsApi.md#createOrganization) | **POST** /organizations | Create another Agent Push Kit customer account |
| [**createOrganizationWithHttpInfo**](CustomerAccountsApi.md#createOrganizationWithHttpInfo) | **POST** /organizations | Create another Agent Push Kit customer account |
| [**listOrganizationMembers**](CustomerAccountsApi.md#listOrganizationMembers) | **GET** /organizations/{organizationId}/members | List members of a customer account |
| [**listOrganizationMembersWithHttpInfo**](CustomerAccountsApi.md#listOrganizationMembersWithHttpInfo) | **GET** /organizations/{organizationId}/members | List members of a customer account |
| [**listOrganizations**](CustomerAccountsApi.md#listOrganizations) | **GET** /organizations | List customer accounts available to the current user |
| [**listOrganizationsWithHttpInfo**](CustomerAccountsApi.md#listOrganizationsWithHttpInfo) | **GET** /organizations | List customer accounts available to the current user |
| [**regenerateOrganizationApiKey**](CustomerAccountsApi.md#regenerateOrganizationApiKey) | **POST** /organizations/{organizationId}/api-key/regenerate | Rotate the application event-ingestion key |
| [**regenerateOrganizationApiKeyWithHttpInfo**](CustomerAccountsApi.md#regenerateOrganizationApiKeyWithHttpInfo) | **POST** /organizations/{organizationId}/api-key/regenerate | Rotate the application event-ingestion key |



## addOrganizationMember

> Membership addOrganizationMember(organizationId, addMemberInput)

Add an already-registered user to a customer account

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.CustomerAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        CustomerAccountsApi apiInstance = new CustomerAccountsApi(defaultClient);
        String organizationId = "organizationId_example"; // String | 
        AddMemberInput addMemberInput = new AddMemberInput(); // AddMemberInput | 
        try {
            Membership result = apiInstance.addOrganizationMember(organizationId, addMemberInput);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling CustomerAccountsApi#addOrganizationMember");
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
| **addMemberInput** | [**AddMemberInput**](AddMemberInput.md)|  | |

### Return type

[**Membership**](Membership.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Member added |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **403** | The operation requires an owner |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |
| **409** | The requested identity or membership already exists |  -  |

## addOrganizationMemberWithHttpInfo

> ApiResponse<Membership> addOrganizationMemberWithHttpInfo(organizationId, addMemberInput)

Add an already-registered user to a customer account

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.CustomerAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        CustomerAccountsApi apiInstance = new CustomerAccountsApi(defaultClient);
        String organizationId = "organizationId_example"; // String | 
        AddMemberInput addMemberInput = new AddMemberInput(); // AddMemberInput | 
        try {
            ApiResponse<Membership> response = apiInstance.addOrganizationMemberWithHttpInfo(organizationId, addMemberInput);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling CustomerAccountsApi#addOrganizationMember");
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
| **addMemberInput** | [**AddMemberInput**](AddMemberInput.md)|  | |

### Return type

ApiResponse<[**Membership**](Membership.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Member added |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **403** | The operation requires an owner |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |
| **409** | The requested identity or membership already exists |  -  |


## createOrganization

> OrganizationCreated createOrganization(createOrganizationInput)

Create another Agent Push Kit customer account

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.CustomerAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        CustomerAccountsApi apiInstance = new CustomerAccountsApi(defaultClient);
        CreateOrganizationInput createOrganizationInput = new CreateOrganizationInput(); // CreateOrganizationInput | 
        try {
            OrganizationCreated result = apiInstance.createOrganization(createOrganizationInput);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling CustomerAccountsApi#createOrganization");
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
| **createOrganizationInput** | [**CreateOrganizationInput**](CreateOrganizationInput.md)|  | |

### Return type

[**OrganizationCreated**](OrganizationCreated.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created; the organization API key is returned only now |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |

## createOrganizationWithHttpInfo

> ApiResponse<OrganizationCreated> createOrganizationWithHttpInfo(createOrganizationInput)

Create another Agent Push Kit customer account

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.CustomerAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        CustomerAccountsApi apiInstance = new CustomerAccountsApi(defaultClient);
        CreateOrganizationInput createOrganizationInput = new CreateOrganizationInput(); // CreateOrganizationInput | 
        try {
            ApiResponse<OrganizationCreated> response = apiInstance.createOrganizationWithHttpInfo(createOrganizationInput);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling CustomerAccountsApi#createOrganization");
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
| **createOrganizationInput** | [**CreateOrganizationInput**](CreateOrganizationInput.md)|  | |

### Return type

ApiResponse<[**OrganizationCreated**](OrganizationCreated.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created; the organization API key is returned only now |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |


## listOrganizationMembers

> List<Membership> listOrganizationMembers(organizationId)

List members of a customer account

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.CustomerAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        CustomerAccountsApi apiInstance = new CustomerAccountsApi(defaultClient);
        String organizationId = "organizationId_example"; // String | 
        try {
            List<Membership> result = apiInstance.listOrganizationMembers(organizationId);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling CustomerAccountsApi#listOrganizationMembers");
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

[**List&lt;Membership&gt;**](Membership.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Members |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |

## listOrganizationMembersWithHttpInfo

> ApiResponse<List<Membership>> listOrganizationMembersWithHttpInfo(organizationId)

List members of a customer account

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.CustomerAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        CustomerAccountsApi apiInstance = new CustomerAccountsApi(defaultClient);
        String organizationId = "organizationId_example"; // String | 
        try {
            ApiResponse<List<Membership>> response = apiInstance.listOrganizationMembersWithHttpInfo(organizationId);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling CustomerAccountsApi#listOrganizationMembers");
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

ApiResponse<[**List&lt;Membership&gt;**](Membership.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Members |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |


## listOrganizations

> List<Organization> listOrganizations()

List customer accounts available to the current user

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.CustomerAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        CustomerAccountsApi apiInstance = new CustomerAccountsApi(defaultClient);
        try {
            List<Organization> result = apiInstance.listOrganizations();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling CustomerAccountsApi#listOrganizations");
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

[**List&lt;Organization&gt;**](Organization.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Customer accounts |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |

## listOrganizationsWithHttpInfo

> ApiResponse<List<Organization>> listOrganizationsWithHttpInfo()

List customer accounts available to the current user

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.CustomerAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        CustomerAccountsApi apiInstance = new CustomerAccountsApi(defaultClient);
        try {
            ApiResponse<List<Organization>> response = apiInstance.listOrganizationsWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling CustomerAccountsApi#listOrganizations");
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

ApiResponse<[**List&lt;Organization&gt;**](Organization.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Customer accounts |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |


## regenerateOrganizationApiKey

> OrganizationApiKeyCreated regenerateOrganizationApiKey(organizationId)

Rotate the application event-ingestion key

The previous &#x60;apk_&#x60; key stops working immediately. The replacement is returned only in this response.

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.CustomerAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        CustomerAccountsApi apiInstance = new CustomerAccountsApi(defaultClient);
        String organizationId = "organizationId_example"; // String | 
        try {
            OrganizationApiKeyCreated result = apiInstance.regenerateOrganizationApiKey(organizationId);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling CustomerAccountsApi#regenerateOrganizationApiKey");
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

[**OrganizationApiKeyCreated**](OrganizationApiKeyCreated.md)


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Key regenerated |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **403** | The operation requires an owner |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |

## regenerateOrganizationApiKeyWithHttpInfo

> ApiResponse<OrganizationApiKeyCreated> regenerateOrganizationApiKeyWithHttpInfo(organizationId)

Rotate the application event-ingestion key

The previous &#x60;apk_&#x60; key stops working immediately. The replacement is returned only in this response.

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.auth.*;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.CustomerAccountsApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");
        
        // Configure HTTP bearer authorization: UserOrAgent
        HttpBearerAuth UserOrAgent = (HttpBearerAuth) defaultClient.getAuthentication("UserOrAgent");
        UserOrAgent.setBearerToken("BEARER TOKEN");

        CustomerAccountsApi apiInstance = new CustomerAccountsApi(defaultClient);
        String organizationId = "organizationId_example"; // String | 
        try {
            ApiResponse<OrganizationApiKeyCreated> response = apiInstance.regenerateOrganizationApiKeyWithHttpInfo(organizationId);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling CustomerAccountsApi#regenerateOrganizationApiKey");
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

ApiResponse<[**OrganizationApiKeyCreated**](OrganizationApiKeyCreated.md)>


### Authorization

[UserOrAgent](../README.md#UserOrAgent)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Key regenerated |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **403** | The operation requires an owner |  -  |
| **404** | The resource is absent or outside the current user&#39;s customer accounts |  -  |

