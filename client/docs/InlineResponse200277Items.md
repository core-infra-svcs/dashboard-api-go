# InlineResponse200277Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PipelineId** | Pointer to **string** | Pipeline ID | [optional] 
**Operation** | Pointer to [**InlineResponse200277Operation**](InlineResponse200277Operation.md) |  | [optional] 
**Status** | Pointer to **string** | Pipeline status. &#x60;pending&#x60; pipelines have not started, &#x60;active&#x60; pipelines have started but not finished, &#x60;success&#x60; pipelines completed successfully, and &#x60;error&#x60; pipelines failed. | [optional] 

## Methods

### NewInlineResponse200277Items

`func NewInlineResponse200277Items() *InlineResponse200277Items`

NewInlineResponse200277Items instantiates a new InlineResponse200277Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200277ItemsWithDefaults

`func NewInlineResponse200277ItemsWithDefaults() *InlineResponse200277Items`

NewInlineResponse200277ItemsWithDefaults instantiates a new InlineResponse200277Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPipelineId

`func (o *InlineResponse200277Items) GetPipelineId() string`

GetPipelineId returns the PipelineId field if non-nil, zero value otherwise.

### GetPipelineIdOk

`func (o *InlineResponse200277Items) GetPipelineIdOk() (*string, bool)`

GetPipelineIdOk returns a tuple with the PipelineId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPipelineId

`func (o *InlineResponse200277Items) SetPipelineId(v string)`

SetPipelineId sets PipelineId field to given value.

### HasPipelineId

`func (o *InlineResponse200277Items) HasPipelineId() bool`

HasPipelineId returns a boolean if a field has been set.

### GetOperation

`func (o *InlineResponse200277Items) GetOperation() InlineResponse200277Operation`

GetOperation returns the Operation field if non-nil, zero value otherwise.

### GetOperationOk

`func (o *InlineResponse200277Items) GetOperationOk() (*InlineResponse200277Operation, bool)`

GetOperationOk returns a tuple with the Operation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperation

`func (o *InlineResponse200277Items) SetOperation(v InlineResponse200277Operation)`

SetOperation sets Operation field to given value.

### HasOperation

`func (o *InlineResponse200277Items) HasOperation() bool`

HasOperation returns a boolean if a field has been set.

### GetStatus

`func (o *InlineResponse200277Items) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *InlineResponse200277Items) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *InlineResponse200277Items) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *InlineResponse200277Items) HasStatus() bool`

HasStatus returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


