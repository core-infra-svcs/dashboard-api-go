# InlineObject91

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Custom** | Pointer to [**[]NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom**](NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom.md) | Custom VPN exclusion rules. Pass an empty array to clear existing rules. | [optional] 
**MajorApplications** | Pointer to [**[]NetworksNetworkIdApplianceTrafficShapingVpnExclusionsMajorApplications**](NetworksNetworkIdApplianceTrafficShapingVpnExclusionsMajorApplications.md) | Major Application based VPN exclusion rules. Pass an empty array to clear existing rules. | [optional] 
**Applications** | Pointer to [**[]NetworksNetworkIdApplianceTrafficShapingVpnExclusionsApplications**](NetworksNetworkIdApplianceTrafficShapingVpnExclusionsApplications.md) | NBAR application-based VPN exclusion rules. The documented example is a NBAR catalog entry. On Secure Router networks, the ID and name must identify the same enabled NBAR application; traffic-shaping application IDs are not interchangeable with NBAR application IDs. Available for networks on firmware &gt;&#x3D; 19.2. | [optional] 
**ApplicationCategoryMapping** | Pointer to [**NetworksNetworkIdApplianceTrafficShapingVpnExclusionsApplicationCategoryMapping**](NetworksNetworkIdApplianceTrafficShapingVpnExclusionsApplicationCategoryMapping.md) |  | [optional] 

## Methods

### NewInlineObject91

`func NewInlineObject91() *InlineObject91`

NewInlineObject91 instantiates a new InlineObject91 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineObject91WithDefaults

`func NewInlineObject91WithDefaults() *InlineObject91`

NewInlineObject91WithDefaults instantiates a new InlineObject91 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCustom

`func (o *InlineObject91) GetCustom() []NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom`

GetCustom returns the Custom field if non-nil, zero value otherwise.

### GetCustomOk

`func (o *InlineObject91) GetCustomOk() (*[]NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom, bool)`

GetCustomOk returns a tuple with the Custom field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustom

`func (o *InlineObject91) SetCustom(v []NetworksNetworkIdApplianceTrafficShapingVpnExclusionsCustom)`

SetCustom sets Custom field to given value.

### HasCustom

`func (o *InlineObject91) HasCustom() bool`

HasCustom returns a boolean if a field has been set.

### GetMajorApplications

`func (o *InlineObject91) GetMajorApplications() []NetworksNetworkIdApplianceTrafficShapingVpnExclusionsMajorApplications`

GetMajorApplications returns the MajorApplications field if non-nil, zero value otherwise.

### GetMajorApplicationsOk

`func (o *InlineObject91) GetMajorApplicationsOk() (*[]NetworksNetworkIdApplianceTrafficShapingVpnExclusionsMajorApplications, bool)`

GetMajorApplicationsOk returns a tuple with the MajorApplications field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMajorApplications

`func (o *InlineObject91) SetMajorApplications(v []NetworksNetworkIdApplianceTrafficShapingVpnExclusionsMajorApplications)`

SetMajorApplications sets MajorApplications field to given value.

### HasMajorApplications

`func (o *InlineObject91) HasMajorApplications() bool`

HasMajorApplications returns a boolean if a field has been set.

### GetApplications

`func (o *InlineObject91) GetApplications() []NetworksNetworkIdApplianceTrafficShapingVpnExclusionsApplications`

GetApplications returns the Applications field if non-nil, zero value otherwise.

### GetApplicationsOk

`func (o *InlineObject91) GetApplicationsOk() (*[]NetworksNetworkIdApplianceTrafficShapingVpnExclusionsApplications, bool)`

GetApplicationsOk returns a tuple with the Applications field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplications

`func (o *InlineObject91) SetApplications(v []NetworksNetworkIdApplianceTrafficShapingVpnExclusionsApplications)`

SetApplications sets Applications field to given value.

### HasApplications

`func (o *InlineObject91) HasApplications() bool`

HasApplications returns a boolean if a field has been set.

### GetApplicationCategoryMapping

`func (o *InlineObject91) GetApplicationCategoryMapping() NetworksNetworkIdApplianceTrafficShapingVpnExclusionsApplicationCategoryMapping`

GetApplicationCategoryMapping returns the ApplicationCategoryMapping field if non-nil, zero value otherwise.

### GetApplicationCategoryMappingOk

`func (o *InlineObject91) GetApplicationCategoryMappingOk() (*NetworksNetworkIdApplianceTrafficShapingVpnExclusionsApplicationCategoryMapping, bool)`

GetApplicationCategoryMappingOk returns a tuple with the ApplicationCategoryMapping field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationCategoryMapping

`func (o *InlineObject91) SetApplicationCategoryMapping(v NetworksNetworkIdApplianceTrafficShapingVpnExclusionsApplicationCategoryMapping)`

SetApplicationCategoryMapping sets ApplicationCategoryMapping field to given value.

### HasApplicationCategoryMapping

`func (o *InlineObject91) HasApplicationCategoryMapping() bool`

HasApplicationCategoryMapping returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


