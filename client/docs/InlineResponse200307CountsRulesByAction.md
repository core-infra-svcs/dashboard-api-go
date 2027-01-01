# InlineResponse200307CountsRulesByAction

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Alert** | Pointer to **int32** | Child rules configured with alert/detect | [optional] 
**Block** | Pointer to **int32** | Child rules configured to block/drop | [optional] 
**Other** | Pointer to **int32** | Child rules configured with other actions | [optional] 

## Methods

### NewInlineResponse200307CountsRulesByAction

`func NewInlineResponse200307CountsRulesByAction() *InlineResponse200307CountsRulesByAction`

NewInlineResponse200307CountsRulesByAction instantiates a new InlineResponse200307CountsRulesByAction object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200307CountsRulesByActionWithDefaults

`func NewInlineResponse200307CountsRulesByActionWithDefaults() *InlineResponse200307CountsRulesByAction`

NewInlineResponse200307CountsRulesByActionWithDefaults instantiates a new InlineResponse200307CountsRulesByAction object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAlert

`func (o *InlineResponse200307CountsRulesByAction) GetAlert() int32`

GetAlert returns the Alert field if non-nil, zero value otherwise.

### GetAlertOk

`func (o *InlineResponse200307CountsRulesByAction) GetAlertOk() (*int32, bool)`

GetAlertOk returns a tuple with the Alert field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlert

`func (o *InlineResponse200307CountsRulesByAction) SetAlert(v int32)`

SetAlert sets Alert field to given value.

### HasAlert

`func (o *InlineResponse200307CountsRulesByAction) HasAlert() bool`

HasAlert returns a boolean if a field has been set.

### GetBlock

`func (o *InlineResponse200307CountsRulesByAction) GetBlock() int32`

GetBlock returns the Block field if non-nil, zero value otherwise.

### GetBlockOk

`func (o *InlineResponse200307CountsRulesByAction) GetBlockOk() (*int32, bool)`

GetBlockOk returns a tuple with the Block field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBlock

`func (o *InlineResponse200307CountsRulesByAction) SetBlock(v int32)`

SetBlock sets Block field to given value.

### HasBlock

`func (o *InlineResponse200307CountsRulesByAction) HasBlock() bool`

HasBlock returns a boolean if a field has been set.

### GetOther

`func (o *InlineResponse200307CountsRulesByAction) GetOther() int32`

GetOther returns the Other field if non-nil, zero value otherwise.

### GetOtherOk

`func (o *InlineResponse200307CountsRulesByAction) GetOtherOk() (*int32, bool)`

GetOtherOk returns a tuple with the Other field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOther

`func (o *InlineResponse200307CountsRulesByAction) SetOther(v int32)`

SetOther sets Other field to given value.

### HasOther

`func (o *InlineResponse200307CountsRulesByAction) HasOther() bool`

HasOther returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


