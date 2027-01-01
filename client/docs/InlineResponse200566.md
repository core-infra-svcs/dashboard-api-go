# InlineResponse200566

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | Pointer to [**[]InlineResponse200566Items**](InlineResponse200566Items.md) | Paginated list of scanning api receivers by network ID. | [optional] 
**Meta** | Pointer to [**InlineResponse200288Meta**](InlineResponse200288Meta.md) |  | [optional] 

## Methods

### NewInlineResponse200566

`func NewInlineResponse200566() *InlineResponse200566`

NewInlineResponse200566 instantiates a new InlineResponse200566 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200566WithDefaults

`func NewInlineResponse200566WithDefaults() *InlineResponse200566`

NewInlineResponse200566WithDefaults instantiates a new InlineResponse200566 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *InlineResponse200566) GetItems() []InlineResponse200566Items`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *InlineResponse200566) GetItemsOk() (*[]InlineResponse200566Items, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *InlineResponse200566) SetItems(v []InlineResponse200566Items)`

SetItems sets Items field to given value.

### HasItems

`func (o *InlineResponse200566) HasItems() bool`

HasItems returns a boolean if a field has been set.

### GetMeta

`func (o *InlineResponse200566) GetMeta() InlineResponse200288Meta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *InlineResponse200566) GetMetaOk() (*InlineResponse200288Meta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *InlineResponse200566) SetMeta(v InlineResponse200288Meta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *InlineResponse200566) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


