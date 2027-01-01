# InlineResponse200538Vrf

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **NullableString** | The VRF name; null in organization responses when VRF is unavailable | 
**LeakRouteToDefaultVrf** | **NullableBool** | Whether the next hop uses default VRF; null in organization responses when VRF is unavailable | 

## Methods

### NewInlineResponse200538Vrf

`func NewInlineResponse200538Vrf(name NullableString, leakRouteToDefaultVrf NullableBool, ) *InlineResponse200538Vrf`

NewInlineResponse200538Vrf instantiates a new InlineResponse200538Vrf object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200538VrfWithDefaults

`func NewInlineResponse200538VrfWithDefaults() *InlineResponse200538Vrf`

NewInlineResponse200538VrfWithDefaults instantiates a new InlineResponse200538Vrf object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *InlineResponse200538Vrf) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineResponse200538Vrf) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineResponse200538Vrf) SetName(v string)`

SetName sets Name field to given value.


### SetNameNil

`func (o *InlineResponse200538Vrf) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *InlineResponse200538Vrf) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetLeakRouteToDefaultVrf

`func (o *InlineResponse200538Vrf) GetLeakRouteToDefaultVrf() bool`

GetLeakRouteToDefaultVrf returns the LeakRouteToDefaultVrf field if non-nil, zero value otherwise.

### GetLeakRouteToDefaultVrfOk

`func (o *InlineResponse200538Vrf) GetLeakRouteToDefaultVrfOk() (*bool, bool)`

GetLeakRouteToDefaultVrfOk returns a tuple with the LeakRouteToDefaultVrf field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLeakRouteToDefaultVrf

`func (o *InlineResponse200538Vrf) SetLeakRouteToDefaultVrf(v bool)`

SetLeakRouteToDefaultVrf sets LeakRouteToDefaultVrf field to given value.


### SetLeakRouteToDefaultVrfNil

`func (o *InlineResponse200538Vrf) SetLeakRouteToDefaultVrfNil(b bool)`

 SetLeakRouteToDefaultVrfNil sets the value for LeakRouteToDefaultVrf to be an explicit nil

### UnsetLeakRouteToDefaultVrf
`func (o *InlineResponse200538Vrf) UnsetLeakRouteToDefaultVrf()`

UnsetLeakRouteToDefaultVrf ensures that no value is present for LeakRouteToDefaultVrf, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


