# InlineResponse200393Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Serial** | **string** | The serial number of the Campus Gateway | 
**Network** | [**InlineResponse200393Network**](InlineResponse200393Network.md) |  | 
**ObservedAt** | **NullableTime** | Date and time when the device last reported its load averages | 
**Load** | [**NullableInlineResponse200393Load**](InlineResponse200393Load.md) |  | 

## Methods

### NewInlineResponse200393Items

`func NewInlineResponse200393Items(serial string, network InlineResponse200393Network, observedAt NullableTime, load NullableInlineResponse200393Load, ) *InlineResponse200393Items`

NewInlineResponse200393Items instantiates a new InlineResponse200393Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200393ItemsWithDefaults

`func NewInlineResponse200393ItemsWithDefaults() *InlineResponse200393Items`

NewInlineResponse200393ItemsWithDefaults instantiates a new InlineResponse200393Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSerial

`func (o *InlineResponse200393Items) GetSerial() string`

GetSerial returns the Serial field if non-nil, zero value otherwise.

### GetSerialOk

`func (o *InlineResponse200393Items) GetSerialOk() (*string, bool)`

GetSerialOk returns a tuple with the Serial field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSerial

`func (o *InlineResponse200393Items) SetSerial(v string)`

SetSerial sets Serial field to given value.


### GetNetwork

`func (o *InlineResponse200393Items) GetNetwork() InlineResponse200393Network`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200393Items) GetNetworkOk() (*InlineResponse200393Network, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200393Items) SetNetwork(v InlineResponse200393Network)`

SetNetwork sets Network field to given value.


### GetObservedAt

`func (o *InlineResponse200393Items) GetObservedAt() time.Time`

GetObservedAt returns the ObservedAt field if non-nil, zero value otherwise.

### GetObservedAtOk

`func (o *InlineResponse200393Items) GetObservedAtOk() (*time.Time, bool)`

GetObservedAtOk returns a tuple with the ObservedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObservedAt

`func (o *InlineResponse200393Items) SetObservedAt(v time.Time)`

SetObservedAt sets ObservedAt field to given value.


### SetObservedAtNil

`func (o *InlineResponse200393Items) SetObservedAtNil(b bool)`

 SetObservedAtNil sets the value for ObservedAt to be an explicit nil

### UnsetObservedAt
`func (o *InlineResponse200393Items) UnsetObservedAt()`

UnsetObservedAt ensures that no value is present for ObservedAt, not even an explicit nil
### GetLoad

`func (o *InlineResponse200393Items) GetLoad() InlineResponse200393Load`

GetLoad returns the Load field if non-nil, zero value otherwise.

### GetLoadOk

`func (o *InlineResponse200393Items) GetLoadOk() (*InlineResponse200393Load, bool)`

GetLoadOk returns a tuple with the Load field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLoad

`func (o *InlineResponse200393Items) SetLoad(v InlineResponse200393Load)`

SetLoad sets Load field to given value.


### SetLoadNil

`func (o *InlineResponse200393Items) SetLoadNil(b bool)`

 SetLoadNil sets the value for Load to be an explicit nil

### UnsetLoad
`func (o *InlineResponse200393Items) UnsetLoad()`

UnsetLoad ensures that no value is present for Load, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


