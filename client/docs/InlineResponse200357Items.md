# InlineResponse200357Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Network** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork.md) |  | [optional] 
**ClientOs** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByClientOsClientOs**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByClientOsClientOs.md) |  | [optional] 
**Driver** | Pointer to [**InlineResponse200341Driver**](InlineResponse200341Driver.md) |  | [optional] 
**FailureContribution** | Pointer to [**InlineResponse200357FailureContribution**](InlineResponse200357FailureContribution.md) |  | [optional] 
**Successes** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkSuccesses**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkSuccesses.md) |  | [optional] 
**Failures** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures.md) |  | [optional] 
**ClientFailureContribution** | Pointer to [**InlineResponse200355ClientFailureContribution**](InlineResponse200355ClientFailureContribution.md) |  | [optional] 
**Clients** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkClients**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkClients.md) |  | [optional] 
**ByContributor** | Pointer to [**[]InlineResponse200355ByContributor**](InlineResponse200355ByContributor.md) | Categories of failure that degraded the given experience objective. | [optional] 

## Methods

### NewInlineResponse200357Items

`func NewInlineResponse200357Items() *InlineResponse200357Items`

NewInlineResponse200357Items instantiates a new InlineResponse200357Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200357ItemsWithDefaults

`func NewInlineResponse200357ItemsWithDefaults() *InlineResponse200357Items`

NewInlineResponse200357ItemsWithDefaults instantiates a new InlineResponse200357Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetwork

`func (o *InlineResponse200357Items) GetNetwork() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200357Items) GetNetworkOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200357Items) SetNetwork(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork)`

SetNetwork sets Network field to given value.

### HasNetwork

`func (o *InlineResponse200357Items) HasNetwork() bool`

HasNetwork returns a boolean if a field has been set.

### GetClientOs

`func (o *InlineResponse200357Items) GetClientOs() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByClientOsClientOs`

GetClientOs returns the ClientOs field if non-nil, zero value otherwise.

### GetClientOsOk

`func (o *InlineResponse200357Items) GetClientOsOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByClientOsClientOs, bool)`

GetClientOsOk returns a tuple with the ClientOs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientOs

`func (o *InlineResponse200357Items) SetClientOs(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByClientOsClientOs)`

SetClientOs sets ClientOs field to given value.

### HasClientOs

`func (o *InlineResponse200357Items) HasClientOs() bool`

HasClientOs returns a boolean if a field has been set.

### GetDriver

`func (o *InlineResponse200357Items) GetDriver() InlineResponse200341Driver`

GetDriver returns the Driver field if non-nil, zero value otherwise.

### GetDriverOk

`func (o *InlineResponse200357Items) GetDriverOk() (*InlineResponse200341Driver, bool)`

GetDriverOk returns a tuple with the Driver field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDriver

`func (o *InlineResponse200357Items) SetDriver(v InlineResponse200341Driver)`

SetDriver sets Driver field to given value.

### HasDriver

`func (o *InlineResponse200357Items) HasDriver() bool`

HasDriver returns a boolean if a field has been set.

### GetFailureContribution

`func (o *InlineResponse200357Items) GetFailureContribution() InlineResponse200357FailureContribution`

GetFailureContribution returns the FailureContribution field if non-nil, zero value otherwise.

### GetFailureContributionOk

`func (o *InlineResponse200357Items) GetFailureContributionOk() (*InlineResponse200357FailureContribution, bool)`

GetFailureContributionOk returns a tuple with the FailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailureContribution

`func (o *InlineResponse200357Items) SetFailureContribution(v InlineResponse200357FailureContribution)`

SetFailureContribution sets FailureContribution field to given value.

### HasFailureContribution

`func (o *InlineResponse200357Items) HasFailureContribution() bool`

HasFailureContribution returns a boolean if a field has been set.

### GetSuccesses

`func (o *InlineResponse200357Items) GetSuccesses() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkSuccesses`

GetSuccesses returns the Successes field if non-nil, zero value otherwise.

### GetSuccessesOk

`func (o *InlineResponse200357Items) GetSuccessesOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkSuccesses, bool)`

GetSuccessesOk returns a tuple with the Successes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccesses

`func (o *InlineResponse200357Items) SetSuccesses(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkSuccesses)`

SetSuccesses sets Successes field to given value.

### HasSuccesses

`func (o *InlineResponse200357Items) HasSuccesses() bool`

HasSuccesses returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200357Items) GetFailures() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200357Items) GetFailuresOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200357Items) SetFailures(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200357Items) HasFailures() bool`

HasFailures returns a boolean if a field has been set.

### GetClientFailureContribution

`func (o *InlineResponse200357Items) GetClientFailureContribution() InlineResponse200355ClientFailureContribution`

GetClientFailureContribution returns the ClientFailureContribution field if non-nil, zero value otherwise.

### GetClientFailureContributionOk

`func (o *InlineResponse200357Items) GetClientFailureContributionOk() (*InlineResponse200355ClientFailureContribution, bool)`

GetClientFailureContributionOk returns a tuple with the ClientFailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientFailureContribution

`func (o *InlineResponse200357Items) SetClientFailureContribution(v InlineResponse200355ClientFailureContribution)`

SetClientFailureContribution sets ClientFailureContribution field to given value.

### HasClientFailureContribution

`func (o *InlineResponse200357Items) HasClientFailureContribution() bool`

HasClientFailureContribution returns a boolean if a field has been set.

### GetClients

`func (o *InlineResponse200357Items) GetClients() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkClients`

GetClients returns the Clients field if non-nil, zero value otherwise.

### GetClientsOk

`func (o *InlineResponse200357Items) GetClientsOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkClients, bool)`

GetClientsOk returns a tuple with the Clients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClients

`func (o *InlineResponse200357Items) SetClients(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkClients)`

SetClients sets Clients field to given value.

### HasClients

`func (o *InlineResponse200357Items) HasClients() bool`

HasClients returns a boolean if a field has been set.

### GetByContributor

`func (o *InlineResponse200357Items) GetByContributor() []InlineResponse200355ByContributor`

GetByContributor returns the ByContributor field if non-nil, zero value otherwise.

### GetByContributorOk

`func (o *InlineResponse200357Items) GetByContributorOk() (*[]InlineResponse200355ByContributor, bool)`

GetByContributorOk returns a tuple with the ByContributor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByContributor

`func (o *InlineResponse200357Items) SetByContributor(v []InlineResponse200355ByContributor)`

SetByContributor sets ByContributor field to given value.

### HasByContributor

`func (o *InlineResponse200357Items) HasByContributor() bool`

HasByContributor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


