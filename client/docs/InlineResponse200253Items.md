# InlineResponse200253Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Network** | Pointer to [**InlineResponse200253Network**](InlineResponse200253Network.md) |  | [optional] 
**Transitions** | Pointer to [**[]InlineResponse200253Transitions**](InlineResponse200253Transitions.md) | OWE transition pairs for the network | [optional] 

## Methods

### NewInlineResponse200253Items

`func NewInlineResponse200253Items() *InlineResponse200253Items`

NewInlineResponse200253Items instantiates a new InlineResponse200253Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200253ItemsWithDefaults

`func NewInlineResponse200253ItemsWithDefaults() *InlineResponse200253Items`

NewInlineResponse200253ItemsWithDefaults instantiates a new InlineResponse200253Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetwork

`func (o *InlineResponse200253Items) GetNetwork() InlineResponse200253Network`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200253Items) GetNetworkOk() (*InlineResponse200253Network, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200253Items) SetNetwork(v InlineResponse200253Network)`

SetNetwork sets Network field to given value.

### HasNetwork

`func (o *InlineResponse200253Items) HasNetwork() bool`

HasNetwork returns a boolean if a field has been set.

### GetTransitions

`func (o *InlineResponse200253Items) GetTransitions() []InlineResponse200253Transitions`

GetTransitions returns the Transitions field if non-nil, zero value otherwise.

### GetTransitionsOk

`func (o *InlineResponse200253Items) GetTransitionsOk() (*[]InlineResponse200253Transitions, bool)`

GetTransitionsOk returns a tuple with the Transitions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTransitions

`func (o *InlineResponse200253Items) SetTransitions(v []InlineResponse200253Transitions)`

SetTransitions sets Transitions field to given value.

### HasTransitions

`func (o *InlineResponse200253Items) HasTransitions() bool`

HasTransitions returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


