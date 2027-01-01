# InlineResponse200340Client

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Client ID. | [optional] 
**Mac** | Pointer to **string** | Client MAC address. | [optional] 
**Name** | Pointer to **string** | Client name. | [optional] 
**Username** | Pointer to **string** | Client username. | [optional] 
**Type** | Pointer to **string** | Client type. | [optional] 
**Os** | Pointer to **string** | Client OS. | [optional] 
**Usage** | Pointer to [**InlineResponse200340ClientUsage**](InlineResponse200340ClientUsage.md) |  | [optional] 
**ImpactedClientsUsage** | Pointer to [**InlineResponse200340ClientImpactedClientsUsage**](InlineResponse200340ClientImpactedClientsUsage.md) |  | [optional] 
**Hogging** | Pointer to [**InlineResponse200340ClientHogging**](InlineResponse200340ClientHogging.md) |  | [optional] 

## Methods

### NewInlineResponse200340Client

`func NewInlineResponse200340Client() *InlineResponse200340Client`

NewInlineResponse200340Client instantiates a new InlineResponse200340Client object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200340ClientWithDefaults

`func NewInlineResponse200340ClientWithDefaults() *InlineResponse200340Client`

NewInlineResponse200340ClientWithDefaults instantiates a new InlineResponse200340Client object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *InlineResponse200340Client) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *InlineResponse200340Client) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *InlineResponse200340Client) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *InlineResponse200340Client) HasId() bool`

HasId returns a boolean if a field has been set.

### GetMac

`func (o *InlineResponse200340Client) GetMac() string`

GetMac returns the Mac field if non-nil, zero value otherwise.

### GetMacOk

`func (o *InlineResponse200340Client) GetMacOk() (*string, bool)`

GetMacOk returns a tuple with the Mac field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMac

`func (o *InlineResponse200340Client) SetMac(v string)`

SetMac sets Mac field to given value.

### HasMac

`func (o *InlineResponse200340Client) HasMac() bool`

HasMac returns a boolean if a field has been set.

### GetName

`func (o *InlineResponse200340Client) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineResponse200340Client) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineResponse200340Client) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *InlineResponse200340Client) HasName() bool`

HasName returns a boolean if a field has been set.

### GetUsername

`func (o *InlineResponse200340Client) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *InlineResponse200340Client) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *InlineResponse200340Client) SetUsername(v string)`

SetUsername sets Username field to given value.

### HasUsername

`func (o *InlineResponse200340Client) HasUsername() bool`

HasUsername returns a boolean if a field has been set.

### GetType

`func (o *InlineResponse200340Client) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *InlineResponse200340Client) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *InlineResponse200340Client) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *InlineResponse200340Client) HasType() bool`

HasType returns a boolean if a field has been set.

### GetOs

`func (o *InlineResponse200340Client) GetOs() string`

GetOs returns the Os field if non-nil, zero value otherwise.

### GetOsOk

`func (o *InlineResponse200340Client) GetOsOk() (*string, bool)`

GetOsOk returns a tuple with the Os field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOs

`func (o *InlineResponse200340Client) SetOs(v string)`

SetOs sets Os field to given value.

### HasOs

`func (o *InlineResponse200340Client) HasOs() bool`

HasOs returns a boolean if a field has been set.

### GetUsage

`func (o *InlineResponse200340Client) GetUsage() InlineResponse200340ClientUsage`

GetUsage returns the Usage field if non-nil, zero value otherwise.

### GetUsageOk

`func (o *InlineResponse200340Client) GetUsageOk() (*InlineResponse200340ClientUsage, bool)`

GetUsageOk returns a tuple with the Usage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsage

`func (o *InlineResponse200340Client) SetUsage(v InlineResponse200340ClientUsage)`

SetUsage sets Usage field to given value.

### HasUsage

`func (o *InlineResponse200340Client) HasUsage() bool`

HasUsage returns a boolean if a field has been set.

### GetImpactedClientsUsage

`func (o *InlineResponse200340Client) GetImpactedClientsUsage() InlineResponse200340ClientImpactedClientsUsage`

GetImpactedClientsUsage returns the ImpactedClientsUsage field if non-nil, zero value otherwise.

### GetImpactedClientsUsageOk

`func (o *InlineResponse200340Client) GetImpactedClientsUsageOk() (*InlineResponse200340ClientImpactedClientsUsage, bool)`

GetImpactedClientsUsageOk returns a tuple with the ImpactedClientsUsage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImpactedClientsUsage

`func (o *InlineResponse200340Client) SetImpactedClientsUsage(v InlineResponse200340ClientImpactedClientsUsage)`

SetImpactedClientsUsage sets ImpactedClientsUsage field to given value.

### HasImpactedClientsUsage

`func (o *InlineResponse200340Client) HasImpactedClientsUsage() bool`

HasImpactedClientsUsage returns a boolean if a field has been set.

### GetHogging

`func (o *InlineResponse200340Client) GetHogging() InlineResponse200340ClientHogging`

GetHogging returns the Hogging field if non-nil, zero value otherwise.

### GetHoggingOk

`func (o *InlineResponse200340Client) GetHoggingOk() (*InlineResponse200340ClientHogging, bool)`

GetHoggingOk returns a tuple with the Hogging field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHogging

`func (o *InlineResponse200340Client) SetHogging(v InlineResponse200340ClientHogging)`

SetHogging sets Hogging field to given value.

### HasHogging

`func (o *InlineResponse200340Client) HasHogging() bool`

HasHogging returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


