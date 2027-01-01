# InlineResponse200403

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Authority** | Pointer to [**InlineResponse200402Authority**](InlineResponse200402Authority.md) |  | [optional] 
**Feature** | Pointer to [**InlineResponse200402Feature**](InlineResponse200402Feature.md) |  | [optional] 
**Status** | Pointer to **string** | Feature certificate authority lifecycle state: untrusted (new), trusted (in use), revoked, or pending_revoked (revocation in progress). | [optional] 
**Contents** | Pointer to **string** | PEM encoded certificate authority contents with newlines as \\n; null if not generated | [optional] 

## Methods

### NewInlineResponse200403

`func NewInlineResponse200403() *InlineResponse200403`

NewInlineResponse200403 instantiates a new InlineResponse200403 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200403WithDefaults

`func NewInlineResponse200403WithDefaults() *InlineResponse200403`

NewInlineResponse200403WithDefaults instantiates a new InlineResponse200403 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAuthority

`func (o *InlineResponse200403) GetAuthority() InlineResponse200402Authority`

GetAuthority returns the Authority field if non-nil, zero value otherwise.

### GetAuthorityOk

`func (o *InlineResponse200403) GetAuthorityOk() (*InlineResponse200402Authority, bool)`

GetAuthorityOk returns a tuple with the Authority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthority

`func (o *InlineResponse200403) SetAuthority(v InlineResponse200402Authority)`

SetAuthority sets Authority field to given value.

### HasAuthority

`func (o *InlineResponse200403) HasAuthority() bool`

HasAuthority returns a boolean if a field has been set.

### GetFeature

`func (o *InlineResponse200403) GetFeature() InlineResponse200402Feature`

GetFeature returns the Feature field if non-nil, zero value otherwise.

### GetFeatureOk

`func (o *InlineResponse200403) GetFeatureOk() (*InlineResponse200402Feature, bool)`

GetFeatureOk returns a tuple with the Feature field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFeature

`func (o *InlineResponse200403) SetFeature(v InlineResponse200402Feature)`

SetFeature sets Feature field to given value.

### HasFeature

`func (o *InlineResponse200403) HasFeature() bool`

HasFeature returns a boolean if a field has been set.

### GetStatus

`func (o *InlineResponse200403) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *InlineResponse200403) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *InlineResponse200403) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *InlineResponse200403) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetContents

`func (o *InlineResponse200403) GetContents() string`

GetContents returns the Contents field if non-nil, zero value otherwise.

### GetContentsOk

`func (o *InlineResponse200403) GetContentsOk() (*string, bool)`

GetContentsOk returns a tuple with the Contents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContents

`func (o *InlineResponse200403) SetContents(v string)`

SetContents sets Contents field to given value.

### HasContents

`func (o *InlineResponse200403) HasContents() bool`

HasContents returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


