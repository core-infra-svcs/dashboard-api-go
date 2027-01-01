# InlineResponse200343Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Network** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork.md) |  | [optional] 
**Device** | Pointer to [**InlineResponse200343Device**](InlineResponse200343Device.md) |  | [optional] 
**Connections** | Pointer to [**InlineResponse200343Connections**](InlineResponse200343Connections.md) |  | [optional] 
**Successes** | Pointer to [**InlineResponse200338Successes**](InlineResponse200338Successes.md) |  | [optional] 
**Failures** | Pointer to [**InlineResponse200338Failures**](InlineResponse200338Failures.md) |  | [optional] 
**ClientFailureContribution** | Pointer to [**InlineResponse200338ClientFailureContribution**](InlineResponse200338ClientFailureContribution.md) |  | [optional] 
**Clients** | Pointer to [**InlineResponse200338Clients**](InlineResponse200338Clients.md) |  | [optional] 
**ByContributor** | Pointer to [**[]InlineResponse200338ByContributor**](InlineResponse200338ByContributor.md) | Categories of failure that degraded the given experience objective. | [optional] 

## Methods

### NewInlineResponse200343Items

`func NewInlineResponse200343Items() *InlineResponse200343Items`

NewInlineResponse200343Items instantiates a new InlineResponse200343Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200343ItemsWithDefaults

`func NewInlineResponse200343ItemsWithDefaults() *InlineResponse200343Items`

NewInlineResponse200343ItemsWithDefaults instantiates a new InlineResponse200343Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetwork

`func (o *InlineResponse200343Items) GetNetwork() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200343Items) GetNetworkOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200343Items) SetNetwork(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork)`

SetNetwork sets Network field to given value.

### HasNetwork

`func (o *InlineResponse200343Items) HasNetwork() bool`

HasNetwork returns a boolean if a field has been set.

### GetDevice

`func (o *InlineResponse200343Items) GetDevice() InlineResponse200343Device`

GetDevice returns the Device field if non-nil, zero value otherwise.

### GetDeviceOk

`func (o *InlineResponse200343Items) GetDeviceOk() (*InlineResponse200343Device, bool)`

GetDeviceOk returns a tuple with the Device field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevice

`func (o *InlineResponse200343Items) SetDevice(v InlineResponse200343Device)`

SetDevice sets Device field to given value.

### HasDevice

`func (o *InlineResponse200343Items) HasDevice() bool`

HasDevice returns a boolean if a field has been set.

### GetConnections

`func (o *InlineResponse200343Items) GetConnections() InlineResponse200343Connections`

GetConnections returns the Connections field if non-nil, zero value otherwise.

### GetConnectionsOk

`func (o *InlineResponse200343Items) GetConnectionsOk() (*InlineResponse200343Connections, bool)`

GetConnectionsOk returns a tuple with the Connections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnections

`func (o *InlineResponse200343Items) SetConnections(v InlineResponse200343Connections)`

SetConnections sets Connections field to given value.

### HasConnections

`func (o *InlineResponse200343Items) HasConnections() bool`

HasConnections returns a boolean if a field has been set.

### GetSuccesses

`func (o *InlineResponse200343Items) GetSuccesses() InlineResponse200338Successes`

GetSuccesses returns the Successes field if non-nil, zero value otherwise.

### GetSuccessesOk

`func (o *InlineResponse200343Items) GetSuccessesOk() (*InlineResponse200338Successes, bool)`

GetSuccessesOk returns a tuple with the Successes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccesses

`func (o *InlineResponse200343Items) SetSuccesses(v InlineResponse200338Successes)`

SetSuccesses sets Successes field to given value.

### HasSuccesses

`func (o *InlineResponse200343Items) HasSuccesses() bool`

HasSuccesses returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200343Items) GetFailures() InlineResponse200338Failures`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200343Items) GetFailuresOk() (*InlineResponse200338Failures, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200343Items) SetFailures(v InlineResponse200338Failures)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200343Items) HasFailures() bool`

HasFailures returns a boolean if a field has been set.

### GetClientFailureContribution

`func (o *InlineResponse200343Items) GetClientFailureContribution() InlineResponse200338ClientFailureContribution`

GetClientFailureContribution returns the ClientFailureContribution field if non-nil, zero value otherwise.

### GetClientFailureContributionOk

`func (o *InlineResponse200343Items) GetClientFailureContributionOk() (*InlineResponse200338ClientFailureContribution, bool)`

GetClientFailureContributionOk returns a tuple with the ClientFailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientFailureContribution

`func (o *InlineResponse200343Items) SetClientFailureContribution(v InlineResponse200338ClientFailureContribution)`

SetClientFailureContribution sets ClientFailureContribution field to given value.

### HasClientFailureContribution

`func (o *InlineResponse200343Items) HasClientFailureContribution() bool`

HasClientFailureContribution returns a boolean if a field has been set.

### GetClients

`func (o *InlineResponse200343Items) GetClients() InlineResponse200338Clients`

GetClients returns the Clients field if non-nil, zero value otherwise.

### GetClientsOk

`func (o *InlineResponse200343Items) GetClientsOk() (*InlineResponse200338Clients, bool)`

GetClientsOk returns a tuple with the Clients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClients

`func (o *InlineResponse200343Items) SetClients(v InlineResponse200338Clients)`

SetClients sets Clients field to given value.

### HasClients

`func (o *InlineResponse200343Items) HasClients() bool`

HasClients returns a boolean if a field has been set.

### GetByContributor

`func (o *InlineResponse200343Items) GetByContributor() []InlineResponse200338ByContributor`

GetByContributor returns the ByContributor field if non-nil, zero value otherwise.

### GetByContributorOk

`func (o *InlineResponse200343Items) GetByContributorOk() (*[]InlineResponse200338ByContributor, bool)`

GetByContributorOk returns a tuple with the ByContributor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByContributor

`func (o *InlineResponse200343Items) SetByContributor(v []InlineResponse200338ByContributor)`

SetByContributor sets ByContributor field to given value.

### HasByContributor

`func (o *InlineResponse200343Items) HasByContributor() bool`

HasByContributor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


