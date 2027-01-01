# InlineResponse200279Counts

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Jobs** | Pointer to [**InlineResponse200279CountsJobs**](InlineResponse200279CountsJobs.md) |  | [optional] 
**ByJobOperation** | Pointer to [**[]InlineResponse200279CountsByJobOperation**](InlineResponse200279CountsByJobOperation.md) | Job count breakdown by pipeline job operation. Contains at most one entry per pipeline job operation with matching jobs. New registered operations may add entries over time. | [optional] 

## Methods

### NewInlineResponse200279Counts

`func NewInlineResponse200279Counts() *InlineResponse200279Counts`

NewInlineResponse200279Counts instantiates a new InlineResponse200279Counts object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200279CountsWithDefaults

`func NewInlineResponse200279CountsWithDefaults() *InlineResponse200279Counts`

NewInlineResponse200279CountsWithDefaults instantiates a new InlineResponse200279Counts object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetJobs

`func (o *InlineResponse200279Counts) GetJobs() InlineResponse200279CountsJobs`

GetJobs returns the Jobs field if non-nil, zero value otherwise.

### GetJobsOk

`func (o *InlineResponse200279Counts) GetJobsOk() (*InlineResponse200279CountsJobs, bool)`

GetJobsOk returns a tuple with the Jobs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJobs

`func (o *InlineResponse200279Counts) SetJobs(v InlineResponse200279CountsJobs)`

SetJobs sets Jobs field to given value.

### HasJobs

`func (o *InlineResponse200279Counts) HasJobs() bool`

HasJobs returns a boolean if a field has been set.

### GetByJobOperation

`func (o *InlineResponse200279Counts) GetByJobOperation() []InlineResponse200279CountsByJobOperation`

GetByJobOperation returns the ByJobOperation field if non-nil, zero value otherwise.

### GetByJobOperationOk

`func (o *InlineResponse200279Counts) GetByJobOperationOk() (*[]InlineResponse200279CountsByJobOperation, bool)`

GetByJobOperationOk returns a tuple with the ByJobOperation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByJobOperation

`func (o *InlineResponse200279Counts) SetByJobOperation(v []InlineResponse200279CountsByJobOperation)`

SetByJobOperation sets ByJobOperation field to given value.

### HasByJobOperation

`func (o *InlineResponse200279Counts) HasByJobOperation() bool`

HasByJobOperation returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


