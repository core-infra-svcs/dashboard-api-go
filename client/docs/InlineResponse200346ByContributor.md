# InlineResponse200346ByContributor

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | Name of failure contributor. | [optional] 
**Failures** | Pointer to [**InlineResponse200346Failures1**](InlineResponse200346Failures1.md) |  | [optional] 
**FailureContribution** | Pointer to [**InlineResponse200346FailureContribution1**](InlineResponse200346FailureContribution1.md) |  | [optional] 
**Clients** | Pointer to [**InlineResponse200346Clients**](InlineResponse200346Clients.md) |  | [optional] 
**ClientFailureContribution** | Pointer to [**InlineResponse200346ClientFailureContribution1**](InlineResponse200346ClientFailureContribution1.md) |  | [optional] 
**ImpactedBands** | Pointer to [**[]InlineResponse200346ImpactedBands**](InlineResponse200346ImpactedBands.md) | Bands with observed client impact for this contributor. | [optional] 
**BySubContributor** | Pointer to [**[]InlineResponse200346BySubContributor**](InlineResponse200346BySubContributor.md) | Failures for the given contributor further split by subcontributor. | [optional] 

## Methods

### NewInlineResponse200346ByContributor

`func NewInlineResponse200346ByContributor() *InlineResponse200346ByContributor`

NewInlineResponse200346ByContributor instantiates a new InlineResponse200346ByContributor object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200346ByContributorWithDefaults

`func NewInlineResponse200346ByContributorWithDefaults() *InlineResponse200346ByContributor`

NewInlineResponse200346ByContributorWithDefaults instantiates a new InlineResponse200346ByContributor object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *InlineResponse200346ByContributor) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineResponse200346ByContributor) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineResponse200346ByContributor) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *InlineResponse200346ByContributor) HasName() bool`

HasName returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200346ByContributor) GetFailures() InlineResponse200346Failures1`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200346ByContributor) GetFailuresOk() (*InlineResponse200346Failures1, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200346ByContributor) SetFailures(v InlineResponse200346Failures1)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200346ByContributor) HasFailures() bool`

HasFailures returns a boolean if a field has been set.

### GetFailureContribution

`func (o *InlineResponse200346ByContributor) GetFailureContribution() InlineResponse200346FailureContribution1`

GetFailureContribution returns the FailureContribution field if non-nil, zero value otherwise.

### GetFailureContributionOk

`func (o *InlineResponse200346ByContributor) GetFailureContributionOk() (*InlineResponse200346FailureContribution1, bool)`

GetFailureContributionOk returns a tuple with the FailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailureContribution

`func (o *InlineResponse200346ByContributor) SetFailureContribution(v InlineResponse200346FailureContribution1)`

SetFailureContribution sets FailureContribution field to given value.

### HasFailureContribution

`func (o *InlineResponse200346ByContributor) HasFailureContribution() bool`

HasFailureContribution returns a boolean if a field has been set.

### GetClients

`func (o *InlineResponse200346ByContributor) GetClients() InlineResponse200346Clients`

GetClients returns the Clients field if non-nil, zero value otherwise.

### GetClientsOk

`func (o *InlineResponse200346ByContributor) GetClientsOk() (*InlineResponse200346Clients, bool)`

GetClientsOk returns a tuple with the Clients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClients

`func (o *InlineResponse200346ByContributor) SetClients(v InlineResponse200346Clients)`

SetClients sets Clients field to given value.

### HasClients

`func (o *InlineResponse200346ByContributor) HasClients() bool`

HasClients returns a boolean if a field has been set.

### GetClientFailureContribution

`func (o *InlineResponse200346ByContributor) GetClientFailureContribution() InlineResponse200346ClientFailureContribution1`

GetClientFailureContribution returns the ClientFailureContribution field if non-nil, zero value otherwise.

### GetClientFailureContributionOk

`func (o *InlineResponse200346ByContributor) GetClientFailureContributionOk() (*InlineResponse200346ClientFailureContribution1, bool)`

GetClientFailureContributionOk returns a tuple with the ClientFailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientFailureContribution

`func (o *InlineResponse200346ByContributor) SetClientFailureContribution(v InlineResponse200346ClientFailureContribution1)`

SetClientFailureContribution sets ClientFailureContribution field to given value.

### HasClientFailureContribution

`func (o *InlineResponse200346ByContributor) HasClientFailureContribution() bool`

HasClientFailureContribution returns a boolean if a field has been set.

### GetImpactedBands

`func (o *InlineResponse200346ByContributor) GetImpactedBands() []InlineResponse200346ImpactedBands`

GetImpactedBands returns the ImpactedBands field if non-nil, zero value otherwise.

### GetImpactedBandsOk

`func (o *InlineResponse200346ByContributor) GetImpactedBandsOk() (*[]InlineResponse200346ImpactedBands, bool)`

GetImpactedBandsOk returns a tuple with the ImpactedBands field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImpactedBands

`func (o *InlineResponse200346ByContributor) SetImpactedBands(v []InlineResponse200346ImpactedBands)`

SetImpactedBands sets ImpactedBands field to given value.

### HasImpactedBands

`func (o *InlineResponse200346ByContributor) HasImpactedBands() bool`

HasImpactedBands returns a boolean if a field has been set.

### GetBySubContributor

`func (o *InlineResponse200346ByContributor) GetBySubContributor() []InlineResponse200346BySubContributor`

GetBySubContributor returns the BySubContributor field if non-nil, zero value otherwise.

### GetBySubContributorOk

`func (o *InlineResponse200346ByContributor) GetBySubContributorOk() (*[]InlineResponse200346BySubContributor, bool)`

GetBySubContributorOk returns a tuple with the BySubContributor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBySubContributor

`func (o *InlineResponse200346ByContributor) SetBySubContributor(v []InlineResponse200346BySubContributor)`

SetBySubContributor sets BySubContributor field to given value.

### HasBySubContributor

`func (o *InlineResponse200346ByContributor) HasBySubContributor() bool`

HasBySubContributor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


