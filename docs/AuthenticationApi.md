# AuthenticationApi

All URIs are relative to *https://api.chatdna.co/agent-push-kit/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**completePasswordReset**](AuthenticationApi.md#completePasswordReset) | **POST** /auth/password-reset/complete | Choose a new password and log in |
| [**completePasswordResetWithHttpInfo**](AuthenticationApi.md#completePasswordResetWithHttpInfo) | **POST** /auth/password-reset/complete | Choose a new password and log in |
| [**loginWithApple**](AuthenticationApi.md#loginWithApple) | **POST** /auth/apple | Log in or attach an account using a Sign in with Apple identity token |
| [**loginWithAppleWithHttpInfo**](AuthenticationApi.md#loginWithAppleWithHttpInfo) | **POST** /auth/apple | Log in or attach an account using a Sign in with Apple identity token |
| [**loginWithGoogle**](AuthenticationApi.md#loginWithGoogle) | **POST** /auth/google | Log in or attach an account using a verified Google ID token |
| [**loginWithGoogleWithHttpInfo**](AuthenticationApi.md#loginWithGoogleWithHttpInfo) | **POST** /auth/google | Log in or attach an account using a verified Google ID token |
| [**loginWithPassword**](AuthenticationApi.md#loginWithPassword) | **POST** /auth/login | Log in with email and password |
| [**loginWithPasswordWithHttpInfo**](AuthenticationApi.md#loginWithPasswordWithHttpInfo) | **POST** /auth/login | Log in with email and password |
| [**register**](AuthenticationApi.md#register) | **POST** /auth/register | Create a user and first customer account |
| [**registerWithHttpInfo**](AuthenticationApi.md#registerWithHttpInfo) | **POST** /auth/register | Create a user and first customer account |
| [**requestPasswordReset**](AuthenticationApi.md#requestPasswordReset) | **POST** /auth/password-reset/request | Email a single-use password reset token |
| [**requestPasswordResetWithHttpInfo**](AuthenticationApi.md#requestPasswordResetWithHttpInfo) | **POST** /auth/password-reset/request | Email a single-use password reset token |



## completePasswordReset

> AuthResponse completePasswordReset(passwordResetCompleteInput)

Choose a new password and log in

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AuthenticationApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");

        AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
        PasswordResetCompleteInput passwordResetCompleteInput = new PasswordResetCompleteInput(); // PasswordResetCompleteInput | 
        try {
            AuthResponse result = apiInstance.completePasswordReset(passwordResetCompleteInput);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AuthenticationApi#completePasswordReset");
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
| **passwordResetCompleteInput** | [**PasswordResetCompleteInput**](PasswordResetCompleteInput.md)|  | |

### Return type

[**AuthResponse**](AuthResponse.md)


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Password changed and authenticated |  -  |
| **400** | Invalid request |  -  |

## completePasswordResetWithHttpInfo

> ApiResponse<AuthResponse> completePasswordResetWithHttpInfo(passwordResetCompleteInput)

Choose a new password and log in

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AuthenticationApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");

        AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
        PasswordResetCompleteInput passwordResetCompleteInput = new PasswordResetCompleteInput(); // PasswordResetCompleteInput | 
        try {
            ApiResponse<AuthResponse> response = apiInstance.completePasswordResetWithHttpInfo(passwordResetCompleteInput);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling AuthenticationApi#completePasswordReset");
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
| **passwordResetCompleteInput** | [**PasswordResetCompleteInput**](PasswordResetCompleteInput.md)|  | |

### Return type

ApiResponse<[**AuthResponse**](AuthResponse.md)>


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Password changed and authenticated |  -  |
| **400** | Invalid request |  -  |


## loginWithApple

> AuthResponse loginWithApple(providerLoginInput)

Log in or attach an account using a Sign in with Apple identity token

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AuthenticationApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");

        AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
        ProviderLoginInput providerLoginInput = new ProviderLoginInput(); // ProviderLoginInput | 
        try {
            AuthResponse result = apiInstance.loginWithApple(providerLoginInput);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AuthenticationApi#loginWithApple");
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
| **providerLoginInput** | [**ProviderLoginInput**](ProviderLoginInput.md)|  | |

### Return type

[**AuthResponse**](AuthResponse.md)


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Authenticated |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **409** | The requested identity or membership already exists |  -  |

## loginWithAppleWithHttpInfo

> ApiResponse<AuthResponse> loginWithAppleWithHttpInfo(providerLoginInput)

Log in or attach an account using a Sign in with Apple identity token

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AuthenticationApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");

        AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
        ProviderLoginInput providerLoginInput = new ProviderLoginInput(); // ProviderLoginInput | 
        try {
            ApiResponse<AuthResponse> response = apiInstance.loginWithAppleWithHttpInfo(providerLoginInput);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling AuthenticationApi#loginWithApple");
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
| **providerLoginInput** | [**ProviderLoginInput**](ProviderLoginInput.md)|  | |

### Return type

ApiResponse<[**AuthResponse**](AuthResponse.md)>


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Authenticated |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **409** | The requested identity or membership already exists |  -  |


## loginWithGoogle

> AuthResponse loginWithGoogle(providerLoginInput)

Log in or attach an account using a verified Google ID token

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AuthenticationApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");

        AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
        ProviderLoginInput providerLoginInput = new ProviderLoginInput(); // ProviderLoginInput | 
        try {
            AuthResponse result = apiInstance.loginWithGoogle(providerLoginInput);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AuthenticationApi#loginWithGoogle");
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
| **providerLoginInput** | [**ProviderLoginInput**](ProviderLoginInput.md)|  | |

### Return type

[**AuthResponse**](AuthResponse.md)


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Authenticated |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **409** | The requested identity or membership already exists |  -  |

## loginWithGoogleWithHttpInfo

> ApiResponse<AuthResponse> loginWithGoogleWithHttpInfo(providerLoginInput)

Log in or attach an account using a verified Google ID token

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AuthenticationApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");

        AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
        ProviderLoginInput providerLoginInput = new ProviderLoginInput(); // ProviderLoginInput | 
        try {
            ApiResponse<AuthResponse> response = apiInstance.loginWithGoogleWithHttpInfo(providerLoginInput);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling AuthenticationApi#loginWithGoogle");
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
| **providerLoginInput** | [**ProviderLoginInput**](ProviderLoginInput.md)|  | |

### Return type

ApiResponse<[**AuthResponse**](AuthResponse.md)>


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Authenticated |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |
| **409** | The requested identity or membership already exists |  -  |


## loginWithPassword

> AuthResponse loginWithPassword(passwordLoginInput)

Log in with email and password

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AuthenticationApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");

        AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
        PasswordLoginInput passwordLoginInput = new PasswordLoginInput(); // PasswordLoginInput | 
        try {
            AuthResponse result = apiInstance.loginWithPassword(passwordLoginInput);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AuthenticationApi#loginWithPassword");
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
| **passwordLoginInput** | [**PasswordLoginInput**](PasswordLoginInput.md)|  | |

### Return type

[**AuthResponse**](AuthResponse.md)


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Authenticated |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |

## loginWithPasswordWithHttpInfo

> ApiResponse<AuthResponse> loginWithPasswordWithHttpInfo(passwordLoginInput)

Log in with email and password

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AuthenticationApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");

        AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
        PasswordLoginInput passwordLoginInput = new PasswordLoginInput(); // PasswordLoginInput | 
        try {
            ApiResponse<AuthResponse> response = apiInstance.loginWithPasswordWithHttpInfo(passwordLoginInput);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling AuthenticationApi#loginWithPassword");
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
| **passwordLoginInput** | [**PasswordLoginInput**](PasswordLoginInput.md)|  | |

### Return type

ApiResponse<[**AuthResponse**](AuthResponse.md)>


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Authenticated |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, or revoked credentials |  -  |


## register

> AuthResponse register(registerInput)

Create a user and first customer account

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AuthenticationApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");

        AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
        RegisterInput registerInput = new RegisterInput(); // RegisterInput | 
        try {
            AuthResponse result = apiInstance.register(registerInput);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AuthenticationApi#register");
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
| **registerInput** | [**RegisterInput**](RegisterInput.md)|  | |

### Return type

[**AuthResponse**](AuthResponse.md)


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Registered and authenticated |  -  |
| **400** | Invalid request |  -  |
| **409** | The requested identity or membership already exists |  -  |

## registerWithHttpInfo

> ApiResponse<AuthResponse> registerWithHttpInfo(registerInput)

Create a user and first customer account

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AuthenticationApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");

        AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
        RegisterInput registerInput = new RegisterInput(); // RegisterInput | 
        try {
            ApiResponse<AuthResponse> response = apiInstance.registerWithHttpInfo(registerInput);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling AuthenticationApi#register");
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
| **registerInput** | [**RegisterInput**](RegisterInput.md)|  | |

### Return type

ApiResponse<[**AuthResponse**](AuthResponse.md)>


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Registered and authenticated |  -  |
| **400** | Invalid request |  -  |
| **409** | The requested identity or membership already exists |  -  |


## requestPasswordReset

> AcceptedResponse requestPasswordReset(passwordResetRequestInput)

Email a single-use password reset token

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AuthenticationApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");

        AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
        PasswordResetRequestInput passwordResetRequestInput = new PasswordResetRequestInput(); // PasswordResetRequestInput | 
        try {
            AcceptedResponse result = apiInstance.requestPasswordReset(passwordResetRequestInput);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AuthenticationApi#requestPasswordReset");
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
| **passwordResetRequestInput** | [**PasswordResetRequestInput**](PasswordResetRequestInput.md)|  | |

### Return type

[**AcceptedResponse**](AcceptedResponse.md)


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Accepted whether or not the email exists |  -  |
| **400** | Invalid request |  -  |

## requestPasswordResetWithHttpInfo

> ApiResponse<AcceptedResponse> requestPasswordResetWithHttpInfo(passwordResetRequestInput)

Email a single-use password reset token

### Example

```java
// Import classes:
import com.agentpushkit.client.ApiClient;
import com.agentpushkit.client.ApiException;
import com.agentpushkit.client.ApiResponse;
import com.agentpushkit.client.Configuration;
import com.agentpushkit.client.models.*;
import com.agentpushkit.client.api.AuthenticationApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.chatdna.co/agent-push-kit/v1");

        AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
        PasswordResetRequestInput passwordResetRequestInput = new PasswordResetRequestInput(); // PasswordResetRequestInput | 
        try {
            ApiResponse<AcceptedResponse> response = apiInstance.requestPasswordResetWithHttpInfo(passwordResetRequestInput);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling AuthenticationApi#requestPasswordReset");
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
| **passwordResetRequestInput** | [**PasswordResetRequestInput**](PasswordResetRequestInput.md)|  | |

### Return type

ApiResponse<[**AcceptedResponse**](AcceptedResponse.md)>


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Accepted whether or not the email exists |  -  |
| **400** | Invalid request |  -  |

