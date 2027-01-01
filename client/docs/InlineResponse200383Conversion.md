# InlineResponse200383Conversion

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | **string** | Mutually exclusive current conversion display status. available means the device is assigned to a network with no active conversion. actionRequired means prechecks failed; readyToConvert means prechecks passed and conversion has not started; inProgress means prechecks or conversion are running; readyForOnboarding means conversion succeeded but target onboarding is incomplete; completed means target onboarding succeeded; failed means conversion execution failed. Values are case-sensitive and have no default. | 

## Methods

### NewInlineResponse200383Conversion

`func NewInlineResponse200383Conversion(status string, ) *InlineResponse200383Conversion`

NewInlineResponse200383Conversion instantiates a new InlineResponse200383Conversion object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200383ConversionWithDefaults

`func NewInlineResponse200383ConversionWithDefaults() *InlineResponse200383Conversion`

NewInlineResponse200383ConversionWithDefaults instantiates a new InlineResponse200383Conversion object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatus

`func (o *InlineResponse200383Conversion) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *InlineResponse200383Conversion) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *InlineResponse200383Conversion) SetStatus(v string)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


