# InlineResponse200329Counts

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Total** | Pointer to **int32** | Total number of impacted metric | [optional] 
**ByFailureType** | Pointer to [**[]InlineResponse200329CountsByFailureType**](InlineResponse200329CountsByFailureType.md) | List of failure types | [optional] 

## Methods

### NewInlineResponse200329Counts

`func NewInlineResponse200329Counts() *InlineResponse200329Counts`

NewInlineResponse200329Counts instantiates a new InlineResponse200329Counts object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200329CountsWithDefaults

`func NewInlineResponse200329CountsWithDefaults() *InlineResponse200329Counts`

NewInlineResponse200329CountsWithDefaults instantiates a new InlineResponse200329Counts object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTotal

`func (o *InlineResponse200329Counts) GetTotal() int32`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *InlineResponse200329Counts) GetTotalOk() (*int32, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *InlineResponse200329Counts) SetTotal(v int32)`

SetTotal sets Total field to given value.

### HasTotal

`func (o *InlineResponse200329Counts) HasTotal() bool`

HasTotal returns a boolean if a field has been set.

### GetByFailureType

`func (o *InlineResponse200329Counts) GetByFailureType() []InlineResponse200329CountsByFailureType`

GetByFailureType returns the ByFailureType field if non-nil, zero value otherwise.

### GetByFailureTypeOk

`func (o *InlineResponse200329Counts) GetByFailureTypeOk() (*[]InlineResponse200329CountsByFailureType, bool)`

GetByFailureTypeOk returns a tuple with the ByFailureType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByFailureType

`func (o *InlineResponse200329Counts) SetByFailureType(v []InlineResponse200329CountsByFailureType)`

SetByFailureType sets ByFailureType field to given value.

### HasByFailureType

`func (o *InlineResponse200329Counts) HasByFailureType() bool`

HasByFailureType returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


