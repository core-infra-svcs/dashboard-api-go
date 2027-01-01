# InlineResponse200141ProductsCampusGatewayNextUpgrade

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Time** | Pointer to **time.Time** | Timestamp of the next scheduled firmware upgrade | [optional] 
**Strategy** | Pointer to **string** | The strategy that network devices will use to perform the upgrade. If unspecified, the scheduled upgrade will use the default strategy for the network. | [optional] 
**ToVersion** | Pointer to [**InlineResponse200141ProductsWirelessNextUpgradeToVersion**](InlineResponse200141ProductsWirelessNextUpgradeToVersion.md) |  | [optional] 

## Methods

### NewInlineResponse200141ProductsCampusGatewayNextUpgrade

`func NewInlineResponse200141ProductsCampusGatewayNextUpgrade() *InlineResponse200141ProductsCampusGatewayNextUpgrade`

NewInlineResponse200141ProductsCampusGatewayNextUpgrade instantiates a new InlineResponse200141ProductsCampusGatewayNextUpgrade object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200141ProductsCampusGatewayNextUpgradeWithDefaults

`func NewInlineResponse200141ProductsCampusGatewayNextUpgradeWithDefaults() *InlineResponse200141ProductsCampusGatewayNextUpgrade`

NewInlineResponse200141ProductsCampusGatewayNextUpgradeWithDefaults instantiates a new InlineResponse200141ProductsCampusGatewayNextUpgrade object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTime

`func (o *InlineResponse200141ProductsCampusGatewayNextUpgrade) GetTime() time.Time`

GetTime returns the Time field if non-nil, zero value otherwise.

### GetTimeOk

`func (o *InlineResponse200141ProductsCampusGatewayNextUpgrade) GetTimeOk() (*time.Time, bool)`

GetTimeOk returns a tuple with the Time field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTime

`func (o *InlineResponse200141ProductsCampusGatewayNextUpgrade) SetTime(v time.Time)`

SetTime sets Time field to given value.

### HasTime

`func (o *InlineResponse200141ProductsCampusGatewayNextUpgrade) HasTime() bool`

HasTime returns a boolean if a field has been set.

### GetStrategy

`func (o *InlineResponse200141ProductsCampusGatewayNextUpgrade) GetStrategy() string`

GetStrategy returns the Strategy field if non-nil, zero value otherwise.

### GetStrategyOk

`func (o *InlineResponse200141ProductsCampusGatewayNextUpgrade) GetStrategyOk() (*string, bool)`

GetStrategyOk returns a tuple with the Strategy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStrategy

`func (o *InlineResponse200141ProductsCampusGatewayNextUpgrade) SetStrategy(v string)`

SetStrategy sets Strategy field to given value.

### HasStrategy

`func (o *InlineResponse200141ProductsCampusGatewayNextUpgrade) HasStrategy() bool`

HasStrategy returns a boolean if a field has been set.

### GetToVersion

`func (o *InlineResponse200141ProductsCampusGatewayNextUpgrade) GetToVersion() InlineResponse200141ProductsWirelessNextUpgradeToVersion`

GetToVersion returns the ToVersion field if non-nil, zero value otherwise.

### GetToVersionOk

`func (o *InlineResponse200141ProductsCampusGatewayNextUpgrade) GetToVersionOk() (*InlineResponse200141ProductsWirelessNextUpgradeToVersion, bool)`

GetToVersionOk returns a tuple with the ToVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToVersion

`func (o *InlineResponse200141ProductsCampusGatewayNextUpgrade) SetToVersion(v InlineResponse200141ProductsWirelessNextUpgradeToVersion)`

SetToVersion sets ToVersion field to given value.

### HasToVersion

`func (o *InlineResponse200141ProductsCampusGatewayNextUpgrade) HasToVersion() bool`

HasToVersion returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


