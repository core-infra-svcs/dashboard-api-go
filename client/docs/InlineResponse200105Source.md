# InlineResponse200105Source

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Cidr** | Pointer to **string** | IP address of the source in CIDR format. Returned when the rule source uses CIDR. | [optional] 
**Port** | Pointer to **string** | Port for the source | [optional] 
**VlanId** | Pointer to **string** | VLAN ID for the source of the rule. Returned when the rule source uses VLAN. | [optional] 

## Methods

### NewInlineResponse200105Source

`func NewInlineResponse200105Source() *InlineResponse200105Source`

NewInlineResponse200105Source instantiates a new InlineResponse200105Source object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200105SourceWithDefaults

`func NewInlineResponse200105SourceWithDefaults() *InlineResponse200105Source`

NewInlineResponse200105SourceWithDefaults instantiates a new InlineResponse200105Source object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCidr

`func (o *InlineResponse200105Source) GetCidr() string`

GetCidr returns the Cidr field if non-nil, zero value otherwise.

### GetCidrOk

`func (o *InlineResponse200105Source) GetCidrOk() (*string, bool)`

GetCidrOk returns a tuple with the Cidr field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCidr

`func (o *InlineResponse200105Source) SetCidr(v string)`

SetCidr sets Cidr field to given value.

### HasCidr

`func (o *InlineResponse200105Source) HasCidr() bool`

HasCidr returns a boolean if a field has been set.

### GetPort

`func (o *InlineResponse200105Source) GetPort() string`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *InlineResponse200105Source) GetPortOk() (*string, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *InlineResponse200105Source) SetPort(v string)`

SetPort sets Port field to given value.

### HasPort

`func (o *InlineResponse200105Source) HasPort() bool`

HasPort returns a boolean if a field has been set.

### GetVlanId

`func (o *InlineResponse200105Source) GetVlanId() string`

GetVlanId returns the VlanId field if non-nil, zero value otherwise.

### GetVlanIdOk

`func (o *InlineResponse200105Source) GetVlanIdOk() (*string, bool)`

GetVlanIdOk returns a tuple with the VlanId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVlanId

`func (o *InlineResponse200105Source) SetVlanId(v string)`

SetVlanId sets VlanId field to given value.

### HasVlanId

`func (o *InlineResponse200105Source) HasVlanId() bool`

HasVlanId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


