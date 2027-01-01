# InlineObject5

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | Pointer to **bool** | Indicates whether the port is enabled | [optional] 
**Personality** | Pointer to [**DevicesSerialApplianceInterfacesPortsUpdatePersonality**](DevicesSerialApplianceInterfacesPortsUpdatePersonality.md) |  | [optional] 
**Uplink** | Pointer to [**DevicesSerialApplianceInterfacesPortsUpdateUplink**](DevicesSerialApplianceInterfacesPortsUpdateUplink.md) |  | [optional] 
**Downlink** | Pointer to [**DevicesSerialApplianceInterfacesPortsUpdateDownlink**](DevicesSerialApplianceInterfacesPortsUpdateDownlink.md) |  | [optional] 
**Speed** | Pointer to **NullableString** | Link speed for the port, in Mbps | [optional] 
**Duplex** | Pointer to **NullableString** | Duplex configuration for the port | [optional] 
**Profile** | Pointer to [**DevicesSerialApplianceInterfacesPortsUpdateProfile**](DevicesSerialApplianceInterfacesPortsUpdateProfile.md) |  | [optional] 

## Methods

### NewInlineObject5

`func NewInlineObject5() *InlineObject5`

NewInlineObject5 instantiates a new InlineObject5 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineObject5WithDefaults

`func NewInlineObject5WithDefaults() *InlineObject5`

NewInlineObject5WithDefaults instantiates a new InlineObject5 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *InlineObject5) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *InlineObject5) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *InlineObject5) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *InlineObject5) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetPersonality

`func (o *InlineObject5) GetPersonality() DevicesSerialApplianceInterfacesPortsUpdatePersonality`

GetPersonality returns the Personality field if non-nil, zero value otherwise.

### GetPersonalityOk

`func (o *InlineObject5) GetPersonalityOk() (*DevicesSerialApplianceInterfacesPortsUpdatePersonality, bool)`

GetPersonalityOk returns a tuple with the Personality field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonality

`func (o *InlineObject5) SetPersonality(v DevicesSerialApplianceInterfacesPortsUpdatePersonality)`

SetPersonality sets Personality field to given value.

### HasPersonality

`func (o *InlineObject5) HasPersonality() bool`

HasPersonality returns a boolean if a field has been set.

### GetUplink

`func (o *InlineObject5) GetUplink() DevicesSerialApplianceInterfacesPortsUpdateUplink`

GetUplink returns the Uplink field if non-nil, zero value otherwise.

### GetUplinkOk

`func (o *InlineObject5) GetUplinkOk() (*DevicesSerialApplianceInterfacesPortsUpdateUplink, bool)`

GetUplinkOk returns a tuple with the Uplink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUplink

`func (o *InlineObject5) SetUplink(v DevicesSerialApplianceInterfacesPortsUpdateUplink)`

SetUplink sets Uplink field to given value.

### HasUplink

`func (o *InlineObject5) HasUplink() bool`

HasUplink returns a boolean if a field has been set.

### GetDownlink

`func (o *InlineObject5) GetDownlink() DevicesSerialApplianceInterfacesPortsUpdateDownlink`

GetDownlink returns the Downlink field if non-nil, zero value otherwise.

### GetDownlinkOk

`func (o *InlineObject5) GetDownlinkOk() (*DevicesSerialApplianceInterfacesPortsUpdateDownlink, bool)`

GetDownlinkOk returns a tuple with the Downlink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownlink

`func (o *InlineObject5) SetDownlink(v DevicesSerialApplianceInterfacesPortsUpdateDownlink)`

SetDownlink sets Downlink field to given value.

### HasDownlink

`func (o *InlineObject5) HasDownlink() bool`

HasDownlink returns a boolean if a field has been set.

### GetSpeed

`func (o *InlineObject5) GetSpeed() string`

GetSpeed returns the Speed field if non-nil, zero value otherwise.

### GetSpeedOk

`func (o *InlineObject5) GetSpeedOk() (*string, bool)`

GetSpeedOk returns a tuple with the Speed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpeed

`func (o *InlineObject5) SetSpeed(v string)`

SetSpeed sets Speed field to given value.

### HasSpeed

`func (o *InlineObject5) HasSpeed() bool`

HasSpeed returns a boolean if a field has been set.

### SetSpeedNil

`func (o *InlineObject5) SetSpeedNil(b bool)`

 SetSpeedNil sets the value for Speed to be an explicit nil

### UnsetSpeed
`func (o *InlineObject5) UnsetSpeed()`

UnsetSpeed ensures that no value is present for Speed, not even an explicit nil
### GetDuplex

`func (o *InlineObject5) GetDuplex() string`

GetDuplex returns the Duplex field if non-nil, zero value otherwise.

### GetDuplexOk

`func (o *InlineObject5) GetDuplexOk() (*string, bool)`

GetDuplexOk returns a tuple with the Duplex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDuplex

`func (o *InlineObject5) SetDuplex(v string)`

SetDuplex sets Duplex field to given value.

### HasDuplex

`func (o *InlineObject5) HasDuplex() bool`

HasDuplex returns a boolean if a field has been set.

### SetDuplexNil

`func (o *InlineObject5) SetDuplexNil(b bool)`

 SetDuplexNil sets the value for Duplex to be an explicit nil

### UnsetDuplex
`func (o *InlineObject5) UnsetDuplex()`

UnsetDuplex ensures that no value is present for Duplex, not even an explicit nil
### GetProfile

`func (o *InlineObject5) GetProfile() DevicesSerialApplianceInterfacesPortsUpdateProfile`

GetProfile returns the Profile field if non-nil, zero value otherwise.

### GetProfileOk

`func (o *InlineObject5) GetProfileOk() (*DevicesSerialApplianceInterfacesPortsUpdateProfile, bool)`

GetProfileOk returns a tuple with the Profile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfile

`func (o *InlineObject5) SetProfile(v DevicesSerialApplianceInterfacesPortsUpdateProfile)`

SetProfile sets Profile field to given value.

### HasProfile

`func (o *InlineObject5) HasProfile() bool`

HasProfile returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


