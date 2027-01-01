# InlineResponse20092

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Network** | [**InlineResponse20092Network**](InlineResponse20092Network.md) |  | 
**Enabled** | **bool** | Whether HTTPS inspection is enabled. | 
**AllowLists** | [**InlineResponse20092AllowLists**](InlineResponse20092AllowLists.md) |  | 

## Methods

### NewInlineResponse20092

`func NewInlineResponse20092(network InlineResponse20092Network, enabled bool, allowLists InlineResponse20092AllowLists, ) *InlineResponse20092`

NewInlineResponse20092 instantiates a new InlineResponse20092 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse20092WithDefaults

`func NewInlineResponse20092WithDefaults() *InlineResponse20092`

NewInlineResponse20092WithDefaults instantiates a new InlineResponse20092 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetwork

`func (o *InlineResponse20092) GetNetwork() InlineResponse20092Network`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse20092) GetNetworkOk() (*InlineResponse20092Network, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse20092) SetNetwork(v InlineResponse20092Network)`

SetNetwork sets Network field to given value.


### GetEnabled

`func (o *InlineResponse20092) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *InlineResponse20092) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *InlineResponse20092) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetAllowLists

`func (o *InlineResponse20092) GetAllowLists() InlineResponse20092AllowLists`

GetAllowLists returns the AllowLists field if non-nil, zero value otherwise.

### GetAllowListsOk

`func (o *InlineResponse20092) GetAllowListsOk() (*InlineResponse20092AllowLists, bool)`

GetAllowListsOk returns a tuple with the AllowLists field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowLists

`func (o *InlineResponse20092) SetAllowLists(v InlineResponse20092AllowLists)`

SetAllowLists sets AllowLists field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


