# InlineResponse200359Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Network** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork.md) |  | [optional] 
**Device** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByDeviceDevice**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByDeviceDevice.md) |  | [optional] 
**FailureContribution** | Pointer to [**InlineResponse200359FailureContribution**](InlineResponse200359FailureContribution.md) |  | [optional] 
**Successes** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkSuccesses**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkSuccesses.md) |  | [optional] 
**Failures** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures.md) |  | [optional] 
**ClientFailureContribution** | Pointer to [**InlineResponse200355ClientFailureContribution**](InlineResponse200355ClientFailureContribution.md) |  | [optional] 
**Clients** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkClients**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkClients.md) |  | [optional] 
**ByContributor** | Pointer to [**[]InlineResponse200355ByContributor**](InlineResponse200355ByContributor.md) | Categories of failure that degraded the given experience objective. | [optional] 

## Methods

### NewInlineResponse200359Items

`func NewInlineResponse200359Items() *InlineResponse200359Items`

NewInlineResponse200359Items instantiates a new InlineResponse200359Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200359ItemsWithDefaults

`func NewInlineResponse200359ItemsWithDefaults() *InlineResponse200359Items`

NewInlineResponse200359ItemsWithDefaults instantiates a new InlineResponse200359Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetwork

`func (o *InlineResponse200359Items) GetNetwork() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200359Items) GetNetworkOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200359Items) SetNetwork(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork)`

SetNetwork sets Network field to given value.

### HasNetwork

`func (o *InlineResponse200359Items) HasNetwork() bool`

HasNetwork returns a boolean if a field has been set.

### GetDevice

`func (o *InlineResponse200359Items) GetDevice() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByDeviceDevice`

GetDevice returns the Device field if non-nil, zero value otherwise.

### GetDeviceOk

`func (o *InlineResponse200359Items) GetDeviceOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByDeviceDevice, bool)`

GetDeviceOk returns a tuple with the Device field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevice

`func (o *InlineResponse200359Items) SetDevice(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkByDeviceDevice)`

SetDevice sets Device field to given value.

### HasDevice

`func (o *InlineResponse200359Items) HasDevice() bool`

HasDevice returns a boolean if a field has been set.

### GetFailureContribution

`func (o *InlineResponse200359Items) GetFailureContribution() InlineResponse200359FailureContribution`

GetFailureContribution returns the FailureContribution field if non-nil, zero value otherwise.

### GetFailureContributionOk

`func (o *InlineResponse200359Items) GetFailureContributionOk() (*InlineResponse200359FailureContribution, bool)`

GetFailureContributionOk returns a tuple with the FailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailureContribution

`func (o *InlineResponse200359Items) SetFailureContribution(v InlineResponse200359FailureContribution)`

SetFailureContribution sets FailureContribution field to given value.

### HasFailureContribution

`func (o *InlineResponse200359Items) HasFailureContribution() bool`

HasFailureContribution returns a boolean if a field has been set.

### GetSuccesses

`func (o *InlineResponse200359Items) GetSuccesses() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkSuccesses`

GetSuccesses returns the Successes field if non-nil, zero value otherwise.

### GetSuccessesOk

`func (o *InlineResponse200359Items) GetSuccessesOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkSuccesses, bool)`

GetSuccessesOk returns a tuple with the Successes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccesses

`func (o *InlineResponse200359Items) SetSuccesses(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkSuccesses)`

SetSuccesses sets Successes field to given value.

### HasSuccesses

`func (o *InlineResponse200359Items) HasSuccesses() bool`

HasSuccesses returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200359Items) GetFailures() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200359Items) GetFailuresOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200359Items) SetFailures(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200359Items) HasFailures() bool`

HasFailures returns a boolean if a field has been set.

### GetClientFailureContribution

`func (o *InlineResponse200359Items) GetClientFailureContribution() InlineResponse200355ClientFailureContribution`

GetClientFailureContribution returns the ClientFailureContribution field if non-nil, zero value otherwise.

### GetClientFailureContributionOk

`func (o *InlineResponse200359Items) GetClientFailureContributionOk() (*InlineResponse200355ClientFailureContribution, bool)`

GetClientFailureContributionOk returns a tuple with the ClientFailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientFailureContribution

`func (o *InlineResponse200359Items) SetClientFailureContribution(v InlineResponse200355ClientFailureContribution)`

SetClientFailureContribution sets ClientFailureContribution field to given value.

### HasClientFailureContribution

`func (o *InlineResponse200359Items) HasClientFailureContribution() bool`

HasClientFailureContribution returns a boolean if a field has been set.

### GetClients

`func (o *InlineResponse200359Items) GetClients() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkClients`

GetClients returns the Clients field if non-nil, zero value otherwise.

### GetClientsOk

`func (o *InlineResponse200359Items) GetClientsOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkClients, bool)`

GetClientsOk returns a tuple with the Clients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClients

`func (o *InlineResponse200359Items) SetClients(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkClients)`

SetClients sets Clients field to given value.

### HasClients

`func (o *InlineResponse200359Items) HasClients() bool`

HasClients returns a boolean if a field has been set.

### GetByContributor

`func (o *InlineResponse200359Items) GetByContributor() []InlineResponse200355ByContributor`

GetByContributor returns the ByContributor field if non-nil, zero value otherwise.

### GetByContributorOk

`func (o *InlineResponse200359Items) GetByContributorOk() (*[]InlineResponse200355ByContributor, bool)`

GetByContributorOk returns a tuple with the ByContributor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByContributor

`func (o *InlineResponse200359Items) SetByContributor(v []InlineResponse200355ByContributor)`

SetByContributor sets ByContributor field to given value.

### HasByContributor

`func (o *InlineResponse200359Items) HasByContributor() bool`

HasByContributor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


