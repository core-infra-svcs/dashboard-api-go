# InlineResponse200417

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | Pointer to [**[]InlineResponse200417Items**](InlineResponse200417Items.md) | Devices available to be assigned to a Cellular Data Management Profile. Maximum 1000 items per page. | [optional] 
**Meta** | Pointer to [**InlineResponse200417Meta**](InlineResponse200417Meta.md) |  | [optional] 

## Methods

### NewInlineResponse200417

`func NewInlineResponse200417() *InlineResponse200417`

NewInlineResponse200417 instantiates a new InlineResponse200417 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200417WithDefaults

`func NewInlineResponse200417WithDefaults() *InlineResponse200417`

NewInlineResponse200417WithDefaults instantiates a new InlineResponse200417 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *InlineResponse200417) GetItems() []InlineResponse200417Items`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *InlineResponse200417) GetItemsOk() (*[]InlineResponse200417Items, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *InlineResponse200417) SetItems(v []InlineResponse200417Items)`

SetItems sets Items field to given value.

### HasItems

`func (o *InlineResponse200417) HasItems() bool`

HasItems returns a boolean if a field has been set.

### GetMeta

`func (o *InlineResponse200417) GetMeta() InlineResponse200417Meta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *InlineResponse200417) GetMetaOk() (*InlineResponse200417Meta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *InlineResponse200417) SetMeta(v InlineResponse200417Meta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *InlineResponse200417) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


