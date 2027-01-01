# InlineResponse20049Ports

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Lldp** | Pointer to [**InlineResponse20049Lldp**](InlineResponse20049Lldp.md) |  | [optional] 
**Cdp** | Pointer to [**InlineResponse20049Cdp**](InlineResponse20049Cdp.md) |  | [optional] 
**DeviceMac** | Pointer to **string** | MAC address for the device | [optional] 
**Device** | Pointer to [**InlineResponse20049Device**](InlineResponse20049Device.md) |  | [optional] 

## Methods

### NewInlineResponse20049Ports

`func NewInlineResponse20049Ports() *InlineResponse20049Ports`

NewInlineResponse20049Ports instantiates a new InlineResponse20049Ports object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse20049PortsWithDefaults

`func NewInlineResponse20049PortsWithDefaults() *InlineResponse20049Ports`

NewInlineResponse20049PortsWithDefaults instantiates a new InlineResponse20049Ports object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLldp

`func (o *InlineResponse20049Ports) GetLldp() InlineResponse20049Lldp`

GetLldp returns the Lldp field if non-nil, zero value otherwise.

### GetLldpOk

`func (o *InlineResponse20049Ports) GetLldpOk() (*InlineResponse20049Lldp, bool)`

GetLldpOk returns a tuple with the Lldp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLldp

`func (o *InlineResponse20049Ports) SetLldp(v InlineResponse20049Lldp)`

SetLldp sets Lldp field to given value.

### HasLldp

`func (o *InlineResponse20049Ports) HasLldp() bool`

HasLldp returns a boolean if a field has been set.

### GetCdp

`func (o *InlineResponse20049Ports) GetCdp() InlineResponse20049Cdp`

GetCdp returns the Cdp field if non-nil, zero value otherwise.

### GetCdpOk

`func (o *InlineResponse20049Ports) GetCdpOk() (*InlineResponse20049Cdp, bool)`

GetCdpOk returns a tuple with the Cdp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCdp

`func (o *InlineResponse20049Ports) SetCdp(v InlineResponse20049Cdp)`

SetCdp sets Cdp field to given value.

### HasCdp

`func (o *InlineResponse20049Ports) HasCdp() bool`

HasCdp returns a boolean if a field has been set.

### GetDeviceMac

`func (o *InlineResponse20049Ports) GetDeviceMac() string`

GetDeviceMac returns the DeviceMac field if non-nil, zero value otherwise.

### GetDeviceMacOk

`func (o *InlineResponse20049Ports) GetDeviceMacOk() (*string, bool)`

GetDeviceMacOk returns a tuple with the DeviceMac field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceMac

`func (o *InlineResponse20049Ports) SetDeviceMac(v string)`

SetDeviceMac sets DeviceMac field to given value.

### HasDeviceMac

`func (o *InlineResponse20049Ports) HasDeviceMac() bool`

HasDeviceMac returns a boolean if a field has been set.

### GetDevice

`func (o *InlineResponse20049Ports) GetDevice() InlineResponse20049Device`

GetDevice returns the Device field if non-nil, zero value otherwise.

### GetDeviceOk

`func (o *InlineResponse20049Ports) GetDeviceOk() (*InlineResponse20049Device, bool)`

GetDeviceOk returns a tuple with the Device field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevice

`func (o *InlineResponse20049Ports) SetDevice(v InlineResponse20049Device)`

SetDevice sets Device field to given value.

### HasDevice

`func (o *InlineResponse20049Ports) HasDevice() bool`

HasDevice returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


