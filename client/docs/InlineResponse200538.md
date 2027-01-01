# InlineResponse200538

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**[]InlineResponse200538Items**](InlineResponse200538Items.md) | The top-level property containing the static routes data. | 
**Meta** | [**InlineResponse200538Meta**](InlineResponse200538Meta.md) |  | 
**Errors** | Pointer to [**[]InlineResponse200538Errors**](InlineResponse200538Errors.md) | Errors encountered while processing the request. | [optional] 

## Methods

### NewInlineResponse200538

`func NewInlineResponse200538(items []InlineResponse200538Items, meta InlineResponse200538Meta, ) *InlineResponse200538`

NewInlineResponse200538 instantiates a new InlineResponse200538 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200538WithDefaults

`func NewInlineResponse200538WithDefaults() *InlineResponse200538`

NewInlineResponse200538WithDefaults instantiates a new InlineResponse200538 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *InlineResponse200538) GetItems() []InlineResponse200538Items`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *InlineResponse200538) GetItemsOk() (*[]InlineResponse200538Items, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *InlineResponse200538) SetItems(v []InlineResponse200538Items)`

SetItems sets Items field to given value.


### GetMeta

`func (o *InlineResponse200538) GetMeta() InlineResponse200538Meta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *InlineResponse200538) GetMetaOk() (*InlineResponse200538Meta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *InlineResponse200538) SetMeta(v InlineResponse200538Meta)`

SetMeta sets Meta field to given value.


### GetErrors

`func (o *InlineResponse200538) GetErrors() []InlineResponse200538Errors`

GetErrors returns the Errors field if non-nil, zero value otherwise.

### GetErrorsOk

`func (o *InlineResponse200538) GetErrorsOk() (*[]InlineResponse200538Errors, bool)`

GetErrorsOk returns a tuple with the Errors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrors

`func (o *InlineResponse200538) SetErrors(v []InlineResponse200538Errors)`

SetErrors sets Errors field to given value.

### HasErrors

`func (o *InlineResponse200538) HasErrors() bool`

HasErrors returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


