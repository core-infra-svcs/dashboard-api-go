# InlineResponse200402Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Authority** | Pointer to [**InlineResponse200402Authority**](InlineResponse200402Authority.md) |  | [optional] 
**Feature** | Pointer to [**InlineResponse200402Feature**](InlineResponse200402Feature.md) |  | [optional] 
**Status** | Pointer to **string** | Feature certificate authority lifecycle state: untrusted (new), trusted (in use), revoked, or pending_revoked (revocation in progress). | [optional] 
**Contents** | Pointer to **string** | PEM encoded certificate authority contents with newlines as \\n; null if not generated | [optional] 
**Chain** | Pointer to **string** | PEM bundle of the complete certification path, ordered from this certificate authority up to the self signed root, with newlines as \\n. Only returned when includeChain is true. If a complete path is unavailable for any certificate authority in the response, the request fails rather than returning a partial path. | [optional] 

## Methods

### NewInlineResponse200402Items

`func NewInlineResponse200402Items() *InlineResponse200402Items`

NewInlineResponse200402Items instantiates a new InlineResponse200402Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200402ItemsWithDefaults

`func NewInlineResponse200402ItemsWithDefaults() *InlineResponse200402Items`

NewInlineResponse200402ItemsWithDefaults instantiates a new InlineResponse200402Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAuthority

`func (o *InlineResponse200402Items) GetAuthority() InlineResponse200402Authority`

GetAuthority returns the Authority field if non-nil, zero value otherwise.

### GetAuthorityOk

`func (o *InlineResponse200402Items) GetAuthorityOk() (*InlineResponse200402Authority, bool)`

GetAuthorityOk returns a tuple with the Authority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthority

`func (o *InlineResponse200402Items) SetAuthority(v InlineResponse200402Authority)`

SetAuthority sets Authority field to given value.

### HasAuthority

`func (o *InlineResponse200402Items) HasAuthority() bool`

HasAuthority returns a boolean if a field has been set.

### GetFeature

`func (o *InlineResponse200402Items) GetFeature() InlineResponse200402Feature`

GetFeature returns the Feature field if non-nil, zero value otherwise.

### GetFeatureOk

`func (o *InlineResponse200402Items) GetFeatureOk() (*InlineResponse200402Feature, bool)`

GetFeatureOk returns a tuple with the Feature field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFeature

`func (o *InlineResponse200402Items) SetFeature(v InlineResponse200402Feature)`

SetFeature sets Feature field to given value.

### HasFeature

`func (o *InlineResponse200402Items) HasFeature() bool`

HasFeature returns a boolean if a field has been set.

### GetStatus

`func (o *InlineResponse200402Items) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *InlineResponse200402Items) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *InlineResponse200402Items) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *InlineResponse200402Items) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetContents

`func (o *InlineResponse200402Items) GetContents() string`

GetContents returns the Contents field if non-nil, zero value otherwise.

### GetContentsOk

`func (o *InlineResponse200402Items) GetContentsOk() (*string, bool)`

GetContentsOk returns a tuple with the Contents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContents

`func (o *InlineResponse200402Items) SetContents(v string)`

SetContents sets Contents field to given value.

### HasContents

`func (o *InlineResponse200402Items) HasContents() bool`

HasContents returns a boolean if a field has been set.

### GetChain

`func (o *InlineResponse200402Items) GetChain() string`

GetChain returns the Chain field if non-nil, zero value otherwise.

### GetChainOk

`func (o *InlineResponse200402Items) GetChainOk() (*string, bool)`

GetChainOk returns a tuple with the Chain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChain

`func (o *InlineResponse200402Items) SetChain(v string)`

SetChain sets Chain field to given value.

### HasChain

`func (o *InlineResponse200402Items) HasChain() bool`

HasChain returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


