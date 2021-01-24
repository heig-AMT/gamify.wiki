# AggregatesApi

All URIs are relative to *http://heig-amt-gamify.herokuapp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getLeaderboard**](AggregatesApi.md#getLeaderboard) | **GET** /leaderboards/{name} | 
[**getUserAggregate**](AggregatesApi.md#getUserAggregate) | **GET** /users/{id} | 


<a name="getLeaderboard"></a>
# **getLeaderboard**
> List&lt;Ranking&gt; getLeaderboard(name, page, size)



get the leaderboard for a category

### Example
```java
// Import classes:
import ch.heigvd.gamify.ApiClient;
import ch.heigvd.gamify.ApiException;
import ch.heigvd.gamify.Configuration;
import ch.heigvd.gamify.auth.*;
import ch.heigvd.gamify.models.*;
import ch.heigvd.gamify.api.AggregatesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://heig-amt-gamify.herokuapp.com");
    
    // Configure API key authorization: apiKeyAuth
    ApiKeyAuth apiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("apiKeyAuth");
    apiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //apiKeyAuth.setApiKeyPrefix("Token");

    AggregatesApi apiInstance = new AggregatesApi(defaultClient);
    String name = "name_example"; // String | name of the category
    Integer page = 56; // Integer | 
    Integer size = 56; // Integer | 
    try {
      List<Ranking> result = apiInstance.getLeaderboard(name, page, size);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AggregatesApi#getLeaderboard");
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
 **name** | **String**| name of the category |
 **page** | **Integer**|  | [optional]
 **size** | **Integer**|  | [optional]

### Return type

[**List&lt;Ranking&gt;**](Ranking.md)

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

<a name="getUserAggregate"></a>
# **getUserAggregate**
> List&lt;Ranking&gt; getUserAggregate(id, categories)



get a specific user information for specified categories and/or his badges

### Example
```java
// Import classes:
import ch.heigvd.gamify.ApiClient;
import ch.heigvd.gamify.ApiException;
import ch.heigvd.gamify.Configuration;
import ch.heigvd.gamify.auth.*;
import ch.heigvd.gamify.models.*;
import ch.heigvd.gamify.api.AggregatesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://heig-amt-gamify.herokuapp.com");
    
    // Configure API key authorization: apiKeyAuth
    ApiKeyAuth apiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("apiKeyAuth");
    apiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //apiKeyAuth.setApiKeyPrefix("Token");

    AggregatesApi apiInstance = new AggregatesApi(defaultClient);
    String id = "id_example"; // String | id of the end user
    List<String> categories = Arrays.asList(); // List<String> | array of categories to be fetches for the user
    try {
      List<Ranking> result = apiInstance.getUserAggregate(id, categories);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AggregatesApi#getUserAggregate");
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
 **id** | **String**| id of the end user |
 **categories** | [**List&lt;String&gt;**](String.md)| array of categories to be fetches for the user | [optional]

### Return type

[**List&lt;Ranking&gt;**](Ranking.md)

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

