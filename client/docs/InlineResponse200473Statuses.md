# InlineResponse200473Statuses

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Overall** | Pointer to **string** | Overall status of network group | [optional] 
**ByProductType** | Pointer to [**[]InlineResponse200473StatusesByProductType**](InlineResponse200473StatusesByProductType.md) | List of status counts by product type | [optional] 

## Methods

### NewInlineResponse200473Statuses

`func NewInlineResponse200473Statuses() *InlineResponse200473Statuses`

NewInlineResponse200473Statuses instantiates a new InlineResponse200473Statuses object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200473StatusesWithDefaults

`func NewInlineResponse200473StatusesWithDefaults() *InlineResponse200473Statuses`

NewInlineResponse200473StatusesWithDefaults instantiates a new InlineResponse200473Statuses object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOverall

`func (o *InlineResponse200473Statuses) GetOverall() string`

GetOverall returns the Overall field if non-nil, zero value otherwise.

### GetOverallOk

`func (o *InlineResponse200473Statuses) GetOverallOk() (*string, bool)`

GetOverallOk returns a tuple with the Overall field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOverall

`func (o *InlineResponse200473Statuses) SetOverall(v string)`

SetOverall sets Overall field to given value.

### HasOverall

`func (o *InlineResponse200473Statuses) HasOverall() bool`

HasOverall returns a boolean if a field has been set.

### GetByProductType

`func (o *InlineResponse200473Statuses) GetByProductType() []InlineResponse200473StatusesByProductType`

GetByProductType returns the ByProductType field if non-nil, zero value otherwise.

### GetByProductTypeOk

`func (o *InlineResponse200473Statuses) GetByProductTypeOk() (*[]InlineResponse200473StatusesByProductType, bool)`

GetByProductTypeOk returns a tuple with the ByProductType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByProductType

`func (o *InlineResponse200473Statuses) SetByProductType(v []InlineResponse200473StatusesByProductType)`

SetByProductType sets ByProductType field to given value.

### HasByProductType

`func (o *InlineResponse200473Statuses) HasByProductType() bool`

HasByProductType returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


