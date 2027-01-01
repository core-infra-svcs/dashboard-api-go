# InlineResponse200441Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Network** | [**InlineResponse200138Network**](InlineResponse200138Network.md) |  | 
**Available** | [**[]InlineResponse200441Available**](InlineResponse200441Available.md) | The list of roles that can be assigned to a syslog server for this network | 

## Methods

### NewInlineResponse200441Items

`func NewInlineResponse200441Items(network InlineResponse200138Network, available []InlineResponse200441Available, ) *InlineResponse200441Items`

NewInlineResponse200441Items instantiates a new InlineResponse200441Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200441ItemsWithDefaults

`func NewInlineResponse200441ItemsWithDefaults() *InlineResponse200441Items`

NewInlineResponse200441ItemsWithDefaults instantiates a new InlineResponse200441Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetwork

`func (o *InlineResponse200441Items) GetNetwork() InlineResponse200138Network`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200441Items) GetNetworkOk() (*InlineResponse200138Network, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200441Items) SetNetwork(v InlineResponse200138Network)`

SetNetwork sets Network field to given value.


### GetAvailable

`func (o *InlineResponse200441Items) GetAvailable() []InlineResponse200441Available`

GetAvailable returns the Available field if non-nil, zero value otherwise.

### GetAvailableOk

`func (o *InlineResponse200441Items) GetAvailableOk() (*[]InlineResponse200441Available, bool)`

GetAvailableOk returns a tuple with the Available field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailable

`func (o *InlineResponse200441Items) SetAvailable(v []InlineResponse200441Available)`

SetAvailable sets Available field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


