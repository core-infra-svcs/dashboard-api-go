# InlineResponse200355BySubContributor

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | Failure subcontributor name. | [optional] 
**Failures** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures2**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures2.md) |  | [optional] 
**FailureContribution** | Pointer to [**InlineResponse200355FailureContribution2**](InlineResponse200355FailureContribution2.md) |  | [optional] 
**Clients** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkClients2**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkClients2.md) |  | [optional] 
**ClientFailureContribution** | Pointer to [**InlineResponse200355ClientFailureContribution2**](InlineResponse200355ClientFailureContribution2.md) |  | [optional] 
**ByReason** | Pointer to [**[]InlineResponse200355ByReason**](InlineResponse200355ByReason.md) | Failures by reason code. | [optional] 

## Methods

### NewInlineResponse200355BySubContributor

`func NewInlineResponse200355BySubContributor() *InlineResponse200355BySubContributor`

NewInlineResponse200355BySubContributor instantiates a new InlineResponse200355BySubContributor object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200355BySubContributorWithDefaults

`func NewInlineResponse200355BySubContributorWithDefaults() *InlineResponse200355BySubContributor`

NewInlineResponse200355BySubContributorWithDefaults instantiates a new InlineResponse200355BySubContributor object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *InlineResponse200355BySubContributor) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineResponse200355BySubContributor) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineResponse200355BySubContributor) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *InlineResponse200355BySubContributor) HasName() bool`

HasName returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200355BySubContributor) GetFailures() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures2`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200355BySubContributor) GetFailuresOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures2, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200355BySubContributor) SetFailures(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkFailures2)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200355BySubContributor) HasFailures() bool`

HasFailures returns a boolean if a field has been set.

### GetFailureContribution

`func (o *InlineResponse200355BySubContributor) GetFailureContribution() InlineResponse200355FailureContribution2`

GetFailureContribution returns the FailureContribution field if non-nil, zero value otherwise.

### GetFailureContributionOk

`func (o *InlineResponse200355BySubContributor) GetFailureContributionOk() (*InlineResponse200355FailureContribution2, bool)`

GetFailureContributionOk returns a tuple with the FailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailureContribution

`func (o *InlineResponse200355BySubContributor) SetFailureContribution(v InlineResponse200355FailureContribution2)`

SetFailureContribution sets FailureContribution field to given value.

### HasFailureContribution

`func (o *InlineResponse200355BySubContributor) HasFailureContribution() bool`

HasFailureContribution returns a boolean if a field has been set.

### GetClients

`func (o *InlineResponse200355BySubContributor) GetClients() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkClients2`

GetClients returns the Clients field if non-nil, zero value otherwise.

### GetClientsOk

`func (o *InlineResponse200355BySubContributor) GetClientsOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkClients2, bool)`

GetClientsOk returns a tuple with the Clients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClients

`func (o *InlineResponse200355BySubContributor) SetClients(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkClients2)`

SetClients sets Clients field to given value.

### HasClients

`func (o *InlineResponse200355BySubContributor) HasClients() bool`

HasClients returns a boolean if a field has been set.

### GetClientFailureContribution

`func (o *InlineResponse200355BySubContributor) GetClientFailureContribution() InlineResponse200355ClientFailureContribution2`

GetClientFailureContribution returns the ClientFailureContribution field if non-nil, zero value otherwise.

### GetClientFailureContributionOk

`func (o *InlineResponse200355BySubContributor) GetClientFailureContributionOk() (*InlineResponse200355ClientFailureContribution2, bool)`

GetClientFailureContributionOk returns a tuple with the ClientFailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientFailureContribution

`func (o *InlineResponse200355BySubContributor) SetClientFailureContribution(v InlineResponse200355ClientFailureContribution2)`

SetClientFailureContribution sets ClientFailureContribution field to given value.

### HasClientFailureContribution

`func (o *InlineResponse200355BySubContributor) HasClientFailureContribution() bool`

HasClientFailureContribution returns a boolean if a field has been set.

### GetByReason

`func (o *InlineResponse200355BySubContributor) GetByReason() []InlineResponse200355ByReason`

GetByReason returns the ByReason field if non-nil, zero value otherwise.

### GetByReasonOk

`func (o *InlineResponse200355BySubContributor) GetByReasonOk() (*[]InlineResponse200355ByReason, bool)`

GetByReasonOk returns a tuple with the ByReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByReason

`func (o *InlineResponse200355BySubContributor) SetByReason(v []InlineResponse200355ByReason)`

SetByReason sets ByReason field to given value.

### HasByReason

`func (o *InlineResponse200355BySubContributor) HasByReason() bool`

HasByReason returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


