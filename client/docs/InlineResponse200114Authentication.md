# InlineResponse200114Authentication

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Password** | Pointer to **string** | Password to configure MD5 authentication between BGP peers | [optional] 

## Methods

### NewInlineResponse200114Authentication

`func NewInlineResponse200114Authentication() *InlineResponse200114Authentication`

NewInlineResponse200114Authentication instantiates a new InlineResponse200114Authentication object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200114AuthenticationWithDefaults

`func NewInlineResponse200114AuthenticationWithDefaults() *InlineResponse200114Authentication`

NewInlineResponse200114AuthenticationWithDefaults instantiates a new InlineResponse200114Authentication object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPassword

`func (o *InlineResponse200114Authentication) GetPassword() string`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *InlineResponse200114Authentication) GetPasswordOk() (*string, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *InlineResponse200114Authentication) SetPassword(v string)`

SetPassword sets Password field to given value.

### HasPassword

`func (o *InlineResponse200114Authentication) HasPassword() bool`

HasPassword returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


