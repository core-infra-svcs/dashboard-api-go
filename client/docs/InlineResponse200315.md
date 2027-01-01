# InlineResponse200315

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | Pointer to [**[]InlineResponse200315Items**](InlineResponse200315Items.md) | The source-to-hub VRF mappings. Each item represents one mapping. The combination of source.network.id and hub.network.id uniquely identifies one mapping within the organization. This identity remains stable while the mapping exists. A change to either network ID identifies a different mapping. An empty page returns an empty array. | [optional] 
**Meta** | Pointer to [**InlineResponse200277Meta**](InlineResponse200277Meta.md) |  | [optional] 

## Methods

### NewInlineResponse200315

`func NewInlineResponse200315() *InlineResponse200315`

NewInlineResponse200315 instantiates a new InlineResponse200315 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200315WithDefaults

`func NewInlineResponse200315WithDefaults() *InlineResponse200315`

NewInlineResponse200315WithDefaults instantiates a new InlineResponse200315 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *InlineResponse200315) GetItems() []InlineResponse200315Items`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *InlineResponse200315) GetItemsOk() (*[]InlineResponse200315Items, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *InlineResponse200315) SetItems(v []InlineResponse200315Items)`

SetItems sets Items field to given value.

### HasItems

`func (o *InlineResponse200315) HasItems() bool`

HasItems returns a boolean if a field has been set.

### GetMeta

`func (o *InlineResponse200315) GetMeta() InlineResponse200277Meta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *InlineResponse200315) GetMetaOk() (*InlineResponse200277Meta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *InlineResponse200315) SetMeta(v InlineResponse200277Meta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *InlineResponse200315) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


