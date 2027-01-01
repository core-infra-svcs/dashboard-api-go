# InlineResponse200356ByContributor

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | Name of failure contributor. | [optional] 
**Successes** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkSuccesses1**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkSuccesses1.md) |  | [optional] 
**Failures** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures1**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures1.md) |  | [optional] 
**FailureContribution** | Pointer to [**InlineResponse200356FailureContribution1**](InlineResponse200356FailureContribution1.md) |  | [optional] 
**BySubContributor** | Pointer to [**[]InlineResponse200356BySubContributor**](InlineResponse200356BySubContributor.md) | Failures for given category further split by subcontributor. | [optional] 

## Methods

### NewInlineResponse200356ByContributor

`func NewInlineResponse200356ByContributor() *InlineResponse200356ByContributor`

NewInlineResponse200356ByContributor instantiates a new InlineResponse200356ByContributor object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200356ByContributorWithDefaults

`func NewInlineResponse200356ByContributorWithDefaults() *InlineResponse200356ByContributor`

NewInlineResponse200356ByContributorWithDefaults instantiates a new InlineResponse200356ByContributor object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *InlineResponse200356ByContributor) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineResponse200356ByContributor) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineResponse200356ByContributor) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *InlineResponse200356ByContributor) HasName() bool`

HasName returns a boolean if a field has been set.

### GetSuccesses

`func (o *InlineResponse200356ByContributor) GetSuccesses() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkSuccesses1`

GetSuccesses returns the Successes field if non-nil, zero value otherwise.

### GetSuccessesOk

`func (o *InlineResponse200356ByContributor) GetSuccessesOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkSuccesses1, bool)`

GetSuccessesOk returns a tuple with the Successes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccesses

`func (o *InlineResponse200356ByContributor) SetSuccesses(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkSuccesses1)`

SetSuccesses sets Successes field to given value.

### HasSuccesses

`func (o *InlineResponse200356ByContributor) HasSuccesses() bool`

HasSuccesses returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200356ByContributor) GetFailures() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures1`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200356ByContributor) GetFailuresOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures1, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200356ByContributor) SetFailures(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures1)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200356ByContributor) HasFailures() bool`

HasFailures returns a boolean if a field has been set.

### GetFailureContribution

`func (o *InlineResponse200356ByContributor) GetFailureContribution() InlineResponse200356FailureContribution1`

GetFailureContribution returns the FailureContribution field if non-nil, zero value otherwise.

### GetFailureContributionOk

`func (o *InlineResponse200356ByContributor) GetFailureContributionOk() (*InlineResponse200356FailureContribution1, bool)`

GetFailureContributionOk returns a tuple with the FailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailureContribution

`func (o *InlineResponse200356ByContributor) SetFailureContribution(v InlineResponse200356FailureContribution1)`

SetFailureContribution sets FailureContribution field to given value.

### HasFailureContribution

`func (o *InlineResponse200356ByContributor) HasFailureContribution() bool`

HasFailureContribution returns a boolean if a field has been set.

### GetBySubContributor

`func (o *InlineResponse200356ByContributor) GetBySubContributor() []InlineResponse200356BySubContributor`

GetBySubContributor returns the BySubContributor field if non-nil, zero value otherwise.

### GetBySubContributorOk

`func (o *InlineResponse200356ByContributor) GetBySubContributorOk() (*[]InlineResponse200356BySubContributor, bool)`

GetBySubContributorOk returns a tuple with the BySubContributor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBySubContributor

`func (o *InlineResponse200356ByContributor) SetBySubContributor(v []InlineResponse200356BySubContributor)`

SetBySubContributor sets BySubContributor field to given value.

### HasBySubContributor

`func (o *InlineResponse200356ByContributor) HasBySubContributor() bool`

HasBySubContributor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


