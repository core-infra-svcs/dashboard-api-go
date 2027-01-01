# InlineResponse200514

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PageItems** | Pointer to **int32** | Number of items in the page | [optional] 
**Contents** | Pointer to [**[]InlineResponse200514Contents**](InlineResponse200514Contents.md) | Array of daily metrics | [optional] 

## Methods

### NewInlineResponse200514

`func NewInlineResponse200514() *InlineResponse200514`

NewInlineResponse200514 instantiates a new InlineResponse200514 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200514WithDefaults

`func NewInlineResponse200514WithDefaults() *InlineResponse200514`

NewInlineResponse200514WithDefaults instantiates a new InlineResponse200514 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPageItems

`func (o *InlineResponse200514) GetPageItems() int32`

GetPageItems returns the PageItems field if non-nil, zero value otherwise.

### GetPageItemsOk

`func (o *InlineResponse200514) GetPageItemsOk() (*int32, bool)`

GetPageItemsOk returns a tuple with the PageItems field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPageItems

`func (o *InlineResponse200514) SetPageItems(v int32)`

SetPageItems sets PageItems field to given value.

### HasPageItems

`func (o *InlineResponse200514) HasPageItems() bool`

HasPageItems returns a boolean if a field has been set.

### GetContents

`func (o *InlineResponse200514) GetContents() []InlineResponse200514Contents`

GetContents returns the Contents field if non-nil, zero value otherwise.

### GetContentsOk

`func (o *InlineResponse200514) GetContentsOk() (*[]InlineResponse200514Contents, bool)`

GetContentsOk returns a tuple with the Contents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContents

`func (o *InlineResponse200514) SetContents(v []InlineResponse200514Contents)`

SetContents sets Contents field to given value.

### HasContents

`func (o *InlineResponse200514) HasContents() bool`

HasContents returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


