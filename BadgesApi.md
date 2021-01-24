# BadgesApi

All URIs are relative to *http://heig-amt-gamify.herokuapp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**deleteBadge**](BadgesApi.md#deleteBadge) | **DELETE** /badges/{name} | 
[**getBadge**](BadgesApi.md#getBadge) | **GET** /badges/{name} | 
[**getBadges**](BadgesApi.md#getBadges) | **GET** /badges | 
[**putBadge**](BadgesApi.md#putBadge) | **PUT** /badges/{name} | 


<a name="deleteBadge"></a>
# **deleteBadge**
> deleteBadge(name)



delete a badge

### Example
```java
// Import classes:
import ch.heigvd.gamify.ApiClient;
import ch.heigvd.gamify.ApiException;
import ch.heigvd.gamify.Configuration;
import ch.heigvd.gamify.auth.*;
import ch.heigvd.gamify.models.*;
import ch.heigvd.gamify.api.BadgesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://heig-amt-gamify.herokuapp.com");
    
    // Configure API key authorization: apiKeyAuth
    ApiKeyAuth apiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("apiKeyAuth");
    apiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //apiKeyAuth.setApiKeyPrefix("Token");

    BadgesApi apiInstance = new BadgesApi(defaultClient);
    String name = "name_example"; // String | name of the badge
    try {
      apiInstance.deleteBadge(name);
    } catch (ApiException e) {
      System.err.println("Exception when calling BadgesApi#deleteBadge");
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
 **name** | **String**| name of the badge |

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

<a name="getBadge"></a>
# **getBadge**
> Badge getBadge(name)



get a specific badge

### Example
```java
// Import classes:
import ch.heigvd.gamify.ApiClient;
import ch.heigvd.gamify.ApiException;
import ch.heigvd.gamify.Configuration;
import ch.heigvd.gamify.auth.*;
import ch.heigvd.gamify.models.*;
import ch.heigvd.gamify.api.BadgesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://heig-amt-gamify.herokuapp.com");
    
    // Configure API key authorization: apiKeyAuth
    ApiKeyAuth apiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("apiKeyAuth");
    apiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //apiKeyAuth.setApiKeyPrefix("Token");

    BadgesApi apiInstance = new BadgesApi(defaultClient);
    String name = "name_example"; // String | name of the badge
    try {
      Badge result = apiInstance.getBadge(name);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling BadgesApi#getBadge");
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
 **name** | **String**| name of the badge |

### Return type

[**Badge**](Badge.md)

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

<a name="getBadges"></a>
# **getBadges**
> List&lt;Badge&gt; getBadges(page, size)



get all the badges

### Example
```java
// Import classes:
import ch.heigvd.gamify.ApiClient;
import ch.heigvd.gamify.ApiException;
import ch.heigvd.gamify.Configuration;
import ch.heigvd.gamify.auth.*;
import ch.heigvd.gamify.models.*;
import ch.heigvd.gamify.api.BadgesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://heig-amt-gamify.herokuapp.com");
    
    // Configure API key authorization: apiKeyAuth
    ApiKeyAuth apiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("apiKeyAuth");
    apiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //apiKeyAuth.setApiKeyPrefix("Token");

    BadgesApi apiInstance = new BadgesApi(defaultClient);
    Integer page = 56; // Integer | 
    Integer size = 56; // Integer | 
    try {
      List<Badge> result = apiInstance.getBadges(page, size);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling BadgesApi#getBadges");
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

[**List&lt;Badge&gt;**](Badge.md)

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

<a name="putBadge"></a>
# **putBadge**
> putBadge(name, badge)



update a badge or create it if it doesn&#39;t exist

### Example
```java
// Import classes:
import ch.heigvd.gamify.ApiClient;
import ch.heigvd.gamify.ApiException;
import ch.heigvd.gamify.Configuration;
import ch.heigvd.gamify.auth.*;
import ch.heigvd.gamify.models.*;
import ch.heigvd.gamify.api.BadgesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://heig-amt-gamify.herokuapp.com");
    
    // Configure API key authorization: apiKeyAuth
    ApiKeyAuth apiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("apiKeyAuth");
    apiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //apiKeyAuth.setApiKeyPrefix("Token");

    BadgesApi apiInstance = new BadgesApi(defaultClient);
    String name = "name_example"; // String | name of the badge
    Badge badge = new Badge(); // Badge | 
    try {
      apiInstance.putBadge(name, badge);
    } catch (ApiException e) {
      System.err.println("Exception when calling BadgesApi#putBadge");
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
 **name** | **String**| name of the badge |
 **badge** | [**Badge**](Badge.md)|  | [optional]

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
**404** | not found |  -  |

