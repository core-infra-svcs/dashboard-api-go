# InlineResponse200440

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | Pointer to [**[]InlineResponse200138**](InlineResponse200138.md) | Outer container to hold the different syslog server configurations per network | [optional] 
**Meta** | Pointer to [**InlineResponse200440Meta**](InlineResponse200440Meta.md) |  | [optional] 

## Methods

### NewInlineResponse200440

`func NewInlineResponse200440() *InlineResponse200440`

NewInlineResponse200440 instantiates a new InlineResponse200440 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200440WithDefaults

`func NewInlineResponse200440WithDefaults() *InlineResponse200440`

NewInlineResponse200440WithDefaults instantiates a new InlineResponse200440 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *InlineResponse200440) GetItems() []InlineResponse200138`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *InlineResponse200440) GetItemsOk() (*[]InlineResponse200138, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *InlineResponse200440) SetItems(v []InlineResponse200138)`

SetItems sets Items field to given value.

### HasItems

`func (o *InlineResponse200440) HasItems() bool`

HasItems returns a boolean if a field has been set.

### GetMeta

`func (o *InlineResponse200440) GetMeta() InlineResponse200440Meta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *InlineResponse200440) GetMetaOk() (*InlineResponse200440Meta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *InlineResponse200440) SetMeta(v InlineResponse200440Meta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *InlineResponse200440) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


