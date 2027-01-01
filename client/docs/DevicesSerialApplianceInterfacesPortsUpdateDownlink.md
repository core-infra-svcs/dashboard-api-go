# DevicesSerialApplianceInterfacesPortsUpdateDownlink

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Mode** | Pointer to **string** | Indicates whether the port is in &#39;trunk&#39; or &#39;access&#39; mode | [optional] 
**L3Subtype** | Pointer to **NullableString** | The Layer 3 subtype for Secure Router Layer 3 LAN ports. &#39;vlan&#39; configures the port as a VLAN-backed Layer 3 subinterface. &#39;l3_interface&#39; configures the port as a routed Layer 3 interface that can be associated through the Wired L3 Configuration API. Omit this for Layer 2 LAN ports. | [optional] 
**Sgt** | Pointer to [**DevicesSerialApplianceInterfacesPortsUpdateDownlinkSgt**](DevicesSerialApplianceInterfacesPortsUpdateDownlinkSgt.md) |  | [optional] 
**Access** | Pointer to [**DevicesSerialApplianceInterfacesPortsUpdateDownlinkAccess**](DevicesSerialApplianceInterfacesPortsUpdateDownlinkAccess.md) |  | [optional] 
**Trunk** | Pointer to [**DevicesSerialApplianceInterfacesPortsUpdateDownlinkTrunk**](DevicesSerialApplianceInterfacesPortsUpdateDownlinkTrunk.md) |  | [optional] 
**Vlan** | Pointer to [**DevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan**](DevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan.md) |  | [optional] 

## Methods

### NewDevicesSerialApplianceInterfacesPortsUpdateDownlink

`func NewDevicesSerialApplianceInterfacesPortsUpdateDownlink() *DevicesSerialApplianceInterfacesPortsUpdateDownlink`

NewDevicesSerialApplianceInterfacesPortsUpdateDownlink instantiates a new DevicesSerialApplianceInterfacesPortsUpdateDownlink object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDevicesSerialApplianceInterfacesPortsUpdateDownlinkWithDefaults

`func NewDevicesSerialApplianceInterfacesPortsUpdateDownlinkWithDefaults() *DevicesSerialApplianceInterfacesPortsUpdateDownlink`

NewDevicesSerialApplianceInterfacesPortsUpdateDownlinkWithDefaults instantiates a new DevicesSerialApplianceInterfacesPortsUpdateDownlink object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMode

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) SetMode(v string)`

SetMode sets Mode field to given value.

### HasMode

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) HasMode() bool`

HasMode returns a boolean if a field has been set.

### GetL3Subtype

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) GetL3Subtype() string`

GetL3Subtype returns the L3Subtype field if non-nil, zero value otherwise.

### GetL3SubtypeOk

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) GetL3SubtypeOk() (*string, bool)`

GetL3SubtypeOk returns a tuple with the L3Subtype field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetL3Subtype

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) SetL3Subtype(v string)`

SetL3Subtype sets L3Subtype field to given value.

### HasL3Subtype

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) HasL3Subtype() bool`

HasL3Subtype returns a boolean if a field has been set.

### SetL3SubtypeNil

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) SetL3SubtypeNil(b bool)`

 SetL3SubtypeNil sets the value for L3Subtype to be an explicit nil

### UnsetL3Subtype
`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) UnsetL3Subtype()`

UnsetL3Subtype ensures that no value is present for L3Subtype, not even an explicit nil
### GetSgt

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) GetSgt() DevicesSerialApplianceInterfacesPortsUpdateDownlinkSgt`

GetSgt returns the Sgt field if non-nil, zero value otherwise.

### GetSgtOk

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) GetSgtOk() (*DevicesSerialApplianceInterfacesPortsUpdateDownlinkSgt, bool)`

GetSgtOk returns a tuple with the Sgt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSgt

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) SetSgt(v DevicesSerialApplianceInterfacesPortsUpdateDownlinkSgt)`

SetSgt sets Sgt field to given value.

### HasSgt

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) HasSgt() bool`

HasSgt returns a boolean if a field has been set.

### GetAccess

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) GetAccess() DevicesSerialApplianceInterfacesPortsUpdateDownlinkAccess`

GetAccess returns the Access field if non-nil, zero value otherwise.

### GetAccessOk

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) GetAccessOk() (*DevicesSerialApplianceInterfacesPortsUpdateDownlinkAccess, bool)`

GetAccessOk returns a tuple with the Access field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccess

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) SetAccess(v DevicesSerialApplianceInterfacesPortsUpdateDownlinkAccess)`

SetAccess sets Access field to given value.

### HasAccess

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) HasAccess() bool`

HasAccess returns a boolean if a field has been set.

### GetTrunk

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) GetTrunk() DevicesSerialApplianceInterfacesPortsUpdateDownlinkTrunk`

GetTrunk returns the Trunk field if non-nil, zero value otherwise.

### GetTrunkOk

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) GetTrunkOk() (*DevicesSerialApplianceInterfacesPortsUpdateDownlinkTrunk, bool)`

GetTrunkOk returns a tuple with the Trunk field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrunk

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) SetTrunk(v DevicesSerialApplianceInterfacesPortsUpdateDownlinkTrunk)`

SetTrunk sets Trunk field to given value.

### HasTrunk

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) HasTrunk() bool`

HasTrunk returns a boolean if a field has been set.

### GetVlan

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) GetVlan() DevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan`

GetVlan returns the Vlan field if non-nil, zero value otherwise.

### GetVlanOk

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) GetVlanOk() (*DevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan, bool)`

GetVlanOk returns a tuple with the Vlan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVlan

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) SetVlan(v DevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan)`

SetVlan sets Vlan field to given value.

### HasVlan

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlink) HasVlan() bool`

HasVlan returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


