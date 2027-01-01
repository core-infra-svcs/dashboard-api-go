# InlineResponse200575SsidRadius

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Servers** | Pointer to [**[]InlineResponse200575SsidRadiusServers**](InlineResponse200575SsidRadiusServers.md) | RADIUS servers for the SSID | [optional] 
**Accounting** | Pointer to [**InlineResponse200575SsidRadiusAccounting**](InlineResponse200575SsidRadiusAccounting.md) |  | [optional] 
**Policies** | Pointer to [**InlineResponse200575SsidRadiusPolicies**](InlineResponse200575SsidRadiusPolicies.md) |  | [optional] 
**Proxy** | Pointer to [**InlineResponse200575SsidRadiusProxy**](InlineResponse200575SsidRadiusProxy.md) |  | [optional] 
**Testing** | Pointer to [**InlineResponse200575SsidRadiusTesting**](InlineResponse200575SsidRadiusTesting.md) |  | [optional] 
**Identifiers** | Pointer to [**InlineResponse200575SsidRadiusIdentifiers**](InlineResponse200575SsidRadiusIdentifiers.md) |  | [optional] 
**Das** | Pointer to [**InlineResponse200575SsidRadiusDas**](InlineResponse200575SsidRadiusDas.md) |  | [optional] 
**EapTimers** | Pointer to [**InlineResponse200575SsidRadiusEapTimers**](InlineResponse200575SsidRadiusEapTimers.md) |  | [optional] 

## Methods

### NewInlineResponse200575SsidRadius

`func NewInlineResponse200575SsidRadius() *InlineResponse200575SsidRadius`

NewInlineResponse200575SsidRadius instantiates a new InlineResponse200575SsidRadius object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200575SsidRadiusWithDefaults

`func NewInlineResponse200575SsidRadiusWithDefaults() *InlineResponse200575SsidRadius`

NewInlineResponse200575SsidRadiusWithDefaults instantiates a new InlineResponse200575SsidRadius object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetServers

`func (o *InlineResponse200575SsidRadius) GetServers() []InlineResponse200575SsidRadiusServers`

GetServers returns the Servers field if non-nil, zero value otherwise.

### GetServersOk

`func (o *InlineResponse200575SsidRadius) GetServersOk() (*[]InlineResponse200575SsidRadiusServers, bool)`

GetServersOk returns a tuple with the Servers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServers

`func (o *InlineResponse200575SsidRadius) SetServers(v []InlineResponse200575SsidRadiusServers)`

SetServers sets Servers field to given value.

### HasServers

`func (o *InlineResponse200575SsidRadius) HasServers() bool`

HasServers returns a boolean if a field has been set.

### GetAccounting

`func (o *InlineResponse200575SsidRadius) GetAccounting() InlineResponse200575SsidRadiusAccounting`

GetAccounting returns the Accounting field if non-nil, zero value otherwise.

### GetAccountingOk

`func (o *InlineResponse200575SsidRadius) GetAccountingOk() (*InlineResponse200575SsidRadiusAccounting, bool)`

GetAccountingOk returns a tuple with the Accounting field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccounting

`func (o *InlineResponse200575SsidRadius) SetAccounting(v InlineResponse200575SsidRadiusAccounting)`

SetAccounting sets Accounting field to given value.

### HasAccounting

`func (o *InlineResponse200575SsidRadius) HasAccounting() bool`

HasAccounting returns a boolean if a field has been set.

### GetPolicies

`func (o *InlineResponse200575SsidRadius) GetPolicies() InlineResponse200575SsidRadiusPolicies`

GetPolicies returns the Policies field if non-nil, zero value otherwise.

### GetPoliciesOk

`func (o *InlineResponse200575SsidRadius) GetPoliciesOk() (*InlineResponse200575SsidRadiusPolicies, bool)`

GetPoliciesOk returns a tuple with the Policies field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicies

`func (o *InlineResponse200575SsidRadius) SetPolicies(v InlineResponse200575SsidRadiusPolicies)`

SetPolicies sets Policies field to given value.

### HasPolicies

`func (o *InlineResponse200575SsidRadius) HasPolicies() bool`

HasPolicies returns a boolean if a field has been set.

### GetProxy

`func (o *InlineResponse200575SsidRadius) GetProxy() InlineResponse200575SsidRadiusProxy`

GetProxy returns the Proxy field if non-nil, zero value otherwise.

### GetProxyOk

`func (o *InlineResponse200575SsidRadius) GetProxyOk() (*InlineResponse200575SsidRadiusProxy, bool)`

GetProxyOk returns a tuple with the Proxy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProxy

`func (o *InlineResponse200575SsidRadius) SetProxy(v InlineResponse200575SsidRadiusProxy)`

SetProxy sets Proxy field to given value.

### HasProxy

`func (o *InlineResponse200575SsidRadius) HasProxy() bool`

HasProxy returns a boolean if a field has been set.

### GetTesting

`func (o *InlineResponse200575SsidRadius) GetTesting() InlineResponse200575SsidRadiusTesting`

GetTesting returns the Testing field if non-nil, zero value otherwise.

### GetTestingOk

`func (o *InlineResponse200575SsidRadius) GetTestingOk() (*InlineResponse200575SsidRadiusTesting, bool)`

GetTestingOk returns a tuple with the Testing field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTesting

`func (o *InlineResponse200575SsidRadius) SetTesting(v InlineResponse200575SsidRadiusTesting)`

SetTesting sets Testing field to given value.

### HasTesting

`func (o *InlineResponse200575SsidRadius) HasTesting() bool`

HasTesting returns a boolean if a field has been set.

### GetIdentifiers

`func (o *InlineResponse200575SsidRadius) GetIdentifiers() InlineResponse200575SsidRadiusIdentifiers`

GetIdentifiers returns the Identifiers field if non-nil, zero value otherwise.

### GetIdentifiersOk

`func (o *InlineResponse200575SsidRadius) GetIdentifiersOk() (*InlineResponse200575SsidRadiusIdentifiers, bool)`

GetIdentifiersOk returns a tuple with the Identifiers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifiers

`func (o *InlineResponse200575SsidRadius) SetIdentifiers(v InlineResponse200575SsidRadiusIdentifiers)`

SetIdentifiers sets Identifiers field to given value.

### HasIdentifiers

`func (o *InlineResponse200575SsidRadius) HasIdentifiers() bool`

HasIdentifiers returns a boolean if a field has been set.

### GetDas

`func (o *InlineResponse200575SsidRadius) GetDas() InlineResponse200575SsidRadiusDas`

GetDas returns the Das field if non-nil, zero value otherwise.

### GetDasOk

`func (o *InlineResponse200575SsidRadius) GetDasOk() (*InlineResponse200575SsidRadiusDas, bool)`

GetDasOk returns a tuple with the Das field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDas

`func (o *InlineResponse200575SsidRadius) SetDas(v InlineResponse200575SsidRadiusDas)`

SetDas sets Das field to given value.

### HasDas

`func (o *InlineResponse200575SsidRadius) HasDas() bool`

HasDas returns a boolean if a field has been set.

### GetEapTimers

`func (o *InlineResponse200575SsidRadius) GetEapTimers() InlineResponse200575SsidRadiusEapTimers`

GetEapTimers returns the EapTimers field if non-nil, zero value otherwise.

### GetEapTimersOk

`func (o *InlineResponse200575SsidRadius) GetEapTimersOk() (*InlineResponse200575SsidRadiusEapTimers, bool)`

GetEapTimersOk returns a tuple with the EapTimers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEapTimers

`func (o *InlineResponse200575SsidRadius) SetEapTimers(v InlineResponse200575SsidRadiusEapTimers)`

SetEapTimers sets EapTimers field to given value.

### HasEapTimers

`func (o *InlineResponse200575SsidRadius) HasEapTimers() bool`

HasEapTimers returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


