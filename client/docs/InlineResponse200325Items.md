# InlineResponse200325Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SegmentStart** | **time.Time** | Starting datetime of the segment in iso8601 format | 
**Totals** | [**InlineResponse200325Totals**](InlineResponse200325Totals.md) |  | 
**ByAlertType** | [**[]InlineResponse200325ByAlertType**](InlineResponse200325ByAlertType.md) | Totals by Type | 

## Methods

### NewInlineResponse200325Items

`func NewInlineResponse200325Items(segmentStart time.Time, totals InlineResponse200325Totals, byAlertType []InlineResponse200325ByAlertType, ) *InlineResponse200325Items`

NewInlineResponse200325Items instantiates a new InlineResponse200325Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200325ItemsWithDefaults

`func NewInlineResponse200325ItemsWithDefaults() *InlineResponse200325Items`

NewInlineResponse200325ItemsWithDefaults instantiates a new InlineResponse200325Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSegmentStart

`func (o *InlineResponse200325Items) GetSegmentStart() time.Time`

GetSegmentStart returns the SegmentStart field if non-nil, zero value otherwise.

### GetSegmentStartOk

`func (o *InlineResponse200325Items) GetSegmentStartOk() (*time.Time, bool)`

GetSegmentStartOk returns a tuple with the SegmentStart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSegmentStart

`func (o *InlineResponse200325Items) SetSegmentStart(v time.Time)`

SetSegmentStart sets SegmentStart field to given value.


### GetTotals

`func (o *InlineResponse200325Items) GetTotals() InlineResponse200325Totals`

GetTotals returns the Totals field if non-nil, zero value otherwise.

### GetTotalsOk

`func (o *InlineResponse200325Items) GetTotalsOk() (*InlineResponse200325Totals, bool)`

GetTotalsOk returns a tuple with the Totals field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotals

`func (o *InlineResponse200325Items) SetTotals(v InlineResponse200325Totals)`

SetTotals sets Totals field to given value.


### GetByAlertType

`func (o *InlineResponse200325Items) GetByAlertType() []InlineResponse200325ByAlertType`

GetByAlertType returns the ByAlertType field if non-nil, zero value otherwise.

### GetByAlertTypeOk

`func (o *InlineResponse200325Items) GetByAlertTypeOk() (*[]InlineResponse200325ByAlertType, bool)`

GetByAlertTypeOk returns a tuple with the ByAlertType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByAlertType

`func (o *InlineResponse200325Items) SetByAlertType(v []InlineResponse200325ByAlertType)`

SetByAlertType sets ByAlertType field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


