# InlineResponse200370Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Network** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork.md) |  | [optional] 
**Server** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByServerServer**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByServerServer.md) |  | [optional] 
**FailureContribution** | Pointer to [**InlineResponse200370FailureContribution**](InlineResponse200370FailureContribution.md) |  | [optional] 
**Successes** | Pointer to [**InlineResponse200363Successes**](InlineResponse200363Successes.md) |  | [optional] 
**Failures** | Pointer to [**InlineResponse200363Failures**](InlineResponse200363Failures.md) |  | [optional] 
**ClientFailureContribution** | Pointer to [**InlineResponse200363ClientFailureContribution**](InlineResponse200363ClientFailureContribution.md) |  | [optional] 
**Clients** | Pointer to [**InlineResponse200338Clients**](InlineResponse200338Clients.md) |  | [optional] 
**ByContributor** | Pointer to [**[]InlineResponse200363ByContributor**](InlineResponse200363ByContributor.md) | Categories of failure that degraded the given experience objective. | [optional] 

## Methods

### NewInlineResponse200370Items

`func NewInlineResponse200370Items() *InlineResponse200370Items`

NewInlineResponse200370Items instantiates a new InlineResponse200370Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200370ItemsWithDefaults

`func NewInlineResponse200370ItemsWithDefaults() *InlineResponse200370Items`

NewInlineResponse200370ItemsWithDefaults instantiates a new InlineResponse200370Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetwork

`func (o *InlineResponse200370Items) GetNetwork() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200370Items) GetNetworkOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200370Items) SetNetwork(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork)`

SetNetwork sets Network field to given value.

### HasNetwork

`func (o *InlineResponse200370Items) HasNetwork() bool`

HasNetwork returns a boolean if a field has been set.

### GetServer

`func (o *InlineResponse200370Items) GetServer() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByServerServer`

GetServer returns the Server field if non-nil, zero value otherwise.

### GetServerOk

`func (o *InlineResponse200370Items) GetServerOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByServerServer, bool)`

GetServerOk returns a tuple with the Server field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServer

`func (o *InlineResponse200370Items) SetServer(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByServerServer)`

SetServer sets Server field to given value.

### HasServer

`func (o *InlineResponse200370Items) HasServer() bool`

HasServer returns a boolean if a field has been set.

### GetFailureContribution

`func (o *InlineResponse200370Items) GetFailureContribution() InlineResponse200370FailureContribution`

GetFailureContribution returns the FailureContribution field if non-nil, zero value otherwise.

### GetFailureContributionOk

`func (o *InlineResponse200370Items) GetFailureContributionOk() (*InlineResponse200370FailureContribution, bool)`

GetFailureContributionOk returns a tuple with the FailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailureContribution

`func (o *InlineResponse200370Items) SetFailureContribution(v InlineResponse200370FailureContribution)`

SetFailureContribution sets FailureContribution field to given value.

### HasFailureContribution

`func (o *InlineResponse200370Items) HasFailureContribution() bool`

HasFailureContribution returns a boolean if a field has been set.

### GetSuccesses

`func (o *InlineResponse200370Items) GetSuccesses() InlineResponse200363Successes`

GetSuccesses returns the Successes field if non-nil, zero value otherwise.

### GetSuccessesOk

`func (o *InlineResponse200370Items) GetSuccessesOk() (*InlineResponse200363Successes, bool)`

GetSuccessesOk returns a tuple with the Successes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccesses

`func (o *InlineResponse200370Items) SetSuccesses(v InlineResponse200363Successes)`

SetSuccesses sets Successes field to given value.

### HasSuccesses

`func (o *InlineResponse200370Items) HasSuccesses() bool`

HasSuccesses returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200370Items) GetFailures() InlineResponse200363Failures`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200370Items) GetFailuresOk() (*InlineResponse200363Failures, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200370Items) SetFailures(v InlineResponse200363Failures)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200370Items) HasFailures() bool`

HasFailures returns a boolean if a field has been set.

### GetClientFailureContribution

`func (o *InlineResponse200370Items) GetClientFailureContribution() InlineResponse200363ClientFailureContribution`

GetClientFailureContribution returns the ClientFailureContribution field if non-nil, zero value otherwise.

### GetClientFailureContributionOk

`func (o *InlineResponse200370Items) GetClientFailureContributionOk() (*InlineResponse200363ClientFailureContribution, bool)`

GetClientFailureContributionOk returns a tuple with the ClientFailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientFailureContribution

`func (o *InlineResponse200370Items) SetClientFailureContribution(v InlineResponse200363ClientFailureContribution)`

SetClientFailureContribution sets ClientFailureContribution field to given value.

### HasClientFailureContribution

`func (o *InlineResponse200370Items) HasClientFailureContribution() bool`

HasClientFailureContribution returns a boolean if a field has been set.

### GetClients

`func (o *InlineResponse200370Items) GetClients() InlineResponse200338Clients`

GetClients returns the Clients field if non-nil, zero value otherwise.

### GetClientsOk

`func (o *InlineResponse200370Items) GetClientsOk() (*InlineResponse200338Clients, bool)`

GetClientsOk returns a tuple with the Clients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClients

`func (o *InlineResponse200370Items) SetClients(v InlineResponse200338Clients)`

SetClients sets Clients field to given value.

### HasClients

`func (o *InlineResponse200370Items) HasClients() bool`

HasClients returns a boolean if a field has been set.

### GetByContributor

`func (o *InlineResponse200370Items) GetByContributor() []InlineResponse200363ByContributor`

GetByContributor returns the ByContributor field if non-nil, zero value otherwise.

### GetByContributorOk

`func (o *InlineResponse200370Items) GetByContributorOk() (*[]InlineResponse200363ByContributor, bool)`

GetByContributorOk returns a tuple with the ByContributor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByContributor

`func (o *InlineResponse200370Items) SetByContributor(v []InlineResponse200363ByContributor)`

SetByContributor sets ByContributor field to given value.

### HasByContributor

`func (o *InlineResponse200370Items) HasByContributor() bool`

HasByContributor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


