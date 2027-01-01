# InlineResponse200351Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Network** | Pointer to [**InlineResponse200346Network**](InlineResponse200346Network.md) |  | [optional] 
**Device** | Pointer to [**InlineResponse200351Device**](InlineResponse200351Device.md) |  | [optional] 
**Connections** | Pointer to [**InlineResponse200348Connections**](InlineResponse200348Connections.md) |  | [optional] 
**Successes** | Pointer to [**InlineResponse200346Successes**](InlineResponse200346Successes.md) |  | [optional] 
**Failures** | Pointer to [**InlineResponse200346Failures**](InlineResponse200346Failures.md) |  | [optional] 
**FailureContribution** | Pointer to [**InlineResponse200346FailureContribution**](InlineResponse200346FailureContribution.md) |  | [optional] 
**ClientFailureContribution** | Pointer to [**InlineResponse200346ClientFailureContribution**](InlineResponse200346ClientFailureContribution.md) |  | [optional] 
**Clients** | Pointer to [**InlineResponse200338Clients**](InlineResponse200338Clients.md) |  | [optional] 
**ByContributor** | Pointer to [**[]InlineResponse200346ByContributor**](InlineResponse200346ByContributor.md) | Categories of failure that degraded the coverage experience. | [optional] 

## Methods

### NewInlineResponse200351Items

`func NewInlineResponse200351Items() *InlineResponse200351Items`

NewInlineResponse200351Items instantiates a new InlineResponse200351Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200351ItemsWithDefaults

`func NewInlineResponse200351ItemsWithDefaults() *InlineResponse200351Items`

NewInlineResponse200351ItemsWithDefaults instantiates a new InlineResponse200351Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetwork

`func (o *InlineResponse200351Items) GetNetwork() InlineResponse200346Network`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200351Items) GetNetworkOk() (*InlineResponse200346Network, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200351Items) SetNetwork(v InlineResponse200346Network)`

SetNetwork sets Network field to given value.

### HasNetwork

`func (o *InlineResponse200351Items) HasNetwork() bool`

HasNetwork returns a boolean if a field has been set.

### GetDevice

`func (o *InlineResponse200351Items) GetDevice() InlineResponse200351Device`

GetDevice returns the Device field if non-nil, zero value otherwise.

### GetDeviceOk

`func (o *InlineResponse200351Items) GetDeviceOk() (*InlineResponse200351Device, bool)`

GetDeviceOk returns a tuple with the Device field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevice

`func (o *InlineResponse200351Items) SetDevice(v InlineResponse200351Device)`

SetDevice sets Device field to given value.

### HasDevice

`func (o *InlineResponse200351Items) HasDevice() bool`

HasDevice returns a boolean if a field has been set.

### GetConnections

`func (o *InlineResponse200351Items) GetConnections() InlineResponse200348Connections`

GetConnections returns the Connections field if non-nil, zero value otherwise.

### GetConnectionsOk

`func (o *InlineResponse200351Items) GetConnectionsOk() (*InlineResponse200348Connections, bool)`

GetConnectionsOk returns a tuple with the Connections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnections

`func (o *InlineResponse200351Items) SetConnections(v InlineResponse200348Connections)`

SetConnections sets Connections field to given value.

### HasConnections

`func (o *InlineResponse200351Items) HasConnections() bool`

HasConnections returns a boolean if a field has been set.

### GetSuccesses

`func (o *InlineResponse200351Items) GetSuccesses() InlineResponse200346Successes`

GetSuccesses returns the Successes field if non-nil, zero value otherwise.

### GetSuccessesOk

`func (o *InlineResponse200351Items) GetSuccessesOk() (*InlineResponse200346Successes, bool)`

GetSuccessesOk returns a tuple with the Successes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccesses

`func (o *InlineResponse200351Items) SetSuccesses(v InlineResponse200346Successes)`

SetSuccesses sets Successes field to given value.

### HasSuccesses

`func (o *InlineResponse200351Items) HasSuccesses() bool`

HasSuccesses returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200351Items) GetFailures() InlineResponse200346Failures`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200351Items) GetFailuresOk() (*InlineResponse200346Failures, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200351Items) SetFailures(v InlineResponse200346Failures)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200351Items) HasFailures() bool`

HasFailures returns a boolean if a field has been set.

### GetFailureContribution

`func (o *InlineResponse200351Items) GetFailureContribution() InlineResponse200346FailureContribution`

GetFailureContribution returns the FailureContribution field if non-nil, zero value otherwise.

### GetFailureContributionOk

`func (o *InlineResponse200351Items) GetFailureContributionOk() (*InlineResponse200346FailureContribution, bool)`

GetFailureContributionOk returns a tuple with the FailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailureContribution

`func (o *InlineResponse200351Items) SetFailureContribution(v InlineResponse200346FailureContribution)`

SetFailureContribution sets FailureContribution field to given value.

### HasFailureContribution

`func (o *InlineResponse200351Items) HasFailureContribution() bool`

HasFailureContribution returns a boolean if a field has been set.

### GetClientFailureContribution

`func (o *InlineResponse200351Items) GetClientFailureContribution() InlineResponse200346ClientFailureContribution`

GetClientFailureContribution returns the ClientFailureContribution field if non-nil, zero value otherwise.

### GetClientFailureContributionOk

`func (o *InlineResponse200351Items) GetClientFailureContributionOk() (*InlineResponse200346ClientFailureContribution, bool)`

GetClientFailureContributionOk returns a tuple with the ClientFailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientFailureContribution

`func (o *InlineResponse200351Items) SetClientFailureContribution(v InlineResponse200346ClientFailureContribution)`

SetClientFailureContribution sets ClientFailureContribution field to given value.

### HasClientFailureContribution

`func (o *InlineResponse200351Items) HasClientFailureContribution() bool`

HasClientFailureContribution returns a boolean if a field has been set.

### GetClients

`func (o *InlineResponse200351Items) GetClients() InlineResponse200338Clients`

GetClients returns the Clients field if non-nil, zero value otherwise.

### GetClientsOk

`func (o *InlineResponse200351Items) GetClientsOk() (*InlineResponse200338Clients, bool)`

GetClientsOk returns a tuple with the Clients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClients

`func (o *InlineResponse200351Items) SetClients(v InlineResponse200338Clients)`

SetClients sets Clients field to given value.

### HasClients

`func (o *InlineResponse200351Items) HasClients() bool`

HasClients returns a boolean if a field has been set.

### GetByContributor

`func (o *InlineResponse200351Items) GetByContributor() []InlineResponse200346ByContributor`

GetByContributor returns the ByContributor field if non-nil, zero value otherwise.

### GetByContributorOk

`func (o *InlineResponse200351Items) GetByContributorOk() (*[]InlineResponse200346ByContributor, bool)`

GetByContributorOk returns a tuple with the ByContributor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByContributor

`func (o *InlineResponse200351Items) SetByContributor(v []InlineResponse200346ByContributor)`

SetByContributor sets ByContributor field to given value.

### HasByContributor

`func (o *InlineResponse200351Items) HasByContributor() bool`

HasByContributor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


