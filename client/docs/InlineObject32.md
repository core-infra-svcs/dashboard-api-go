# InlineObject32

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | The type of the route provided. The only supported value for now is &#39;BGP&#39;. | 
**Vrf** | [**DevicesSerialLiveToolsRouteDetailsVrf**](DevicesSerialLiveToolsRouteDetailsVrf.md) |  | 
**Destination** | [**DevicesSerialLiveToolsRouteDetailsDestination**](DevicesSerialLiveToolsRouteDetailsDestination.md) |  | 
**NextHop** | [**DevicesSerialLiveToolsRouteDetailsNextHop**](DevicesSerialLiveToolsRouteDetailsNextHop.md) |  | 
**Callback** | Pointer to [**DevicesSerialLiveToolsArpTableCallback**](DevicesSerialLiveToolsArpTableCallback.md) |  | [optional] 

## Methods

### NewInlineObject32

`func NewInlineObject32(type_ string, vrf DevicesSerialLiveToolsRouteDetailsVrf, destination DevicesSerialLiveToolsRouteDetailsDestination, nextHop DevicesSerialLiveToolsRouteDetailsNextHop, ) *InlineObject32`

NewInlineObject32 instantiates a new InlineObject32 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineObject32WithDefaults

`func NewInlineObject32WithDefaults() *InlineObject32`

NewInlineObject32WithDefaults instantiates a new InlineObject32 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *InlineObject32) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *InlineObject32) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *InlineObject32) SetType(v string)`

SetType sets Type field to given value.


### GetVrf

`func (o *InlineObject32) GetVrf() DevicesSerialLiveToolsRouteDetailsVrf`

GetVrf returns the Vrf field if non-nil, zero value otherwise.

### GetVrfOk

`func (o *InlineObject32) GetVrfOk() (*DevicesSerialLiveToolsRouteDetailsVrf, bool)`

GetVrfOk returns a tuple with the Vrf field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVrf

`func (o *InlineObject32) SetVrf(v DevicesSerialLiveToolsRouteDetailsVrf)`

SetVrf sets Vrf field to given value.


### GetDestination

`func (o *InlineObject32) GetDestination() DevicesSerialLiveToolsRouteDetailsDestination`

GetDestination returns the Destination field if non-nil, zero value otherwise.

### GetDestinationOk

`func (o *InlineObject32) GetDestinationOk() (*DevicesSerialLiveToolsRouteDetailsDestination, bool)`

GetDestinationOk returns a tuple with the Destination field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestination

`func (o *InlineObject32) SetDestination(v DevicesSerialLiveToolsRouteDetailsDestination)`

SetDestination sets Destination field to given value.


### GetNextHop

`func (o *InlineObject32) GetNextHop() DevicesSerialLiveToolsRouteDetailsNextHop`

GetNextHop returns the NextHop field if non-nil, zero value otherwise.

### GetNextHopOk

`func (o *InlineObject32) GetNextHopOk() (*DevicesSerialLiveToolsRouteDetailsNextHop, bool)`

GetNextHopOk returns a tuple with the NextHop field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextHop

`func (o *InlineObject32) SetNextHop(v DevicesSerialLiveToolsRouteDetailsNextHop)`

SetNextHop sets NextHop field to given value.


### GetCallback

`func (o *InlineObject32) GetCallback() DevicesSerialLiveToolsArpTableCallback`

GetCallback returns the Callback field if non-nil, zero value otherwise.

### GetCallbackOk

`func (o *InlineObject32) GetCallbackOk() (*DevicesSerialLiveToolsArpTableCallback, bool)`

GetCallbackOk returns a tuple with the Callback field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCallback

`func (o *InlineObject32) SetCallback(v DevicesSerialLiveToolsArpTableCallback)`

SetCallback sets Callback field to given value.

### HasCallback

`func (o *InlineObject32) HasCallback() bool`

HasCallback returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


