# InlineResponse200208Overrides

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Switches** | Pointer to **[]string** | (optional) List of switch serials for non-template network | [optional] 
**Stacks** | Pointer to **[]string** | (optional) List of switch stack ids for non-template network | [optional] 
**SwitchProfiles** | Pointer to **[]string** | (optional) List of switch templates ids for template network | [optional] 
**IgmpSnoopingEnabled** | Pointer to **NullableBool** | IGMP snooping enabled for switches, switch stacks or switch templates | [optional] 
**FloodUnknownMulticastTrafficEnabled** | Pointer to **NullableBool** | Flood unknown multicast traffic enabled for switches, switch stacks or switch templates | [optional] 

## Methods

### NewInlineResponse200208Overrides

`func NewInlineResponse200208Overrides() *InlineResponse200208Overrides`

NewInlineResponse200208Overrides instantiates a new InlineResponse200208Overrides object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200208OverridesWithDefaults

`func NewInlineResponse200208OverridesWithDefaults() *InlineResponse200208Overrides`

NewInlineResponse200208OverridesWithDefaults instantiates a new InlineResponse200208Overrides object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSwitches

`func (o *InlineResponse200208Overrides) GetSwitches() []string`

GetSwitches returns the Switches field if non-nil, zero value otherwise.

### GetSwitchesOk

`func (o *InlineResponse200208Overrides) GetSwitchesOk() (*[]string, bool)`

GetSwitchesOk returns a tuple with the Switches field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSwitches

`func (o *InlineResponse200208Overrides) SetSwitches(v []string)`

SetSwitches sets Switches field to given value.

### HasSwitches

`func (o *InlineResponse200208Overrides) HasSwitches() bool`

HasSwitches returns a boolean if a field has been set.

### GetStacks

`func (o *InlineResponse200208Overrides) GetStacks() []string`

GetStacks returns the Stacks field if non-nil, zero value otherwise.

### GetStacksOk

`func (o *InlineResponse200208Overrides) GetStacksOk() (*[]string, bool)`

GetStacksOk returns a tuple with the Stacks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStacks

`func (o *InlineResponse200208Overrides) SetStacks(v []string)`

SetStacks sets Stacks field to given value.

### HasStacks

`func (o *InlineResponse200208Overrides) HasStacks() bool`

HasStacks returns a boolean if a field has been set.

### GetSwitchProfiles

`func (o *InlineResponse200208Overrides) GetSwitchProfiles() []string`

GetSwitchProfiles returns the SwitchProfiles field if non-nil, zero value otherwise.

### GetSwitchProfilesOk

`func (o *InlineResponse200208Overrides) GetSwitchProfilesOk() (*[]string, bool)`

GetSwitchProfilesOk returns a tuple with the SwitchProfiles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSwitchProfiles

`func (o *InlineResponse200208Overrides) SetSwitchProfiles(v []string)`

SetSwitchProfiles sets SwitchProfiles field to given value.

### HasSwitchProfiles

`func (o *InlineResponse200208Overrides) HasSwitchProfiles() bool`

HasSwitchProfiles returns a boolean if a field has been set.

### GetIgmpSnoopingEnabled

`func (o *InlineResponse200208Overrides) GetIgmpSnoopingEnabled() bool`

GetIgmpSnoopingEnabled returns the IgmpSnoopingEnabled field if non-nil, zero value otherwise.

### GetIgmpSnoopingEnabledOk

`func (o *InlineResponse200208Overrides) GetIgmpSnoopingEnabledOk() (*bool, bool)`

GetIgmpSnoopingEnabledOk returns a tuple with the IgmpSnoopingEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIgmpSnoopingEnabled

`func (o *InlineResponse200208Overrides) SetIgmpSnoopingEnabled(v bool)`

SetIgmpSnoopingEnabled sets IgmpSnoopingEnabled field to given value.

### HasIgmpSnoopingEnabled

`func (o *InlineResponse200208Overrides) HasIgmpSnoopingEnabled() bool`

HasIgmpSnoopingEnabled returns a boolean if a field has been set.

### SetIgmpSnoopingEnabledNil

`func (o *InlineResponse200208Overrides) SetIgmpSnoopingEnabledNil(b bool)`

 SetIgmpSnoopingEnabledNil sets the value for IgmpSnoopingEnabled to be an explicit nil

### UnsetIgmpSnoopingEnabled
`func (o *InlineResponse200208Overrides) UnsetIgmpSnoopingEnabled()`

UnsetIgmpSnoopingEnabled ensures that no value is present for IgmpSnoopingEnabled, not even an explicit nil
### GetFloodUnknownMulticastTrafficEnabled

`func (o *InlineResponse200208Overrides) GetFloodUnknownMulticastTrafficEnabled() bool`

GetFloodUnknownMulticastTrafficEnabled returns the FloodUnknownMulticastTrafficEnabled field if non-nil, zero value otherwise.

### GetFloodUnknownMulticastTrafficEnabledOk

`func (o *InlineResponse200208Overrides) GetFloodUnknownMulticastTrafficEnabledOk() (*bool, bool)`

GetFloodUnknownMulticastTrafficEnabledOk returns a tuple with the FloodUnknownMulticastTrafficEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFloodUnknownMulticastTrafficEnabled

`func (o *InlineResponse200208Overrides) SetFloodUnknownMulticastTrafficEnabled(v bool)`

SetFloodUnknownMulticastTrafficEnabled sets FloodUnknownMulticastTrafficEnabled field to given value.

### HasFloodUnknownMulticastTrafficEnabled

`func (o *InlineResponse200208Overrides) HasFloodUnknownMulticastTrafficEnabled() bool`

HasFloodUnknownMulticastTrafficEnabled returns a boolean if a field has been set.

### SetFloodUnknownMulticastTrafficEnabledNil

`func (o *InlineResponse200208Overrides) SetFloodUnknownMulticastTrafficEnabledNil(b bool)`

 SetFloodUnknownMulticastTrafficEnabledNil sets the value for FloodUnknownMulticastTrafficEnabled to be an explicit nil

### UnsetFloodUnknownMulticastTrafficEnabled
`func (o *InlineResponse200208Overrides) UnsetFloodUnknownMulticastTrafficEnabled()`

UnsetFloodUnknownMulticastTrafficEnabled ensures that no value is present for FloodUnknownMulticastTrafficEnabled, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


