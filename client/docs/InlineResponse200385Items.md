# InlineResponse200385Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClusterId** | Pointer to **string** | ID of the primary cluster | [optional] 
**Name** | Pointer to **string** | Name of the primary cluster | [optional] 
**Network** | Pointer to [**InlineResponse200385Network**](InlineResponse200385Network.md) |  | [optional] 
**Model** | Pointer to **string** | Device model of the primary cluster | [optional] 
**Available** | Pointer to [**[]InlineResponse200385Available**](InlineResponse200385Available.md) | Available backup cluster targets for this primary cluster | [optional] 

## Methods

### NewInlineResponse200385Items

`func NewInlineResponse200385Items() *InlineResponse200385Items`

NewInlineResponse200385Items instantiates a new InlineResponse200385Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200385ItemsWithDefaults

`func NewInlineResponse200385ItemsWithDefaults() *InlineResponse200385Items`

NewInlineResponse200385ItemsWithDefaults instantiates a new InlineResponse200385Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClusterId

`func (o *InlineResponse200385Items) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *InlineResponse200385Items) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *InlineResponse200385Items) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.

### HasClusterId

`func (o *InlineResponse200385Items) HasClusterId() bool`

HasClusterId returns a boolean if a field has been set.

### GetName

`func (o *InlineResponse200385Items) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineResponse200385Items) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineResponse200385Items) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *InlineResponse200385Items) HasName() bool`

HasName returns a boolean if a field has been set.

### GetNetwork

`func (o *InlineResponse200385Items) GetNetwork() InlineResponse200385Network`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse200385Items) GetNetworkOk() (*InlineResponse200385Network, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse200385Items) SetNetwork(v InlineResponse200385Network)`

SetNetwork sets Network field to given value.

### HasNetwork

`func (o *InlineResponse200385Items) HasNetwork() bool`

HasNetwork returns a boolean if a field has been set.

### GetModel

`func (o *InlineResponse200385Items) GetModel() string`

GetModel returns the Model field if non-nil, zero value otherwise.

### GetModelOk

`func (o *InlineResponse200385Items) GetModelOk() (*string, bool)`

GetModelOk returns a tuple with the Model field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModel

`func (o *InlineResponse200385Items) SetModel(v string)`

SetModel sets Model field to given value.

### HasModel

`func (o *InlineResponse200385Items) HasModel() bool`

HasModel returns a boolean if a field has been set.

### GetAvailable

`func (o *InlineResponse200385Items) GetAvailable() []InlineResponse200385Available`

GetAvailable returns the Available field if non-nil, zero value otherwise.

### GetAvailableOk

`func (o *InlineResponse200385Items) GetAvailableOk() (*[]InlineResponse200385Available, bool)`

GetAvailableOk returns a tuple with the Available field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailable

`func (o *InlineResponse200385Items) SetAvailable(v []InlineResponse200385Available)`

SetAvailable sets Available field to given value.

### HasAvailable

`func (o *InlineResponse200385Items) HasAvailable() bool`

HasAvailable returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


