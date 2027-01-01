# InlineResponse200105Applications

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Application&#39;s Meraki ID. | 
**Name** | **string** | Application&#39;s name. | 
**Protocol** | **string** | Protocol. | 
**Source** | Pointer to [**InlineResponse200105Source**](InlineResponse200105Source.md) |  | [optional] 

## Methods

### NewInlineResponse200105Applications

`func NewInlineResponse200105Applications(id string, name string, protocol string, ) *InlineResponse200105Applications`

NewInlineResponse200105Applications instantiates a new InlineResponse200105Applications object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200105ApplicationsWithDefaults

`func NewInlineResponse200105ApplicationsWithDefaults() *InlineResponse200105Applications`

NewInlineResponse200105ApplicationsWithDefaults instantiates a new InlineResponse200105Applications object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *InlineResponse200105Applications) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *InlineResponse200105Applications) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *InlineResponse200105Applications) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *InlineResponse200105Applications) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineResponse200105Applications) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineResponse200105Applications) SetName(v string)`

SetName sets Name field to given value.


### GetProtocol

`func (o *InlineResponse200105Applications) GetProtocol() string`

GetProtocol returns the Protocol field if non-nil, zero value otherwise.

### GetProtocolOk

`func (o *InlineResponse200105Applications) GetProtocolOk() (*string, bool)`

GetProtocolOk returns a tuple with the Protocol field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProtocol

`func (o *InlineResponse200105Applications) SetProtocol(v string)`

SetProtocol sets Protocol field to given value.


### GetSource

`func (o *InlineResponse200105Applications) GetSource() InlineResponse200105Source`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *InlineResponse200105Applications) GetSourceOk() (*InlineResponse200105Source, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *InlineResponse200105Applications) SetSource(v InlineResponse200105Source)`

SetSource sets Source field to given value.

### HasSource

`func (o *InlineResponse200105Applications) HasSource() bool`

HasSource returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


