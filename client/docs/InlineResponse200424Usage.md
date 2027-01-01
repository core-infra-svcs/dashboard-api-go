# InlineResponse200424Usage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Total** | Pointer to **int32** | Total cellular data used in bytes across all SIMs | [optional] 
**BySim** | Pointer to [**[]InlineResponse200424UsageBySim**](InlineResponse200424UsageBySim.md) | Cellular data used in bytes by SIM. Maximum 3 SIM entries. | [optional] 

## Methods

### NewInlineResponse200424Usage

`func NewInlineResponse200424Usage() *InlineResponse200424Usage`

NewInlineResponse200424Usage instantiates a new InlineResponse200424Usage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200424UsageWithDefaults

`func NewInlineResponse200424UsageWithDefaults() *InlineResponse200424Usage`

NewInlineResponse200424UsageWithDefaults instantiates a new InlineResponse200424Usage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTotal

`func (o *InlineResponse200424Usage) GetTotal() int32`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *InlineResponse200424Usage) GetTotalOk() (*int32, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *InlineResponse200424Usage) SetTotal(v int32)`

SetTotal sets Total field to given value.

### HasTotal

`func (o *InlineResponse200424Usage) HasTotal() bool`

HasTotal returns a boolean if a field has been set.

### GetBySim

`func (o *InlineResponse200424Usage) GetBySim() []InlineResponse200424UsageBySim`

GetBySim returns the BySim field if non-nil, zero value otherwise.

### GetBySimOk

`func (o *InlineResponse200424Usage) GetBySimOk() (*[]InlineResponse200424UsageBySim, bool)`

GetBySimOk returns a tuple with the BySim field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBySim

`func (o *InlineResponse200424Usage) SetBySim(v []InlineResponse200424UsageBySim)`

SetBySim sets BySim field to given value.

### HasBySim

`func (o *InlineResponse200424Usage) HasBySim() bool`

HasBySim returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


