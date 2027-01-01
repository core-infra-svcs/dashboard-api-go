# InlineObject70

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **NullableString** | User-friendly name for the L3 interface | [optional] 
**Port** | Pointer to [**NullableNetworksNetworkIdApplianceInterfacesL3InterfaceIdPort**](NetworksNetworkIdApplianceInterfacesL3InterfaceIdPort.md) |  | [optional] 
**Ipv4** | Pointer to [**InlineResponse20118Ipv4**](InlineResponse20118Ipv4.md) |  | [optional] 

## Methods

### NewInlineObject70

`func NewInlineObject70() *InlineObject70`

NewInlineObject70 instantiates a new InlineObject70 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineObject70WithDefaults

`func NewInlineObject70WithDefaults() *InlineObject70`

NewInlineObject70WithDefaults instantiates a new InlineObject70 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *InlineObject70) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineObject70) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineObject70) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *InlineObject70) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *InlineObject70) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *InlineObject70) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetPort

`func (o *InlineObject70) GetPort() NetworksNetworkIdApplianceInterfacesL3InterfaceIdPort`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *InlineObject70) GetPortOk() (*NetworksNetworkIdApplianceInterfacesL3InterfaceIdPort, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *InlineObject70) SetPort(v NetworksNetworkIdApplianceInterfacesL3InterfaceIdPort)`

SetPort sets Port field to given value.

### HasPort

`func (o *InlineObject70) HasPort() bool`

HasPort returns a boolean if a field has been set.

### SetPortNil

`func (o *InlineObject70) SetPortNil(b bool)`

 SetPortNil sets the value for Port to be an explicit nil

### UnsetPort
`func (o *InlineObject70) UnsetPort()`

UnsetPort ensures that no value is present for Port, not even an explicit nil
### GetIpv4

`func (o *InlineObject70) GetIpv4() InlineResponse20118Ipv4`

GetIpv4 returns the Ipv4 field if non-nil, zero value otherwise.

### GetIpv4Ok

`func (o *InlineObject70) GetIpv4Ok() (*InlineResponse20118Ipv4, bool)`

GetIpv4Ok returns a tuple with the Ipv4 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIpv4

`func (o *InlineObject70) SetIpv4(v InlineResponse20118Ipv4)`

SetIpv4 sets Ipv4 field to given value.

### HasIpv4

`func (o *InlineObject70) HasIpv4() bool`

HasIpv4 returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


