# InlineResponse20118

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InterfaceId** | Pointer to **string** | Interface ID | [optional] 
**Name** | Pointer to **NullableString** | User-friendly name for the L3 interface | [optional] 
**Ipv4** | Pointer to [**InlineResponse20118Ipv4**](InlineResponse20118Ipv4.md) |  | [optional] 
**Port** | Pointer to [**InlineResponse20118Port**](InlineResponse20118Port.md) |  | [optional] 

## Methods

### NewInlineResponse20118

`func NewInlineResponse20118() *InlineResponse20118`

NewInlineResponse20118 instantiates a new InlineResponse20118 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse20118WithDefaults

`func NewInlineResponse20118WithDefaults() *InlineResponse20118`

NewInlineResponse20118WithDefaults instantiates a new InlineResponse20118 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInterfaceId

`func (o *InlineResponse20118) GetInterfaceId() string`

GetInterfaceId returns the InterfaceId field if non-nil, zero value otherwise.

### GetInterfaceIdOk

`func (o *InlineResponse20118) GetInterfaceIdOk() (*string, bool)`

GetInterfaceIdOk returns a tuple with the InterfaceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInterfaceId

`func (o *InlineResponse20118) SetInterfaceId(v string)`

SetInterfaceId sets InterfaceId field to given value.

### HasInterfaceId

`func (o *InlineResponse20118) HasInterfaceId() bool`

HasInterfaceId returns a boolean if a field has been set.

### GetName

`func (o *InlineResponse20118) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineResponse20118) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineResponse20118) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *InlineResponse20118) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *InlineResponse20118) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *InlineResponse20118) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetIpv4

`func (o *InlineResponse20118) GetIpv4() InlineResponse20118Ipv4`

GetIpv4 returns the Ipv4 field if non-nil, zero value otherwise.

### GetIpv4Ok

`func (o *InlineResponse20118) GetIpv4Ok() (*InlineResponse20118Ipv4, bool)`

GetIpv4Ok returns a tuple with the Ipv4 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIpv4

`func (o *InlineResponse20118) SetIpv4(v InlineResponse20118Ipv4)`

SetIpv4 sets Ipv4 field to given value.

### HasIpv4

`func (o *InlineResponse20118) HasIpv4() bool`

HasIpv4 returns a boolean if a field has been set.

### GetPort

`func (o *InlineResponse20118) GetPort() InlineResponse20118Port`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *InlineResponse20118) GetPortOk() (*InlineResponse20118Port, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *InlineResponse20118) SetPort(v InlineResponse20118Port)`

SetPort sets Port field to given value.

### HasPort

`func (o *InlineResponse20118) HasPort() bool`

HasPort returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


