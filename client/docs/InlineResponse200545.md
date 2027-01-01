# InlineResponse200545

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | Pointer to [**[]InlineResponse200545Items**](InlineResponse200545Items.md) | List of networks with SSID-level summaries of wireless clients impacted by connection failures. Results are sorted by impact count, with sort order configurable via the sortOrder parameter. | [optional] 
**Meta** | Pointer to [**InlineResponse200545Meta**](InlineResponse200545Meta.md) |  | [optional] 

## Methods

### NewInlineResponse200545

`func NewInlineResponse200545() *InlineResponse200545`

NewInlineResponse200545 instantiates a new InlineResponse200545 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200545WithDefaults

`func NewInlineResponse200545WithDefaults() *InlineResponse200545`

NewInlineResponse200545WithDefaults instantiates a new InlineResponse200545 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *InlineResponse200545) GetItems() []InlineResponse200545Items`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *InlineResponse200545) GetItemsOk() (*[]InlineResponse200545Items, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *InlineResponse200545) SetItems(v []InlineResponse200545Items)`

SetItems sets Items field to given value.

### HasItems

`func (o *InlineResponse200545) HasItems() bool`

HasItems returns a boolean if a field has been set.

### GetMeta

`func (o *InlineResponse200545) GetMeta() InlineResponse200545Meta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *InlineResponse200545) GetMetaOk() (*InlineResponse200545Meta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *InlineResponse200545) SetMeta(v InlineResponse200545Meta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *InlineResponse200545) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


