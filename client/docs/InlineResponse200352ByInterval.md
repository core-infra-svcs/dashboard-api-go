# InlineResponse200352ByInterval

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**StartTs** | Pointer to **time.Time** | The start time | [optional] 
**EndTs** | Pointer to **time.Time** | The end time | [optional] 
**Successes** | Pointer to [**InlineResponse200352Successes**](InlineResponse200352Successes.md) |  | [optional] 
**Failures** | Pointer to [**InlineResponse200352Failures**](InlineResponse200352Failures.md) |  | [optional] 

## Methods

### NewInlineResponse200352ByInterval

`func NewInlineResponse200352ByInterval() *InlineResponse200352ByInterval`

NewInlineResponse200352ByInterval instantiates a new InlineResponse200352ByInterval object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200352ByIntervalWithDefaults

`func NewInlineResponse200352ByIntervalWithDefaults() *InlineResponse200352ByInterval`

NewInlineResponse200352ByIntervalWithDefaults instantiates a new InlineResponse200352ByInterval object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStartTs

`func (o *InlineResponse200352ByInterval) GetStartTs() time.Time`

GetStartTs returns the StartTs field if non-nil, zero value otherwise.

### GetStartTsOk

`func (o *InlineResponse200352ByInterval) GetStartTsOk() (*time.Time, bool)`

GetStartTsOk returns a tuple with the StartTs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartTs

`func (o *InlineResponse200352ByInterval) SetStartTs(v time.Time)`

SetStartTs sets StartTs field to given value.

### HasStartTs

`func (o *InlineResponse200352ByInterval) HasStartTs() bool`

HasStartTs returns a boolean if a field has been set.

### GetEndTs

`func (o *InlineResponse200352ByInterval) GetEndTs() time.Time`

GetEndTs returns the EndTs field if non-nil, zero value otherwise.

### GetEndTsOk

`func (o *InlineResponse200352ByInterval) GetEndTsOk() (*time.Time, bool)`

GetEndTsOk returns a tuple with the EndTs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndTs

`func (o *InlineResponse200352ByInterval) SetEndTs(v time.Time)`

SetEndTs sets EndTs field to given value.

### HasEndTs

`func (o *InlineResponse200352ByInterval) HasEndTs() bool`

HasEndTs returns a boolean if a field has been set.

### GetSuccesses

`func (o *InlineResponse200352ByInterval) GetSuccesses() InlineResponse200352Successes`

GetSuccesses returns the Successes field if non-nil, zero value otherwise.

### GetSuccessesOk

`func (o *InlineResponse200352ByInterval) GetSuccessesOk() (*InlineResponse200352Successes, bool)`

GetSuccessesOk returns a tuple with the Successes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccesses

`func (o *InlineResponse200352ByInterval) SetSuccesses(v InlineResponse200352Successes)`

SetSuccesses sets Successes field to given value.

### HasSuccesses

`func (o *InlineResponse200352ByInterval) HasSuccesses() bool`

HasSuccesses returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200352ByInterval) GetFailures() InlineResponse200352Failures`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200352ByInterval) GetFailuresOk() (*InlineResponse200352Failures, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200352ByInterval) SetFailures(v InlineResponse200352Failures)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200352ByInterval) HasFailures() bool`

HasFailures returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


