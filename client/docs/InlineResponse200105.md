# InlineResponse200105

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NetworkId** | **string** | ID of the network whose VPN exclusion rules are returned. | 
**NetworkName** | **string** | Name of the network whose VPN exclusion rules are returned. | 
**Custom** | [**[]InlineResponse200105Custom**](InlineResponse200105Custom.md) | Custom VPN exclusion rules. | 
**MajorApplications** | [**[]InlineResponse200105MajorApplications**](InlineResponse200105MajorApplications.md) | Major Application based VPN exclusion rules. | 
**Applications** | [**[]InlineResponse200105Applications**](InlineResponse200105Applications.md) | NBAR application-based VPN exclusion rules. The documented example is a NBAR catalog entry. On Secure Router networks, traffic-shaping application IDs are not interchangeable with NBAR application IDs. Available for networks on firmware &gt;&#x3D; 19.2. | 

## Methods

### NewInlineResponse200105

`func NewInlineResponse200105(networkId string, networkName string, custom []InlineResponse200105Custom, majorApplications []InlineResponse200105MajorApplications, applications []InlineResponse200105Applications, ) *InlineResponse200105`

NewInlineResponse200105 instantiates a new InlineResponse200105 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200105WithDefaults

`func NewInlineResponse200105WithDefaults() *InlineResponse200105`

NewInlineResponse200105WithDefaults instantiates a new InlineResponse200105 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetworkId

`func (o *InlineResponse200105) GetNetworkId() string`

GetNetworkId returns the NetworkId field if non-nil, zero value otherwise.

### GetNetworkIdOk

`func (o *InlineResponse200105) GetNetworkIdOk() (*string, bool)`

GetNetworkIdOk returns a tuple with the NetworkId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkId

`func (o *InlineResponse200105) SetNetworkId(v string)`

SetNetworkId sets NetworkId field to given value.


### GetNetworkName

`func (o *InlineResponse200105) GetNetworkName() string`

GetNetworkName returns the NetworkName field if non-nil, zero value otherwise.

### GetNetworkNameOk

`func (o *InlineResponse200105) GetNetworkNameOk() (*string, bool)`

GetNetworkNameOk returns a tuple with the NetworkName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkName

`func (o *InlineResponse200105) SetNetworkName(v string)`

SetNetworkName sets NetworkName field to given value.


### GetCustom

`func (o *InlineResponse200105) GetCustom() []InlineResponse200105Custom`

GetCustom returns the Custom field if non-nil, zero value otherwise.

### GetCustomOk

`func (o *InlineResponse200105) GetCustomOk() (*[]InlineResponse200105Custom, bool)`

GetCustomOk returns a tuple with the Custom field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustom

`func (o *InlineResponse200105) SetCustom(v []InlineResponse200105Custom)`

SetCustom sets Custom field to given value.


### GetMajorApplications

`func (o *InlineResponse200105) GetMajorApplications() []InlineResponse200105MajorApplications`

GetMajorApplications returns the MajorApplications field if non-nil, zero value otherwise.

### GetMajorApplicationsOk

`func (o *InlineResponse200105) GetMajorApplicationsOk() (*[]InlineResponse200105MajorApplications, bool)`

GetMajorApplicationsOk returns a tuple with the MajorApplications field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMajorApplications

`func (o *InlineResponse200105) SetMajorApplications(v []InlineResponse200105MajorApplications)`

SetMajorApplications sets MajorApplications field to given value.


### GetApplications

`func (o *InlineResponse200105) GetApplications() []InlineResponse200105Applications`

GetApplications returns the Applications field if non-nil, zero value otherwise.

### GetApplicationsOk

`func (o *InlineResponse200105) GetApplicationsOk() (*[]InlineResponse200105Applications, bool)`

GetApplicationsOk returns a tuple with the Applications field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplications

`func (o *InlineResponse200105) SetApplications(v []InlineResponse200105Applications)`

SetApplications sets Applications field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


