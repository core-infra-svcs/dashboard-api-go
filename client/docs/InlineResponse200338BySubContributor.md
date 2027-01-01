# InlineResponse200338BySubContributor

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | Failure subcontributor name. | [optional] 
**Failures** | Pointer to [**InlineResponse200338Failures2**](InlineResponse200338Failures2.md) |  | [optional] 
**FailureContribution** | Pointer to [**InlineResponse200338FailureContribution1**](InlineResponse200338FailureContribution1.md) |  | [optional] 
**ClientFailureContribution** | Pointer to [**InlineResponse200338ClientFailureContribution2**](InlineResponse200338ClientFailureContribution2.md) |  | [optional] 
**ImpactedBands** | Pointer to [**[]InlineResponse200338ImpactedBands**](InlineResponse200338ImpactedBands.md) | Bands with observed client impact for this subcontributor. | [optional] 
**MostImpactedChannel** | Pointer to [**InlineResponse200338MostImpactedChannel**](InlineResponse200338MostImpactedChannel.md) |  | [optional] 

## Methods

### NewInlineResponse200338BySubContributor

`func NewInlineResponse200338BySubContributor() *InlineResponse200338BySubContributor`

NewInlineResponse200338BySubContributor instantiates a new InlineResponse200338BySubContributor object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200338BySubContributorWithDefaults

`func NewInlineResponse200338BySubContributorWithDefaults() *InlineResponse200338BySubContributor`

NewInlineResponse200338BySubContributorWithDefaults instantiates a new InlineResponse200338BySubContributor object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *InlineResponse200338BySubContributor) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineResponse200338BySubContributor) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineResponse200338BySubContributor) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *InlineResponse200338BySubContributor) HasName() bool`

HasName returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200338BySubContributor) GetFailures() InlineResponse200338Failures2`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200338BySubContributor) GetFailuresOk() (*InlineResponse200338Failures2, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200338BySubContributor) SetFailures(v InlineResponse200338Failures2)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200338BySubContributor) HasFailures() bool`

HasFailures returns a boolean if a field has been set.

### GetFailureContribution

`func (o *InlineResponse200338BySubContributor) GetFailureContribution() InlineResponse200338FailureContribution1`

GetFailureContribution returns the FailureContribution field if non-nil, zero value otherwise.

### GetFailureContributionOk

`func (o *InlineResponse200338BySubContributor) GetFailureContributionOk() (*InlineResponse200338FailureContribution1, bool)`

GetFailureContributionOk returns a tuple with the FailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailureContribution

`func (o *InlineResponse200338BySubContributor) SetFailureContribution(v InlineResponse200338FailureContribution1)`

SetFailureContribution sets FailureContribution field to given value.

### HasFailureContribution

`func (o *InlineResponse200338BySubContributor) HasFailureContribution() bool`

HasFailureContribution returns a boolean if a field has been set.

### GetClientFailureContribution

`func (o *InlineResponse200338BySubContributor) GetClientFailureContribution() InlineResponse200338ClientFailureContribution2`

GetClientFailureContribution returns the ClientFailureContribution field if non-nil, zero value otherwise.

### GetClientFailureContributionOk

`func (o *InlineResponse200338BySubContributor) GetClientFailureContributionOk() (*InlineResponse200338ClientFailureContribution2, bool)`

GetClientFailureContributionOk returns a tuple with the ClientFailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientFailureContribution

`func (o *InlineResponse200338BySubContributor) SetClientFailureContribution(v InlineResponse200338ClientFailureContribution2)`

SetClientFailureContribution sets ClientFailureContribution field to given value.

### HasClientFailureContribution

`func (o *InlineResponse200338BySubContributor) HasClientFailureContribution() bool`

HasClientFailureContribution returns a boolean if a field has been set.

### GetImpactedBands

`func (o *InlineResponse200338BySubContributor) GetImpactedBands() []InlineResponse200338ImpactedBands`

GetImpactedBands returns the ImpactedBands field if non-nil, zero value otherwise.

### GetImpactedBandsOk

`func (o *InlineResponse200338BySubContributor) GetImpactedBandsOk() (*[]InlineResponse200338ImpactedBands, bool)`

GetImpactedBandsOk returns a tuple with the ImpactedBands field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImpactedBands

`func (o *InlineResponse200338BySubContributor) SetImpactedBands(v []InlineResponse200338ImpactedBands)`

SetImpactedBands sets ImpactedBands field to given value.

### HasImpactedBands

`func (o *InlineResponse200338BySubContributor) HasImpactedBands() bool`

HasImpactedBands returns a boolean if a field has been set.

### GetMostImpactedChannel

`func (o *InlineResponse200338BySubContributor) GetMostImpactedChannel() InlineResponse200338MostImpactedChannel`

GetMostImpactedChannel returns the MostImpactedChannel field if non-nil, zero value otherwise.

### GetMostImpactedChannelOk

`func (o *InlineResponse200338BySubContributor) GetMostImpactedChannelOk() (*InlineResponse200338MostImpactedChannel, bool)`

GetMostImpactedChannelOk returns a tuple with the MostImpactedChannel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMostImpactedChannel

`func (o *InlineResponse200338BySubContributor) SetMostImpactedChannel(v InlineResponse200338MostImpactedChannel)`

SetMostImpactedChannel sets MostImpactedChannel field to given value.

### HasMostImpactedChannel

`func (o *InlineResponse200338BySubContributor) HasMostImpactedChannel() bool`

HasMostImpactedChannel returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


