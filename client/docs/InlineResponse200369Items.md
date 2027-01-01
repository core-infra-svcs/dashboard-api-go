# InlineResponse200369Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Network** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork.md) |  | [optional] 
**ByInterval** | Pointer to [**[]InlineResponse200369ByInterval**](InlineResponse200369ByInterval.md) | Successes and failures, bucketed into time intervals. | [optional] 

## Methods

### NewInlineResponse200369Items

`func NewInlineResponse200369Items() *InlineResponse200369Items`

NewInlineResponse200369Items instantiates a new InlineResponse200369Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200369ItemsWithDefaults

`func NewInlineResponse200369ItemsWithDefaults() *InlineResponse200369Items`

NewInlineResponse200369ItemsWithDefaults instantiates a new InlineResponse200369Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetwork

`func (o *InlineResponse200369Items) GetNetwork() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200369Items) GetNetworkOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200369Items) SetNetwork(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork)`

SetNetwork sets Network field to given value.

### HasNetwork

`func (o *InlineResponse200369Items) HasNetwork() bool`

HasNetwork returns a boolean if a field has been set.

### GetByInterval

`func (o *InlineResponse200369Items) GetByInterval() []InlineResponse200369ByInterval`

GetByInterval returns the ByInterval field if non-nil, zero value otherwise.

### GetByIntervalOk

`func (o *InlineResponse200369Items) GetByIntervalOk() (*[]InlineResponse200369ByInterval, bool)`

GetByIntervalOk returns a tuple with the ByInterval field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByInterval

`func (o *InlineResponse200369Items) SetByInterval(v []InlineResponse200369ByInterval)`

SetByInterval sets ByInterval field to given value.

### HasByInterval

`func (o *InlineResponse200369Items) HasByInterval() bool`

HasByInterval returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


