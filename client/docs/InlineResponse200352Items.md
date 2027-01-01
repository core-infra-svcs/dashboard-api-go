# InlineResponse200352Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Network** | Pointer to [**InlineResponse200346Network**](InlineResponse200346Network.md) |  | [optional] 
**ByInterval** | Pointer to [**[]InlineResponse200352ByInterval**](InlineResponse200352ByInterval.md) | Successes and failures, bucketed into time intervals. | [optional] 

## Methods

### NewInlineResponse200352Items

`func NewInlineResponse200352Items() *InlineResponse200352Items`

NewInlineResponse200352Items instantiates a new InlineResponse200352Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200352ItemsWithDefaults

`func NewInlineResponse200352ItemsWithDefaults() *InlineResponse200352Items`

NewInlineResponse200352ItemsWithDefaults instantiates a new InlineResponse200352Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetwork

`func (o *InlineResponse200352Items) GetNetwork() InlineResponse200346Network`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200352Items) GetNetworkOk() (*InlineResponse200346Network, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200352Items) SetNetwork(v InlineResponse200346Network)`

SetNetwork sets Network field to given value.

### HasNetwork

`func (o *InlineResponse200352Items) HasNetwork() bool`

HasNetwork returns a boolean if a field has been set.

### GetByInterval

`func (o *InlineResponse200352Items) GetByInterval() []InlineResponse200352ByInterval`

GetByInterval returns the ByInterval field if non-nil, zero value otherwise.

### GetByIntervalOk

`func (o *InlineResponse200352Items) GetByIntervalOk() (*[]InlineResponse200352ByInterval, bool)`

GetByIntervalOk returns a tuple with the ByInterval field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByInterval

`func (o *InlineResponse200352Items) SetByInterval(v []InlineResponse200352ByInterval)`

SetByInterval sets ByInterval field to given value.

### HasByInterval

`func (o *InlineResponse200352Items) HasByInterval() bool`

HasByInterval returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


