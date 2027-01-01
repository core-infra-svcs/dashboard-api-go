# InlineResponse200354BySubContributor

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | Failure sub-contributor name. | [optional] 
**Failures** | Pointer to [**InlineResponse200354Failures2**](InlineResponse200354Failures2.md) |  | [optional] 
**FailureContribution** | Pointer to [**InlineResponse200354FailureContribution1**](InlineResponse200354FailureContribution1.md) |  | [optional] 
**Clients** | Pointer to [**InlineResponse200354Clients2**](InlineResponse200354Clients2.md) |  | [optional] 
**ClientFailureContribution** | Pointer to [**InlineResponse200354ClientFailureContribution1**](InlineResponse200354ClientFailureContribution1.md) |  | [optional] 
**ByReason** | Pointer to [**[]InlineResponse200354ByReason**](InlineResponse200354ByReason.md) | Failure reasons. Maximum 100 entries. Sub-contributor totals include reasons not listed. No ordering is guaranteed. | [optional] 

## Methods

### NewInlineResponse200354BySubContributor

`func NewInlineResponse200354BySubContributor() *InlineResponse200354BySubContributor`

NewInlineResponse200354BySubContributor instantiates a new InlineResponse200354BySubContributor object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200354BySubContributorWithDefaults

`func NewInlineResponse200354BySubContributorWithDefaults() *InlineResponse200354BySubContributor`

NewInlineResponse200354BySubContributorWithDefaults instantiates a new InlineResponse200354BySubContributor object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *InlineResponse200354BySubContributor) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineResponse200354BySubContributor) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineResponse200354BySubContributor) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *InlineResponse200354BySubContributor) HasName() bool`

HasName returns a boolean if a field has been set.

### GetFailures

`func (o *InlineResponse200354BySubContributor) GetFailures() InlineResponse200354Failures2`

GetFailures returns the Failures field if non-nil, zero value otherwise.

### GetFailuresOk

`func (o *InlineResponse200354BySubContributor) GetFailuresOk() (*InlineResponse200354Failures2, bool)`

GetFailuresOk returns a tuple with the Failures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailures

`func (o *InlineResponse200354BySubContributor) SetFailures(v InlineResponse200354Failures2)`

SetFailures sets Failures field to given value.

### HasFailures

`func (o *InlineResponse200354BySubContributor) HasFailures() bool`

HasFailures returns a boolean if a field has been set.

### GetFailureContribution

`func (o *InlineResponse200354BySubContributor) GetFailureContribution() InlineResponse200354FailureContribution1`

GetFailureContribution returns the FailureContribution field if non-nil, zero value otherwise.

### GetFailureContributionOk

`func (o *InlineResponse200354BySubContributor) GetFailureContributionOk() (*InlineResponse200354FailureContribution1, bool)`

GetFailureContributionOk returns a tuple with the FailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailureContribution

`func (o *InlineResponse200354BySubContributor) SetFailureContribution(v InlineResponse200354FailureContribution1)`

SetFailureContribution sets FailureContribution field to given value.

### HasFailureContribution

`func (o *InlineResponse200354BySubContributor) HasFailureContribution() bool`

HasFailureContribution returns a boolean if a field has been set.

### GetClients

`func (o *InlineResponse200354BySubContributor) GetClients() InlineResponse200354Clients2`

GetClients returns the Clients field if non-nil, zero value otherwise.

### GetClientsOk

`func (o *InlineResponse200354BySubContributor) GetClientsOk() (*InlineResponse200354Clients2, bool)`

GetClientsOk returns a tuple with the Clients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClients

`func (o *InlineResponse200354BySubContributor) SetClients(v InlineResponse200354Clients2)`

SetClients sets Clients field to given value.

### HasClients

`func (o *InlineResponse200354BySubContributor) HasClients() bool`

HasClients returns a boolean if a field has been set.

### GetClientFailureContribution

`func (o *InlineResponse200354BySubContributor) GetClientFailureContribution() InlineResponse200354ClientFailureContribution1`

GetClientFailureContribution returns the ClientFailureContribution field if non-nil, zero value otherwise.

### GetClientFailureContributionOk

`func (o *InlineResponse200354BySubContributor) GetClientFailureContributionOk() (*InlineResponse200354ClientFailureContribution1, bool)`

GetClientFailureContributionOk returns a tuple with the ClientFailureContribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientFailureContribution

`func (o *InlineResponse200354BySubContributor) SetClientFailureContribution(v InlineResponse200354ClientFailureContribution1)`

SetClientFailureContribution sets ClientFailureContribution field to given value.

### HasClientFailureContribution

`func (o *InlineResponse200354BySubContributor) HasClientFailureContribution() bool`

HasClientFailureContribution returns a boolean if a field has been set.

### GetByReason

`func (o *InlineResponse200354BySubContributor) GetByReason() []InlineResponse200354ByReason`

GetByReason returns the ByReason field if non-nil, zero value otherwise.

### GetByReasonOk

`func (o *InlineResponse200354BySubContributor) GetByReasonOk() (*[]InlineResponse200354ByReason, bool)`

GetByReasonOk returns a tuple with the ByReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByReason

`func (o *InlineResponse200354BySubContributor) SetByReason(v []InlineResponse200354ByReason)`

SetByReason sets ByReason field to given value.

### HasByReason

`func (o *InlineResponse200354BySubContributor) HasByReason() bool`

HasByReason returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


