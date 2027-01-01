# InlineResponse200420

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | Pointer to [**[]InlineResponse200420Items**](InlineResponse200420Items.md) | List of Cellular Data Management Profile device assignments. Maximum 1000 assignments per page. | [optional] 
**Meta** | Pointer to [**InlineResponse200420Meta**](InlineResponse200420Meta.md) |  | [optional] 

## Methods

### NewInlineResponse200420

`func NewInlineResponse200420() *InlineResponse200420`

NewInlineResponse200420 instantiates a new InlineResponse200420 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200420WithDefaults

`func NewInlineResponse200420WithDefaults() *InlineResponse200420`

NewInlineResponse200420WithDefaults instantiates a new InlineResponse200420 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *InlineResponse200420) GetItems() []InlineResponse200420Items`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *InlineResponse200420) GetItemsOk() (*[]InlineResponse200420Items, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *InlineResponse200420) SetItems(v []InlineResponse200420Items)`

SetItems sets Items field to given value.

### HasItems

`func (o *InlineResponse200420) HasItems() bool`

HasItems returns a boolean if a field has been set.

### GetMeta

`func (o *InlineResponse200420) GetMeta() InlineResponse200420Meta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *InlineResponse200420) GetMetaOk() (*InlineResponse200420Meta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *InlineResponse200420) SetMeta(v InlineResponse200420Meta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *InlineResponse200420) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


