# DevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NativeVlan** | Pointer to **string** | The native VLAN ID used by the Layer 3 VLAN subtype. The value must be a string VLAN ID in the 0-4094 range, must exist in the network, and must not be one of the Secure Router reserved or excluded VLAN IDs. | [optional] 
**AllowedVlans** | Pointer to **[]string** | The VLAN IDs and ranges used by the Layer 3 VLAN subtype. Each item must be a string VLAN ID or VLAN range, for example &#39;10&#39; or &#39;10-20&#39;. VLAN IDs must be in the 0-4094 range, must exist in the network, and must not include Secure Router reserved or excluded VLAN IDs. At least one VLAN ID or range is required. &#39;all&#39; is not accepted for Layer 3 VLAN subtype ports. No explicit maximum item count is enforced; the comma-separated allowed VLAN string must not exceed 224 characters. | [optional] 

## Methods

### NewDevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan

`func NewDevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan() *DevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan`

NewDevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan instantiates a new DevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDevicesSerialApplianceInterfacesPortsUpdateDownlinkVlanWithDefaults

`func NewDevicesSerialApplianceInterfacesPortsUpdateDownlinkVlanWithDefaults() *DevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan`

NewDevicesSerialApplianceInterfacesPortsUpdateDownlinkVlanWithDefaults instantiates a new DevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNativeVlan

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan) GetNativeVlan() string`

GetNativeVlan returns the NativeVlan field if non-nil, zero value otherwise.

### GetNativeVlanOk

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan) GetNativeVlanOk() (*string, bool)`

GetNativeVlanOk returns a tuple with the NativeVlan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNativeVlan

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan) SetNativeVlan(v string)`

SetNativeVlan sets NativeVlan field to given value.

### HasNativeVlan

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan) HasNativeVlan() bool`

HasNativeVlan returns a boolean if a field has been set.

### GetAllowedVlans

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan) GetAllowedVlans() []string`

GetAllowedVlans returns the AllowedVlans field if non-nil, zero value otherwise.

### GetAllowedVlansOk

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan) GetAllowedVlansOk() (*[]string, bool)`

GetAllowedVlansOk returns a tuple with the AllowedVlans field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowedVlans

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan) SetAllowedVlans(v []string)`

SetAllowedVlans sets AllowedVlans field to given value.

### HasAllowedVlans

`func (o *DevicesSerialApplianceInterfacesPortsUpdateDownlinkVlan) HasAllowedVlans() bool`

HasAllowedVlans returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


