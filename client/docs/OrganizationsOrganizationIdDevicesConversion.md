# OrganizationsOrganizationIdDevicesConversion

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | **NullableString** | Mutually exclusive current conversion display status when conversion applies. available means the device is assigned to a network with no active conversion. actionRequired means prechecks failed; readyToConvert means prechecks passed and conversion has not started; inProgress means prechecks or conversion are running; readyForOnboarding means conversion succeeded but target onboarding is incomplete; completed means target onboarding succeeded; failed means conversion execution failed. Values are case-sensitive and have no default. null means conversion does not apply to the device product type. | 

## Methods

### NewOrganizationsOrganizationIdDevicesConversion

`func NewOrganizationsOrganizationIdDevicesConversion(status NullableString, ) *OrganizationsOrganizationIdDevicesConversion`

NewOrganizationsOrganizationIdDevicesConversion instantiates a new OrganizationsOrganizationIdDevicesConversion object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrganizationsOrganizationIdDevicesConversionWithDefaults

`func NewOrganizationsOrganizationIdDevicesConversionWithDefaults() *OrganizationsOrganizationIdDevicesConversion`

NewOrganizationsOrganizationIdDevicesConversionWithDefaults instantiates a new OrganizationsOrganizationIdDevicesConversion object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatus

`func (o *OrganizationsOrganizationIdDevicesConversion) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *OrganizationsOrganizationIdDevicesConversion) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *OrganizationsOrganizationIdDevicesConversion) SetStatus(v string)`

SetStatus sets Status field to given value.


### SetStatusNil

`func (o *OrganizationsOrganizationIdDevicesConversion) SetStatusNil(b bool)`

 SetStatusNil sets the value for Status to be an explicit nil

### UnsetStatus
`func (o *OrganizationsOrganizationIdDevicesConversion) UnsetStatus()`

UnsetStatus ensures that no value is present for Status, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


