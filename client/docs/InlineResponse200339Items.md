# InlineResponse200339Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Network** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork.md) |  | [optional] 
**Band** | Pointer to **string** | Wireless band. | [optional] 
**Connections** | Pointer to [**InlineResponse200339Connections**](InlineResponse200339Connections.md) |  | [optional] 
**Usage** | Pointer to [**InlineResponse200339Usage**](InlineResponse200339Usage.md) |  | [optional] 
**ImpactedClientsUsage** | Pointer to [**InlineResponse200339ImpactedClientsUsage**](InlineResponse200339ImpactedClientsUsage.md) |  | [optional] 
**Successes** | Pointer to [**InlineResponse200338Successes**](InlineResponse200338Successes.md) |  | [optional] 
**Failures** | Pointer to [**InlineResponse200338Failures**](InlineResponse200338Failures.md) |  | [optional] 
**ClientFailureContribution** | Pointer to [**InlineResponse200338ClientFailureContribution**](InlineResponse200338ClientFailureContribution.md) |  | [optional] 
**Clients** | Pointer to [**InlineResponse200338Clients**](InlineResponse200338Clients.md) |  | [optional] 
**ByContributor** | Pointer to [**[]InlineResponse200338ByContributor**](InlineResponse200338ByContributor.md) | Categories of failure that degraded the given experience objective. | [optional] 

## Methods

### NewInlineResponse200339Items

`func NewInlineResponse200339Items() *InlineResponse200339Items`

NewInlineResponse200339Items instantiates a new InlineResponse200339Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200339ItemsWithDefaults

`func NewInlineResponse200339ItemsWithDefaults() *InlineResponse200339Items`

NewInlineResponse200339ItemsWithDefaults instantiates a new InlineResponse200339Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetwork

`func (o *InlineResponse200339Items) GetNetwork() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200339Items) GetNetworkOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200339Items) SetNetwork(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork)`

SetNetwork sets Network field to given value.

### HasNetwork

`func (o *InlineResponse200339Items) HasNetwork() bool`

HasNetwork returns a boolean if a field has been set.

### GetBand

`func (o *InlineResponse200339Items) GetBand() string`

GetBand returns the Band field if non-nil, zero value otherwise.

### GetBandOk

`func (o *InlineResponse200339Items) GetBandOk() (*string, bool)`

GetBandOk returns a tuple with the Band field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBand

`func (o *InlineResponse200339Items) SetBand(v string)`

SetBand sets Band field to given value.

### HasBand

`func (o *InlineResponse200339Items) HasBand() bool`

HasBand returns a boolean if a field has been set.

### GetConnections

`func (o *InlineResponse200339Items) GetConnections() InlineResponse200339Connections`

GetConnections returns the Connections field if non-nil, zero value otherwise.

### GetConnectionsOk

`func (o *InlineResponse200339Items) GetConnectionsOk() (*InlineResponse200339Connections, bool)`

GetConnectionsOk returns a tuple with the Connections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnections

`func (o *InlineResponse200339Items) SetConnections(v InlineResponse200339Connections)`

SetConnections sets Connections field to given value.

### HasConnections

`func (o *InlineResponse200339Items) HasConnections() bool`

HasConnections returns a boolean if a field has been set.

### GetUsage

`func (o *InlineResponse200339Items) GetUsage() InlineResponse200339Usage`

GetUsage returns the Usage field if non-nil, zero value otherwise.

### GetUsageOk

`func (o *InlineResponse200339Items) GetUsageOk() (*InlineResponse200339Usage, bool)`

GetUsageOk returns a tuple with the Usage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsage

`func (o *InlineResponse200339Items) SetUsage(v InlineResponse200339Usage)`

SetUsage sets Usage field to given value.

### HasUsage

`func (o *InlineResponse200339Items) HasUsage() bool`

HasUsage returns a boolean if a field has been set.

### GetImpactedClientsUsage

`func (o *InlineResponse200339Items) GetImpactedClientsUsage() InlineResponse200339ImpactedClientsUsage`

GetImpactedClientsUsage returns the ImpactedClientsUsage field if non-nil, zero value otherwise.

### GetImpactedClientsUsageOk

`func (o *InlineResponse200339Items) GetImpactedClientsUsageOk() (*InlineResponse200339ImpactedClientsUsage, bool)`

GetImpactedClientsUsageOk returns a tuple with the ImpactedClientsUsage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImpactedClientsUsage

`func (o *InlineResponse200339Items) SetImpactedClientsUsage(v InlineResponse200339ImpactedClientsUsage)`

SetImpactedClientsUsage sets ImpactedClientsUsage field to given value.

### HasImpactedClientsUsage

`func (o *InlineResponse200339Items) HasImpactedClientsUsage() bool`

HasImpactedClientsUsage returns a boolean if a field has been set.

### GetSuccesses

`func (o *InlineResponse200339Items) GetSuccesses() InlineResponse200338Successes`

GetSuccesses returns the Successes field if non-nil, zero value otherwise.

### GetSuccessesOk

`func (o *InlineResponse200339Items) GetSuccessesOk() (*InlineResponse200338Successes, bool)`

GetSuccessesOk returns a tuple with the Successes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccesses

`func (o *InlineResponse200339Items) SetSuccesses(v InlineResponse200338Successes)`

SetSuccesses sets Successes field to given value.

### HasSuccesses

`func (o *InlineResponse200339Items) HasSuccesses() bool`

HasSuccesses returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200339Items) GetFailures() InlineResponse200338Failures`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200339Items) GetFailuresOk() (*InlineResponse200338Failures, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200339Items) SetFailures(v InlineResponse200338Failures)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200339Items) HasFailures() bool`

HasFailures returns a boolean if a field has been set.

### GetClientFailureContribution

`func (o *InlineResponse200339Items) GetClientFailureContribution() InlineResponse200338ClientFailureContribution`

GetClientFailureContribution returns the ClientFailureContribution field if non-nil, zero value otherwise.

### GetClientFailureContributionOk

`func (o *InlineResponse200339Items) GetClientFailureContributionOk() (*InlineResponse200338ClientFailureContribution, bool)`

GetClientFailureContributionOk returns a tuple with the ClientFailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientFailureContribution

`func (o *InlineResponse200339Items) SetClientFailureContribution(v InlineResponse200338ClientFailureContribution)`

SetClientFailureContribution sets ClientFailureContribution field to given value.

### HasClientFailureContribution

`func (o *InlineResponse200339Items) HasClientFailureContribution() bool`

HasClientFailureContribution returns a boolean if a field has been set.

### GetClients

`func (o *InlineResponse200339Items) GetClients() InlineResponse200338Clients`

GetClients returns the Clients field if non-nil, zero value otherwise.

### GetClientsOk

`func (o *InlineResponse200339Items) GetClientsOk() (*InlineResponse200338Clients, bool)`

GetClientsOk returns a tuple with the Clients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClients

`func (o *InlineResponse200339Items) SetClients(v InlineResponse200338Clients)`

SetClients sets Clients field to given value.

### HasClients

`func (o *InlineResponse200339Items) HasClients() bool`

HasClients returns a boolean if a field has been set.

### GetByContributor

`func (o *InlineResponse200339Items) GetByContributor() []InlineResponse200338ByContributor`

GetByContributor returns the ByContributor field if non-nil, zero value otherwise.

### GetByContributorOk

`func (o *InlineResponse200339Items) GetByContributorOk() (*[]InlineResponse200338ByContributor, bool)`

GetByContributorOk returns a tuple with the ByContributor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByContributor

`func (o *InlineResponse200339Items) SetByContributor(v []InlineResponse200338ByContributor)`

SetByContributor sets ByContributor field to given value.

### HasByContributor

`func (o *InlineResponse200339Items) HasByContributor() bool`

HasByContributor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


