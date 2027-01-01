# InlineResponse200255

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | Pointer to **bool** | If true, the SSID device type group policies are enabled. | [optional] 
**DeviceTypePolicies** | Pointer to [**[]InlineResponse200255DeviceTypePolicies**](InlineResponse200255DeviceTypePolicies.md) | List of device type policies. | [optional] 

## Methods

### NewInlineResponse200255

`func NewInlineResponse200255() *InlineResponse200255`

NewInlineResponse200255 instantiates a new InlineResponse200255 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200255WithDefaults

`func NewInlineResponse200255WithDefaults() *InlineResponse200255`

NewInlineResponse200255WithDefaults instantiates a new InlineResponse200255 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *InlineResponse200255) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *InlineResponse200255) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *InlineResponse200255) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *InlineResponse200255) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetDeviceTypePolicies

`func (o *InlineResponse200255) GetDeviceTypePolicies() []InlineResponse200255DeviceTypePolicies`

GetDeviceTypePolicies returns the DeviceTypePolicies field if non-nil, zero value otherwise.

### GetDeviceTypePoliciesOk

`func (o *InlineResponse200255) GetDeviceTypePoliciesOk() (*[]InlineResponse200255DeviceTypePolicies, bool)`

GetDeviceTypePoliciesOk returns a tuple with the DeviceTypePolicies field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceTypePolicies

`func (o *InlineResponse200255) SetDeviceTypePolicies(v []InlineResponse200255DeviceTypePolicies)`

SetDeviceTypePolicies sets DeviceTypePolicies field to given value.

### HasDeviceTypePolicies

`func (o *InlineResponse200255) HasDeviceTypePolicies() bool`

HasDeviceTypePolicies returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


