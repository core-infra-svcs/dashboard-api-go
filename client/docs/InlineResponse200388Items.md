# InlineResponse200388Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClusterId** | **string** | The unique identifier of the campus gateway cluster | 
**Name** | **string** | The name of the campus gateway cluster | 
**Url** | **string** | Dashboard URL for campus gateway cluster settings for this row&#39;s campus gateway network | 
**Network** | [**InlineResponse200388Network**](InlineResponse200388Network.md) |  | 
**Source** | [**InlineResponse200388Source**](InlineResponse200388Source.md) |  | 

## Methods

### NewInlineResponse200388Items

`func NewInlineResponse200388Items(clusterId string, name string, url string, network InlineResponse200388Network, source InlineResponse200388Source, ) *InlineResponse200388Items`

NewInlineResponse200388Items instantiates a new InlineResponse200388Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200388ItemsWithDefaults

`func NewInlineResponse200388ItemsWithDefaults() *InlineResponse200388Items`

NewInlineResponse200388ItemsWithDefaults instantiates a new InlineResponse200388Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClusterId

`func (o *InlineResponse200388Items) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *InlineResponse200388Items) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *InlineResponse200388Items) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.


### GetName

`func (o *InlineResponse200388Items) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineResponse200388Items) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineResponse200388Items) SetName(v string)`

SetName sets Name field to given value.


### GetUrl

`func (o *InlineResponse200388Items) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *InlineResponse200388Items) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *InlineResponse200388Items) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetNetwork

`func (o *InlineResponse200388Items) GetNetwork() InlineResponse200388Network`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200388Items) GetNetworkOk() (*InlineResponse200388Network, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200388Items) SetNetwork(v InlineResponse200388Network)`

SetNetwork sets Network field to given value.


### GetSource

`func (o *InlineResponse200388Items) GetSource() InlineResponse200388Source`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *InlineResponse200388Items) GetSourceOk() (*InlineResponse200388Source, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *InlineResponse200388Items) SetSource(v InlineResponse200388Source)`

SetSource sets Source field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


