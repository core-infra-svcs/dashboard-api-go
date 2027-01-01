# InlineResponse200575SsidRadiusPolicies

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Failover** | Pointer to [**InlineResponse200575SsidRadiusPoliciesFailover**](InlineResponse200575SsidRadiusPoliciesFailover.md) |  | [optional] 
**LoadBalancing** | Pointer to [**InlineResponse200575SsidRadiusPoliciesLoadBalancing**](InlineResponse200575SsidRadiusPoliciesLoadBalancing.md) |  | [optional] 
**Fallback** | Pointer to [**InlineResponse200575SsidRadiusPoliciesFallback**](InlineResponse200575SsidRadiusPoliciesFallback.md) |  | [optional] 
**Attribute** | Pointer to **string** | RADIUS attribute for policies | [optional] 
**Timeout** | Pointer to **int32** | The amount of time for which a RADIUS client waits for a reply from the RADIUS server (must be between 1-10 seconds). | [optional] 
**NumAttempts** | Pointer to **int32** | The maximum number of transmit attempts after which a RADIUS server is failed over (must be between 1-5). | [optional] 

## Methods

### NewInlineResponse200575SsidRadiusPolicies

`func NewInlineResponse200575SsidRadiusPolicies() *InlineResponse200575SsidRadiusPolicies`

NewInlineResponse200575SsidRadiusPolicies instantiates a new InlineResponse200575SsidRadiusPolicies object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200575SsidRadiusPoliciesWithDefaults

`func NewInlineResponse200575SsidRadiusPoliciesWithDefaults() *InlineResponse200575SsidRadiusPolicies`

NewInlineResponse200575SsidRadiusPoliciesWithDefaults instantiates a new InlineResponse200575SsidRadiusPolicies object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFailover

`func (o *InlineResponse200575SsidRadiusPolicies) GetFailover() InlineResponse200575SsidRadiusPoliciesFailover`

GetFailover returns the Failover field if non-nil, zero value otherwise.

### GetFailoverOk

`func (o *InlineResponse200575SsidRadiusPolicies) GetFailoverOk() (*InlineResponse200575SsidRadiusPoliciesFailover, bool)`

GetFailoverOk returns a tuple with the Failover field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailover

`func (o *InlineResponse200575SsidRadiusPolicies) SetFailover(v InlineResponse200575SsidRadiusPoliciesFailover)`

SetFailover sets Failover field to given value.

### HasFailover

`func (o *InlineResponse200575SsidRadiusPolicies) HasFailover() bool`

HasFailover returns a boolean if a field has been set.

### GetLoadBalancing

`func (o *InlineResponse200575SsidRadiusPolicies) GetLoadBalancing() InlineResponse200575SsidRadiusPoliciesLoadBalancing`

GetLoadBalancing returns the LoadBalancing field if non-nil, zero value otherwise.

### GetLoadBalancingOk

`func (o *InlineResponse200575SsidRadiusPolicies) GetLoadBalancingOk() (*InlineResponse200575SsidRadiusPoliciesLoadBalancing, bool)`

GetLoadBalancingOk returns a tuple with the LoadBalancing field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLoadBalancing

`func (o *InlineResponse200575SsidRadiusPolicies) SetLoadBalancing(v InlineResponse200575SsidRadiusPoliciesLoadBalancing)`

SetLoadBalancing sets LoadBalancing field to given value.

### HasLoadBalancing

`func (o *InlineResponse200575SsidRadiusPolicies) HasLoadBalancing() bool`

HasLoadBalancing returns a boolean if a field has been set.

### GetFallback

`func (o *InlineResponse200575SsidRadiusPolicies) GetFallback() InlineResponse200575SsidRadiusPoliciesFallback`

GetFallback returns the Fallback field if non-nil, zero value otherwise.

### GetFallbackOk

`func (o *InlineResponse200575SsidRadiusPolicies) GetFallbackOk() (*InlineResponse200575SsidRadiusPoliciesFallback, bool)`

GetFallbackOk returns a tuple with the Fallback field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFallback

`func (o *InlineResponse200575SsidRadiusPolicies) SetFallback(v InlineResponse200575SsidRadiusPoliciesFallback)`

SetFallback sets Fallback field to given value.

### HasFallback

`func (o *InlineResponse200575SsidRadiusPolicies) HasFallback() bool`

HasFallback returns a boolean if a field has been set.

### GetAttribute

`func (o *InlineResponse200575SsidRadiusPolicies) GetAttribute() string`

GetAttribute returns the Attribute field if non-nil, zero value otherwise.

### GetAttributeOk

`func (o *InlineResponse200575SsidRadiusPolicies) GetAttributeOk() (*string, bool)`

GetAttributeOk returns a tuple with the Attribute field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttribute

`func (o *InlineResponse200575SsidRadiusPolicies) SetAttribute(v string)`

SetAttribute sets Attribute field to given value.

### HasAttribute

`func (o *InlineResponse200575SsidRadiusPolicies) HasAttribute() bool`

HasAttribute returns a boolean if a field has been set.

### GetTimeout

`func (o *InlineResponse200575SsidRadiusPolicies) GetTimeout() int32`

GetTimeout returns the Timeout field if non-nil, zero value otherwise.

### GetTimeoutOk

`func (o *InlineResponse200575SsidRadiusPolicies) GetTimeoutOk() (*int32, bool)`

GetTimeoutOk returns a tuple with the Timeout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeout

`func (o *InlineResponse200575SsidRadiusPolicies) SetTimeout(v int32)`

SetTimeout sets Timeout field to given value.

### HasTimeout

`func (o *InlineResponse200575SsidRadiusPolicies) HasTimeout() bool`

HasTimeout returns a boolean if a field has been set.

### GetNumAttempts

`func (o *InlineResponse200575SsidRadiusPolicies) GetNumAttempts() int32`

GetNumAttempts returns the NumAttempts field if non-nil, zero value otherwise.

### GetNumAttemptsOk

`func (o *InlineResponse200575SsidRadiusPolicies) GetNumAttemptsOk() (*int32, bool)`

GetNumAttemptsOk returns a tuple with the NumAttempts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNumAttempts

`func (o *InlineResponse200575SsidRadiusPolicies) SetNumAttempts(v int32)`

SetNumAttempts sets NumAttempts field to given value.

### HasNumAttempts

`func (o *InlineResponse200575SsidRadiusPolicies) HasNumAttempts() bool`

HasNumAttempts returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


