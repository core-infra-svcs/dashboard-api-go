# InlineResponse200365Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Network** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork.md) |  | [optional] 
**Client** | Pointer to [**InlineResponse200356Client**](InlineResponse200356Client.md) |  | [optional] 
**FailureContribution** | Pointer to [**InlineResponse200365FailureContribution**](InlineResponse200365FailureContribution.md) |  | [optional] 
**Successes** | Pointer to [**InlineResponse200363Successes**](InlineResponse200363Successes.md) |  | [optional] 
**Failures** | Pointer to [**InlineResponse200365Failures**](InlineResponse200365Failures.md) |  | [optional] 
**ByContributor** | Pointer to [**[]InlineResponse200365ByContributor**](InlineResponse200365ByContributor.md) | Categories of failure that degraded the given experience objective. | [optional] 

## Methods

### NewInlineResponse200365Items

`func NewInlineResponse200365Items() *InlineResponse200365Items`

NewInlineResponse200365Items instantiates a new InlineResponse200365Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200365ItemsWithDefaults

`func NewInlineResponse200365ItemsWithDefaults() *InlineResponse200365Items`

NewInlineResponse200365ItemsWithDefaults instantiates a new InlineResponse200365Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetwork

`func (o *InlineResponse200365Items) GetNetwork() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200365Items) GetNetworkOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200365Items) SetNetwork(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork)`

SetNetwork sets Network field to given value.

### HasNetwork

`func (o *InlineResponse200365Items) HasNetwork() bool`

HasNetwork returns a boolean if a field has been set.

### GetClient

`func (o *InlineResponse200365Items) GetClient() InlineResponse200356Client`

GetClient returns the Client field if non-nil, zero value otherwise.

### GetClientOk

`func (o *InlineResponse200365Items) GetClientOk() (*InlineResponse200356Client, bool)`

GetClientOk returns a tuple with the Client field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClient

`func (o *InlineResponse200365Items) SetClient(v InlineResponse200356Client)`

SetClient sets Client field to given value.

### HasClient

`func (o *InlineResponse200365Items) HasClient() bool`

HasClient returns a boolean if a field has been set.

### GetFailureContribution

`func (o *InlineResponse200365Items) GetFailureContribution() InlineResponse200365FailureContribution`

GetFailureContribution returns the FailureContribution field if non-nil, zero value otherwise.

### GetFailureContributionOk

`func (o *InlineResponse200365Items) GetFailureContributionOk() (*InlineResponse200365FailureContribution, bool)`

GetFailureContributionOk returns a tuple with the FailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailureContribution

`func (o *InlineResponse200365Items) SetFailureContribution(v InlineResponse200365FailureContribution)`

SetFailureContribution sets FailureContribution field to given value.

### HasFailureContribution

`func (o *InlineResponse200365Items) HasFailureContribution() bool`

HasFailureContribution returns a boolean if a field has been set.

### GetSuccesses

`func (o *InlineResponse200365Items) GetSuccesses() InlineResponse200363Successes`

GetSuccesses returns the Successes field if non-nil, zero value otherwise.

### GetSuccessesOk

`func (o *InlineResponse200365Items) GetSuccessesOk() (*InlineResponse200363Successes, bool)`

GetSuccessesOk returns a tuple with the Successes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccesses

`func (o *InlineResponse200365Items) SetSuccesses(v InlineResponse200363Successes)`

SetSuccesses sets Successes field to given value.

### HasSuccesses

`func (o *InlineResponse200365Items) HasSuccesses() bool`

HasSuccesses returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200365Items) GetFailures() InlineResponse200365Failures`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200365Items) GetFailuresOk() (*InlineResponse200365Failures, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200365Items) SetFailures(v InlineResponse200365Failures)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200365Items) HasFailures() bool`

HasFailures returns a boolean if a field has been set.

### GetByContributor

`func (o *InlineResponse200365Items) GetByContributor() []InlineResponse200365ByContributor`

GetByContributor returns the ByContributor field if non-nil, zero value otherwise.

### GetByContributorOk

`func (o *InlineResponse200365Items) GetByContributorOk() (*[]InlineResponse200365ByContributor, bool)`

GetByContributorOk returns a tuple with the ByContributor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByContributor

`func (o *InlineResponse200365Items) SetByContributor(v []InlineResponse200365ByContributor)`

SetByContributor sets ByContributor field to given value.

### HasByContributor

`func (o *InlineResponse200365Items) HasByContributor() bool`

HasByContributor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


