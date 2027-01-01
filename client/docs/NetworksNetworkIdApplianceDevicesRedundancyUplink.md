# NetworksNetworkIdApplianceDevicesRedundancyUplink

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Mode** | Pointer to **NullableString** | Uplink mode (public|virtual); null is required for Catalyst active-active HA | [optional] 
**Interfaces** | Pointer to [**[]NetworksNetworkIdApplianceDevicesRedundancyUplinkInterfaces**](NetworksNetworkIdApplianceDevicesRedundancyUplinkInterfaces.md) | Interfaces to configure | [optional] 
**Sharing** | Pointer to [**NetworksNetworkIdApplianceDevicesRedundancyUplinkSharing**](NetworksNetworkIdApplianceDevicesRedundancyUplinkSharing.md) |  | [optional] 

## Methods

### NewNetworksNetworkIdApplianceDevicesRedundancyUplink

`func NewNetworksNetworkIdApplianceDevicesRedundancyUplink() *NetworksNetworkIdApplianceDevicesRedundancyUplink`

NewNetworksNetworkIdApplianceDevicesRedundancyUplink instantiates a new NetworksNetworkIdApplianceDevicesRedundancyUplink object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNetworksNetworkIdApplianceDevicesRedundancyUplinkWithDefaults

`func NewNetworksNetworkIdApplianceDevicesRedundancyUplinkWithDefaults() *NetworksNetworkIdApplianceDevicesRedundancyUplink`

NewNetworksNetworkIdApplianceDevicesRedundancyUplinkWithDefaults instantiates a new NetworksNetworkIdApplianceDevicesRedundancyUplink object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMode

`func (o *NetworksNetworkIdApplianceDevicesRedundancyUplink) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *NetworksNetworkIdApplianceDevicesRedundancyUplink) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *NetworksNetworkIdApplianceDevicesRedundancyUplink) SetMode(v string)`

SetMode sets Mode field to given value.

### HasMode

`func (o *NetworksNetworkIdApplianceDevicesRedundancyUplink) HasMode() bool`

HasMode returns a boolean if a field has been set.

### SetModeNil

`func (o *NetworksNetworkIdApplianceDevicesRedundancyUplink) SetModeNil(b bool)`

 SetModeNil sets the value for Mode to be an explicit nil

### UnsetMode
`func (o *NetworksNetworkIdApplianceDevicesRedundancyUplink) UnsetMode()`

UnsetMode ensures that no value is present for Mode, not even an explicit nil
### GetInterfaces

`func (o *NetworksNetworkIdApplianceDevicesRedundancyUplink) GetInterfaces() []NetworksNetworkIdApplianceDevicesRedundancyUplinkInterfaces`

GetInterfaces returns the Interfaces field if non-nil, zero value otherwise.

### GetInterfacesOk

`func (o *NetworksNetworkIdApplianceDevicesRedundancyUplink) GetInterfacesOk() (*[]NetworksNetworkIdApplianceDevicesRedundancyUplinkInterfaces, bool)`

GetInterfacesOk returns a tuple with the Interfaces field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInterfaces

`func (o *NetworksNetworkIdApplianceDevicesRedundancyUplink) SetInterfaces(v []NetworksNetworkIdApplianceDevicesRedundancyUplinkInterfaces)`

SetInterfaces sets Interfaces field to given value.

### HasInterfaces

`func (o *NetworksNetworkIdApplianceDevicesRedundancyUplink) HasInterfaces() bool`

HasInterfaces returns a boolean if a field has been set.

### GetSharing

`func (o *NetworksNetworkIdApplianceDevicesRedundancyUplink) GetSharing() NetworksNetworkIdApplianceDevicesRedundancyUplinkSharing`

GetSharing returns the Sharing field if non-nil, zero value otherwise.

### GetSharingOk

`func (o *NetworksNetworkIdApplianceDevicesRedundancyUplink) GetSharingOk() (*NetworksNetworkIdApplianceDevicesRedundancyUplinkSharing, bool)`

GetSharingOk returns a tuple with the Sharing field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSharing

`func (o *NetworksNetworkIdApplianceDevicesRedundancyUplink) SetSharing(v NetworksNetworkIdApplianceDevicesRedundancyUplinkSharing)`

SetSharing sets Sharing field to given value.

### HasSharing

`func (o *NetworksNetworkIdApplianceDevicesRedundancyUplink) HasSharing() bool`

HasSharing returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


