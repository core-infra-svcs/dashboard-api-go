# InlineResponse200425

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | Pointer to [**[]InlineResponse200425Items**](InlineResponse200425Items.md) | List of cellular geolocation telemetry for devices in the organization. Maximum 100 devices per page by default and 1000 maximum per page. | [optional] 
**Meta** | Pointer to [**InlineResponse200425Meta**](InlineResponse200425Meta.md) |  | [optional] 

## Methods

### NewInlineResponse200425

`func NewInlineResponse200425() *InlineResponse200425`

NewInlineResponse200425 instantiates a new InlineResponse200425 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200425WithDefaults

`func NewInlineResponse200425WithDefaults() *InlineResponse200425`

NewInlineResponse200425WithDefaults instantiates a new InlineResponse200425 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *InlineResponse200425) GetItems() []InlineResponse200425Items`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *InlineResponse200425) GetItemsOk() (*[]InlineResponse200425Items, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *InlineResponse200425) SetItems(v []InlineResponse200425Items)`

SetItems sets Items field to given value.

### HasItems

`func (o *InlineResponse200425) HasItems() bool`

HasItems returns a boolean if a field has been set.

### GetMeta

`func (o *InlineResponse200425) GetMeta() InlineResponse200425Meta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *InlineResponse200425) GetMetaOk() (*InlineResponse200425Meta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *InlineResponse200425) SetMeta(v InlineResponse200425Meta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *InlineResponse200425) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


