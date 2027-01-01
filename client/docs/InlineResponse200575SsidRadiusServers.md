# InlineResponse200575SsidRadiusServers

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** | Unique identifier of the RADIUS server | [optional] 
**Address** | Pointer to **string** | The IP address or FQDN of the RADIUS server | [optional] 
**Name** | Pointer to **string** | Name of the RADIUS server | [optional] 
**Modes** | Pointer to [**[]InlineResponse200575SsidRadiusModes**](InlineResponse200575SsidRadiusModes.md) | Available server modes | [optional] 

## Methods

### NewInlineResponse200575SsidRadiusServers

`func NewInlineResponse200575SsidRadiusServers() *InlineResponse200575SsidRadiusServers`

NewInlineResponse200575SsidRadiusServers instantiates a new InlineResponse200575SsidRadiusServers object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200575SsidRadiusServersWithDefaults

`func NewInlineResponse200575SsidRadiusServersWithDefaults() *InlineResponse200575SsidRadiusServers`

NewInlineResponse200575SsidRadiusServersWithDefaults instantiates a new InlineResponse200575SsidRadiusServers object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *InlineResponse200575SsidRadiusServers) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *InlineResponse200575SsidRadiusServers) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *InlineResponse200575SsidRadiusServers) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *InlineResponse200575SsidRadiusServers) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAddress

`func (o *InlineResponse200575SsidRadiusServers) GetAddress() string`

GetAddress returns the Address field if non-nil, zero value otherwise.

### GetAddressOk

`func (o *InlineResponse200575SsidRadiusServers) GetAddressOk() (*string, bool)`

GetAddressOk returns a tuple with the Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddress

`func (o *InlineResponse200575SsidRadiusServers) SetAddress(v string)`

SetAddress sets Address field to given value.

### HasAddress

`func (o *InlineResponse200575SsidRadiusServers) HasAddress() bool`

HasAddress returns a boolean if a field has been set.

### GetName

`func (o *InlineResponse200575SsidRadiusServers) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineResponse200575SsidRadiusServers) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineResponse200575SsidRadiusServers) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *InlineResponse200575SsidRadiusServers) HasName() bool`

HasName returns a boolean if a field has been set.

### GetModes

`func (o *InlineResponse200575SsidRadiusServers) GetModes() []InlineResponse200575SsidRadiusModes`

GetModes returns the Modes field if non-nil, zero value otherwise.

### GetModesOk

`func (o *InlineResponse200575SsidRadiusServers) GetModesOk() (*[]InlineResponse200575SsidRadiusModes, bool)`

GetModesOk returns a tuple with the Modes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModes

`func (o *InlineResponse200575SsidRadiusServers) SetModes(v []InlineResponse200575SsidRadiusModes)`

SetModes sets Modes field to given value.

### HasModes

`func (o *InlineResponse200575SsidRadiusServers) HasModes() bool`

HasModes returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


