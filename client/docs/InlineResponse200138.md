# InlineResponse200138

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Network** | [**InlineResponse200138Network**](InlineResponse200138Network.md) |  | 
**Servers** | [**[]InlineResponse200138Servers**](InlineResponse200138Servers.md) | The list of syslog server configurations that are assigned to this network; suggested maximum array size is 10 | 

## Methods

### NewInlineResponse200138

`func NewInlineResponse200138(network InlineResponse200138Network, servers []InlineResponse200138Servers, ) *InlineResponse200138`

NewInlineResponse200138 instantiates a new InlineResponse200138 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200138WithDefaults

`func NewInlineResponse200138WithDefaults() *InlineResponse200138`

NewInlineResponse200138WithDefaults instantiates a new InlineResponse200138 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetwork

`func (o *InlineResponse200138) GetNetwork() InlineResponse200138Network`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200138) GetNetworkOk() (*InlineResponse200138Network, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200138) SetNetwork(v InlineResponse200138Network)`

SetNetwork sets Network field to given value.


### GetServers

`func (o *InlineResponse200138) GetServers() []InlineResponse200138Servers`

GetServers returns the Servers field if non-nil, zero value otherwise.

### GetServersOk

`func (o *InlineResponse200138) GetServersOk() (*[]InlineResponse200138Servers, bool)`

GetServersOk returns a tuple with the Servers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServers

`func (o *InlineResponse200138) SetServers(v []InlineResponse200138Servers)`

SetServers sets Servers field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


