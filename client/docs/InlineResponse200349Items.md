# InlineResponse200349Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Network** | Pointer to [**InlineResponse200346Network**](InlineResponse200346Network.md) |  | [optional] 
**ClientOs** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByClientOsClientOs**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByClientOsClientOs.md) |  | [optional] 
**Driver** | Pointer to [**InlineResponse200341Driver**](InlineResponse200341Driver.md) |  | [optional] 
**Successes** | Pointer to [**InlineResponse200346Successes**](InlineResponse200346Successes.md) |  | [optional] 
**Failures** | Pointer to [**InlineResponse200346Failures**](InlineResponse200346Failures.md) |  | [optional] 
**FailureContribution** | Pointer to [**InlineResponse200346FailureContribution**](InlineResponse200346FailureContribution.md) |  | [optional] 
**ClientFailureContribution** | Pointer to [**InlineResponse200346ClientFailureContribution**](InlineResponse200346ClientFailureContribution.md) |  | [optional] 
**Clients** | Pointer to [**InlineResponse200338Clients**](InlineResponse200338Clients.md) |  | [optional] 
**ByContributor** | Pointer to [**[]InlineResponse200346ByContributor**](InlineResponse200346ByContributor.md) | Categories of failure that degraded the coverage experience. | [optional] 

## Methods

### NewInlineResponse200349Items

`func NewInlineResponse200349Items() *InlineResponse200349Items`

NewInlineResponse200349Items instantiates a new InlineResponse200349Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200349ItemsWithDefaults

`func NewInlineResponse200349ItemsWithDefaults() *InlineResponse200349Items`

NewInlineResponse200349ItemsWithDefaults instantiates a new InlineResponse200349Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetwork

`func (o *InlineResponse200349Items) GetNetwork() InlineResponse200346Network`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200349Items) GetNetworkOk() (*InlineResponse200346Network, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200349Items) SetNetwork(v InlineResponse200346Network)`

SetNetwork sets Network field to given value.

### HasNetwork

`func (o *InlineResponse200349Items) HasNetwork() bool`

HasNetwork returns a boolean if a field has been set.

### GetClientOs

`func (o *InlineResponse200349Items) GetClientOs() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByClientOsClientOs`

GetClientOs returns the ClientOs field if non-nil, zero value otherwise.

### GetClientOsOk

`func (o *InlineResponse200349Items) GetClientOsOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByClientOsClientOs, bool)`

GetClientOsOk returns a tuple with the ClientOs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientOs

`func (o *InlineResponse200349Items) SetClientOs(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByClientOsClientOs)`

SetClientOs sets ClientOs field to given value.

### HasClientOs

`func (o *InlineResponse200349Items) HasClientOs() bool`

HasClientOs returns a boolean if a field has been set.

### GetDriver

`func (o *InlineResponse200349Items) GetDriver() InlineResponse200341Driver`

GetDriver returns the Driver field if non-nil, zero value otherwise.

### GetDriverOk

`func (o *InlineResponse200349Items) GetDriverOk() (*InlineResponse200341Driver, bool)`

GetDriverOk returns a tuple with the Driver field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDriver

`func (o *InlineResponse200349Items) SetDriver(v InlineResponse200341Driver)`

SetDriver sets Driver field to given value.

### HasDriver

`func (o *InlineResponse200349Items) HasDriver() bool`

HasDriver returns a boolean if a field has been set.

### GetSuccesses

`func (o *InlineResponse200349Items) GetSuccesses() InlineResponse200346Successes`

GetSuccesses returns the Successes field if non-nil, zero value otherwise.

### GetSuccessesOk

`func (o *InlineResponse200349Items) GetSuccessesOk() (*InlineResponse200346Successes, bool)`

GetSuccessesOk returns a tuple with the Successes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccesses

`func (o *InlineResponse200349Items) SetSuccesses(v InlineResponse200346Successes)`

SetSuccesses sets Successes field to given value.

### HasSuccesses

`func (o *InlineResponse200349Items) HasSuccesses() bool`

HasSuccesses returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200349Items) GetFailures() InlineResponse200346Failures`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200349Items) GetFailuresOk() (*InlineResponse200346Failures, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200349Items) SetFailures(v InlineResponse200346Failures)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200349Items) HasFailures() bool`

HasFailures returns a boolean if a field has been set.

### GetFailureContribution

`func (o *InlineResponse200349Items) GetFailureContribution() InlineResponse200346FailureContribution`

GetFailureContribution returns the FailureContribution field if non-nil, zero value otherwise.

### GetFailureContributionOk

`func (o *InlineResponse200349Items) GetFailureContributionOk() (*InlineResponse200346FailureContribution, bool)`

GetFailureContributionOk returns a tuple with the FailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailureContribution

`func (o *InlineResponse200349Items) SetFailureContribution(v InlineResponse200346FailureContribution)`

SetFailureContribution sets FailureContribution field to given value.

### HasFailureContribution

`func (o *InlineResponse200349Items) HasFailureContribution() bool`

HasFailureContribution returns a boolean if a field has been set.

### GetClientFailureContribution

`func (o *InlineResponse200349Items) GetClientFailureContribution() InlineResponse200346ClientFailureContribution`

GetClientFailureContribution returns the ClientFailureContribution field if non-nil, zero value otherwise.

### GetClientFailureContributionOk

`func (o *InlineResponse200349Items) GetClientFailureContributionOk() (*InlineResponse200346ClientFailureContribution, bool)`

GetClientFailureContributionOk returns a tuple with the ClientFailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientFailureContribution

`func (o *InlineResponse200349Items) SetClientFailureContribution(v InlineResponse200346ClientFailureContribution)`

SetClientFailureContribution sets ClientFailureContribution field to given value.

### HasClientFailureContribution

`func (o *InlineResponse200349Items) HasClientFailureContribution() bool`

HasClientFailureContribution returns a boolean if a field has been set.

### GetClients

`func (o *InlineResponse200349Items) GetClients() InlineResponse200338Clients`

GetClients returns the Clients field if non-nil, zero value otherwise.

### GetClientsOk

`func (o *InlineResponse200349Items) GetClientsOk() (*InlineResponse200338Clients, bool)`

GetClientsOk returns a tuple with the Clients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClients

`func (o *InlineResponse200349Items) SetClients(v InlineResponse200338Clients)`

SetClients sets Clients field to given value.

### HasClients

`func (o *InlineResponse200349Items) HasClients() bool`

HasClients returns a boolean if a field has been set.

### GetByContributor

`func (o *InlineResponse200349Items) GetByContributor() []InlineResponse200346ByContributor`

GetByContributor returns the ByContributor field if non-nil, zero value otherwise.

### GetByContributorOk

`func (o *InlineResponse200349Items) GetByContributorOk() (*[]InlineResponse200346ByContributor, bool)`

GetByContributorOk returns a tuple with the ByContributor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByContributor

`func (o *InlineResponse200349Items) SetByContributor(v []InlineResponse200346ByContributor)`

SetByContributor sets ByContributor field to given value.

### HasByContributor

`func (o *InlineResponse200349Items) HasByContributor() bool`

HasByContributor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


