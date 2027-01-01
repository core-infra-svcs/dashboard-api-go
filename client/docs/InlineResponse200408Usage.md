# InlineResponse200408Usage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Overall** | Pointer to [**InlineResponse200408UsageOverall**](InlineResponse200408UsageOverall.md) |  | [optional] 
**Average** | Pointer to **float32** | Average data usage in MiB of each client in organization | [optional] 

## Methods

### NewInlineResponse200408Usage

`func NewInlineResponse200408Usage() *InlineResponse200408Usage`

NewInlineResponse200408Usage instantiates a new InlineResponse200408Usage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200408UsageWithDefaults

`func NewInlineResponse200408UsageWithDefaults() *InlineResponse200408Usage`

NewInlineResponse200408UsageWithDefaults instantiates a new InlineResponse200408Usage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOverall

`func (o *InlineResponse200408Usage) GetOverall() InlineResponse200408UsageOverall`

GetOverall returns the Overall field if non-nil, zero value otherwise.

### GetOverallOk

`func (o *InlineResponse200408Usage) GetOverallOk() (*InlineResponse200408UsageOverall, bool)`

GetOverallOk returns a tuple with the Overall field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOverall

`func (o *InlineResponse200408Usage) SetOverall(v InlineResponse200408UsageOverall)`

SetOverall sets Overall field to given value.

### HasOverall

`func (o *InlineResponse200408Usage) HasOverall() bool`

HasOverall returns a boolean if a field has been set.

### GetAverage

`func (o *InlineResponse200408Usage) GetAverage() float32`

GetAverage returns the Average field if non-nil, zero value otherwise.

### GetAverageOk

`func (o *InlineResponse200408Usage) GetAverageOk() (*float32, bool)`

GetAverageOk returns a tuple with the Average field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAverage

`func (o *InlineResponse200408Usage) SetAverage(v float32)`

SetAverage sets Average field to given value.

### HasAverage

`func (o *InlineResponse200408Usage) HasAverage() bool`

HasAverage returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


