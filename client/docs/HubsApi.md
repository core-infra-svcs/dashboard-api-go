# \HubsApi

All URIs are relative to *https://api.meraki.com/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetOrganizationApplianceVpnSiteToSiteHubsVrfs**](HubsApi.md#GetOrganizationApplianceVpnSiteToSiteHubsVrfs) | **Get** /organizations/{organizationId}/appliance/vpn/siteToSite/hubs/vrfs | Return source-to-hub VRF mappings for site-to-site VPN within an organization.
[**UpdateNetworkApplianceVpnSiteToSiteHubVrfs**](HubsApi.md#UpdateNetworkApplianceVpnSiteToSiteHubVrfs) | **Put** /networks/{networkId}/appliance/vpn/siteToSite/hubs/{hubNetworkId}/vrfs | Replace the complete VRF mapping for a source network and hub pair



## GetOrganizationApplianceVpnSiteToSiteHubsVrfs

> InlineResponse200315 GetOrganizationApplianceVpnSiteToSiteHubsVrfs(ctx, organizationId).PerPage(perPage).StartingAfter(startingAfter).EndingBefore(endingBefore).NetworkIds(networkIds).Execute()

Return source-to-hub VRF mappings for site-to-site VPN within an organization.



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
    organizationId := "organizationId_example" // string | Organization ID
    perPage := int32(56) // int32 | The number of entries per page returned. Acceptable range is 3 - 500. Default is 50. (optional)
    startingAfter := "startingAfter_example" // string | A token used by the server to indicate the start of the page. Often this is a timestamp or an ID but it is not limited to those. This parameter should not be defined by client applications. The link for the first, last, prev, or next page in the HTTP Link header should define it. (optional)
    endingBefore := "endingBefore_example" // string | A token used by the server to indicate the end of the page. Often this is a timestamp or an ID but it is not limited to those. This parameter should not be defined by client applications. The link for the first, last, prev, or next page in the HTTP Link header should define it. (optional)
    networkIds := []string{"Inner_example"} // []string | Optional parameter to filter source-to-hub mappings by source network IDs. Maximum 100 network IDs. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.HubsApi.GetOrganizationApplianceVpnSiteToSiteHubsVrfs(context.Background(), organizationId).PerPage(perPage).StartingAfter(startingAfter).EndingBefore(endingBefore).NetworkIds(networkIds).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `HubsApi.GetOrganizationApplianceVpnSiteToSiteHubsVrfs``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetOrganizationApplianceVpnSiteToSiteHubsVrfs`: InlineResponse200315
    fmt.Fprintf(os.Stdout, "Response from `HubsApi.GetOrganizationApplianceVpnSiteToSiteHubsVrfs`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**organizationId** | **string** | Organization ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetOrganizationApplianceVpnSiteToSiteHubsVrfsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **perPage** | **int32** | The number of entries per page returned. Acceptable range is 3 - 500. Default is 50. | 
 **startingAfter** | **string** | A token used by the server to indicate the start of the page. Often this is a timestamp or an ID but it is not limited to those. This parameter should not be defined by client applications. The link for the first, last, prev, or next page in the HTTP Link header should define it. | 
 **endingBefore** | **string** | A token used by the server to indicate the end of the page. Often this is a timestamp or an ID but it is not limited to those. This parameter should not be defined by client applications. The link for the first, last, prev, or next page in the HTTP Link header should define it. | 
 **networkIds** | **[]string** | Optional parameter to filter source-to-hub mappings by source network IDs. Maximum 100 network IDs. | 

### Return type

[**InlineResponse200315**](InlineResponse200315.md)

### Authorization

[bearerAuth](../README.md#bearerAuth), [meraki_api_key](../README.md#meraki_api_key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateNetworkApplianceVpnSiteToSiteHubVrfs

> []InlineResponse200115 UpdateNetworkApplianceVpnSiteToSiteHubVrfs(ctx, networkId, hubNetworkId).UpdateNetworkApplianceVpnSiteToSiteHubVrfs(updateNetworkApplianceVpnSiteToSiteHubVrfs).Execute()

Replace the complete VRF mapping for a source network and hub pair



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
    networkId := "networkId_example" // string | Network ID
    hubNetworkId := "hubNetworkId_example" // string | Hub network ID
    updateNetworkApplianceVpnSiteToSiteHubVrfs := *openapiclient.NewInlineObject102([]openapiclient.NetworksNetworkIdApplianceVpnSiteToSiteHubsHubNetworkIdVrfsVrfs{*openapiclient.NewNetworksNetworkIdApplianceVpnSiteToSiteHubsHubNetworkIdVrfsVrfs("Id_example")}) // InlineObject102 | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.HubsApi.UpdateNetworkApplianceVpnSiteToSiteHubVrfs(context.Background(), networkId, hubNetworkId).UpdateNetworkApplianceVpnSiteToSiteHubVrfs(updateNetworkApplianceVpnSiteToSiteHubVrfs).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `HubsApi.UpdateNetworkApplianceVpnSiteToSiteHubVrfs``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateNetworkApplianceVpnSiteToSiteHubVrfs`: []InlineResponse200115
    fmt.Fprintf(os.Stdout, "Response from `HubsApi.UpdateNetworkApplianceVpnSiteToSiteHubVrfs`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**networkId** | **string** | Network ID | 
**hubNetworkId** | **string** | Hub network ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateNetworkApplianceVpnSiteToSiteHubVrfsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updateNetworkApplianceVpnSiteToSiteHubVrfs** | [**InlineObject102**](InlineObject102.md) |  | 

### Return type

[**[]InlineResponse200115**](InlineResponse200115.md)

### Authorization

[bearerAuth](../README.md#bearerAuth), [meraki_api_key](../README.md#meraki_api_key)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

