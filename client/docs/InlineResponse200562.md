# InlineResponse200562

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | Pointer to [**[]InlineResponse200562Items**](InlineResponse200562Items.md) | List of CRLs for the specified CAs | [optional] 
**Meta** | Pointer to [**InlineResponse200405Meta**](InlineResponse200405Meta.md) |  | [optional] 

## Methods

### NewInlineResponse200562

`func NewInlineResponse200562() *InlineResponse200562`

NewInlineResponse200562 instantiates a new InlineResponse200562 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200562WithDefaults

`func NewInlineResponse200562WithDefaults() *InlineResponse200562`

NewInlineResponse200562WithDefaults instantiates a new InlineResponse200562 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *InlineResponse200562) GetItems() []InlineResponse200562Items`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *InlineResponse200562) GetItemsOk() (*[]InlineResponse200562Items, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *InlineResponse200562) SetItems(v []InlineResponse200562Items)`

SetItems sets Items field to given value.

### HasItems

`func (o *InlineResponse200562) HasItems() bool`

HasItems returns a boolean if a field has been set.

### GetMeta

`func (o *InlineResponse200562) GetMeta() InlineResponse200405Meta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *InlineResponse200562) GetMetaOk() (*InlineResponse200405Meta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *InlineResponse200562) SetMeta(v InlineResponse200405Meta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *InlineResponse200562) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


