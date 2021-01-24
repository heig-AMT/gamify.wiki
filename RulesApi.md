# RulesApi

All URIs are relative to *http://heig-amt-gamify.herokuapp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**deleteRule**](RulesApi.md#deleteRule) | **DELETE** /rules/{name} | 
[**getRule**](RulesApi.md#getRule) | **GET** /rules/{name} | 
[**getRules**](RulesApi.md#getRules) | **GET** /rules | 
[**postRule**](RulesApi.md#postRule) | **POST** /rules | 
[**putRule**](RulesApi.md#putRule) | **PUT** /rules/{name} | 


<a name="deleteRule"></a>
# **deleteRule**
> deleteRule(name)



delete a rule

### Example
```java
// Import classes:
import ch.heigvd.gamify.ApiClient;
import ch.heigvd.gamify.ApiException;
import ch.heigvd.gamify.Configuration;
import ch.heigvd.gamify.auth.*;
import ch.heigvd.gamify.models.*;
import ch.heigvd.gamify.api.RulesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://heig-amt-gamify.herokuapp.com");
    
    // Configure API key authorization: apiKeyAuth
    ApiKeyAuth apiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("apiKeyAuth");
    apiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //apiKeyAuth.setApiKeyPrefix("Token");

    RulesApi apiInstance = new RulesApi(defaultClient);
    String name = "name_example"; // String | name of the rule
    try {
      apiInstance.deleteRule(name);
    } catch (ApiException e) {
      System.err.println("Exception when calling RulesApi#deleteRule");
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
 **name** | **String**| name of the rule |

### Return type

null (empty response body)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | success |  -  |
**403** | forbidden |  -  |
**404** | not found |  -  |

<a name="getRule"></a>
# **getRule**
> Rule getRule(name)



get a specific rule

### Example
```java
// Import classes:
import ch.heigvd.gamify.ApiClient;
import ch.heigvd.gamify.ApiException;
import ch.heigvd.gamify.Configuration;
import ch.heigvd.gamify.auth.*;
import ch.heigvd.gamify.models.*;
import ch.heigvd.gamify.api.RulesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://heig-amt-gamify.herokuapp.com");
    
    // Configure API key authorization: apiKeyAuth
    ApiKeyAuth apiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("apiKeyAuth");
    apiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //apiKeyAuth.setApiKeyPrefix("Token");

    RulesApi apiInstance = new RulesApi(defaultClient);
    String name = "name_example"; // String | name of the rule
    try {
      Rule result = apiInstance.getRule(name);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling RulesApi#getRule");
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
 **name** | **String**| name of the rule |

### Return type

[**Rule**](Rule.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | success |  -  |
**403** | forbidden |  -  |
**404** | not found |  -  |

<a name="getRules"></a>
# **getRules**
> List&lt;Rule&gt; getRules(page, size)



get all the rules

### Example
```java
// Import classes:
import ch.heigvd.gamify.ApiClient;
import ch.heigvd.gamify.ApiException;
import ch.heigvd.gamify.Configuration;
import ch.heigvd.gamify.auth.*;
import ch.heigvd.gamify.models.*;
import ch.heigvd.gamify.api.RulesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://heig-amt-gamify.herokuapp.com");
    
    // Configure API key authorization: apiKeyAuth
    ApiKeyAuth apiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("apiKeyAuth");
    apiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //apiKeyAuth.setApiKeyPrefix("Token");

    RulesApi apiInstance = new RulesApi(defaultClient);
    Integer page = 56; // Integer | 
    Integer size = 56; // Integer | 
    try {
      List<Rule> result = apiInstance.getRules(page, size);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling RulesApi#getRules");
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
 **page** | **Integer**|  | [optional]
 **size** | **Integer**|  | [optional]

### Return type

[**List&lt;Rule&gt;**](Rule.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | success |  -  |
**403** | forbidden |  -  |

<a name="postRule"></a>
# **postRule**
> postRule(rule)



creates a new rule

### Example
```java
// Import classes:
import ch.heigvd.gamify.ApiClient;
import ch.heigvd.gamify.ApiException;
import ch.heigvd.gamify.Configuration;
import ch.heigvd.gamify.auth.*;
import ch.heigvd.gamify.models.*;
import ch.heigvd.gamify.api.RulesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://heig-amt-gamify.herokuapp.com");
    
    // Configure API key authorization: apiKeyAuth
    ApiKeyAuth apiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("apiKeyAuth");
    apiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //apiKeyAuth.setApiKeyPrefix("Token");

    RulesApi apiInstance = new RulesApi(defaultClient);
    Rule rule = new Rule(); // Rule | 
    try {
      apiInstance.postRule(rule);
    } catch (ApiException e) {
      System.err.println("Exception when calling RulesApi#postRule");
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
 **rule** | [**Rule**](Rule.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | success |  -  |
**403** | forbidden |  -  |
**409** | conflict |  -  |

<a name="putRule"></a>
# **putRule**
> putRule(name, rule)



update a rule or create it if it doesn&#39;t exist

### Example
```java
// Import classes:
import ch.heigvd.gamify.ApiClient;
import ch.heigvd.gamify.ApiException;
import ch.heigvd.gamify.Configuration;
import ch.heigvd.gamify.auth.*;
import ch.heigvd.gamify.models.*;
import ch.heigvd.gamify.api.RulesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://heig-amt-gamify.herokuapp.com");
    
    // Configure API key authorization: apiKeyAuth
    ApiKeyAuth apiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("apiKeyAuth");
    apiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //apiKeyAuth.setApiKeyPrefix("Token");

    RulesApi apiInstance = new RulesApi(defaultClient);
    String name = "name_example"; // String | name of the rule
    Rule rule = new Rule(); // Rule | 
    try {
      apiInstance.putRule(name, rule);
    } catch (ApiException e) {
      System.err.println("Exception when calling RulesApi#putRule");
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
 **name** | **String**| name of the rule |
 **rule** | [**Rule**](Rule.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | success |  -  |
**403** | forbidden |  -  |

