# InlineResponse20076Uplink

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Mode** | Pointer to **NullableString** | Uplink mode (public|virtual); null is required for Catalyst active-active HA | [optional] 
**Interfaces** | Pointer to [**[]InlineResponse20076UplinkInterfaces**](InlineResponse20076UplinkInterfaces.md) | List of WAN interfaces | [optional] 
**Sharing** | Pointer to [**InlineResponse20076UplinkSharing**](InlineResponse20076UplinkSharing.md) |  | [optional] 

## Methods

### NewInlineResponse20076Uplink

`func NewInlineResponse20076Uplink() *InlineResponse20076Uplink`

NewInlineResponse20076Uplink instantiates a new InlineResponse20076Uplink object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse20076UplinkWithDefaults

`func NewInlineResponse20076UplinkWithDefaults() *InlineResponse20076Uplink`

NewInlineResponse20076UplinkWithDefaults instantiates a new InlineResponse20076Uplink object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMode

`func (o *InlineResponse20076Uplink) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *InlineResponse20076Uplink) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *InlineResponse20076Uplink) SetMode(v string)`

SetMode sets Mode field to given value.

### HasMode

`func (o *InlineResponse20076Uplink) HasMode() bool`

HasMode returns a boolean if a field has been set.

### SetModeNil

`func (o *InlineResponse20076Uplink) SetModeNil(b bool)`

 SetModeNil sets the value for Mode to be an explicit nil

### UnsetMode
`func (o *InlineResponse20076Uplink) UnsetMode()`

UnsetMode ensures that no value is present for Mode, not even an explicit nil
### GetInterfaces

`func (o *InlineResponse20076Uplink) GetInterfaces() []InlineResponse20076UplinkInterfaces`

GetInterfaces returns the Interfaces field if non-nil, zero value otherwise.

### GetInterfacesOk

`func (o *InlineResponse20076Uplink) GetInterfacesOk() (*[]InlineResponse20076UplinkInterfaces, bool)`

GetInterfacesOk returns a tuple with the Interfaces field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInterfaces

`func (o *InlineResponse20076Uplink) SetInterfaces(v []InlineResponse20076UplinkInterfaces)`

SetInterfaces sets Interfaces field to given value.

### HasInterfaces

`func (o *InlineResponse20076Uplink) HasInterfaces() bool`

HasInterfaces returns a boolean if a field has been set.

### GetSharing

`func (o *InlineResponse20076Uplink) GetSharing() InlineResponse20076UplinkSharing`

GetSharing returns the Sharing field if non-nil, zero value otherwise.

### GetSharingOk

`func (o *InlineResponse20076Uplink) GetSharingOk() (*InlineResponse20076UplinkSharing, bool)`

GetSharingOk returns a tuple with the Sharing field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSharing

`func (o *InlineResponse20076Uplink) SetSharing(v InlineResponse20076UplinkSharing)`

SetSharing sets Sharing field to given value.

### HasSharing

`func (o *InlineResponse20076Uplink) HasSharing() bool`

HasSharing returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


