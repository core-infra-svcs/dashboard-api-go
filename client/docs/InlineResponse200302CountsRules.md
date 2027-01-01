# InlineResponse200302CountsRules

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Total** | Pointer to **int32** | Total number of rules evaluated by the policy. | [optional] 
**Overridden** | Pointer to [**InlineResponse200302CountsRulesOverridden**](InlineResponse200302CountsRulesOverridden.md) |  | [optional] 
**ByAction** | Pointer to [**InlineResponse200302CountsRulesByAction**](InlineResponse200302CountsRulesByAction.md) |  | [optional] 

## Methods

### NewInlineResponse200302CountsRules

`func NewInlineResponse200302CountsRules() *InlineResponse200302CountsRules`

NewInlineResponse200302CountsRules instantiates a new InlineResponse200302CountsRules object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200302CountsRulesWithDefaults

`func NewInlineResponse200302CountsRulesWithDefaults() *InlineResponse200302CountsRules`

NewInlineResponse200302CountsRulesWithDefaults instantiates a new InlineResponse200302CountsRules object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTotal

`func (o *InlineResponse200302CountsRules) GetTotal() int32`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *InlineResponse200302CountsRules) GetTotalOk() (*int32, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *InlineResponse200302CountsRules) SetTotal(v int32)`

SetTotal sets Total field to given value.

### HasTotal

`func (o *InlineResponse200302CountsRules) HasTotal() bool`

HasTotal returns a boolean if a field has been set.

### GetOverridden

`func (o *InlineResponse200302CountsRules) GetOverridden() InlineResponse200302CountsRulesOverridden`

GetOverridden returns the Overridden field if non-nil, zero value otherwise.

### GetOverriddenOk

`func (o *InlineResponse200302CountsRules) GetOverriddenOk() (*InlineResponse200302CountsRulesOverridden, bool)`

GetOverriddenOk returns a tuple with the Overridden field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOverridden

`func (o *InlineResponse200302CountsRules) SetOverridden(v InlineResponse200302CountsRulesOverridden)`

SetOverridden sets Overridden field to given value.

### HasOverridden

`func (o *InlineResponse200302CountsRules) HasOverridden() bool`

HasOverridden returns a boolean if a field has been set.

### GetByAction

`func (o *InlineResponse200302CountsRules) GetByAction() InlineResponse200302CountsRulesByAction`

GetByAction returns the ByAction field if non-nil, zero value otherwise.

### GetByActionOk

`func (o *InlineResponse200302CountsRules) GetByActionOk() (*InlineResponse200302CountsRulesByAction, bool)`

GetByActionOk returns a tuple with the ByAction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByAction

`func (o *InlineResponse200302CountsRules) SetByAction(v InlineResponse200302CountsRulesByAction)`

SetByAction sets ByAction field to given value.

### HasByAction

`func (o *InlineResponse200302CountsRules) HasByAction() bool`

HasByAction returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


