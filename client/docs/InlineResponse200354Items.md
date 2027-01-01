# InlineResponse200354Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Network** | Pointer to [**InlineResponse200354Network**](InlineResponse200354Network.md) |  | [optional] 
**Successes** | Pointer to [**InlineResponse200354Successes**](InlineResponse200354Successes.md) |  | [optional] 
**Failures** | Pointer to [**InlineResponse200354Failures**](InlineResponse200354Failures.md) |  | [optional] 
**Clients** | Pointer to [**InlineResponse200354Clients**](InlineResponse200354Clients.md) |  | [optional] 
**ByContributor** | Pointer to [**[]InlineResponse200354ByContributor**](InlineResponse200354ByContributor.md) | Connection failures grouped by contributor. Maximum 5 entries. No ordering is guaranteed. | [optional] 

## Methods

### NewInlineResponse200354Items

`func NewInlineResponse200354Items() *InlineResponse200354Items`

NewInlineResponse200354Items instantiates a new InlineResponse200354Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200354ItemsWithDefaults

`func NewInlineResponse200354ItemsWithDefaults() *InlineResponse200354Items`

NewInlineResponse200354ItemsWithDefaults instantiates a new InlineResponse200354Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetwork

`func (o *InlineResponse200354Items) GetNetwork() InlineResponse200354Network`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200354Items) GetNetworkOk() (*InlineResponse200354Network, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200354Items) SetNetwork(v InlineResponse200354Network)`

SetNetwork sets Network field to given value.

### HasNetwork

`func (o *InlineResponse200354Items) HasNetwork() bool`

HasNetwork returns a boolean if a field has been set.

### GetSuccesses

`func (o *InlineResponse200354Items) GetSuccesses() InlineResponse200354Successes`

GetSuccesses returns the Successes field if non-nil, zero value otherwise.

### GetSuccessesOk

`func (o *InlineResponse200354Items) GetSuccessesOk() (*InlineResponse200354Successes, bool)`

GetSuccessesOk returns a tuple with the Successes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccesses

`func (o *InlineResponse200354Items) SetSuccesses(v InlineResponse200354Successes)`

SetSuccesses sets Successes field to given value.

### HasSuccesses

`func (o *InlineResponse200354Items) HasSuccesses() bool`

HasSuccesses returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200354Items) GetFailures() InlineResponse200354Failures`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200354Items) GetFailuresOk() (*InlineResponse200354Failures, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200354Items) SetFailures(v InlineResponse200354Failures)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200354Items) HasFailures() bool`

HasFailures returns a boolean if a field has been set.

### GetClients

`func (o *InlineResponse200354Items) GetClients() InlineResponse200354Clients`

GetClients returns the Clients field if non-nil, zero value otherwise.

### GetClientsOk

`func (o *InlineResponse200354Items) GetClientsOk() (*InlineResponse200354Clients, bool)`

GetClientsOk returns a tuple with the Clients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClients

`func (o *InlineResponse200354Items) SetClients(v InlineResponse200354Clients)`

SetClients sets Clients field to given value.

### HasClients

`func (o *InlineResponse200354Items) HasClients() bool`

HasClients returns a boolean if a field has been set.

### GetByContributor

`func (o *InlineResponse200354Items) GetByContributor() []InlineResponse200354ByContributor`

GetByContributor returns the ByContributor field if non-nil, zero value otherwise.

### GetByContributorOk

`func (o *InlineResponse200354Items) GetByContributorOk() (*[]InlineResponse200354ByContributor, bool)`

GetByContributorOk returns a tuple with the ByContributor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByContributor

`func (o *InlineResponse200354Items) SetByContributor(v []InlineResponse200354ByContributor)`

SetByContributor sets ByContributor field to given value.

### HasByContributor

`func (o *InlineResponse200354Items) HasByContributor() bool`

HasByContributor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


