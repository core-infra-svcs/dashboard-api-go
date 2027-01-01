# InlineResponse200143

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Products** | Pointer to [**InlineResponse200143Products**](InlineResponse200143Products.md) |  | [optional] 
**Stages** | Pointer to [**[]InlineResponse200143Stages**](InlineResponse200143Stages.md) | The ordered stages in the network | [optional] 
**Reasons** | Pointer to [**[]InlineResponse200142Reasons**](InlineResponse200142Reasons.md) | Reasons for the rollback | [optional] 

## Methods

### NewInlineResponse200143

`func NewInlineResponse200143() *InlineResponse200143`

NewInlineResponse200143 instantiates a new InlineResponse200143 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200143WithDefaults

`func NewInlineResponse200143WithDefaults() *InlineResponse200143`

NewInlineResponse200143WithDefaults instantiates a new InlineResponse200143 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProducts

`func (o *InlineResponse200143) GetProducts() InlineResponse200143Products`

GetProducts returns the Products field if non-nil, zero value otherwise.

### GetProductsOk

`func (o *InlineResponse200143) GetProductsOk() (*InlineResponse200143Products, bool)`

GetProductsOk returns a tuple with the Products field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProducts

`func (o *InlineResponse200143) SetProducts(v InlineResponse200143Products)`

SetProducts sets Products field to given value.

### HasProducts

`func (o *InlineResponse200143) HasProducts() bool`

HasProducts returns a boolean if a field has been set.

### GetStages

`func (o *InlineResponse200143) GetStages() []InlineResponse200143Stages`

GetStages returns the Stages field if non-nil, zero value otherwise.

### GetStagesOk

`func (o *InlineResponse200143) GetStagesOk() (*[]InlineResponse200143Stages, bool)`

GetStagesOk returns a tuple with the Stages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStages

`func (o *InlineResponse200143) SetStages(v []InlineResponse200143Stages)`

SetStages sets Stages field to given value.

### HasStages

`func (o *InlineResponse200143) HasStages() bool`

HasStages returns a boolean if a field has been set.

### GetReasons

`func (o *InlineResponse200143) GetReasons() []InlineResponse200142Reasons`

GetReasons returns the Reasons field if non-nil, zero value otherwise.

### GetReasonsOk

`func (o *InlineResponse200143) GetReasonsOk() (*[]InlineResponse200142Reasons, bool)`

GetReasonsOk returns a tuple with the Reasons field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReasons

`func (o *InlineResponse200143) SetReasons(v []InlineResponse200142Reasons)`

SetReasons sets Reasons field to given value.

### HasReasons

`func (o *InlineResponse200143) HasReasons() bool`

HasReasons returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


