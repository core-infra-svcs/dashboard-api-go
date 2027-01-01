# InlineObject54

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DefaultDestinations** | Pointer to [**InlineResponse20072DefaultDestinations**](InlineResponse20072DefaultDestinations.md) |  | [optional] 
**Alerts** | Pointer to [**[]InlineResponse20072Alerts**](InlineResponse20072Alerts.md) | Alert-specific configuration for each type. Only alerts that pertain to the network can be updated. | [optional] 
**Muting** | Pointer to [**InlineResponse20072Muting**](InlineResponse20072Muting.md) |  | [optional] 

## Methods

### NewInlineObject54

`func NewInlineObject54() *InlineObject54`

NewInlineObject54 instantiates a new InlineObject54 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineObject54WithDefaults

`func NewInlineObject54WithDefaults() *InlineObject54`

NewInlineObject54WithDefaults instantiates a new InlineObject54 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDefaultDestinations

`func (o *InlineObject54) GetDefaultDestinations() InlineResponse20072DefaultDestinations`

GetDefaultDestinations returns the DefaultDestinations field if non-nil, zero value otherwise.

### GetDefaultDestinationsOk

`func (o *InlineObject54) GetDefaultDestinationsOk() (*InlineResponse20072DefaultDestinations, bool)`

GetDefaultDestinationsOk returns a tuple with the DefaultDestinations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultDestinations

`func (o *InlineObject54) SetDefaultDestinations(v InlineResponse20072DefaultDestinations)`

SetDefaultDestinations sets DefaultDestinations field to given value.

### HasDefaultDestinations

`func (o *InlineObject54) HasDefaultDestinations() bool`

HasDefaultDestinations returns a boolean if a field has been set.

### GetAlerts

`func (o *InlineObject54) GetAlerts() []InlineResponse20072Alerts`

GetAlerts returns the Alerts field if non-nil, zero value otherwise.

### GetAlertsOk

`func (o *InlineObject54) GetAlertsOk() (*[]InlineResponse20072Alerts, bool)`

GetAlertsOk returns a tuple with the Alerts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlerts

`func (o *InlineObject54) SetAlerts(v []InlineResponse20072Alerts)`

SetAlerts sets Alerts field to given value.

### HasAlerts

`func (o *InlineObject54) HasAlerts() bool`

HasAlerts returns a boolean if a field has been set.

### GetMuting

`func (o *InlineObject54) GetMuting() InlineResponse20072Muting`

GetMuting returns the Muting field if non-nil, zero value otherwise.

### GetMutingOk

`func (o *InlineObject54) GetMutingOk() (*InlineResponse20072Muting, bool)`

GetMutingOk returns a tuple with the Muting field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMuting

`func (o *InlineObject54) SetMuting(v InlineResponse20072Muting)`

SetMuting sets Muting field to given value.

### HasMuting

`func (o *InlineObject54) HasMuting() bool`

HasMuting returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


