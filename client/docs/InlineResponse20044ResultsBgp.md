# InlineResponse20044ResultsBgp

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** | The BGP route type reported by the device. | [optional] 
**Metrics** | Pointer to [**InlineResponse20044ResultsBgpMetrics**](InlineResponse20044ResultsBgpMetrics.md) |  | [optional] 
**AutonomousSystem** | Pointer to [**InlineResponse20044ResultsBgpAutonomousSystem**](InlineResponse20044ResultsBgpAutonomousSystem.md) |  | [optional] 
**Communities** | Pointer to [**InlineResponse20044ResultsBgpCommunities**](InlineResponse20044ResultsBgpCommunities.md) |  | [optional] 

## Methods

### NewInlineResponse20044ResultsBgp

`func NewInlineResponse20044ResultsBgp() *InlineResponse20044ResultsBgp`

NewInlineResponse20044ResultsBgp instantiates a new InlineResponse20044ResultsBgp object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse20044ResultsBgpWithDefaults

`func NewInlineResponse20044ResultsBgpWithDefaults() *InlineResponse20044ResultsBgp`

NewInlineResponse20044ResultsBgpWithDefaults instantiates a new InlineResponse20044ResultsBgp object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *InlineResponse20044ResultsBgp) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *InlineResponse20044ResultsBgp) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *InlineResponse20044ResultsBgp) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *InlineResponse20044ResultsBgp) HasType() bool`

HasType returns a boolean if a field has been set.

### GetMetrics

`func (o *InlineResponse20044ResultsBgp) GetMetrics() InlineResponse20044ResultsBgpMetrics`

GetMetrics returns the Metrics field if non-nil, zero value otherwise.

### GetMetricsOk

`func (o *InlineResponse20044ResultsBgp) GetMetricsOk() (*InlineResponse20044ResultsBgpMetrics, bool)`

GetMetricsOk returns a tuple with the Metrics field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetrics

`func (o *InlineResponse20044ResultsBgp) SetMetrics(v InlineResponse20044ResultsBgpMetrics)`

SetMetrics sets Metrics field to given value.

### HasMetrics

`func (o *InlineResponse20044ResultsBgp) HasMetrics() bool`

HasMetrics returns a boolean if a field has been set.

### GetAutonomousSystem

`func (o *InlineResponse20044ResultsBgp) GetAutonomousSystem() InlineResponse20044ResultsBgpAutonomousSystem`

GetAutonomousSystem returns the AutonomousSystem field if non-nil, zero value otherwise.

### GetAutonomousSystemOk

`func (o *InlineResponse20044ResultsBgp) GetAutonomousSystemOk() (*InlineResponse20044ResultsBgpAutonomousSystem, bool)`

GetAutonomousSystemOk returns a tuple with the AutonomousSystem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutonomousSystem

`func (o *InlineResponse20044ResultsBgp) SetAutonomousSystem(v InlineResponse20044ResultsBgpAutonomousSystem)`

SetAutonomousSystem sets AutonomousSystem field to given value.

### HasAutonomousSystem

`func (o *InlineResponse20044ResultsBgp) HasAutonomousSystem() bool`

HasAutonomousSystem returns a boolean if a field has been set.

### GetCommunities

`func (o *InlineResponse20044ResultsBgp) GetCommunities() InlineResponse20044ResultsBgpCommunities`

GetCommunities returns the Communities field if non-nil, zero value otherwise.

### GetCommunitiesOk

`func (o *InlineResponse20044ResultsBgp) GetCommunitiesOk() (*InlineResponse20044ResultsBgpCommunities, bool)`

GetCommunitiesOk returns a tuple with the Communities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommunities

`func (o *InlineResponse20044ResultsBgp) SetCommunities(v InlineResponse20044ResultsBgpCommunities)`

SetCommunities sets Communities field to given value.

### HasCommunities

`func (o *InlineResponse20044ResultsBgp) HasCommunities() bool`

HasCommunities returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


