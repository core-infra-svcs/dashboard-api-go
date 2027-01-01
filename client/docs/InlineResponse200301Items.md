# InlineResponse200301Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PolicyId** | Pointer to **NullableString** | Identifier for the policy (present for default base policies). | [optional] 
**Name** | Pointer to **string** | Display name of the policy. | [optional] 
**Description** | Pointer to **NullableString** | Details about the policy. | [optional] 
**BasePolicy** | Pointer to [**NullableInlineResponse200301BasePolicy**](InlineResponse200301BasePolicy.md) |  | [optional] 
**IsBasePolicy** | Pointer to **bool** | Indicates whether the policy is one of the default base policies. | [optional] 

## Methods

### NewInlineResponse200301Items

`func NewInlineResponse200301Items() *InlineResponse200301Items`

NewInlineResponse200301Items instantiates a new InlineResponse200301Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200301ItemsWithDefaults

`func NewInlineResponse200301ItemsWithDefaults() *InlineResponse200301Items`

NewInlineResponse200301ItemsWithDefaults instantiates a new InlineResponse200301Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPolicyId

`func (o *InlineResponse200301Items) GetPolicyId() string`

GetPolicyId returns the PolicyId field if non-nil, zero value otherwise.

### GetPolicyIdOk

`func (o *InlineResponse200301Items) GetPolicyIdOk() (*string, bool)`

GetPolicyIdOk returns a tuple with the PolicyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicyId

`func (o *InlineResponse200301Items) SetPolicyId(v string)`

SetPolicyId sets PolicyId field to given value.

### HasPolicyId

`func (o *InlineResponse200301Items) HasPolicyId() bool`

HasPolicyId returns a boolean if a field has been set.

### SetPolicyIdNil

`func (o *InlineResponse200301Items) SetPolicyIdNil(b bool)`

 SetPolicyIdNil sets the value for PolicyId to be an explicit nil

### UnsetPolicyId
`func (o *InlineResponse200301Items) UnsetPolicyId()`

UnsetPolicyId ensures that no value is present for PolicyId, not even an explicit nil
### GetName

`func (o *InlineResponse200301Items) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineResponse200301Items) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineResponse200301Items) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *InlineResponse200301Items) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *InlineResponse200301Items) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *InlineResponse200301Items) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *InlineResponse200301Items) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *InlineResponse200301Items) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *InlineResponse200301Items) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *InlineResponse200301Items) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetBasePolicy

`func (o *InlineResponse200301Items) GetBasePolicy() InlineResponse200301BasePolicy`

GetBasePolicy returns the BasePolicy field if non-nil, zero value otherwise.

### GetBasePolicyOk

`func (o *InlineResponse200301Items) GetBasePolicyOk() (*InlineResponse200301BasePolicy, bool)`

GetBasePolicyOk returns a tuple with the BasePolicy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBasePolicy

`func (o *InlineResponse200301Items) SetBasePolicy(v InlineResponse200301BasePolicy)`

SetBasePolicy sets BasePolicy field to given value.

### HasBasePolicy

`func (o *InlineResponse200301Items) HasBasePolicy() bool`

HasBasePolicy returns a boolean if a field has been set.

### SetBasePolicyNil

`func (o *InlineResponse200301Items) SetBasePolicyNil(b bool)`

 SetBasePolicyNil sets the value for BasePolicy to be an explicit nil

### UnsetBasePolicy
`func (o *InlineResponse200301Items) UnsetBasePolicy()`

UnsetBasePolicy ensures that no value is present for BasePolicy, not even an explicit nil
### GetIsBasePolicy

`func (o *InlineResponse200301Items) GetIsBasePolicy() bool`

GetIsBasePolicy returns the IsBasePolicy field if non-nil, zero value otherwise.

### GetIsBasePolicyOk

`func (o *InlineResponse200301Items) GetIsBasePolicyOk() (*bool, bool)`

GetIsBasePolicyOk returns a tuple with the IsBasePolicy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsBasePolicy

`func (o *InlineResponse200301Items) SetIsBasePolicy(v bool)`

SetIsBasePolicy sets IsBasePolicy field to given value.

### HasIsBasePolicy

`func (o *InlineResponse200301Items) HasIsBasePolicy() bool`

HasIsBasePolicy returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


