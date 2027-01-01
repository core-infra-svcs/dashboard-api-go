# InlineResponse200426

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | Pointer to [**[]InlineResponse200426Items**](InlineResponse200426Items.md) | List of cellular uplink signal information for devices in the organization. Maximum 1000 devices per page. | [optional] 
**Meta** | Pointer to [**InlineResponse200426Meta**](InlineResponse200426Meta.md) |  | [optional] 

## Methods

### NewInlineResponse200426

`func NewInlineResponse200426() *InlineResponse200426`

NewInlineResponse200426 instantiates a new InlineResponse200426 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200426WithDefaults

`func NewInlineResponse200426WithDefaults() *InlineResponse200426`

NewInlineResponse200426WithDefaults instantiates a new InlineResponse200426 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *InlineResponse200426) GetItems() []InlineResponse200426Items`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *InlineResponse200426) GetItemsOk() (*[]InlineResponse200426Items, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *InlineResponse200426) SetItems(v []InlineResponse200426Items)`

SetItems sets Items field to given value.

### HasItems

`func (o *InlineResponse200426) HasItems() bool`

HasItems returns a boolean if a field has been set.

### GetMeta

`func (o *InlineResponse200426) GetMeta() InlineResponse200426Meta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *InlineResponse200426) GetMetaOk() (*InlineResponse200426Meta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *InlineResponse200426) SetMeta(v InlineResponse200426Meta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *InlineResponse200426) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


