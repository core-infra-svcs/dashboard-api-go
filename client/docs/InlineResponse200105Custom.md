# InlineResponse200105Custom

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Protocol** | **string** | Protocol. DNS-based custom rules are not supported on Secure Router networks. | 
**Destination** | **string** | Destination address; hostname required for DNS, IPv4 otherwise. | 
**Port** | **string** | Destination port. | 
**Source** | Pointer to [**InlineResponse200105Source**](InlineResponse200105Source.md) |  | [optional] 

## Methods

### NewInlineResponse200105Custom

`func NewInlineResponse200105Custom(protocol string, destination string, port string, ) *InlineResponse200105Custom`

NewInlineResponse200105Custom instantiates a new InlineResponse200105Custom object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200105CustomWithDefaults

`func NewInlineResponse200105CustomWithDefaults() *InlineResponse200105Custom`

NewInlineResponse200105CustomWithDefaults instantiates a new InlineResponse200105Custom object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProtocol

`func (o *InlineResponse200105Custom) GetProtocol() string`

GetProtocol returns the Protocol field if non-nil, zero value otherwise.

### GetProtocolOk

`func (o *InlineResponse200105Custom) GetProtocolOk() (*string, bool)`

GetProtocolOk returns a tuple with the Protocol field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProtocol

`func (o *InlineResponse200105Custom) SetProtocol(v string)`

SetProtocol sets Protocol field to given value.


### GetDestination

`func (o *InlineResponse200105Custom) GetDestination() string`

GetDestination returns the Destination field if non-nil, zero value otherwise.

### GetDestinationOk

`func (o *InlineResponse200105Custom) GetDestinationOk() (*string, bool)`

GetDestinationOk returns a tuple with the Destination field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestination

`func (o *InlineResponse200105Custom) SetDestination(v string)`

SetDestination sets Destination field to given value.


### GetPort

`func (o *InlineResponse200105Custom) GetPort() string`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *InlineResponse200105Custom) GetPortOk() (*string, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *InlineResponse200105Custom) SetPort(v string)`

SetPort sets Port field to given value.


### GetSource

`func (o *InlineResponse200105Custom) GetSource() InlineResponse200105Source`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *InlineResponse200105Custom) GetSourceOk() (*InlineResponse200105Source, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *InlineResponse200105Custom) SetSource(v InlineResponse200105Source)`

SetSource sets Source field to given value.

### HasSource

`func (o *InlineResponse200105Custom) HasSource() bool`

HasSource returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


