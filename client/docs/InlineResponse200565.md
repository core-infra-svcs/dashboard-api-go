# InlineResponse200565

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | Pointer to [**[]InlineResponse200565Items**](InlineResponse200565Items.md) | Paginated list of scanning settings by network ID. | [optional] 
**Meta** | Pointer to [**InlineResponse200288Meta**](InlineResponse200288Meta.md) |  | [optional] 

## Methods

### NewInlineResponse200565

`func NewInlineResponse200565() *InlineResponse200565`

NewInlineResponse200565 instantiates a new InlineResponse200565 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200565WithDefaults

`func NewInlineResponse200565WithDefaults() *InlineResponse200565`

NewInlineResponse200565WithDefaults instantiates a new InlineResponse200565 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *InlineResponse200565) GetItems() []InlineResponse200565Items`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *InlineResponse200565) GetItemsOk() (*[]InlineResponse200565Items, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *InlineResponse200565) SetItems(v []InlineResponse200565Items)`

SetItems sets Items field to given value.

### HasItems

`func (o *InlineResponse200565) HasItems() bool`

HasItems returns a boolean if a field has been set.

### GetMeta

`func (o *InlineResponse200565) GetMeta() InlineResponse200288Meta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *InlineResponse200565) GetMetaOk() (*InlineResponse200288Meta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *InlineResponse200565) SetMeta(v InlineResponse200288Meta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *InlineResponse200565) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


