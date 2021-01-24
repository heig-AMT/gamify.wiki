# AccountsApi

All URIs are relative to *http://heig-amt-gamify.herokuapp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**deleteAccount**](AccountsApi.md#deleteAccount) | **DELETE** /accounts | 
[**login**](AccountsApi.md#login) | **POST** /accounts/token | 
[**registerAccount**](AccountsApi.md#registerAccount) | **POST** /accounts | 
[**updateAccount**](AccountsApi.md#updateAccount) | **PUT** /accounts | 


<a name="deleteAccount"></a>
# **deleteAccount**
> deleteAccount()



delete an account

### Example
```java
// Import classes:
import ch.heigvd.gamify.ApiClient;
import ch.heigvd.gamify.ApiException;
import ch.heigvd.gamify.Configuration;
import ch.heigvd.gamify.auth.*;
import ch.heigvd.gamify.models.*;
import ch.heigvd.gamify.api.AccountsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://heig-amt-gamify.herokuapp.com");
    
    // Configure HTTP basic authorization: basicAuth
    HttpBasicAuth basicAuth = (HttpBasicAuth) defaultClient.getAuthentication("basicAuth");
    basicAuth.setUsername("YOUR USERNAME");
    basicAuth.setPassword("YOUR PASSWORD");

    AccountsApi apiInstance = new AccountsApi(defaultClient);
    try {
      apiInstance.deleteAccount();
    } catch (ApiException e) {
      System.err.println("Exception when calling AccountsApi#deleteAccount");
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

null (empty response body)

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | success |  -  |
**400** | bad request |  -  |
**401** | unauthorized |  -  |
**404** | not found |  -  |

<a name="login"></a>
# **login**
> AuthenticationSuccess login()



login to an account

### Example
```java
// Import classes:
import ch.heigvd.gamify.ApiClient;
import ch.heigvd.gamify.ApiException;
import ch.heigvd.gamify.Configuration;
import ch.heigvd.gamify.auth.*;
import ch.heigvd.gamify.models.*;
import ch.heigvd.gamify.api.AccountsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://heig-amt-gamify.herokuapp.com");
    
    // Configure HTTP basic authorization: basicAuth
    HttpBasicAuth basicAuth = (HttpBasicAuth) defaultClient.getAuthentication("basicAuth");
    basicAuth.setUsername("YOUR USERNAME");
    basicAuth.setPassword("YOUR PASSWORD");

    AccountsApi apiInstance = new AccountsApi(defaultClient);
    try {
      AuthenticationSuccess result = apiInstance.login();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AccountsApi#login");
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

[**AuthenticationSuccess**](AuthenticationSuccess.md)

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | success |  -  |
**401** | unauthorized |  -  |

<a name="registerAccount"></a>
# **registerAccount**
> AuthenticationSuccess registerAccount(registration)



register a new account

### Example
```java
// Import classes:
import ch.heigvd.gamify.ApiClient;
import ch.heigvd.gamify.ApiException;
import ch.heigvd.gamify.Configuration;
import ch.heigvd.gamify.models.*;
import ch.heigvd.gamify.api.AccountsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://heig-amt-gamify.herokuapp.com");

    AccountsApi apiInstance = new AccountsApi(defaultClient);
    Registration registration = new Registration(); // Registration | 
    try {
      AuthenticationSuccess result = apiInstance.registerAccount(registration);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AccountsApi#registerAccount");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **registration** | [**Registration**](Registration.md)|  | [optional]

### Return type

[**AuthenticationSuccess**](AuthenticationSuccess.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | success |  -  |
**400** | bad request |  -  |
**401** | unauthorized |  -  |

<a name="updateAccount"></a>
# **updateAccount**
> AuthenticationSuccess updateAccount(password)



update an account&#39;s password

### Example
```java
// Import classes:
import ch.heigvd.gamify.ApiClient;
import ch.heigvd.gamify.ApiException;
import ch.heigvd.gamify.Configuration;
import ch.heigvd.gamify.auth.*;
import ch.heigvd.gamify.models.*;
import ch.heigvd.gamify.api.AccountsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://heig-amt-gamify.herokuapp.com");
    
    // Configure HTTP basic authorization: basicAuth
    HttpBasicAuth basicAuth = (HttpBasicAuth) defaultClient.getAuthentication("basicAuth");
    basicAuth.setUsername("YOUR USERNAME");
    basicAuth.setPassword("YOUR PASSWORD");

    AccountsApi apiInstance = new AccountsApi(defaultClient);
    Password password = new Password(); // Password | 
    try {
      AuthenticationSuccess result = apiInstance.updateAccount(password);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AccountsApi#updateAccount");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **password** | [**Password**](Password.md)|  | [optional]

### Return type

[**AuthenticationSuccess**](AuthenticationSuccess.md)

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | success |  -  |
**400** | bad request |  -  |
**401** | unauthorized |  -  |
**404** | not found |  -  |

