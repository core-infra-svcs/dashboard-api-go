# InlineResponse200326ConfigurationAlertDestinationsWebhook

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | Pointer to **bool** | Whether or not the webhook channel is enabled for this alert type | [optional] 
**Recipients** | Pointer to [**[]InlineResponse200326ConfigurationAlertDestinationsWebhookRecipients**](InlineResponse200326ConfigurationAlertDestinationsWebhookRecipients.md) | List of webhook recipients | [optional] 

## Methods

### NewInlineResponse200326ConfigurationAlertDestinationsWebhook

`func NewInlineResponse200326ConfigurationAlertDestinationsWebhook() *InlineResponse200326ConfigurationAlertDestinationsWebhook`

NewInlineResponse200326ConfigurationAlertDestinationsWebhook instantiates a new InlineResponse200326ConfigurationAlertDestinationsWebhook object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200326ConfigurationAlertDestinationsWebhookWithDefaults

`func NewInlineResponse200326ConfigurationAlertDestinationsWebhookWithDefaults() *InlineResponse200326ConfigurationAlertDestinationsWebhook`

NewInlineResponse200326ConfigurationAlertDestinationsWebhookWithDefaults instantiates a new InlineResponse200326ConfigurationAlertDestinationsWebhook object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *InlineResponse200326ConfigurationAlertDestinationsWebhook) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *InlineResponse200326ConfigurationAlertDestinationsWebhook) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *InlineResponse200326ConfigurationAlertDestinationsWebhook) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *InlineResponse200326ConfigurationAlertDestinationsWebhook) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetRecipients

`func (o *InlineResponse200326ConfigurationAlertDestinationsWebhook) GetRecipients() []InlineResponse200326ConfigurationAlertDestinationsWebhookRecipients`

GetRecipients returns the Recipients field if non-nil, zero value otherwise.

### GetRecipientsOk

`func (o *InlineResponse200326ConfigurationAlertDestinationsWebhook) GetRecipientsOk() (*[]InlineResponse200326ConfigurationAlertDestinationsWebhookRecipients, bool)`

GetRecipientsOk returns a tuple with the Recipients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecipients

`func (o *InlineResponse200326ConfigurationAlertDestinationsWebhook) SetRecipients(v []InlineResponse200326ConfigurationAlertDestinationsWebhookRecipients)`

SetRecipients sets Recipients field to given value.

### HasRecipients

`func (o *InlineResponse200326ConfigurationAlertDestinationsWebhook) HasRecipients() bool`

HasRecipients returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


