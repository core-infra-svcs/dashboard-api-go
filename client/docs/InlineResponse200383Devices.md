# InlineResponse200383Devices

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Serial** | Pointer to **string** | Serial of the device | [optional] 
**MemberId** | Pointer to **string** | Member number assigned to the device within cluster - This is a read only attribute and cannot be altered using post/put operations | [optional] 
**Conversion** | [**InlineResponse200383Conversion**](InlineResponse200383Conversion.md) |  | 
**Uplinks** | Pointer to [**[]InlineResponse20120Uplinks1**](InlineResponse20120Uplinks1.md) | Uplink settings of the device | [optional] 
**Tunnels** | Pointer to [**[]InlineResponse20120Tunnels1**](InlineResponse20120Tunnels1.md) | Tunnel settings of the device | [optional] 

## Methods

### NewInlineResponse200383Devices

`func NewInlineResponse200383Devices(conversion InlineResponse200383Conversion, ) *InlineResponse200383Devices`

NewInlineResponse200383Devices instantiates a new InlineResponse200383Devices object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200383DevicesWithDefaults

`func NewInlineResponse200383DevicesWithDefaults() *InlineResponse200383Devices`

NewInlineResponse200383DevicesWithDefaults instantiates a new InlineResponse200383Devices object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSerial

`func (o *InlineResponse200383Devices) GetSerial() string`

GetSerial returns the Serial field if non-nil, zero value otherwise.

### GetSerialOk

`func (o *InlineResponse200383Devices) GetSerialOk() (*string, bool)`

GetSerialOk returns a tuple with the Serial field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSerial

`func (o *InlineResponse200383Devices) SetSerial(v string)`

SetSerial sets Serial field to given value.

### HasSerial

`func (o *InlineResponse200383Devices) HasSerial() bool`

HasSerial returns a boolean if a field has been set.

### GetMemberId

`func (o *InlineResponse200383Devices) GetMemberId() string`

GetMemberId returns the MemberId field if non-nil, zero value otherwise.

### GetMemberIdOk

`func (o *InlineResponse200383Devices) GetMemberIdOk() (*string, bool)`

GetMemberIdOk returns a tuple with the MemberId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemberId

`func (o *InlineResponse200383Devices) SetMemberId(v string)`

SetMemberId sets MemberId field to given value.

### HasMemberId

`func (o *InlineResponse200383Devices) HasMemberId() bool`

HasMemberId returns a boolean if a field has been set.

### GetConversion

`func (o *InlineResponse200383Devices) GetConversion() InlineResponse200383Conversion`

GetConversion returns the Conversion field if non-nil, zero value otherwise.

### GetConversionOk

`func (o *InlineResponse200383Devices) GetConversionOk() (*InlineResponse200383Conversion, bool)`

GetConversionOk returns a tuple with the Conversion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConversion

`func (o *InlineResponse200383Devices) SetConversion(v InlineResponse200383Conversion)`

SetConversion sets Conversion field to given value.


### GetUplinks

`func (o *InlineResponse200383Devices) GetUplinks() []InlineResponse20120Uplinks1`

GetUplinks returns the Uplinks field if non-nil, zero value otherwise.

### GetUplinksOk

`func (o *InlineResponse200383Devices) GetUplinksOk() (*[]InlineResponse20120Uplinks1, bool)`

GetUplinksOk returns a tuple with the Uplinks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUplinks

`func (o *InlineResponse200383Devices) SetUplinks(v []InlineResponse20120Uplinks1)`

SetUplinks sets Uplinks field to given value.

### HasUplinks

`func (o *InlineResponse200383Devices) HasUplinks() bool`

HasUplinks returns a boolean if a field has been set.

### GetTunnels

`func (o *InlineResponse200383Devices) GetTunnels() []InlineResponse20120Tunnels1`

GetTunnels returns the Tunnels field if non-nil, zero value otherwise.

### GetTunnelsOk

`func (o *InlineResponse200383Devices) GetTunnelsOk() (*[]InlineResponse20120Tunnels1, bool)`

GetTunnelsOk returns a tuple with the Tunnels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTunnels

`func (o *InlineResponse200383Devices) SetTunnels(v []InlineResponse20120Tunnels1)`

SetTunnels sets Tunnels field to given value.

### HasTunnels

`func (o *InlineResponse200383Devices) HasTunnels() bool`

HasTunnels returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


