# InlineResponse200387Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Number** | **int32** | SSID number | 
**SsidId** | **string** | SSID identifier | 
**Name** | **string** | SSID name | 
**Url** | **string** | SSID management URL | 
**Network** | [**InlineResponse200387Network**](InlineResponse200387Network.md) |  | 
**Cluster** | [**InlineResponse200386Cluster**](InlineResponse200386Cluster.md) |  | 

## Methods

### NewInlineResponse200387Items

`func NewInlineResponse200387Items(number int32, ssidId string, name string, url string, network InlineResponse200387Network, cluster InlineResponse200386Cluster, ) *InlineResponse200387Items`

NewInlineResponse200387Items instantiates a new InlineResponse200387Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200387ItemsWithDefaults

`func NewInlineResponse200387ItemsWithDefaults() *InlineResponse200387Items`

NewInlineResponse200387ItemsWithDefaults instantiates a new InlineResponse200387Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNumber

`func (o *InlineResponse200387Items) GetNumber() int32`

GetNumber returns the Number field if non-nil, zero value otherwise.

### GetNumberOk

`func (o *InlineResponse200387Items) GetNumberOk() (*int32, bool)`

GetNumberOk returns a tuple with the Number field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNumber

`func (o *InlineResponse200387Items) SetNumber(v int32)`

SetNumber sets Number field to given value.


### GetSsidId

`func (o *InlineResponse200387Items) GetSsidId() string`

GetSsidId returns the SsidId field if non-nil, zero value otherwise.

### GetSsidIdOk

`func (o *InlineResponse200387Items) GetSsidIdOk() (*string, bool)`

GetSsidIdOk returns a tuple with the SsidId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSsidId

`func (o *InlineResponse200387Items) SetSsidId(v string)`

SetSsidId sets SsidId field to given value.


### GetName

`func (o *InlineResponse200387Items) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineResponse200387Items) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineResponse200387Items) SetName(v string)`

SetName sets Name field to given value.


### GetUrl

`func (o *InlineResponse200387Items) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *InlineResponse200387Items) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *InlineResponse200387Items) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetNetwork

`func (o *InlineResponse200387Items) GetNetwork() InlineResponse200387Network`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200387Items) GetNetworkOk() (*InlineResponse200387Network, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200387Items) SetNetwork(v InlineResponse200387Network)`

SetNetwork sets Network field to given value.


### GetCluster

`func (o *InlineResponse200387Items) GetCluster() InlineResponse200386Cluster`

GetCluster returns the Cluster field if non-nil, zero value otherwise.

### GetClusterOk

`func (o *InlineResponse200387Items) GetClusterOk() (*InlineResponse200386Cluster, bool)`

GetClusterOk returns a tuple with the Cluster field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCluster

`func (o *InlineResponse200387Items) SetCluster(v InlineResponse200386Cluster)`

SetCluster sets Cluster field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


