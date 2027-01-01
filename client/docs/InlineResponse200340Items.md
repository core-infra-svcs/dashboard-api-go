# InlineResponse200340Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Network** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork.md) |  | [optional] 
**Client** | Pointer to [**InlineResponse200340Client**](InlineResponse200340Client.md) |  | [optional] 
**Connections** | Pointer to [**InlineResponse200340Connections**](InlineResponse200340Connections.md) |  | [optional] 
**Successes** | Pointer to [**InlineResponse200338Successes**](InlineResponse200338Successes.md) |  | [optional] 
**Failures** | Pointer to [**InlineResponse200338Failures**](InlineResponse200338Failures.md) |  | [optional] 
**ByContributor** | Pointer to [**[]InlineResponse200338ByContributor**](InlineResponse200338ByContributor.md) | Categories of failure that degraded the given experience objective. | [optional] 

## Methods

### NewInlineResponse200340Items

`func NewInlineResponse200340Items() *InlineResponse200340Items`

NewInlineResponse200340Items instantiates a new InlineResponse200340Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200340ItemsWithDefaults

`func NewInlineResponse200340ItemsWithDefaults() *InlineResponse200340Items`

NewInlineResponse200340ItemsWithDefaults instantiates a new InlineResponse200340Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetwork

`func (o *InlineResponse200340Items) GetNetwork() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200340Items) GetNetworkOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200340Items) SetNetwork(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork)`

SetNetwork sets Network field to given value.

### HasNetwork

`func (o *InlineResponse200340Items) HasNetwork() bool`

HasNetwork returns a boolean if a field has been set.

### GetClient

`func (o *InlineResponse200340Items) GetClient() InlineResponse200340Client`

GetClient returns the Client field if non-nil, zero value otherwise.

### GetClientOk

`func (o *InlineResponse200340Items) GetClientOk() (*InlineResponse200340Client, bool)`

GetClientOk returns a tuple with the Client field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClient

`func (o *InlineResponse200340Items) SetClient(v InlineResponse200340Client)`

SetClient sets Client field to given value.

### HasClient

`func (o *InlineResponse200340Items) HasClient() bool`

HasClient returns a boolean if a field has been set.

### GetConnections

`func (o *InlineResponse200340Items) GetConnections() InlineResponse200340Connections`

GetConnections returns the Connections field if non-nil, zero value otherwise.

### GetConnectionsOk

`func (o *InlineResponse200340Items) GetConnectionsOk() (*InlineResponse200340Connections, bool)`

GetConnectionsOk returns a tuple with the Connections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnections

`func (o *InlineResponse200340Items) SetConnections(v InlineResponse200340Connections)`

SetConnections sets Connections field to given value.

### HasConnections

`func (o *InlineResponse200340Items) HasConnections() bool`

HasConnections returns a boolean if a field has been set.

### GetSuccesses

`func (o *InlineResponse200340Items) GetSuccesses() InlineResponse200338Successes`

GetSuccesses returns the Successes field if non-nil, zero value otherwise.

### GetSuccessesOk

`func (o *InlineResponse200340Items) GetSuccessesOk() (*InlineResponse200338Successes, bool)`

GetSuccessesOk returns a tuple with the Successes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccesses

`func (o *InlineResponse200340Items) SetSuccesses(v InlineResponse200338Successes)`

SetSuccesses sets Successes field to given value.

### HasSuccesses

`func (o *InlineResponse200340Items) HasSuccesses() bool`

HasSuccesses returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200340Items) GetFailures() InlineResponse200338Failures`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200340Items) GetFailuresOk() (*InlineResponse200338Failures, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200340Items) SetFailures(v InlineResponse200338Failures)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200340Items) HasFailures() bool`

HasFailures returns a boolean if a field has been set.

### GetByContributor

`func (o *InlineResponse200340Items) GetByContributor() []InlineResponse200338ByContributor`

GetByContributor returns the ByContributor field if non-nil, zero value otherwise.

### GetByContributorOk

`func (o *InlineResponse200340Items) GetByContributorOk() (*[]InlineResponse200338ByContributor, bool)`

GetByContributorOk returns a tuple with the ByContributor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByContributor

`func (o *InlineResponse200340Items) SetByContributor(v []InlineResponse200338ByContributor)`

SetByContributor sets ByContributor field to given value.

### HasByContributor

`func (o *InlineResponse200340Items) HasByContributor() bool`

HasByContributor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


