# InlineResponse200365

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Meta** | Pointer to [**InlineResponse200338Meta**](InlineResponse200338Meta.md) |  | [optional] 
**Items** | Pointer to [**[]InlineResponse200365Items**](InlineResponse200365Items.md) | Wireless connection successes and failures by network. | [optional] 

## Methods

### NewInlineResponse200365

`func NewInlineResponse200365() *InlineResponse200365`

NewInlineResponse200365 instantiates a new InlineResponse200365 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200365WithDefaults

`func NewInlineResponse200365WithDefaults() *InlineResponse200365`

NewInlineResponse200365WithDefaults instantiates a new InlineResponse200365 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMeta

`func (o *InlineResponse200365) GetMeta() InlineResponse200338Meta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *InlineResponse200365) GetMetaOk() (*InlineResponse200338Meta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *InlineResponse200365) SetMeta(v InlineResponse200338Meta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *InlineResponse200365) HasMeta() bool`

HasMeta returns a boolean if a field has been set.

### GetItems

`func (o *InlineResponse200365) GetItems() []InlineResponse200365Items`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *InlineResponse200365) GetItemsOk() (*[]InlineResponse200365Items, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *InlineResponse200365) SetItems(v []InlineResponse200365Items)`

SetItems sets Items field to given value.

### HasItems

`func (o *InlineResponse200365) HasItems() bool`

HasItems returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


