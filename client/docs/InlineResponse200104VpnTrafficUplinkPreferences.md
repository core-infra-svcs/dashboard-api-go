# InlineResponse200104VpnTrafficUplinkPreferences

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TrafficFilters** | [**[]InlineResponse200104TrafficFilters1**](InlineResponse200104TrafficFilters1.md) | Traffic filters | 
**PreferredUplink** | **string** | Preferred uplink for uplink preference rule. Must be one of: &#39;wan1&#39;, &#39;wan2&#39;, &#39;bestForVoIP&#39;, &#39;loadBalancing&#39;, &#39;defaultUplink&#39; or &#39;cellular&#39;, or any other valid uplink (wanX, cellular) if it applies to the network | 
**Vrf** | Pointer to [**InlineResponse200104Vrf1**](InlineResponse200104Vrf1.md) |  | [optional] 
**FailOverCriterion** | Pointer to **string** | Fail over criterion for uplink preference rule. Must be one of: &#39;poorPerformance&#39; or &#39;uplinkDown&#39; | [optional] 
**PerformanceClass** | Pointer to [**InlineResponse200104PerformanceClass**](InlineResponse200104PerformanceClass.md) |  | [optional] 

## Methods

### NewInlineResponse200104VpnTrafficUplinkPreferences

`func NewInlineResponse200104VpnTrafficUplinkPreferences(trafficFilters []InlineResponse200104TrafficFilters1, preferredUplink string, ) *InlineResponse200104VpnTrafficUplinkPreferences`

NewInlineResponse200104VpnTrafficUplinkPreferences instantiates a new InlineResponse200104VpnTrafficUplinkPreferences object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200104VpnTrafficUplinkPreferencesWithDefaults

`func NewInlineResponse200104VpnTrafficUplinkPreferencesWithDefaults() *InlineResponse200104VpnTrafficUplinkPreferences`

NewInlineResponse200104VpnTrafficUplinkPreferencesWithDefaults instantiates a new InlineResponse200104VpnTrafficUplinkPreferences object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTrafficFilters

`func (o *InlineResponse200104VpnTrafficUplinkPreferences) GetTrafficFilters() []InlineResponse200104TrafficFilters1`

GetTrafficFilters returns the TrafficFilters field if non-nil, zero value otherwise.

### GetTrafficFiltersOk

`func (o *InlineResponse200104VpnTrafficUplinkPreferences) GetTrafficFiltersOk() (*[]InlineResponse200104TrafficFilters1, bool)`

GetTrafficFiltersOk returns a tuple with the TrafficFilters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrafficFilters

`func (o *InlineResponse200104VpnTrafficUplinkPreferences) SetTrafficFilters(v []InlineResponse200104TrafficFilters1)`

SetTrafficFilters sets TrafficFilters field to given value.


### GetPreferredUplink

`func (o *InlineResponse200104VpnTrafficUplinkPreferences) GetPreferredUplink() string`

GetPreferredUplink returns the PreferredUplink field if non-nil, zero value otherwise.

### GetPreferredUplinkOk

`func (o *InlineResponse200104VpnTrafficUplinkPreferences) GetPreferredUplinkOk() (*string, bool)`

GetPreferredUplinkOk returns a tuple with the PreferredUplink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreferredUplink

`func (o *InlineResponse200104VpnTrafficUplinkPreferences) SetPreferredUplink(v string)`

SetPreferredUplink sets PreferredUplink field to given value.


### GetVrf

`func (o *InlineResponse200104VpnTrafficUplinkPreferences) GetVrf() InlineResponse200104Vrf1`

GetVrf returns the Vrf field if non-nil, zero value otherwise.

### GetVrfOk

`func (o *InlineResponse200104VpnTrafficUplinkPreferences) GetVrfOk() (*InlineResponse200104Vrf1, bool)`

GetVrfOk returns a tuple with the Vrf field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVrf

`func (o *InlineResponse200104VpnTrafficUplinkPreferences) SetVrf(v InlineResponse200104Vrf1)`

SetVrf sets Vrf field to given value.

### HasVrf

`func (o *InlineResponse200104VpnTrafficUplinkPreferences) HasVrf() bool`

HasVrf returns a boolean if a field has been set.

### GetFailOverCriterion

`func (o *InlineResponse200104VpnTrafficUplinkPreferences) GetFailOverCriterion() string`

GetFailOverCriterion returns the FailOverCriterion field if non-nil, zero value otherwise.

### GetFailOverCriterionOk

`func (o *InlineResponse200104VpnTrafficUplinkPreferences) GetFailOverCriterionOk() (*string, bool)`

GetFailOverCriterionOk returns a tuple with the FailOverCriterion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailOverCriterion

`func (o *InlineResponse200104VpnTrafficUplinkPreferences) SetFailOverCriterion(v string)`

SetFailOverCriterion sets FailOverCriterion field to given value.

### HasFailOverCriterion

`func (o *InlineResponse200104VpnTrafficUplinkPreferences) HasFailOverCriterion() bool`

HasFailOverCriterion returns a boolean if a field has been set.

### GetPerformanceClass

`func (o *InlineResponse200104VpnTrafficUplinkPreferences) GetPerformanceClass() InlineResponse200104PerformanceClass`

GetPerformanceClass returns the PerformanceClass field if non-nil, zero value otherwise.

### GetPerformanceClassOk

`func (o *InlineResponse200104VpnTrafficUplinkPreferences) GetPerformanceClassOk() (*InlineResponse200104PerformanceClass, bool)`

GetPerformanceClassOk returns a tuple with the PerformanceClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPerformanceClass

`func (o *InlineResponse200104VpnTrafficUplinkPreferences) SetPerformanceClass(v InlineResponse200104PerformanceClass)`

SetPerformanceClass sets PerformanceClass field to given value.

### HasPerformanceClass

`func (o *InlineResponse200104VpnTrafficUplinkPreferences) HasPerformanceClass() bool`

HasPerformanceClass returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


