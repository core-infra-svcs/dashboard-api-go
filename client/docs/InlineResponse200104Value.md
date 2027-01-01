# InlineResponse200104Value

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Protocol** | Pointer to **string** | Protocol of &#39;custom&#39; type traffic filter. Must be one of: &#39;tcp&#39;, &#39;udp&#39;, &#39;icmp6&#39; or &#39;any&#39; | [optional] 
**Source** | [**InlineResponse200104ValueSource**](InlineResponse200104ValueSource.md) |  | 
**Destination** | [**InlineResponse200104ValueDestination**](InlineResponse200104ValueDestination.md) |  | 

## Methods

### NewInlineResponse200104Value

`func NewInlineResponse200104Value(source InlineResponse200104ValueSource, destination InlineResponse200104ValueDestination, ) *InlineResponse200104Value`

NewInlineResponse200104Value instantiates a new InlineResponse200104Value object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200104ValueWithDefaults

`func NewInlineResponse200104ValueWithDefaults() *InlineResponse200104Value`

NewInlineResponse200104ValueWithDefaults instantiates a new InlineResponse200104Value object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProtocol

`func (o *InlineResponse200104Value) GetProtocol() string`

GetProtocol returns the Protocol field if non-nil, zero value otherwise.

### GetProtocolOk

`func (o *InlineResponse200104Value) GetProtocolOk() (*string, bool)`

GetProtocolOk returns a tuple with the Protocol field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProtocol

`func (o *InlineResponse200104Value) SetProtocol(v string)`

SetProtocol sets Protocol field to given value.

### HasProtocol

`func (o *InlineResponse200104Value) HasProtocol() bool`

HasProtocol returns a boolean if a field has been set.

### GetSource

`func (o *InlineResponse200104Value) GetSource() InlineResponse200104ValueSource`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *InlineResponse200104Value) GetSourceOk() (*InlineResponse200104ValueSource, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *InlineResponse200104Value) SetSource(v InlineResponse200104ValueSource)`

SetSource sets Source field to given value.


### GetDestination

`func (o *InlineResponse200104Value) GetDestination() InlineResponse200104ValueDestination`

GetDestination returns the Destination field if non-nil, zero value otherwise.

### GetDestinationOk

`func (o *InlineResponse200104Value) GetDestinationOk() (*InlineResponse200104ValueDestination, bool)`

GetDestinationOk returns a tuple with the Destination field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestination

`func (o *InlineResponse200104Value) SetDestination(v InlineResponse200104ValueDestination)`

SetDestination sets Destination field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


