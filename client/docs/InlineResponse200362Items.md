# InlineResponse200362Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Network** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork.md) |  | [optional] 
**Ssid** | Pointer to [**InlineResponse200345Ssid**](InlineResponse200345Ssid.md) |  | [optional] 
**FailureContribution** | Pointer to [**InlineResponse200362FailureContribution**](InlineResponse200362FailureContribution.md) |  | [optional] 
**Successes** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkSuccesses**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkSuccesses.md) |  | [optional] 
**Failures** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures.md) |  | [optional] 
**ClientFailureContribution** | Pointer to [**InlineResponse200355ClientFailureContribution**](InlineResponse200355ClientFailureContribution.md) |  | [optional] 
**Clients** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkClients**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkClients.md) |  | [optional] 
**ByContributor** | Pointer to [**[]InlineResponse200355ByContributor**](InlineResponse200355ByContributor.md) | Categories of failure that degraded the given experience objective. | [optional] 

## Methods

### NewInlineResponse200362Items

`func NewInlineResponse200362Items() *InlineResponse200362Items`

NewInlineResponse200362Items instantiates a new InlineResponse200362Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200362ItemsWithDefaults

`func NewInlineResponse200362ItemsWithDefaults() *InlineResponse200362Items`

NewInlineResponse200362ItemsWithDefaults instantiates a new InlineResponse200362Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetwork

`func (o *InlineResponse200362Items) GetNetwork() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200362Items) GetNetworkOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200362Items) SetNetwork(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork)`

SetNetwork sets Network field to given value.

### HasNetwork

`func (o *InlineResponse200362Items) HasNetwork() bool`

HasNetwork returns a boolean if a field has been set.

### GetSsid

`func (o *InlineResponse200362Items) GetSsid() InlineResponse200345Ssid`

GetSsid returns the Ssid field if non-nil, zero value otherwise.

### GetSsidOk

`func (o *InlineResponse200362Items) GetSsidOk() (*InlineResponse200345Ssid, bool)`

GetSsidOk returns a tuple with the Ssid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSsid

`func (o *InlineResponse200362Items) SetSsid(v InlineResponse200345Ssid)`

SetSsid sets Ssid field to given value.

### HasSsid

`func (o *InlineResponse200362Items) HasSsid() bool`

HasSsid returns a boolean if a field has been set.

### GetFailureContribution

`func (o *InlineResponse200362Items) GetFailureContribution() InlineResponse200362FailureContribution`

GetFailureContribution returns the FailureContribution field if non-nil, zero value otherwise.

### GetFailureContributionOk

`func (o *InlineResponse200362Items) GetFailureContributionOk() (*InlineResponse200362FailureContribution, bool)`

GetFailureContributionOk returns a tuple with the FailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailureContribution

`func (o *InlineResponse200362Items) SetFailureContribution(v InlineResponse200362FailureContribution)`

SetFailureContribution sets FailureContribution field to given value.

### HasFailureContribution

`func (o *InlineResponse200362Items) HasFailureContribution() bool`

HasFailureContribution returns a boolean if a field has been set.

### GetSuccesses

`func (o *InlineResponse200362Items) GetSuccesses() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkSuccesses`

GetSuccesses returns the Successes field if non-nil, zero value otherwise.

### GetSuccessesOk

`func (o *InlineResponse200362Items) GetSuccessesOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkSuccesses, bool)`

GetSuccessesOk returns a tuple with the Successes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccesses

`func (o *InlineResponse200362Items) SetSuccesses(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkSuccesses)`

SetSuccesses sets Successes field to given value.

### HasSuccesses

`func (o *InlineResponse200362Items) HasSuccesses() bool`

HasSuccesses returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200362Items) GetFailures() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200362Items) GetFailuresOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200362Items) SetFailures(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200362Items) HasFailures() bool`

HasFailures returns a boolean if a field has been set.

### GetClientFailureContribution

`func (o *InlineResponse200362Items) GetClientFailureContribution() InlineResponse200355ClientFailureContribution`

GetClientFailureContribution returns the ClientFailureContribution field if non-nil, zero value otherwise.

### GetClientFailureContributionOk

`func (o *InlineResponse200362Items) GetClientFailureContributionOk() (*InlineResponse200355ClientFailureContribution, bool)`

GetClientFailureContributionOk returns a tuple with the ClientFailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientFailureContribution

`func (o *InlineResponse200362Items) SetClientFailureContribution(v InlineResponse200355ClientFailureContribution)`

SetClientFailureContribution sets ClientFailureContribution field to given value.

### HasClientFailureContribution

`func (o *InlineResponse200362Items) HasClientFailureContribution() bool`

HasClientFailureContribution returns a boolean if a field has been set.

### GetClients

`func (o *InlineResponse200362Items) GetClients() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkClients`

GetClients returns the Clients field if non-nil, zero value otherwise.

### GetClientsOk

`func (o *InlineResponse200362Items) GetClientsOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkClients, bool)`

GetClientsOk returns a tuple with the Clients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClients

`func (o *InlineResponse200362Items) SetClients(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkClients)`

SetClients sets Clients field to given value.

### HasClients

`func (o *InlineResponse200362Items) HasClients() bool`

HasClients returns a boolean if a field has been set.

### GetByContributor

`func (o *InlineResponse200362Items) GetByContributor() []InlineResponse200355ByContributor`

GetByContributor returns the ByContributor field if non-nil, zero value otherwise.

### GetByContributorOk

`func (o *InlineResponse200362Items) GetByContributorOk() (*[]InlineResponse200355ByContributor, bool)`

GetByContributorOk returns a tuple with the ByContributor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByContributor

`func (o *InlineResponse200362Items) SetByContributor(v []InlineResponse200355ByContributor)`

SetByContributor sets ByContributor field to given value.

### HasByContributor

`func (o *InlineResponse200362Items) HasByContributor() bool`

HasByContributor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


