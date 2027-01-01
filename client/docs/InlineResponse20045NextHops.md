# InlineResponse20045NextHops

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Number** | Pointer to **int32** | The priority of the next hop starting from 0. Lower numbers indicate higher priority. | [optional] 
**Address** | Pointer to **string** | The IP address of the next hop | [optional] 
**Vlan** | Pointer to [**InlineResponse20045Vlan**](InlineResponse20045Vlan.md) |  | [optional] 
**Vpn** | Pointer to [**InlineResponse20045Vpn**](InlineResponse20045Vpn.md) |  | [optional] 

## Methods

### NewInlineResponse20045NextHops

`func NewInlineResponse20045NextHops() *InlineResponse20045NextHops`

NewInlineResponse20045NextHops instantiates a new InlineResponse20045NextHops object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse20045NextHopsWithDefaults

`func NewInlineResponse20045NextHopsWithDefaults() *InlineResponse20045NextHops`

NewInlineResponse20045NextHopsWithDefaults instantiates a new InlineResponse20045NextHops object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNumber

`func (o *InlineResponse20045NextHops) GetNumber() int32`

GetNumber returns the Number field if non-nil, zero value otherwise.

### GetNumberOk

`func (o *InlineResponse20045NextHops) GetNumberOk() (*int32, bool)`

GetNumberOk returns a tuple with the Number field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNumber

`func (o *InlineResponse20045NextHops) SetNumber(v int32)`

SetNumber sets Number field to given value.

### HasNumber

`func (o *InlineResponse20045NextHops) HasNumber() bool`

HasNumber returns a boolean if a field has been set.

### GetAddress

`func (o *InlineResponse20045NextHops) GetAddress() string`

GetAddress returns the Address field if non-nil, zero value otherwise.

### GetAddressOk

`func (o *InlineResponse20045NextHops) GetAddressOk() (*string, bool)`

GetAddressOk returns a tuple with the Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddress

`func (o *InlineResponse20045NextHops) SetAddress(v string)`

SetAddress sets Address field to given value.

### HasAddress

`func (o *InlineResponse20045NextHops) HasAddress() bool`

HasAddress returns a boolean if a field has been set.

### GetVlan

`func (o *InlineResponse20045NextHops) GetVlan() InlineResponse20045Vlan`

GetVlan returns the Vlan field if non-nil, zero value otherwise.

### GetVlanOk

`func (o *InlineResponse20045NextHops) GetVlanOk() (*InlineResponse20045Vlan, bool)`

GetVlanOk returns a tuple with the Vlan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVlan

`func (o *InlineResponse20045NextHops) SetVlan(v InlineResponse20045Vlan)`

SetVlan sets Vlan field to given value.

### HasVlan

`func (o *InlineResponse20045NextHops) HasVlan() bool`

HasVlan returns a boolean if a field has been set.

### GetVpn

`func (o *InlineResponse20045NextHops) GetVpn() InlineResponse20045Vpn`

GetVpn returns the Vpn field if non-nil, zero value otherwise.

### GetVpnOk

`func (o *InlineResponse20045NextHops) GetVpnOk() (*InlineResponse20045Vpn, bool)`

GetVpnOk returns a tuple with the Vpn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVpn

`func (o *InlineResponse20045NextHops) SetVpn(v InlineResponse20045Vpn)`

SetVpn sets Vpn field to given value.

### HasVpn

`func (o *InlineResponse20045NextHops) HasVpn() bool`

HasVpn returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


