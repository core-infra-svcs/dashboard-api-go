# InlineResponse200545Clients

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Impacted** | Pointer to [**InlineResponse200545ClientsImpacted**](InlineResponse200545ClientsImpacted.md) |  | [optional] 
**Total** | Pointer to **int32** | Total number of unique clients observed on the SSID. | [optional] 

## Methods

### NewInlineResponse200545Clients

`func NewInlineResponse200545Clients() *InlineResponse200545Clients`

NewInlineResponse200545Clients instantiates a new InlineResponse200545Clients object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200545ClientsWithDefaults

`func NewInlineResponse200545ClientsWithDefaults() *InlineResponse200545Clients`

NewInlineResponse200545ClientsWithDefaults instantiates a new InlineResponse200545Clients object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetImpacted

`func (o *InlineResponse200545Clients) GetImpacted() InlineResponse200545ClientsImpacted`

GetImpacted returns the Impacted field if non-nil, zero value otherwise.

### GetImpactedOk

`func (o *InlineResponse200545Clients) GetImpactedOk() (*InlineResponse200545ClientsImpacted, bool)`

GetImpactedOk returns a tuple with the Impacted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImpacted

`func (o *InlineResponse200545Clients) SetImpacted(v InlineResponse200545ClientsImpacted)`

SetImpacted sets Impacted field to given value.

### HasImpacted

`func (o *InlineResponse200545Clients) HasImpacted() bool`

HasImpacted returns a boolean if a field has been set.

### GetTotal

`func (o *InlineResponse200545Clients) GetTotal() int32`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *InlineResponse200545Clients) GetTotalOk() (*int32, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *InlineResponse200545Clients) SetTotal(v int32)`

SetTotal sets Total field to given value.

### HasTotal

`func (o *InlineResponse200545Clients) HasTotal() bool`

HasTotal returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


