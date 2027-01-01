# InlineResponse200338ByContributor

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | Name of failure contributor. | [optional] 
**Successes** | Pointer to [**InlineResponse200338Successes1**](InlineResponse200338Successes1.md) |  | [optional] 
**Failures** | Pointer to [**InlineResponse200338Failures1**](InlineResponse200338Failures1.md) |  | [optional] 
**FailureContribution** | Pointer to [**InlineResponse200338FailureContribution**](InlineResponse200338FailureContribution.md) |  | [optional] 
**Clients** | Pointer to [**InlineResponse200338Clients1**](InlineResponse200338Clients1.md) |  | [optional] 
**ClientFailureContribution** | Pointer to [**InlineResponse200338ClientFailureContribution1**](InlineResponse200338ClientFailureContribution1.md) |  | [optional] 
**ImpactedBands** | Pointer to [**[]InlineResponse200338ImpactedBands**](InlineResponse200338ImpactedBands.md) | Bands with observed client impact for this contributor. | [optional] 
**MostImpactedChannel** | Pointer to [**InlineResponse200338MostImpactedChannel**](InlineResponse200338MostImpactedChannel.md) |  | [optional] 
**BySubContributor** | Pointer to [**[]InlineResponse200338BySubContributor**](InlineResponse200338BySubContributor.md) | Failures for given category further split by subcontributor. | [optional] 

## Methods

### NewInlineResponse200338ByContributor

`func NewInlineResponse200338ByContributor() *InlineResponse200338ByContributor`

NewInlineResponse200338ByContributor instantiates a new InlineResponse200338ByContributor object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200338ByContributorWithDefaults

`func NewInlineResponse200338ByContributorWithDefaults() *InlineResponse200338ByContributor`

NewInlineResponse200338ByContributorWithDefaults instantiates a new InlineResponse200338ByContributor object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *InlineResponse200338ByContributor) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineResponse200338ByContributor) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineResponse200338ByContributor) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *InlineResponse200338ByContributor) HasName() bool`

HasName returns a boolean if a field has been set.

### GetSuccesses

`func (o *InlineResponse200338ByContributor) GetSuccesses() InlineResponse200338Successes1`

GetSuccesses returns the Successes field if non-nil, zero value otherwise.

### GetSuccessesOk

`func (o *InlineResponse200338ByContributor) GetSuccessesOk() (*InlineResponse200338Successes1, bool)`

GetSuccessesOk returns a tuple with the Successes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccesses

`func (o *InlineResponse200338ByContributor) SetSuccesses(v InlineResponse200338Successes1)`

SetSuccesses sets Successes field to given value.

### HasSuccesses

`func (o *InlineResponse200338ByContributor) HasSuccesses() bool`

HasSuccesses returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200338ByContributor) GetFailures() InlineResponse200338Failures1`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200338ByContributor) GetFailuresOk() (*InlineResponse200338Failures1, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200338ByContributor) SetFailures(v InlineResponse200338Failures1)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200338ByContributor) HasFailures() bool`

HasFailures returns a boolean if a field has been set.

### GetFailureContribution

`func (o *InlineResponse200338ByContributor) GetFailureContribution() InlineResponse200338FailureContribution`

GetFailureContribution returns the FailureContribution field if non-nil, zero value otherwise.

### GetFailureContributionOk

`func (o *InlineResponse200338ByContributor) GetFailureContributionOk() (*InlineResponse200338FailureContribution, bool)`

GetFailureContributionOk returns a tuple with the FailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailureContribution

`func (o *InlineResponse200338ByContributor) SetFailureContribution(v InlineResponse200338FailureContribution)`

SetFailureContribution sets FailureContribution field to given value.

### HasFailureContribution

`func (o *InlineResponse200338ByContributor) HasFailureContribution() bool`

HasFailureContribution returns a boolean if a field has been set.

### GetClients

`func (o *InlineResponse200338ByContributor) GetClients() InlineResponse200338Clients1`

GetClients returns the Clients field if non-nil, zero value otherwise.

### GetClientsOk

`func (o *InlineResponse200338ByContributor) GetClientsOk() (*InlineResponse200338Clients1, bool)`

GetClientsOk returns a tuple with the Clients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClients

`func (o *InlineResponse200338ByContributor) SetClients(v InlineResponse200338Clients1)`

SetClients sets Clients field to given value.

### HasClients

`func (o *InlineResponse200338ByContributor) HasClients() bool`

HasClients returns a boolean if a field has been set.

### GetClientFailureContribution

`func (o *InlineResponse200338ByContributor) GetClientFailureContribution() InlineResponse200338ClientFailureContribution1`

GetClientFailureContribution returns the ClientFailureContribution field if non-nil, zero value otherwise.

### GetClientFailureContributionOk

`func (o *InlineResponse200338ByContributor) GetClientFailureContributionOk() (*InlineResponse200338ClientFailureContribution1, bool)`

GetClientFailureContributionOk returns a tuple with the ClientFailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientFailureContribution

`func (o *InlineResponse200338ByContributor) SetClientFailureContribution(v InlineResponse200338ClientFailureContribution1)`

SetClientFailureContribution sets ClientFailureContribution field to given value.

### HasClientFailureContribution

`func (o *InlineResponse200338ByContributor) HasClientFailureContribution() bool`

HasClientFailureContribution returns a boolean if a field has been set.

### GetImpactedBands

`func (o *InlineResponse200338ByContributor) GetImpactedBands() []InlineResponse200338ImpactedBands`

GetImpactedBands returns the ImpactedBands field if non-nil, zero value otherwise.

### GetImpactedBandsOk

`func (o *InlineResponse200338ByContributor) GetImpactedBandsOk() (*[]InlineResponse200338ImpactedBands, bool)`

GetImpactedBandsOk returns a tuple with the ImpactedBands field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImpactedBands

`func (o *InlineResponse200338ByContributor) SetImpactedBands(v []InlineResponse200338ImpactedBands)`

SetImpactedBands sets ImpactedBands field to given value.

### HasImpactedBands

`func (o *InlineResponse200338ByContributor) HasImpactedBands() bool`

HasImpactedBands returns a boolean if a field has been set.

### GetMostImpactedChannel

`func (o *InlineResponse200338ByContributor) GetMostImpactedChannel() InlineResponse200338MostImpactedChannel`

GetMostImpactedChannel returns the MostImpactedChannel field if non-nil, zero value otherwise.

### GetMostImpactedChannelOk

`func (o *InlineResponse200338ByContributor) GetMostImpactedChannelOk() (*InlineResponse200338MostImpactedChannel, bool)`

GetMostImpactedChannelOk returns a tuple with the MostImpactedChannel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMostImpactedChannel

`func (o *InlineResponse200338ByContributor) SetMostImpactedChannel(v InlineResponse200338MostImpactedChannel)`

SetMostImpactedChannel sets MostImpactedChannel field to given value.

### HasMostImpactedChannel

`func (o *InlineResponse200338ByContributor) HasMostImpactedChannel() bool`

HasMostImpactedChannel returns a boolean if a field has been set.

### GetBySubContributor

`func (o *InlineResponse200338ByContributor) GetBySubContributor() []InlineResponse200338BySubContributor`

GetBySubContributor returns the BySubContributor field if non-nil, zero value otherwise.

### GetBySubContributorOk

`func (o *InlineResponse200338ByContributor) GetBySubContributorOk() (*[]InlineResponse200338BySubContributor, bool)`

GetBySubContributorOk returns a tuple with the BySubContributor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBySubContributor

`func (o *InlineResponse200338ByContributor) SetBySubContributor(v []InlineResponse200338BySubContributor)`

SetBySubContributor sets BySubContributor field to given value.

### HasBySubContributor

`func (o *InlineResponse200338ByContributor) HasBySubContributor() bool`

HasBySubContributor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


