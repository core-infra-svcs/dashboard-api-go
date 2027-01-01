# InlineResponse200307CountsRules

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Total** | Pointer to **int32** | Total number of child rules for this rule group. | [optional] 
**ByAction** | Pointer to [**InlineResponse200307CountsRulesByAction**](InlineResponse200307CountsRulesByAction.md) |  | [optional] 

## Methods

### NewInlineResponse200307CountsRules

`func NewInlineResponse200307CountsRules() *InlineResponse200307CountsRules`

NewInlineResponse200307CountsRules instantiates a new InlineResponse200307CountsRules object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200307CountsRulesWithDefaults

`func NewInlineResponse200307CountsRulesWithDefaults() *InlineResponse200307CountsRules`

NewInlineResponse200307CountsRulesWithDefaults instantiates a new InlineResponse200307CountsRules object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTotal

`func (o *InlineResponse200307CountsRules) GetTotal() int32`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *InlineResponse200307CountsRules) GetTotalOk() (*int32, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *InlineResponse200307CountsRules) SetTotal(v int32)`

SetTotal sets Total field to given value.

### HasTotal

`func (o *InlineResponse200307CountsRules) HasTotal() bool`

HasTotal returns a boolean if a field has been set.

### GetByAction

`func (o *InlineResponse200307CountsRules) GetByAction() InlineResponse200307CountsRulesByAction`

GetByAction returns the ByAction field if non-nil, zero value otherwise.

### GetByActionOk

`func (o *InlineResponse200307CountsRules) GetByActionOk() (*InlineResponse200307CountsRulesByAction, bool)`

GetByActionOk returns a tuple with the ByAction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByAction

`func (o *InlineResponse200307CountsRules) SetByAction(v InlineResponse200307CountsRulesByAction)`

SetByAction sets ByAction field to given value.

### HasByAction

`func (o *InlineResponse200307CountsRules) HasByAction() bool`

HasByAction returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


