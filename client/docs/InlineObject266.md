# InlineObject266

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Contents** | **string** | The private key and certificate used to inspect HTTPS traffic. The certificate must be in .pem format. | 
**Serials** | **[]string** | Serial numbers of the security appliances that will receive the new HTTPS certificate for HTTPS Inspection | 

## Methods

### NewInlineObject266

`func NewInlineObject266(contents string, serials []string, ) *InlineObject266`

NewInlineObject266 instantiates a new InlineObject266 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineObject266WithDefaults

`func NewInlineObject266WithDefaults() *InlineObject266`

NewInlineObject266WithDefaults instantiates a new InlineObject266 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContents

`func (o *InlineObject266) GetContents() string`

GetContents returns the Contents field if non-nil, zero value otherwise.

### GetContentsOk

`func (o *InlineObject266) GetContentsOk() (*string, bool)`

GetContentsOk returns a tuple with the Contents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContents

`func (o *InlineObject266) SetContents(v string)`

SetContents sets Contents field to given value.


### GetSerials

`func (o *InlineObject266) GetSerials() []string`

GetSerials returns the Serials field if non-nil, zero value otherwise.

### GetSerialsOk

`func (o *InlineObject266) GetSerialsOk() (*[]string, bool)`

GetSerialsOk returns a tuple with the Serials field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSerials

`func (o *InlineObject266) SetSerials(v []string)`

SetSerials sets Serials field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


