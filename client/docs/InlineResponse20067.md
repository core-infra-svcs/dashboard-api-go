# InlineResponse20067

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Serial** | Pointer to **string** | The device serial | [optional] 
**Network** | Pointer to [**InlineResponse20067Network**](InlineResponse20067Network.md) |  | [optional] 
**RfProfile** | Pointer to [**InlineResponse20067RfProfile**](InlineResponse20067RfProfile.md) |  | [optional] 
**Radios** | Pointer to [**[]InlineResponse20067Radios**](InlineResponse20067Radios.md) | Individual radios on the device | [optional] 

## Methods

### NewInlineResponse20067

`func NewInlineResponse20067() *InlineResponse20067`

NewInlineResponse20067 instantiates a new InlineResponse20067 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse20067WithDefaults

`func NewInlineResponse20067WithDefaults() *InlineResponse20067`

NewInlineResponse20067WithDefaults instantiates a new InlineResponse20067 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSerial

`func (o *InlineResponse20067) GetSerial() string`

GetSerial returns the Serial field if non-nil, zero value otherwise.

### GetSerialOk

`func (o *InlineResponse20067) GetSerialOk() (*string, bool)`

GetSerialOk returns a tuple with the Serial field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSerial

`func (o *InlineResponse20067) SetSerial(v string)`

SetSerial sets Serial field to given value.

### HasSerial

`func (o *InlineResponse20067) HasSerial() bool`

HasSerial returns a boolean if a field has been set.

### GetNetwork

`func (o *InlineResponse20067) GetNetwork() InlineResponse20067Network`

GetNetwork returns the Network field if non-nil, zero value otherwise.

### GetNetworkOk

`func (o *InlineResponse20067) GetNetworkOk() (*InlineResponse20067Network, bool)`

GetNetworkOk returns a tuple with the Network field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetwork

`func (o *InlineResponse20067) SetNetwork(v InlineResponse20067Network)`

SetNetwork sets Network field to given value.

### HasNetwork

`func (o *InlineResponse20067) HasNetwork() bool`

HasNetwork returns a boolean if a field has been set.

### GetRfProfile

`func (o *InlineResponse20067) GetRfProfile() InlineResponse20067RfProfile`

GetRfProfile returns the RfProfile field if non-nil, zero value otherwise.

### GetRfProfileOk

`func (o *InlineResponse20067) GetRfProfileOk() (*InlineResponse20067RfProfile, bool)`

GetRfProfileOk returns a tuple with the RfProfile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRfProfile

`func (o *InlineResponse20067) SetRfProfile(v InlineResponse20067RfProfile)`

SetRfProfile sets RfProfile field to given value.

### HasRfProfile

`func (o *InlineResponse20067) HasRfProfile() bool`

HasRfProfile returns a boolean if a field has been set.

### GetRadios

`func (o *InlineResponse20067) GetRadios() []InlineResponse20067Radios`

GetRadios returns the Radios field if non-nil, zero value otherwise.

### GetRadiosOk

`func (o *InlineResponse20067) GetRadiosOk() (*[]InlineResponse20067Radios, bool)`

GetRadiosOk returns a tuple with the Radios field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRadios

`func (o *InlineResponse20067) SetRadios(v []InlineResponse20067Radios)`

SetRadios sets Radios field to given value.

### HasRadios

`func (o *InlineResponse20067) HasRadios() bool`

HasRadios returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


