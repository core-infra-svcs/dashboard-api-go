# InlineResponse200326Configuration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | Pointer to **bool** | Whether the alerts are enabled | [optional] 
**Maintenance** | Pointer to [**InlineResponse200326ConfigurationMaintenance**](InlineResponse200326ConfigurationMaintenance.md) |  | [optional] 
**AlertDestinations** | Pointer to [**InlineResponse200326ConfigurationAlertDestinations**](InlineResponse200326ConfigurationAlertDestinations.md) |  | [optional] 

## Methods

### NewInlineResponse200326Configuration

`func NewInlineResponse200326Configuration() *InlineResponse200326Configuration`

NewInlineResponse200326Configuration instantiates a new InlineResponse200326Configuration object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200326ConfigurationWithDefaults

`func NewInlineResponse200326ConfigurationWithDefaults() *InlineResponse200326Configuration`

NewInlineResponse200326ConfigurationWithDefaults instantiates a new InlineResponse200326Configuration object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *InlineResponse200326Configuration) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *InlineResponse200326Configuration) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *InlineResponse200326Configuration) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *InlineResponse200326Configuration) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetMaintenance

`func (o *InlineResponse200326Configuration) GetMaintenance() InlineResponse200326ConfigurationMaintenance`

GetMaintenance returns the Maintenance field if non-nil, zero value otherwise.

### GetMaintenanceOk

`func (o *InlineResponse200326Configuration) GetMaintenanceOk() (*InlineResponse200326ConfigurationMaintenance, bool)`

GetMaintenanceOk returns a tuple with the Maintenance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaintenance

`func (o *InlineResponse200326Configuration) SetMaintenance(v InlineResponse200326ConfigurationMaintenance)`

SetMaintenance sets Maintenance field to given value.

### HasMaintenance

`func (o *InlineResponse200326Configuration) HasMaintenance() bool`

HasMaintenance returns a boolean if a field has been set.

### GetAlertDestinations

`func (o *InlineResponse200326Configuration) GetAlertDestinations() InlineResponse200326ConfigurationAlertDestinations`

GetAlertDestinations returns the AlertDestinations field if non-nil, zero value otherwise.

### GetAlertDestinationsOk

`func (o *InlineResponse200326Configuration) GetAlertDestinationsOk() (*InlineResponse200326ConfigurationAlertDestinations, bool)`

GetAlertDestinationsOk returns a tuple with the AlertDestinations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlertDestinations

`func (o *InlineResponse200326Configuration) SetAlertDestinations(v InlineResponse200326ConfigurationAlertDestinations)`

SetAlertDestinations sets AlertDestinations field to given value.

### HasAlertDestinations

`func (o *InlineResponse200326Configuration) HasAlertDestinations() bool`

HasAlertDestinations returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


