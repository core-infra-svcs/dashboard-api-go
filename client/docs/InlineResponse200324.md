# InlineResponse200324

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**[]InlineResponse200324Items**](InlineResponse200324Items.md) | Organization Alert counts by type | 
**Meta** | [**InlineResponse200323Meta**](InlineResponse200323Meta.md) |  | 

## Methods

### NewInlineResponse200324

`func NewInlineResponse200324(items []InlineResponse200324Items, meta InlineResponse200323Meta, ) *InlineResponse200324`

NewInlineResponse200324 instantiates a new InlineResponse200324 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200324WithDefaults

`func NewInlineResponse200324WithDefaults() *InlineResponse200324`

NewInlineResponse200324WithDefaults instantiates a new InlineResponse200324 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *InlineResponse200324) GetItems() []InlineResponse200324Items`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *InlineResponse200324) GetItemsOk() (*[]InlineResponse200324Items, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *InlineResponse200324) SetItems(v []InlineResponse200324Items)`

SetItems sets Items field to given value.


### GetMeta

`func (o *InlineResponse200324) GetMeta() InlineResponse200323Meta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *InlineResponse200324) GetMetaOk() (*InlineResponse200323Meta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *InlineResponse200324) SetMeta(v InlineResponse200323Meta)`

SetMeta sets Meta field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


