# InlineResponse200104WanTrafficUplinkPreferences

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TrafficFilters** | [**[]InlineResponse200104TrafficFilters**](InlineResponse200104TrafficFilters.md) | Traffic filters | 
**PreferredUplink** | **string** | Preferred uplink for uplink preference rule. Must be one of: &#39;wan1&#39; or &#39;wan2&#39;, or any other valid uplink (wanX, cellular) if it applies to the network | 
**Vrf** | Pointer to [**InlineResponse200104Vrf**](InlineResponse200104Vrf.md) |  | [optional] 

## Methods

### NewInlineResponse200104WanTrafficUplinkPreferences

`func NewInlineResponse200104WanTrafficUplinkPreferences(trafficFilters []InlineResponse200104TrafficFilters, preferredUplink string, ) *InlineResponse200104WanTrafficUplinkPreferences`

NewInlineResponse200104WanTrafficUplinkPreferences instantiates a new InlineResponse200104WanTrafficUplinkPreferences object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200104WanTrafficUplinkPreferencesWithDefaults

`func NewInlineResponse200104WanTrafficUplinkPreferencesWithDefaults() *InlineResponse200104WanTrafficUplinkPreferences`

NewInlineResponse200104WanTrafficUplinkPreferencesWithDefaults instantiates a new InlineResponse200104WanTrafficUplinkPreferences object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTrafficFilters

`func (o *InlineResponse200104WanTrafficUplinkPreferences) GetTrafficFilters() []InlineResponse200104TrafficFilters`

GetTrafficFilters returns the TrafficFilters field if non-nil, zero value otherwise.

### GetTrafficFiltersOk

`func (o *InlineResponse200104WanTrafficUplinkPreferences) GetTrafficFiltersOk() (*[]InlineResponse200104TrafficFilters, bool)`

GetTrafficFiltersOk returns a tuple with the TrafficFilters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrafficFilters

`func (o *InlineResponse200104WanTrafficUplinkPreferences) SetTrafficFilters(v []InlineResponse200104TrafficFilters)`

SetTrafficFilters sets TrafficFilters field to given value.


### GetPreferredUplink

`func (o *InlineResponse200104WanTrafficUplinkPreferences) GetPreferredUplink() string`

GetPreferredUplink returns the PreferredUplink field if non-nil, zero value otherwise.

### GetPreferredUplinkOk

`func (o *InlineResponse200104WanTrafficUplinkPreferences) GetPreferredUplinkOk() (*string, bool)`

GetPreferredUplinkOk returns a tuple with the PreferredUplink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreferredUplink

`func (o *InlineResponse200104WanTrafficUplinkPreferences) SetPreferredUplink(v string)`

SetPreferredUplink sets PreferredUplink field to given value.


### GetVrf

`func (o *InlineResponse200104WanTrafficUplinkPreferences) GetVrf() InlineResponse200104Vrf`

GetVrf returns the Vrf field if non-nil, zero value otherwise.

### GetVrfOk

`func (o *InlineResponse200104WanTrafficUplinkPreferences) GetVrfOk() (*InlineResponse200104Vrf, bool)`

GetVrfOk returns a tuple with the Vrf field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVrf

`func (o *InlineResponse200104WanTrafficUplinkPreferences) SetVrf(v InlineResponse200104Vrf)`

SetVrf sets Vrf field to given value.

### HasVrf

`func (o *InlineResponse200104WanTrafficUplinkPreferences) HasVrf() bool`

HasVrf returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


