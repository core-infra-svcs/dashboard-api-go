# InlineObject4

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Interface** | Pointer to [**DevicesSerialApplianceInterfacesPortsUpdateInterface**](DevicesSerialApplianceInterfacesPortsUpdateInterface.md) |  | [optional] 
**Enabled** | Pointer to **bool** | Indicates whether the port is enabled | [optional] 
**Personality** | Pointer to [**DevicesSerialApplianceInterfacesPortsUpdatePersonality**](DevicesSerialApplianceInterfacesPortsUpdatePersonality.md) |  | [optional] 
**Uplink** | Pointer to [**DevicesSerialApplianceInterfacesPortsUpdateUplink**](DevicesSerialApplianceInterfacesPortsUpdateUplink.md) |  | [optional] 
**Downlink** | Pointer to [**DevicesSerialApplianceInterfacesPortsUpdateDownlink**](DevicesSerialApplianceInterfacesPortsUpdateDownlink.md) |  | [optional] 
**Speed** | Pointer to **NullableString** | Link speed for the port, in Mbps | [optional] 
**Duplex** | Pointer to **NullableString** | Duplex configuration for the port | [optional] 
**Profile** | Pointer to [**DevicesSerialApplianceInterfacesPortsUpdateProfile**](DevicesSerialApplianceInterfacesPortsUpdateProfile.md) |  | [optional] 

## Methods

### NewInlineObject4

`func NewInlineObject4() *InlineObject4`

NewInlineObject4 instantiates a new InlineObject4 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineObject4WithDefaults

`func NewInlineObject4WithDefaults() *InlineObject4`

NewInlineObject4WithDefaults instantiates a new InlineObject4 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInterface

`func (o *InlineObject4) GetInterface() DevicesSerialApplianceInterfacesPortsUpdateInterface`

GetInterface returns the Interface field if non-nil, zero value otherwise.

### GetInterfaceOk

`func (o *InlineObject4) GetInterfaceOk() (*DevicesSerialApplianceInterfacesPortsUpdateInterface, bool)`

GetInterfaceOk returns a tuple with the Interface field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInterface

`func (o *InlineObject4) SetInterface(v DevicesSerialApplianceInterfacesPortsUpdateInterface)`

SetInterface sets Interface field to given value.

### HasInterface

`func (o *InlineObject4) HasInterface() bool`

HasInterface returns a boolean if a field has been set.

### GetEnabled

`func (o *InlineObject4) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *InlineObject4) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *InlineObject4) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *InlineObject4) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetPersonality

`func (o *InlineObject4) GetPersonality() DevicesSerialApplianceInterfacesPortsUpdatePersonality`

GetPersonality returns the Personality field if non-nil, zero value otherwise.

### GetPersonalityOk

`func (o *InlineObject4) GetPersonalityOk() (*DevicesSerialApplianceInterfacesPortsUpdatePersonality, bool)`

GetPersonalityOk returns a tuple with the Personality field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonality

`func (o *InlineObject4) SetPersonality(v DevicesSerialApplianceInterfacesPortsUpdatePersonality)`

SetPersonality sets Personality field to given value.

### HasPersonality

`func (o *InlineObject4) HasPersonality() bool`

HasPersonality returns a boolean if a field has been set.

### GetUplink

`func (o *InlineObject4) GetUplink() DevicesSerialApplianceInterfacesPortsUpdateUplink`

GetUplink returns the Uplink field if non-nil, zero value otherwise.

### GetUplinkOk

`func (o *InlineObject4) GetUplinkOk() (*DevicesSerialApplianceInterfacesPortsUpdateUplink, bool)`

GetUplinkOk returns a tuple with the Uplink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUplink

`func (o *InlineObject4) SetUplink(v DevicesSerialApplianceInterfacesPortsUpdateUplink)`

SetUplink sets Uplink field to given value.

### HasUplink

`func (o *InlineObject4) HasUplink() bool`

HasUplink returns a boolean if a field has been set.

### GetDownlink

`func (o *InlineObject4) GetDownlink() DevicesSerialApplianceInterfacesPortsUpdateDownlink`

GetDownlink returns the Downlink field if non-nil, zero value otherwise.

### GetDownlinkOk

`func (o *InlineObject4) GetDownlinkOk() (*DevicesSerialApplianceInterfacesPortsUpdateDownlink, bool)`

GetDownlinkOk returns a tuple with the Downlink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownlink

`func (o *InlineObject4) SetDownlink(v DevicesSerialApplianceInterfacesPortsUpdateDownlink)`

SetDownlink sets Downlink field to given value.

### HasDownlink

`func (o *InlineObject4) HasDownlink() bool`

HasDownlink returns a boolean if a field has been set.

### GetSpeed

`func (o *InlineObject4) GetSpeed() string`

GetSpeed returns the Speed field if non-nil, zero value otherwise.

### GetSpeedOk

`func (o *InlineObject4) GetSpeedOk() (*string, bool)`

GetSpeedOk returns a tuple with the Speed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpeed

`func (o *InlineObject4) SetSpeed(v string)`

SetSpeed sets Speed field to given value.

### HasSpeed

`func (o *InlineObject4) HasSpeed() bool`

HasSpeed returns a boolean if a field has been set.

### SetSpeedNil

`func (o *InlineObject4) SetSpeedNil(b bool)`

 SetSpeedNil sets the value for Speed to be an explicit nil

### UnsetSpeed
`func (o *InlineObject4) UnsetSpeed()`

UnsetSpeed ensures that no value is present for Speed, not even an explicit nil
### GetDuplex

`func (o *InlineObject4) GetDuplex() string`

GetDuplex returns the Duplex field if non-nil, zero value otherwise.

### GetDuplexOk

`func (o *InlineObject4) GetDuplexOk() (*string, bool)`

GetDuplexOk returns a tuple with the Duplex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDuplex

`func (o *InlineObject4) SetDuplex(v string)`

SetDuplex sets Duplex field to given value.

### HasDuplex

`func (o *InlineObject4) HasDuplex() bool`

HasDuplex returns a boolean if a field has been set.

### SetDuplexNil

`func (o *InlineObject4) SetDuplexNil(b bool)`

 SetDuplexNil sets the value for Duplex to be an explicit nil

### UnsetDuplex
`func (o *InlineObject4) UnsetDuplex()`

UnsetDuplex ensures that no value is present for Duplex, not even an explicit nil
### GetProfile

`func (o *InlineObject4) GetProfile() DevicesSerialApplianceInterfacesPortsUpdateProfile`

GetProfile returns the Profile field if non-nil, zero value otherwise.

### GetProfileOk

`func (o *InlineObject4) GetProfileOk() (*DevicesSerialApplianceInterfacesPortsUpdateProfile, bool)`

GetProfileOk returns a tuple with the Profile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfile

`func (o *InlineObject4) SetProfile(v DevicesSerialApplianceInterfacesPortsUpdateProfile)`

SetProfile sets Profile field to given value.

### HasProfile

`func (o *InlineObject4) HasProfile() bool`

HasProfile returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


