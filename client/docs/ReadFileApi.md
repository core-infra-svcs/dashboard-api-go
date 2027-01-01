# \ReadFileApi

All URIs are relative to *https://api.meraki.com/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateDeviceLiveToolsReadFile**](ReadFileApi.md#CreateDeviceLiveToolsReadFile) | **Post** /devices/{serial}/liveTools/readFile | Enqueue a job to read a file from the device
[**GetDeviceLiveToolsReadFile**](ReadFileApi.md#GetDeviceLiveToolsReadFile) | **Get** /devices/{serial}/liveTools/readFile/{readFileId} | Return a read file live tool job.



## CreateDeviceLiveToolsReadFile

> InlineResponse20111 CreateDeviceLiveToolsReadFile(ctx, serial).CreateDeviceLiveToolsReadFile(createDeviceLiveToolsReadFile).Execute()

Enqueue a job to read a file from the device



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    serial := "serial_example" // string | Serial
    createDeviceLiveToolsReadFile := *openapiclient.NewInlineObject31() // InlineObject31 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ReadFileApi.CreateDeviceLiveToolsReadFile(context.Background(), serial).CreateDeviceLiveToolsReadFile(createDeviceLiveToolsReadFile).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ReadFileApi.CreateDeviceLiveToolsReadFile``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateDeviceLiveToolsReadFile`: InlineResponse20111
    fmt.Fprintf(os.Stdout, "Response from `ReadFileApi.CreateDeviceLiveToolsReadFile`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serial** | **string** | Serial | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateDeviceLiveToolsReadFileRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createDeviceLiveToolsReadFile** | [**InlineObject31**](InlineObject31.md) |  | 

### Return type

[**InlineResponse20111**](InlineResponse20111.md)

### Authorization

[bearerAuth](../README.md#bearerAuth), [meraki_api_key](../README.md#meraki_api_key)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetDeviceLiveToolsReadFile

> InlineResponse20043 GetDeviceLiveToolsReadFile(ctx, serial, readFileId).Execute()

Return a read file live tool job.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    serial := "serial_example" // string | Serial
    readFileId := "readFileId_example" // string | Read file ID

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ReadFileApi.GetDeviceLiveToolsReadFile(context.Background(), serial, readFileId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ReadFileApi.GetDeviceLiveToolsReadFile``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetDeviceLiveToolsReadFile`: InlineResponse20043
    fmt.Fprintf(os.Stdout, "Response from `ReadFileApi.GetDeviceLiveToolsReadFile`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serial** | **string** | Serial | 
**readFileId** | **string** | Read file ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetDeviceLiveToolsReadFileRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**InlineResponse20043**](InlineResponse20043.md)

### Authorization

[bearerAuth](../README.md#bearerAuth), [meraki_api_key](../README.md#meraki_api_key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

