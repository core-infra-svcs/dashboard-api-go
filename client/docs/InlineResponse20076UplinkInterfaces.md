# InlineResponse20076UplinkInterfaces

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | Interface name (wan1|wan2|wanN) | [optional] 
**Addresses** | Pointer to [**[]InlineResponse20076UplinkAddresses**](InlineResponse20076UplinkAddresses.md) | Addresses for this interface | [optional] 

## Methods

### NewInlineResponse20076UplinkInterfaces

`func NewInlineResponse20076UplinkInterfaces() *InlineResponse20076UplinkInterfaces`

NewInlineResponse20076UplinkInterfaces instantiates a new InlineResponse20076UplinkInterfaces object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse20076UplinkInterfacesWithDefaults

`func NewInlineResponse20076UplinkInterfacesWithDefaults() *InlineResponse20076UplinkInterfaces`

NewInlineResponse20076UplinkInterfacesWithDefaults instantiates a new InlineResponse20076UplinkInterfaces object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *InlineResponse20076UplinkInterfaces) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineResponse20076UplinkInterfaces) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineResponse20076UplinkInterfaces) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *InlineResponse20076UplinkInterfaces) HasName() bool`

HasName returns a boolean if a field has been set.

### GetAddresses

`func (o *InlineResponse20076UplinkInterfaces) GetAddresses() []InlineResponse20076UplinkAddresses`

GetAddresses returns the Addresses field if non-nil, zero value otherwise.

### GetAddressesOk

`func (o *InlineResponse20076UplinkInterfaces) GetAddressesOk() (*[]InlineResponse20076UplinkAddresses, bool)`

GetAddressesOk returns a tuple with the Addresses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddresses

`func (o *InlineResponse20076UplinkInterfaces) SetAddresses(v []InlineResponse20076UplinkAddresses)`

SetAddresses sets Addresses field to given value.

### HasAddresses

`func (o *InlineResponse20076UplinkInterfaces) HasAddresses() bool`

HasAddresses returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


