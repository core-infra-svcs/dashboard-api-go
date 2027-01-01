# NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Protocol** | **string** | Protocol. DNS-based custom rules are not supported on Secure Router networks. | 
**Destination** | Pointer to **string** | Destination address; hostname required for DNS, IPv4 otherwise. | [optional] 
**Port** | Pointer to **string** | Destination port. | [optional] 
**Source** | Pointer to [**NetworksNetworkIdApplianceTrafficShapingVpnExclusionsSource**](NetworksNetworkIdApplianceTrafficShapingVpnExclusionsSource.md) |  | [optional] 

## Methods

### NewNetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom

`func NewNetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom(protocol string, ) *NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom`

NewNetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom instantiates a new NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustomWithDefaults

`func NewNetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustomWithDefaults() *NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom`

NewNetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustomWithDefaults instantiates a new NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProtocol

`func (o *NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom) GetProtocol() string`

GetProtocol returns the Protocol field if non-nil, zero value otherwise.

### GetProtocolOk

`func (o *NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom) GetProtocolOk() (*string, bool)`

GetProtocolOk returns a tuple with the Protocol field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProtocol

`func (o *NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom) SetProtocol(v string)`

SetProtocol sets Protocol field to given value.


### GetDestination

`func (o *NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom) GetDestination() string`

GetDestination returns the Destination field if non-nil, zero value otherwise.

### GetDestinationOk

`func (o *NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom) GetDestinationOk() (*string, bool)`

GetDestinationOk returns a tuple with the Destination field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestination

`func (o *NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom) SetDestination(v string)`

SetDestination sets Destination field to given value.

### HasDestination

`func (o *NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom) HasDestination() bool`

HasDestination returns a boolean if a field has been set.

### GetPort

`func (o *NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom) GetPort() string`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom) GetPortOk() (*string, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom) SetPort(v string)`

SetPort sets Port field to given value.

### HasPort

`func (o *NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom) HasPort() bool`

HasPort returns a boolean if a field has been set.

### GetSource

`func (o *NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom) GetSource() NetworksNetworkIdApplianceTrafficShapingVpnExclusionsSource`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom) GetSourceOk() (*NetworksNetworkIdApplianceTrafficShapingVpnExclusionsSource, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom) SetSource(v NetworksNetworkIdApplianceTrafficShapingVpnExclusionsSource)`

SetSource sets Source field to given value.

### HasSource

`func (o *NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom) HasSource() bool`

HasSource returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


