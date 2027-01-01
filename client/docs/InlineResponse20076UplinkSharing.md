# InlineResponse20076UplinkSharing

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | Pointer to **bool** | Enable uplink sharing | [optional] 
**VlanId** | Pointer to **NullableString** | Existing network VLAN ID used for uplink sharing on MX and Catalyst appliances. For Catalyst active-active HA, it extends the primary appliance&#39;s WAN to the secondary appliance. | [optional] 
**ByInterface** | Pointer to [**[]NetworksNetworkIdApplianceDevicesRedundancyUplinkSharingByInterface**](NetworksNetworkIdApplianceDevicesRedundancyUplinkSharingByInterface.md) | Per-interface sharing configuration | [optional] 

## Methods

### NewInlineResponse20076UplinkSharing

`func NewInlineResponse20076UplinkSharing() *InlineResponse20076UplinkSharing`

NewInlineResponse20076UplinkSharing instantiates a new InlineResponse20076UplinkSharing object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse20076UplinkSharingWithDefaults

`func NewInlineResponse20076UplinkSharingWithDefaults() *InlineResponse20076UplinkSharing`

NewInlineResponse20076UplinkSharingWithDefaults instantiates a new InlineResponse20076UplinkSharing object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *InlineResponse20076UplinkSharing) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *InlineResponse20076UplinkSharing) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *InlineResponse20076UplinkSharing) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *InlineResponse20076UplinkSharing) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetVlanId

`func (o *InlineResponse20076UplinkSharing) GetVlanId() string`

GetVlanId returns the VlanId field if non-nil, zero value otherwise.

### GetVlanIdOk

`func (o *InlineResponse20076UplinkSharing) GetVlanIdOk() (*string, bool)`

GetVlanIdOk returns a tuple with the VlanId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVlanId

`func (o *InlineResponse20076UplinkSharing) SetVlanId(v string)`

SetVlanId sets VlanId field to given value.

### HasVlanId

`func (o *InlineResponse20076UplinkSharing) HasVlanId() bool`

HasVlanId returns a boolean if a field has been set.

### SetVlanIdNil

`func (o *InlineResponse20076UplinkSharing) SetVlanIdNil(b bool)`

 SetVlanIdNil sets the value for VlanId to be an explicit nil

### UnsetVlanId
`func (o *InlineResponse20076UplinkSharing) UnsetVlanId()`

UnsetVlanId ensures that no value is present for VlanId, not even an explicit nil
### GetByInterface

`func (o *InlineResponse20076UplinkSharing) GetByInterface() []NetworksNetworkIdApplianceDevicesRedundancyUplinkSharingByInterface`

GetByInterface returns the ByInterface field if non-nil, zero value otherwise.

### GetByInterfaceOk

`func (o *InlineResponse20076UplinkSharing) GetByInterfaceOk() (*[]NetworksNetworkIdApplianceDevicesRedundancyUplinkSharingByInterface, bool)`

GetByInterfaceOk returns a tuple with the ByInterface field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByInterface

`func (o *InlineResponse20076UplinkSharing) SetByInterface(v []NetworksNetworkIdApplianceDevicesRedundancyUplinkSharingByInterface)`

SetByInterface sets ByInterface field to given value.

### HasByInterface

`func (o *InlineResponse20076UplinkSharing) HasByInterface() bool`

HasByInterface returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


