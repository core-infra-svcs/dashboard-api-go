# InlineResponse200575SsidSplash

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Mode** | Pointer to **string** | Splash mode | [optional] 
**CaptivePortal** | Pointer to [**InlineResponse200575SsidSplashCaptivePortal**](InlineResponse200575SsidSplashCaptivePortal.md) |  | [optional] 
**Redirect** | Pointer to [**InlineResponse200575SsidSplashRedirect**](InlineResponse200575SsidSplashRedirect.md) |  | [optional] 
**Timeout** | Pointer to **int32** | Splash timeout in minutes. How often users must complete the Splash | [optional] 
**Auth** | Pointer to [**InlineResponse200575SsidSplashAuth**](InlineResponse200575SsidSplashAuth.md) |  | [optional] 
**ControllerUnreachable** | Pointer to [**InlineResponse200575SsidSplashControllerUnreachable**](InlineResponse200575SsidSplashControllerUnreachable.md) |  | [optional] 
**PreAccess** | Pointer to [**InlineResponse200575SsidSplashPreAccess**](InlineResponse200575SsidSplashPreAccess.md) |  | [optional] 

## Methods

### NewInlineResponse200575SsidSplash

`func NewInlineResponse200575SsidSplash() *InlineResponse200575SsidSplash`

NewInlineResponse200575SsidSplash instantiates a new InlineResponse200575SsidSplash object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200575SsidSplashWithDefaults

`func NewInlineResponse200575SsidSplashWithDefaults() *InlineResponse200575SsidSplash`

NewInlineResponse200575SsidSplashWithDefaults instantiates a new InlineResponse200575SsidSplash object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMode

`func (o *InlineResponse200575SsidSplash) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *InlineResponse200575SsidSplash) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *InlineResponse200575SsidSplash) SetMode(v string)`

SetMode sets Mode field to given value.

### HasMode

`func (o *InlineResponse200575SsidSplash) HasMode() bool`

HasMode returns a boolean if a field has been set.

### GetCaptivePortal

`func (o *InlineResponse200575SsidSplash) GetCaptivePortal() InlineResponse200575SsidSplashCaptivePortal`

GetCaptivePortal returns the CaptivePortal field if non-nil, zero value otherwise.

### GetCaptivePortalOk

`func (o *InlineResponse200575SsidSplash) GetCaptivePortalOk() (*InlineResponse200575SsidSplashCaptivePortal, bool)`

GetCaptivePortalOk returns a tuple with the CaptivePortal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaptivePortal

`func (o *InlineResponse200575SsidSplash) SetCaptivePortal(v InlineResponse200575SsidSplashCaptivePortal)`

SetCaptivePortal sets CaptivePortal field to given value.

### HasCaptivePortal

`func (o *InlineResponse200575SsidSplash) HasCaptivePortal() bool`

HasCaptivePortal returns a boolean if a field has been set.

### GetRedirect

`func (o *InlineResponse200575SsidSplash) GetRedirect() InlineResponse200575SsidSplashRedirect`

GetRedirect returns the Redirect field if non-nil, zero value otherwise.

### GetRedirectOk

`func (o *InlineResponse200575SsidSplash) GetRedirectOk() (*InlineResponse200575SsidSplashRedirect, bool)`

GetRedirectOk returns a tuple with the Redirect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedirect

`func (o *InlineResponse200575SsidSplash) SetRedirect(v InlineResponse200575SsidSplashRedirect)`

SetRedirect sets Redirect field to given value.

### HasRedirect

`func (o *InlineResponse200575SsidSplash) HasRedirect() bool`

HasRedirect returns a boolean if a field has been set.

### GetTimeout

`func (o *InlineResponse200575SsidSplash) GetTimeout() int32`

GetTimeout returns the Timeout field if non-nil, zero value otherwise.

### GetTimeoutOk

`func (o *InlineResponse200575SsidSplash) GetTimeoutOk() (*int32, bool)`

GetTimeoutOk returns a tuple with the Timeout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeout

`func (o *InlineResponse200575SsidSplash) SetTimeout(v int32)`

SetTimeout sets Timeout field to given value.

### HasTimeout

`func (o *InlineResponse200575SsidSplash) HasTimeout() bool`

HasTimeout returns a boolean if a field has been set.

### GetAuth

`func (o *InlineResponse200575SsidSplash) GetAuth() InlineResponse200575SsidSplashAuth`

GetAuth returns the Auth field if non-nil, zero value otherwise.

### GetAuthOk

`func (o *InlineResponse200575SsidSplash) GetAuthOk() (*InlineResponse200575SsidSplashAuth, bool)`

GetAuthOk returns a tuple with the Auth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuth

`func (o *InlineResponse200575SsidSplash) SetAuth(v InlineResponse200575SsidSplashAuth)`

SetAuth sets Auth field to given value.

### HasAuth

`func (o *InlineResponse200575SsidSplash) HasAuth() bool`

HasAuth returns a boolean if a field has been set.

### GetControllerUnreachable

`func (o *InlineResponse200575SsidSplash) GetControllerUnreachable() InlineResponse200575SsidSplashControllerUnreachable`

GetControllerUnreachable returns the ControllerUnreachable field if non-nil, zero value otherwise.

### GetControllerUnreachableOk

`func (o *InlineResponse200575SsidSplash) GetControllerUnreachableOk() (*InlineResponse200575SsidSplashControllerUnreachable, bool)`

GetControllerUnreachableOk returns a tuple with the ControllerUnreachable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetControllerUnreachable

`func (o *InlineResponse200575SsidSplash) SetControllerUnreachable(v InlineResponse200575SsidSplashControllerUnreachable)`

SetControllerUnreachable sets ControllerUnreachable field to given value.

### HasControllerUnreachable

`func (o *InlineResponse200575SsidSplash) HasControllerUnreachable() bool`

HasControllerUnreachable returns a boolean if a field has been set.

### GetPreAccess

`func (o *InlineResponse200575SsidSplash) GetPreAccess() InlineResponse200575SsidSplashPreAccess`

GetPreAccess returns the PreAccess field if non-nil, zero value otherwise.

### GetPreAccessOk

`func (o *InlineResponse200575SsidSplash) GetPreAccessOk() (*InlineResponse200575SsidSplashPreAccess, bool)`

GetPreAccessOk returns a tuple with the PreAccess field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreAccess

`func (o *InlineResponse200575SsidSplash) SetPreAccess(v InlineResponse200575SsidSplashPreAccess)`

SetPreAccess sets PreAccess field to given value.

### HasPreAccess

`func (o *InlineResponse200575SsidSplash) HasPreAccess() bool`

HasPreAccess returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


