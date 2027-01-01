# InlineResponse200354ByContributor

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | Failure contributor name. | [optional] 
**Successes** | Pointer to [**InlineResponse200354Successes1**](InlineResponse200354Successes1.md) |  | [optional] 
**Failures** | Pointer to [**InlineResponse200354Failures1**](InlineResponse200354Failures1.md) |  | [optional] 
**FailureContribution** | Pointer to [**InlineResponse200354FailureContribution**](InlineResponse200354FailureContribution.md) |  | [optional] 
**ClientFailureContribution** | Pointer to [**InlineResponse200354ClientFailureContribution**](InlineResponse200354ClientFailureContribution.md) |  | [optional] 
**Clients** | Pointer to [**InlineResponse200354Clients1**](InlineResponse200354Clients1.md) |  | [optional] 
**BySubContributor** | Pointer to [**[]InlineResponse200354BySubContributor**](InlineResponse200354BySubContributor.md) | Failure subcontributors. Maximum 10 entries. Contributor totals include entries not listed. No ordering is guaranteed. | [optional] 

## Methods

### NewInlineResponse200354ByContributor

`func NewInlineResponse200354ByContributor() *InlineResponse200354ByContributor`

NewInlineResponse200354ByContributor instantiates a new InlineResponse200354ByContributor object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200354ByContributorWithDefaults

`func NewInlineResponse200354ByContributorWithDefaults() *InlineResponse200354ByContributor`

NewInlineResponse200354ByContributorWithDefaults instantiates a new InlineResponse200354ByContributor object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *InlineResponse200354ByContributor) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineResponse200354ByContributor) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineResponse200354ByContributor) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *InlineResponse200354ByContributor) HasName() bool`

HasName returns a boolean if a field has been set.

### GetSuccesses

`func (o *InlineResponse200354ByContributor) GetSuccesses() InlineResponse200354Successes1`

GetSuccesses returns the Successes field if non-nil, zero value otherwise.

### GetSuccessesOk

`func (o *InlineResponse200354ByContributor) GetSuccessesOk() (*InlineResponse200354Successes1, bool)`

GetSuccessesOk returns a tuple with the Successes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccesses

`func (o *InlineResponse200354ByContributor) SetSuccesses(v InlineResponse200354Successes1)`

SetSuccesses sets Successes field to given value.

### HasSuccesses

`func (o *InlineResponse200354ByContributor) HasSuccesses() bool`

HasSuccesses returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200354ByContributor) GetFailures() InlineResponse200354Failures1`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200354ByContributor) GetFailuresOk() (*InlineResponse200354Failures1, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200354ByContributor) SetFailures(v InlineResponse200354Failures1)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200354ByContributor) HasFailures() bool`

HasFailures returns a boolean if a field has been set.

### GetFailureContribution

`func (o *InlineResponse200354ByContributor) GetFailureContribution() InlineResponse200354FailureContribution`

GetFailureContribution returns the FailureContribution field if non-nil, zero value otherwise.

### GetFailureContributionOk

`func (o *InlineResponse200354ByContributor) GetFailureContributionOk() (*InlineResponse200354FailureContribution, bool)`

GetFailureContributionOk returns a tuple with the FailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailureContribution

`func (o *InlineResponse200354ByContributor) SetFailureContribution(v InlineResponse200354FailureContribution)`

SetFailureContribution sets FailureContribution field to given value.

### HasFailureContribution

`func (o *InlineResponse200354ByContributor) HasFailureContribution() bool`

HasFailureContribution returns a boolean if a field has been set.

### GetClientFailureContribution

`func (o *InlineResponse200354ByContributor) GetClientFailureContribution() InlineResponse200354ClientFailureContribution`

GetClientFailureContribution returns the ClientFailureContribution field if non-nil, zero value otherwise.

### GetClientFailureContributionOk

`func (o *InlineResponse200354ByContributor) GetClientFailureContributionOk() (*InlineResponse200354ClientFailureContribution, bool)`

GetClientFailureContributionOk returns a tuple with the ClientFailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientFailureContribution

`func (o *InlineResponse200354ByContributor) SetClientFailureContribution(v InlineResponse200354ClientFailureContribution)`

SetClientFailureContribution sets ClientFailureContribution field to given value.

### HasClientFailureContribution

`func (o *InlineResponse200354ByContributor) HasClientFailureContribution() bool`

HasClientFailureContribution returns a boolean if a field has been set.

### GetClients

`func (o *InlineResponse200354ByContributor) GetClients() InlineResponse200354Clients1`

GetClients returns the Clients field if non-nil, zero value otherwise.

### GetClientsOk

`func (o *InlineResponse200354ByContributor) GetClientsOk() (*InlineResponse200354Clients1, bool)`

GetClientsOk returns a tuple with the Clients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClients

`func (o *InlineResponse200354ByContributor) SetClients(v InlineResponse200354Clients1)`

SetClients sets Clients field to given value.

### HasClients

`func (o *InlineResponse200354ByContributor) HasClients() bool`

HasClients returns a boolean if a field has been set.

### GetBySubContributor

`func (o *InlineResponse200354ByContributor) GetBySubContributor() []InlineResponse200354BySubContributor`

GetBySubContributor returns the BySubContributor field if non-nil, zero value otherwise.

### GetBySubContributorOk

`func (o *InlineResponse200354ByContributor) GetBySubContributorOk() (*[]InlineResponse200354BySubContributor, bool)`

GetBySubContributorOk returns a tuple with the BySubContributor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBySubContributor

`func (o *InlineResponse200354ByContributor) SetBySubContributor(v []InlineResponse200354BySubContributor)`

SetBySubContributor sets BySubContributor field to given value.

### HasBySubContributor

`func (o *InlineResponse200354ByContributor) HasBySubContributor() bool`

HasBySubContributor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


