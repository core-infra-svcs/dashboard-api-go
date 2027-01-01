# InlineResponse200340ClientHogging

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IsHoggingBandwidth** | Pointer to **bool** | Whether this client is hogging bandwidth. | [optional] 
**TrafficHogged** | Pointer to **int32** | Traffic hogged by this client in bytes. | [optional] 
**TrafficHoggedPercentage** | Pointer to **float32** | Percentage of this client&#39;s hogged traffic out of the network&#39;s total hogged traffic. | [optional] 
**ImpactedBands** | Pointer to [**[]InlineResponse200340ClientHoggingImpactedBands**](InlineResponse200340ClientHoggingImpactedBands.md) | Bands carrying this hogging client&#39;s traffic, most impacted (highest traffic) first. | [optional] 

## Methods

### NewInlineResponse200340ClientHogging

`func NewInlineResponse200340ClientHogging() *InlineResponse200340ClientHogging`

NewInlineResponse200340ClientHogging instantiates a new InlineResponse200340ClientHogging object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200340ClientHoggingWithDefaults

`func NewInlineResponse200340ClientHoggingWithDefaults() *InlineResponse200340ClientHogging`

NewInlineResponse200340ClientHoggingWithDefaults instantiates a new InlineResponse200340ClientHogging object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIsHoggingBandwidth

`func (o *InlineResponse200340ClientHogging) GetIsHoggingBandwidth() bool`

GetIsHoggingBandwidth returns the IsHoggingBandwidth field if non-nil, zero value otherwise.

### GetIsHoggingBandwidthOk

`func (o *InlineResponse200340ClientHogging) GetIsHoggingBandwidthOk() (*bool, bool)`

GetIsHoggingBandwidthOk returns a tuple with the IsHoggingBandwidth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsHoggingBandwidth

`func (o *InlineResponse200340ClientHogging) SetIsHoggingBandwidth(v bool)`

SetIsHoggingBandwidth sets IsHoggingBandwidth field to given value.

### HasIsHoggingBandwidth

`func (o *InlineResponse200340ClientHogging) HasIsHoggingBandwidth() bool`

HasIsHoggingBandwidth returns a boolean if a field has been set.

### GetTrafficHogged

`func (o *InlineResponse200340ClientHogging) GetTrafficHogged() int32`

GetTrafficHogged returns the TrafficHogged field if non-nil, zero value otherwise.

### GetTrafficHoggedOk

`func (o *InlineResponse200340ClientHogging) GetTrafficHoggedOk() (*int32, bool)`

GetTrafficHoggedOk returns a tuple with the TrafficHogged field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrafficHogged

`func (o *InlineResponse200340ClientHogging) SetTrafficHogged(v int32)`

SetTrafficHogged sets TrafficHogged field to given value.

### HasTrafficHogged

`func (o *InlineResponse200340ClientHogging) HasTrafficHogged() bool`

HasTrafficHogged returns a boolean if a field has been set.

### GetTrafficHoggedPercentage

`func (o *InlineResponse200340ClientHogging) GetTrafficHoggedPercentage() float32`

GetTrafficHoggedPercentage returns the TrafficHoggedPercentage field if non-nil, zero value otherwise.

### GetTrafficHoggedPercentageOk

`func (o *InlineResponse200340ClientHogging) GetTrafficHoggedPercentageOk() (*float32, bool)`

GetTrafficHoggedPercentageOk returns a tuple with the TrafficHoggedPercentage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrafficHoggedPercentage

`func (o *InlineResponse200340ClientHogging) SetTrafficHoggedPercentage(v float32)`

SetTrafficHoggedPercentage sets TrafficHoggedPercentage field to given value.

### HasTrafficHoggedPercentage

`func (o *InlineResponse200340ClientHogging) HasTrafficHoggedPercentage() bool`

HasTrafficHoggedPercentage returns a boolean if a field has been set.

### GetImpactedBands

`func (o *InlineResponse200340ClientHogging) GetImpactedBands() []InlineResponse200340ClientHoggingImpactedBands`

GetImpactedBands returns the ImpactedBands field if non-nil, zero value otherwise.

### GetImpactedBandsOk

`func (o *InlineResponse200340ClientHogging) GetImpactedBandsOk() (*[]InlineResponse200340ClientHoggingImpactedBands, bool)`

GetImpactedBandsOk returns a tuple with the ImpactedBands field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImpactedBands

`func (o *InlineResponse200340ClientHogging) SetImpactedBands(v []InlineResponse200340ClientHoggingImpactedBands)`

SetImpactedBands sets ImpactedBands field to given value.

### HasImpactedBands

`func (o *InlineResponse200340ClientHogging) HasImpactedBands() bool`

HasImpactedBands returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


