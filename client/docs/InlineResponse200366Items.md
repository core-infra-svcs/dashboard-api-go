# InlineResponse200366Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Network** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork.md) |  | [optional] 
**ClientOs** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByClientOsClientOs**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByClientOsClientOs.md) |  | [optional] 
**Driver** | Pointer to [**InlineResponse200341Driver**](InlineResponse200341Driver.md) |  | [optional] 
**FailureContribution** | Pointer to [**InlineResponse200366FailureContribution**](InlineResponse200366FailureContribution.md) |  | [optional] 
**Successes** | Pointer to [**InlineResponse200363Successes**](InlineResponse200363Successes.md) |  | [optional] 
**Failures** | Pointer to [**InlineResponse200363Failures**](InlineResponse200363Failures.md) |  | [optional] 
**ClientFailureContribution** | Pointer to [**InlineResponse200363ClientFailureContribution**](InlineResponse200363ClientFailureContribution.md) |  | [optional] 
**Clients** | Pointer to [**InlineResponse200338Clients**](InlineResponse200338Clients.md) |  | [optional] 
**ByContributor** | Pointer to [**[]InlineResponse200363ByContributor**](InlineResponse200363ByContributor.md) | Categories of failure that degraded the given experience objective. | [optional] 

## Methods

### NewInlineResponse200366Items

`func NewInlineResponse200366Items() *InlineResponse200366Items`

NewInlineResponse200366Items instantiates a new InlineResponse200366Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200366ItemsWithDefaults

`func NewInlineResponse200366ItemsWithDefaults() *InlineResponse200366Items`

NewInlineResponse200366ItemsWithDefaults instantiates a new InlineResponse200366Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetwork

`func (o *InlineResponse200366Items) GetNetwork() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200366Items) GetNetworkOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200366Items) SetNetwork(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork)`

SetNetwork sets Network field to given value.

### HasNetwork

`func (o *InlineResponse200366Items) HasNetwork() bool`

HasNetwork returns a boolean if a field has been set.

### GetClientOs

`func (o *InlineResponse200366Items) GetClientOs() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByClientOsClientOs`

GetClientOs returns the ClientOs field if non-nil, zero value otherwise.

### GetClientOsOk

`func (o *InlineResponse200366Items) GetClientOsOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByClientOsClientOs, bool)`

GetClientOsOk returns a tuple with the ClientOs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientOs

`func (o *InlineResponse200366Items) SetClientOs(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByClientOsClientOs)`

SetClientOs sets ClientOs field to given value.

### HasClientOs

`func (o *InlineResponse200366Items) HasClientOs() bool`

HasClientOs returns a boolean if a field has been set.

### GetDriver

`func (o *InlineResponse200366Items) GetDriver() InlineResponse200341Driver`

GetDriver returns the Driver field if non-nil, zero value otherwise.

### GetDriverOk

`func (o *InlineResponse200366Items) GetDriverOk() (*InlineResponse200341Driver, bool)`

GetDriverOk returns a tuple with the Driver field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDriver

`func (o *InlineResponse200366Items) SetDriver(v InlineResponse200341Driver)`

SetDriver sets Driver field to given value.

### HasDriver

`func (o *InlineResponse200366Items) HasDriver() bool`

HasDriver returns a boolean if a field has been set.

### GetFailureContribution

`func (o *InlineResponse200366Items) GetFailureContribution() InlineResponse200366FailureContribution`

GetFailureContribution returns the FailureContribution field if non-nil, zero value otherwise.

### GetFailureContributionOk

`func (o *InlineResponse200366Items) GetFailureContributionOk() (*InlineResponse200366FailureContribution, bool)`

GetFailureContributionOk returns a tuple with the FailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailureContribution

`func (o *InlineResponse200366Items) SetFailureContribution(v InlineResponse200366FailureContribution)`

SetFailureContribution sets FailureContribution field to given value.

### HasFailureContribution

`func (o *InlineResponse200366Items) HasFailureContribution() bool`

HasFailureContribution returns a boolean if a field has been set.

### GetSuccesses

`func (o *InlineResponse200366Items) GetSuccesses() InlineResponse200363Successes`

GetSuccesses returns the Successes field if non-nil, zero value otherwise.

### GetSuccessesOk

`func (o *InlineResponse200366Items) GetSuccessesOk() (*InlineResponse200363Successes, bool)`

GetSuccessesOk returns a tuple with the Successes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccesses

`func (o *InlineResponse200366Items) SetSuccesses(v InlineResponse200363Successes)`

SetSuccesses sets Successes field to given value.

### HasSuccesses

`func (o *InlineResponse200366Items) HasSuccesses() bool`

HasSuccesses returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200366Items) GetFailures() InlineResponse200363Failures`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200366Items) GetFailuresOk() (*InlineResponse200363Failures, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200366Items) SetFailures(v InlineResponse200363Failures)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200366Items) HasFailures() bool`

HasFailures returns a boolean if a field has been set.

### GetClientFailureContribution

`func (o *InlineResponse200366Items) GetClientFailureContribution() InlineResponse200363ClientFailureContribution`

GetClientFailureContribution returns the ClientFailureContribution field if non-nil, zero value otherwise.

### GetClientFailureContributionOk

`func (o *InlineResponse200366Items) GetClientFailureContributionOk() (*InlineResponse200363ClientFailureContribution, bool)`

GetClientFailureContributionOk returns a tuple with the ClientFailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientFailureContribution

`func (o *InlineResponse200366Items) SetClientFailureContribution(v InlineResponse200363ClientFailureContribution)`

SetClientFailureContribution sets ClientFailureContribution field to given value.

### HasClientFailureContribution

`func (o *InlineResponse200366Items) HasClientFailureContribution() bool`

HasClientFailureContribution returns a boolean if a field has been set.

### GetClients

`func (o *InlineResponse200366Items) GetClients() InlineResponse200338Clients`

GetClients returns the Clients field if non-nil, zero value otherwise.

### GetClientsOk

`func (o *InlineResponse200366Items) GetClientsOk() (*InlineResponse200338Clients, bool)`

GetClientsOk returns a tuple with the Clients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClients

`func (o *InlineResponse200366Items) SetClients(v InlineResponse200338Clients)`

SetClients sets Clients field to given value.

### HasClients

`func (o *InlineResponse200366Items) HasClients() bool`

HasClients returns a boolean if a field has been set.

### GetByContributor

`func (o *InlineResponse200366Items) GetByContributor() []InlineResponse200363ByContributor`

GetByContributor returns the ByContributor field if non-nil, zero value otherwise.

### GetByContributorOk

`func (o *InlineResponse200366Items) GetByContributorOk() (*[]InlineResponse200363ByContributor, bool)`

GetByContributorOk returns a tuple with the ByContributor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByContributor

`func (o *InlineResponse200366Items) SetByContributor(v []InlineResponse200363ByContributor)`

SetByContributor sets ByContributor field to given value.

### HasByContributor

`func (o *InlineResponse200366Items) HasByContributor() bool`

HasByContributor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


