# InlineResponse200360ByInterval

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**StartTs** | Pointer to **time.Time** | The start time | [optional] 
**EndTs** | Pointer to **time.Time** | The end time | [optional] 
**Successes** | Pointer to [**InlineResponse200360Successes**](InlineResponse200360Successes.md) |  | [optional] 
**Failures** | Pointer to [**InlineResponse200360Failures**](InlineResponse200360Failures.md) |  | [optional] 

## Methods

### NewInlineResponse200360ByInterval

`func NewInlineResponse200360ByInterval() *InlineResponse200360ByInterval`

NewInlineResponse200360ByInterval instantiates a new InlineResponse200360ByInterval object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200360ByIntervalWithDefaults

`func NewInlineResponse200360ByIntervalWithDefaults() *InlineResponse200360ByInterval`

NewInlineResponse200360ByIntervalWithDefaults instantiates a new InlineResponse200360ByInterval object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStartTs

`func (o *InlineResponse200360ByInterval) GetStartTs() time.Time`

GetStartTs returns the StartTs field if non-nil, zero value otherwise.

### GetStartTsOk

`func (o *InlineResponse200360ByInterval) GetStartTsOk() (*time.Time, bool)`

GetStartTsOk returns a tuple with the StartTs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartTs

`func (o *InlineResponse200360ByInterval) SetStartTs(v time.Time)`

SetStartTs sets StartTs field to given value.

### HasStartTs

`func (o *InlineResponse200360ByInterval) HasStartTs() bool`

HasStartTs returns a boolean if a field has been set.

### GetEndTs

`func (o *InlineResponse200360ByInterval) GetEndTs() time.Time`

GetEndTs returns the EndTs field if non-nil, zero value otherwise.

### GetEndTsOk

`func (o *InlineResponse200360ByInterval) GetEndTsOk() (*time.Time, bool)`

GetEndTsOk returns a tuple with the EndTs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndTs

`func (o *InlineResponse200360ByInterval) SetEndTs(v time.Time)`

SetEndTs sets EndTs field to given value.

### HasEndTs

`func (o *InlineResponse200360ByInterval) HasEndTs() bool`

HasEndTs returns a boolean if a field has been set.

### GetSuccesses

`func (o *InlineResponse200360ByInterval) GetSuccesses() InlineResponse200360Successes`

GetSuccesses returns the Successes field if non-nil, zero value otherwise.

### GetSuccessesOk

`func (o *InlineResponse200360ByInterval) GetSuccessesOk() (*InlineResponse200360Successes, bool)`

GetSuccessesOk returns a tuple with the Successes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccesses

`func (o *InlineResponse200360ByInterval) SetSuccesses(v InlineResponse200360Successes)`

SetSuccesses sets Successes field to given value.

### HasSuccesses

`func (o *InlineResponse200360ByInterval) HasSuccesses() bool`

HasSuccesses returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200360ByInterval) GetFailures() InlineResponse200360Failures`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200360ByInterval) GetFailuresOk() (*InlineResponse200360Failures, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200360ByInterval) SetFailures(v InlineResponse200360Failures)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200360ByInterval) HasFailures() bool`

HasFailures returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


