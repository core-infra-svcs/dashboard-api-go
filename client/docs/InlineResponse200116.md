# InlineResponse200116

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Mode** | Pointer to **string** | The site-to-site VPN mode. | [optional] 
**Hubs** | Pointer to [**[]InlineResponse200116Hubs**](InlineResponse200116Hubs.md) | The list of VPN hubs, in order of preference. | [optional] 
**Subnets** | Pointer to [**[]InlineResponse200116Subnets**](InlineResponse200116Subnets.md) | The list of local VPN subnets and their VPN presence. VLAN entries include vlanId and subnetting where applicable. When the corresponding NFO is enabled, NAT settings are returned for every VLAN; non-VLAN entries omit vlanId, subnetting, and nat.legacy. | [optional] 
**Sgt** | Pointer to [**InlineResponse200116Sgt**](InlineResponse200116Sgt.md) |  | [optional] 
**Subnet** | Pointer to [**InlineResponse200116Subnet**](InlineResponse200116Subnet.md) |  | [optional] 
**HostTranslations** | Pointer to [**[]InlineResponse200116HostTranslations**](InlineResponse200116HostTranslations.md) | The list of VPN host translations. Host translations are supported starting from MX firmware version 26.1.2 | [optional] 
**NatTraversal** | Pointer to [**InlineResponse200116NatTraversal**](InlineResponse200116NatTraversal.md) |  | [optional] 

## Methods

### NewInlineResponse200116

`func NewInlineResponse200116() *InlineResponse200116`

NewInlineResponse200116 instantiates a new InlineResponse200116 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200116WithDefaults

`func NewInlineResponse200116WithDefaults() *InlineResponse200116`

NewInlineResponse200116WithDefaults instantiates a new InlineResponse200116 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMode

`func (o *InlineResponse200116) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *InlineResponse200116) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *InlineResponse200116) SetMode(v string)`

SetMode sets Mode field to given value.

### HasMode

`func (o *InlineResponse200116) HasMode() bool`

HasMode returns a boolean if a field has been set.

### GetHubs

`func (o *InlineResponse200116) GetHubs() []InlineResponse200116Hubs`

GetHubs returns the Hubs field if non-nil, zero value otherwise.

### GetHubsOk

`func (o *InlineResponse200116) GetHubsOk() (*[]InlineResponse200116Hubs, bool)`

GetHubsOk returns a tuple with the Hubs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHubs

`func (o *InlineResponse200116) SetHubs(v []InlineResponse200116Hubs)`

SetHubs sets Hubs field to given value.

### HasHubs

`func (o *InlineResponse200116) HasHubs() bool`

HasHubs returns a boolean if a field has been set.

### GetSubnets

`func (o *InlineResponse200116) GetSubnets() []InlineResponse200116Subnets`

GetSubnets returns the Subnets field if non-nil, zero value otherwise.

### GetSubnetsOk

`func (o *InlineResponse200116) GetSubnetsOk() (*[]InlineResponse200116Subnets, bool)`

GetSubnetsOk returns a tuple with the Subnets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubnets

`func (o *InlineResponse200116) SetSubnets(v []InlineResponse200116Subnets)`

SetSubnets sets Subnets field to given value.

### HasSubnets

`func (o *InlineResponse200116) HasSubnets() bool`

HasSubnets returns a boolean if a field has been set.

### GetSgt

`func (o *InlineResponse200116) GetSgt() InlineResponse200116Sgt`

GetSgt returns the Sgt field if non-nil, zero value otherwise.

### GetSgtOk

`func (o *InlineResponse200116) GetSgtOk() (*InlineResponse200116Sgt, bool)`

GetSgtOk returns a tuple with the Sgt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSgt

`func (o *InlineResponse200116) SetSgt(v InlineResponse200116Sgt)`

SetSgt sets Sgt field to given value.

### HasSgt

`func (o *InlineResponse200116) HasSgt() bool`

HasSgt returns a boolean if a field has been set.

### GetSubnet

`func (o *InlineResponse200116) GetSubnet() InlineResponse200116Subnet`

GetSubnet returns the Subnet field if non-nil, zero value otherwise.

### GetSubnetOk

`func (o *InlineResponse200116) GetSubnetOk() (*InlineResponse200116Subnet, bool)`

GetSubnetOk returns a tuple with the Subnet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubnet

`func (o *InlineResponse200116) SetSubnet(v InlineResponse200116Subnet)`

SetSubnet sets Subnet field to given value.

### HasSubnet

`func (o *InlineResponse200116) HasSubnet() bool`

HasSubnet returns a boolean if a field has been set.

### GetHostTranslations

`func (o *InlineResponse200116) GetHostTranslations() []InlineResponse200116HostTranslations`

GetHostTranslations returns the HostTranslations field if non-nil, zero value otherwise.

### GetHostTranslationsOk

`func (o *InlineResponse200116) GetHostTranslationsOk() (*[]InlineResponse200116HostTranslations, bool)`

GetHostTranslationsOk returns a tuple with the HostTranslations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHostTranslations

`func (o *InlineResponse200116) SetHostTranslations(v []InlineResponse200116HostTranslations)`

SetHostTranslations sets HostTranslations field to given value.

### HasHostTranslations

`func (o *InlineResponse200116) HasHostTranslations() bool`

HasHostTranslations returns a boolean if a field has been set.

### GetNatTraversal

`func (o *InlineResponse200116) GetNatTraversal() InlineResponse200116NatTraversal`

GetNatTraversal returns the NatTraversal field if non-nil, zero value otherwise.

### GetNatTraversalOk

`func (o *InlineResponse200116) GetNatTraversalOk() (*InlineResponse200116NatTraversal, bool)`

GetNatTraversalOk returns a tuple with the NatTraversal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNatTraversal

`func (o *InlineResponse200116) SetNatTraversal(v InlineResponse200116NatTraversal)`

SetNatTraversal sets NatTraversal field to given value.

### HasNatTraversal

`func (o *InlineResponse200116) HasNatTraversal() bool`

HasNatTraversal returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


