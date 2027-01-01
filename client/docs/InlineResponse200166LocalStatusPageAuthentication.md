# InlineResponse200166LocalStatusPageAuthentication

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | Pointer to **bool** | Enables / disables the authentication on Local Status page(s). Beta: For networks with a Catalyst router, authentication cannot be disabled and must be enabled when localStatusPageEnabled is true. | [optional] 
**Username** | Pointer to **string** | The username used for Local Status Page(s). Setting this to null or empty string will clear the value, allowing you to use the default of &#39;admin&#39;. Beta: For networks with a Catalyst router, only &#39;admin&#39; or null is accepted. | [optional] 

## Methods

### NewInlineResponse200166LocalStatusPageAuthentication

`func NewInlineResponse200166LocalStatusPageAuthentication() *InlineResponse200166LocalStatusPageAuthentication`

NewInlineResponse200166LocalStatusPageAuthentication instantiates a new InlineResponse200166LocalStatusPageAuthentication object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200166LocalStatusPageAuthenticationWithDefaults

`func NewInlineResponse200166LocalStatusPageAuthenticationWithDefaults() *InlineResponse200166LocalStatusPageAuthentication`

NewInlineResponse200166LocalStatusPageAuthenticationWithDefaults instantiates a new InlineResponse200166LocalStatusPageAuthentication object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *InlineResponse200166LocalStatusPageAuthentication) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *InlineResponse200166LocalStatusPageAuthentication) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *InlineResponse200166LocalStatusPageAuthentication) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *InlineResponse200166LocalStatusPageAuthentication) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetUsername

`func (o *InlineResponse200166LocalStatusPageAuthentication) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *InlineResponse200166LocalStatusPageAuthentication) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *InlineResponse200166LocalStatusPageAuthentication) SetUsername(v string)`

SetUsername sets Username field to given value.

### HasUsername

`func (o *InlineResponse200166LocalStatusPageAuthentication) HasUsername() bool`

HasUsername returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


