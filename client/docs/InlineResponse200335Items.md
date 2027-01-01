# InlineResponse200335Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Network** | Pointer to [**OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork**](OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork.md) |  | [optional] 
**ByInterval** | Pointer to [**[]InlineResponse200335ByInterval**](InlineResponse200335ByInterval.md) | Successes and failures, bucketed into time intervals. | [optional] 

## Methods

### NewInlineResponse200335Items

`func NewInlineResponse200335Items() *InlineResponse200335Items`

NewInlineResponse200335Items instantiates a new InlineResponse200335Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200335ItemsWithDefaults

`func NewInlineResponse200335ItemsWithDefaults() *InlineResponse200335Items`

NewInlineResponse200335ItemsWithDefaults instantiates a new InlineResponse200335Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetwork

`func (o *InlineResponse200335Items) GetNetwork() OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200335Items) GetNetworkOk() (*OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200335Items) SetNetwork(v OrganizationsOrganizationIdAssuranceWiredExperienceSuccessfulConnectionsByNetworkNetwork)`

SetNetwork sets Network field to given value.

### HasNetwork

`func (o *InlineResponse200335Items) HasNetwork() bool`

HasNetwork returns a boolean if a field has been set.

### GetByInterval

`func (o *InlineResponse200335Items) GetByInterval() []InlineResponse200335ByInterval`

GetByInterval returns the ByInterval field if non-nil, zero value otherwise.

### GetByIntervalOk

`func (o *InlineResponse200335Items) GetByIntervalOk() (*[]InlineResponse200335ByInterval, bool)`

GetByIntervalOk returns a tuple with the ByInterval field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByInterval

`func (o *InlineResponse200335Items) SetByInterval(v []InlineResponse200335ByInterval)`

SetByInterval sets ByInterval field to given value.

### HasByInterval

`func (o *InlineResponse200335Items) HasByInterval() bool`

HasByInterval returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


