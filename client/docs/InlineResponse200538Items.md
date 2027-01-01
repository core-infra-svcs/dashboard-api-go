# InlineResponse200538Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**StaticRouteId** | **string** | The identifier of a layer 3 static route | 
**Name** | **NullableString** | The name or description of the layer 3 static route; null when unnamed | 
**Subnet** | **string** | The IP address of the subnetwork specified in CIDR notation (ex. 1.2.3.0/24) | 
**NextHopIp** | **string** | IPv4 or IPv6 address of the next-hop router for this destination network | 
**ManagementNextHop** | **NullableString** | Fallback IPv4 or IPv6 next hop for management traffic; null in organization responses when unset | 
**IsDefaultUplinkRoute** | **NullableBool** | Whether this is a default uplink route; null in organization responses when unavailable | 
**Vrf** | [**InlineResponse200538Vrf**](InlineResponse200538Vrf.md) |  | 
**AdvertiseViaOspf** | **bool** | Whether the static route is advertised via OSPF | 
**PreferOverOspfRoutes** | **bool** | Whether the static route is preferred over OSPF routes | 
**NetworkId** | **string** | Network ID | 
**Serial** | **NullableString** | Device serial when the static route is owned by a switch. Null for a switch stack. | 
**SwitchStackId** | **NullableString** | Switch stack ID when the static route is owned by a switch stack. Null for a standalone switch. | 

## Methods

### NewInlineResponse200538Items

`func NewInlineResponse200538Items(staticRouteId string, name NullableString, subnet string, nextHopIp string, managementNextHop NullableString, isDefaultUplinkRoute NullableBool, vrf InlineResponse200538Vrf, advertiseViaOspf bool, preferOverOspfRoutes bool, networkId string, serial NullableString, switchStackId NullableString, ) *InlineResponse200538Items`

NewInlineResponse200538Items instantiates a new InlineResponse200538Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200538ItemsWithDefaults

`func NewInlineResponse200538ItemsWithDefaults() *InlineResponse200538Items`

NewInlineResponse200538ItemsWithDefaults instantiates a new InlineResponse200538Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStaticRouteId

`func (o *InlineResponse200538Items) GetStaticRouteId() string`

GetStaticRouteId returns the StaticRouteId field if non-nil, zero value otherwise.

### GetStaticRouteIdOk

`func (o *InlineResponse200538Items) GetStaticRouteIdOk() (*string, bool)`

GetStaticRouteIdOk returns a tuple with the StaticRouteId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStaticRouteId

`func (o *InlineResponse200538Items) SetStaticRouteId(v string)`

SetStaticRouteId sets StaticRouteId field to given value.


### GetName

`func (o *InlineResponse200538Items) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineResponse200538Items) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineResponse200538Items) SetName(v string)`

SetName sets Name field to given value.


### SetNameNil

`func (o *InlineResponse200538Items) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *InlineResponse200538Items) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetSubnet

`func (o *InlineResponse200538Items) GetSubnet() string`

GetSubnet returns the Subnet field if non-nil, zero value otherwise.

### GetSubnetOk

`func (o *InlineResponse200538Items) GetSubnetOk() (*string, bool)`

GetSubnetOk returns a tuple with the Subnet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubnet

`func (o *InlineResponse200538Items) SetSubnet(v string)`

SetSubnet sets Subnet field to given value.


### GetNextHopIp

`func (o *InlineResponse200538Items) GetNextHopIp() string`

GetNextHopIp returns the NextHopIp field if non-nil, zero value otherwise.

### GetNextHopIpOk

`func (o *InlineResponse200538Items) GetNextHopIpOk() (*string, bool)`

GetNextHopIpOk returns a tuple with the NextHopIp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextHopIp

`func (o *InlineResponse200538Items) SetNextHopIp(v string)`

SetNextHopIp sets NextHopIp field to given value.


### GetManagementNextHop

`func (o *InlineResponse200538Items) GetManagementNextHop() string`

GetManagementNextHop returns the ManagementNextHop field if non-nil, zero value otherwise.

### GetManagementNextHopOk

`func (o *InlineResponse200538Items) GetManagementNextHopOk() (*string, bool)`

GetManagementNextHopOk returns a tuple with the ManagementNextHop field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagementNextHop

`func (o *InlineResponse200538Items) SetManagementNextHop(v string)`

SetManagementNextHop sets ManagementNextHop field to given value.


### SetManagementNextHopNil

`func (o *InlineResponse200538Items) SetManagementNextHopNil(b bool)`

 SetManagementNextHopNil sets the value for ManagementNextHop to be an explicit nil

### UnsetManagementNextHop
`func (o *InlineResponse200538Items) UnsetManagementNextHop()`

UnsetManagementNextHop ensures that no value is present for ManagementNextHop, not even an explicit nil
### GetIsDefaultUplinkRoute

`func (o *InlineResponse200538Items) GetIsDefaultUplinkRoute() bool`

GetIsDefaultUplinkRoute returns the IsDefaultUplinkRoute field if non-nil, zero value otherwise.

### GetIsDefaultUplinkRouteOk

`func (o *InlineResponse200538Items) GetIsDefaultUplinkRouteOk() (*bool, bool)`

GetIsDefaultUplinkRouteOk returns a tuple with the IsDefaultUplinkRoute field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsDefaultUplinkRoute

`func (o *InlineResponse200538Items) SetIsDefaultUplinkRoute(v bool)`

SetIsDefaultUplinkRoute sets IsDefaultUplinkRoute field to given value.


### SetIsDefaultUplinkRouteNil

`func (o *InlineResponse200538Items) SetIsDefaultUplinkRouteNil(b bool)`

 SetIsDefaultUplinkRouteNil sets the value for IsDefaultUplinkRoute to be an explicit nil

### UnsetIsDefaultUplinkRoute
`func (o *InlineResponse200538Items) UnsetIsDefaultUplinkRoute()`

UnsetIsDefaultUplinkRoute ensures that no value is present for IsDefaultUplinkRoute, not even an explicit nil
### GetVrf

`func (o *InlineResponse200538Items) GetVrf() InlineResponse200538Vrf`

GetVrf returns the Vrf field if non-nil, zero value otherwise.

### GetVrfOk

`func (o *InlineResponse200538Items) GetVrfOk() (*InlineResponse200538Vrf, bool)`

GetVrfOk returns a tuple with the Vrf field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVrf

`func (o *InlineResponse200538Items) SetVrf(v InlineResponse200538Vrf)`

SetVrf sets Vrf field to given value.


### GetAdvertiseViaOspf

`func (o *InlineResponse200538Items) GetAdvertiseViaOspf() bool`

GetAdvertiseViaOspf returns the AdvertiseViaOspf field if non-nil, zero value otherwise.

### GetAdvertiseViaOspfOk

`func (o *InlineResponse200538Items) GetAdvertiseViaOspfOk() (*bool, bool)`

GetAdvertiseViaOspfOk returns a tuple with the AdvertiseViaOspf field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdvertiseViaOspf

`func (o *InlineResponse200538Items) SetAdvertiseViaOspf(v bool)`

SetAdvertiseViaOspf sets AdvertiseViaOspf field to given value.


### GetPreferOverOspfRoutes

`func (o *InlineResponse200538Items) GetPreferOverOspfRoutes() bool`

GetPreferOverOspfRoutes returns the PreferOverOspfRoutes field if non-nil, zero value otherwise.

### GetPreferOverOspfRoutesOk

`func (o *InlineResponse200538Items) GetPreferOverOspfRoutesOk() (*bool, bool)`

GetPreferOverOspfRoutesOk returns a tuple with the PreferOverOspfRoutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreferOverOspfRoutes

`func (o *InlineResponse200538Items) SetPreferOverOspfRoutes(v bool)`

SetPreferOverOspfRoutes sets PreferOverOspfRoutes field to given value.


### GetNetworkId

`func (o *InlineResponse200538Items) GetNetworkId() string`

GetNetworkId returns the NetworkId field if non-nil, zero value otherwise.

### GetNetworkIdOk

`func (o *InlineResponse200538Items) GetNetworkIdOk() (*string, bool)`

GetNetworkIdOk returns a tuple with the NetworkId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkId

`func (o *InlineResponse200538Items) SetNetworkId(v string)`

SetNetworkId sets NetworkId field to given value.


### GetSerial

`func (o *InlineResponse200538Items) GetSerial() string`

GetSerial returns the Serial field if non-nil, zero value otherwise.

### GetSerialOk

`func (o *InlineResponse200538Items) GetSerialOk() (*string, bool)`

GetSerialOk returns a tuple with the Serial field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSerial

`func (o *InlineResponse200538Items) SetSerial(v string)`

SetSerial sets Serial field to given value.


### SetSerialNil

`func (o *InlineResponse200538Items) SetSerialNil(b bool)`

 SetSerialNil sets the value for Serial to be an explicit nil

### UnsetSerial
`func (o *InlineResponse200538Items) UnsetSerial()`

UnsetSerial ensures that no value is present for Serial, not even an explicit nil
### GetSwitchStackId

`func (o *InlineResponse200538Items) GetSwitchStackId() string`

GetSwitchStackId returns the SwitchStackId field if non-nil, zero value otherwise.

### GetSwitchStackIdOk

`func (o *InlineResponse200538Items) GetSwitchStackIdOk() (*string, bool)`

GetSwitchStackIdOk returns a tuple with the SwitchStackId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSwitchStackId

`func (o *InlineResponse200538Items) SetSwitchStackId(v string)`

SetSwitchStackId sets SwitchStackId field to given value.


### SetSwitchStackIdNil

`func (o *InlineResponse200538Items) SetSwitchStackIdNil(b bool)`

 SetSwitchStackIdNil sets the value for SwitchStackId to be an explicit nil

### UnsetSwitchStackId
`func (o *InlineResponse200538Items) UnsetSwitchStackId()`

UnsetSwitchStackId ensures that no value is present for SwitchStackId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


