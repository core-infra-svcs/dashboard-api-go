# InlineResponse200386Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NetworkId** | **string** | Network identifier | 
**Name** | **string** | Network name | 
**Tunneling** | [**InlineResponse200386Tunneling**](InlineResponse200386Tunneling.md) |  | 
**Site** | Pointer to [**InlineResponse200386Site**](InlineResponse200386Site.md) |  | [optional] 
**Url** | **string** | Network management URL | 
**Counts** | [**InlineResponse200386Counts**](InlineResponse200386Counts.md) |  | 
**Cluster** | [**InlineResponse200386Cluster**](InlineResponse200386Cluster.md) |  | 

## Methods

### NewInlineResponse200386Items

`func NewInlineResponse200386Items(networkId string, name string, tunneling InlineResponse200386Tunneling, url string, counts InlineResponse200386Counts, cluster InlineResponse200386Cluster, ) *InlineResponse200386Items`

NewInlineResponse200386Items instantiates a new InlineResponse200386Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200386ItemsWithDefaults

`func NewInlineResponse200386ItemsWithDefaults() *InlineResponse200386Items`

NewInlineResponse200386ItemsWithDefaults instantiates a new InlineResponse200386Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetworkId

`func (o *InlineResponse200386Items) GetNetworkId() string`

GetNetworkId returns the NetworkId field if non-nil, zero value otherwise.

### GetNetworkIdOk

`func (o *InlineResponse200386Items) GetNetworkIdOk() (*string, bool)`

GetNetworkIdOk returns a tuple with the NetworkId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkId

`func (o *InlineResponse200386Items) SetNetworkId(v string)`

SetNetworkId sets NetworkId field to given value.


### GetName

`func (o *InlineResponse200386Items) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineResponse200386Items) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineResponse200386Items) SetName(v string)`

SetName sets Name field to given value.


### GetTunneling

`func (o *InlineResponse200386Items) GetTunneling() InlineResponse200386Tunneling`

GetTunneling returns the Tunneling field if non-nil, zero value otherwise.

### GetTunnelingOk

`func (o *InlineResponse200386Items) GetTunnelingOk() (*InlineResponse200386Tunneling, bool)`

GetTunnelingOk returns a tuple with the Tunneling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTunneling

`func (o *InlineResponse200386Items) SetTunneling(v InlineResponse200386Tunneling)`

SetTunneling sets Tunneling field to given value.


### GetSite

`func (o *InlineResponse200386Items) GetSite() InlineResponse200386Site`

GetSite returns the Site field if non-nil, zero value otherwise.

### GetSiteOk

`func (o *InlineResponse200386Items) GetSiteOk() (*InlineResponse200386Site, bool)`

GetSiteOk returns a tuple with the Site field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSite

`func (o *InlineResponse200386Items) SetSite(v InlineResponse200386Site)`

SetSite sets Site field to given value.

### HasSite

`func (o *InlineResponse200386Items) HasSite() bool`

HasSite returns a boolean if a field has been set.

### GetUrl

`func (o *InlineResponse200386Items) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *InlineResponse200386Items) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *InlineResponse200386Items) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetCounts

`func (o *InlineResponse200386Items) GetCounts() InlineResponse200386Counts`

GetCounts returns the Counts field if non-nil, zero value otherwise.

### GetCountsOk

`func (o *InlineResponse200386Items) GetCountsOk() (*InlineResponse200386Counts, bool)`

GetCountsOk returns a tuple with the Counts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCounts

`func (o *InlineResponse200386Items) SetCounts(v InlineResponse200386Counts)`

SetCounts sets Counts field to given value.


### GetCluster

`func (o *InlineResponse200386Items) GetCluster() InlineResponse200386Cluster`

GetCluster returns the Cluster field if non-nil, zero value otherwise.

### GetClusterOk

`func (o *InlineResponse200386Items) GetClusterOk() (*InlineResponse200386Cluster, bool)`

GetClusterOk returns a tuple with the Cluster field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCluster

`func (o *InlineResponse200386Items) SetCluster(v InlineResponse200386Cluster)`

SetCluster sets Cluster field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


