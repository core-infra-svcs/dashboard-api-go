# InlineResponse20045Entries

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** | The type of route defined | [optional] 
**Subnet** | Pointer to **string** | The subnet of the route in CIDR format | [optional] 
**NextHops** | Pointer to [**[]InlineResponse20045NextHops**](InlineResponse20045NextHops.md) | Ordered list of ECMP(Equal cost multiple path) next hops for the destination subnet | [optional] 
**IpVersion** | Pointer to **string** | The IP version of the route&#39; | [optional] 
**Vrf** | Pointer to [**InlineResponse20045Vrf**](InlineResponse20045Vrf.md) |  | [optional] 

## Methods

### NewInlineResponse20045Entries

`func NewInlineResponse20045Entries() *InlineResponse20045Entries`

NewInlineResponse20045Entries instantiates a new InlineResponse20045Entries object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse20045EntriesWithDefaults

`func NewInlineResponse20045EntriesWithDefaults() *InlineResponse20045Entries`

NewInlineResponse20045EntriesWithDefaults instantiates a new InlineResponse20045Entries object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *InlineResponse20045Entries) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *InlineResponse20045Entries) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *InlineResponse20045Entries) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *InlineResponse20045Entries) HasType() bool`

HasType returns a boolean if a field has been set.

### GetSubnet

`func (o *InlineResponse20045Entries) GetSubnet() string`

GetSubnet returns the Subnet field if non-nil, zero value otherwise.

### GetSubnetOk

`func (o *InlineResponse20045Entries) GetSubnetOk() (*string, bool)`

GetSubnetOk returns a tuple with the Subnet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubnet

`func (o *InlineResponse20045Entries) SetSubnet(v string)`

SetSubnet sets Subnet field to given value.

### HasSubnet

`func (o *InlineResponse20045Entries) HasSubnet() bool`

HasSubnet returns a boolean if a field has been set.

### GetNextHops

`func (o *InlineResponse20045Entries) GetNextHops() []InlineResponse20045NextHops`

GetNextHops returns the NextHops field if non-nil, zero value otherwise.

### GetNextHopsOk

`func (o *InlineResponse20045Entries) GetNextHopsOk() (*[]InlineResponse20045NextHops, bool)`

GetNextHopsOk returns a tuple with the NextHops field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextHops

`func (o *InlineResponse20045Entries) SetNextHops(v []InlineResponse20045NextHops)`

SetNextHops sets NextHops field to given value.

### HasNextHops

`func (o *InlineResponse20045Entries) HasNextHops() bool`

HasNextHops returns a boolean if a field has been set.

### GetIpVersion

`func (o *InlineResponse20045Entries) GetIpVersion() string`

GetIpVersion returns the IpVersion field if non-nil, zero value otherwise.

### GetIpVersionOk

`func (o *InlineResponse20045Entries) GetIpVersionOk() (*string, bool)`

GetIpVersionOk returns a tuple with the IpVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIpVersion

`func (o *InlineResponse20045Entries) SetIpVersion(v string)`

SetIpVersion sets IpVersion field to given value.

### HasIpVersion

`func (o *InlineResponse20045Entries) HasIpVersion() bool`

HasIpVersion returns a boolean if a field has been set.

### GetVrf

`func (o *InlineResponse20045Entries) GetVrf() InlineResponse20045Vrf`

GetVrf returns the Vrf field if non-nil, zero value otherwise.

### GetVrfOk

`func (o *InlineResponse20045Entries) GetVrfOk() (*InlineResponse20045Vrf, bool)`

GetVrfOk returns a tuple with the Vrf field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVrf

`func (o *InlineResponse20045Entries) SetVrf(v InlineResponse20045Vrf)`

SetVrf sets Vrf field to given value.

### HasVrf

`func (o *InlineResponse20045Entries) HasVrf() bool`

HasVrf returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


