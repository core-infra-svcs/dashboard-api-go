# InlineObject31

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Command** | Pointer to **string** | Allowlisted command to execute. Defaults to cat when filePath is provided. | [optional] 
**FilePath** | Pointer to **string** | Allowlisted file or directory path used by cat, grep, head, ls, and wc -l. | [optional] 
**ClickHandler** | Pointer to **string** | Allowlisted read-only Click handler used by click_read. | [optional] 
**Args** | Pointer to **string** | Optional Click handler parameter used by click_read. | [optional] 
**Filter** | Pointer to **string** | Optional case-insensitive literal output filter; required for grep. | [optional] 
**Lines** | Pointer to **int32** | Maximum lines returned by head. Defaults to 10. | [optional] 
**Flags** | Pointer to **string** | Optional flags for grep (-i) or ls (-ltrahs). | [optional] 
**Operation** | Pointer to **string** | Compatibility read operation. Supported values are fileRead and clickRead. | [optional] 
**Path** | Pointer to **string** | Compatibility file path or Click handler path. | [optional] 
**Param** | Pointer to **string** | Optional Click handler parameter for clickRead operations. | [optional] 
**MaxBytes** | Pointer to **int32** | Optional maximum response bytes to return. | [optional] 
**TimeoutMs** | Pointer to **int32** | Optional device request timeout in milliseconds. | [optional] 
**AllowRestricted** | Pointer to **bool** | Must be true when requesting a restricted path such as /storage/config. | [optional] 
**Purpose** | Pointer to **string** | Optional caller-supplied purpose for the read request. | [optional] 
**Callback** | Pointer to [**DevicesSerialLiveToolsArpTableCallback**](DevicesSerialLiveToolsArpTableCallback.md) |  | [optional] 

## Methods

### NewInlineObject31

`func NewInlineObject31() *InlineObject31`

NewInlineObject31 instantiates a new InlineObject31 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineObject31WithDefaults

`func NewInlineObject31WithDefaults() *InlineObject31`

NewInlineObject31WithDefaults instantiates a new InlineObject31 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCommand

`func (o *InlineObject31) GetCommand() string`

GetCommand returns the Command field if non-nil, zero value otherwise.

### GetCommandOk

`func (o *InlineObject31) GetCommandOk() (*string, bool)`

GetCommandOk returns a tuple with the Command field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommand

`func (o *InlineObject31) SetCommand(v string)`

SetCommand sets Command field to given value.

### HasCommand

`func (o *InlineObject31) HasCommand() bool`

HasCommand returns a boolean if a field has been set.

### GetFilePath

`func (o *InlineObject31) GetFilePath() string`

GetFilePath returns the FilePath field if non-nil, zero value otherwise.

### GetFilePathOk

`func (o *InlineObject31) GetFilePathOk() (*string, bool)`

GetFilePathOk returns a tuple with the FilePath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilePath

`func (o *InlineObject31) SetFilePath(v string)`

SetFilePath sets FilePath field to given value.

### HasFilePath

`func (o *InlineObject31) HasFilePath() bool`

HasFilePath returns a boolean if a field has been set.

### GetClickHandler

`func (o *InlineObject31) GetClickHandler() string`

GetClickHandler returns the ClickHandler field if non-nil, zero value otherwise.

### GetClickHandlerOk

`func (o *InlineObject31) GetClickHandlerOk() (*string, bool)`

GetClickHandlerOk returns a tuple with the ClickHandler field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClickHandler

`func (o *InlineObject31) SetClickHandler(v string)`

SetClickHandler sets ClickHandler field to given value.

### HasClickHandler

`func (o *InlineObject31) HasClickHandler() bool`

HasClickHandler returns a boolean if a field has been set.

### GetArgs

`func (o *InlineObject31) GetArgs() string`

GetArgs returns the Args field if non-nil, zero value otherwise.

### GetArgsOk

`func (o *InlineObject31) GetArgsOk() (*string, bool)`

GetArgsOk returns a tuple with the Args field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArgs

`func (o *InlineObject31) SetArgs(v string)`

SetArgs sets Args field to given value.

### HasArgs

`func (o *InlineObject31) HasArgs() bool`

HasArgs returns a boolean if a field has been set.

### GetFilter

`func (o *InlineObject31) GetFilter() string`

GetFilter returns the Filter field if non-nil, zero value otherwise.

### GetFilterOk

`func (o *InlineObject31) GetFilterOk() (*string, bool)`

GetFilterOk returns a tuple with the Filter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilter

`func (o *InlineObject31) SetFilter(v string)`

SetFilter sets Filter field to given value.

### HasFilter

`func (o *InlineObject31) HasFilter() bool`

HasFilter returns a boolean if a field has been set.

### GetLines

`func (o *InlineObject31) GetLines() int32`

GetLines returns the Lines field if non-nil, zero value otherwise.

### GetLinesOk

`func (o *InlineObject31) GetLinesOk() (*int32, bool)`

GetLinesOk returns a tuple with the Lines field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLines

`func (o *InlineObject31) SetLines(v int32)`

SetLines sets Lines field to given value.

### HasLines

`func (o *InlineObject31) HasLines() bool`

HasLines returns a boolean if a field has been set.

### GetFlags

`func (o *InlineObject31) GetFlags() string`

GetFlags returns the Flags field if non-nil, zero value otherwise.

### GetFlagsOk

`func (o *InlineObject31) GetFlagsOk() (*string, bool)`

GetFlagsOk returns a tuple with the Flags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFlags

`func (o *InlineObject31) SetFlags(v string)`

SetFlags sets Flags field to given value.

### HasFlags

`func (o *InlineObject31) HasFlags() bool`

HasFlags returns a boolean if a field has been set.

### GetOperation

`func (o *InlineObject31) GetOperation() string`

GetOperation returns the Operation field if non-nil, zero value otherwise.

### GetOperationOk

`func (o *InlineObject31) GetOperationOk() (*string, bool)`

GetOperationOk returns a tuple with the Operation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperation

`func (o *InlineObject31) SetOperation(v string)`

SetOperation sets Operation field to given value.

### HasOperation

`func (o *InlineObject31) HasOperation() bool`

HasOperation returns a boolean if a field has been set.

### GetPath

`func (o *InlineObject31) GetPath() string`

GetPath returns the Path field if non-nil, zero value otherwise.

### GetPathOk

`func (o *InlineObject31) GetPathOk() (*string, bool)`

GetPathOk returns a tuple with the Path field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPath

`func (o *InlineObject31) SetPath(v string)`

SetPath sets Path field to given value.

### HasPath

`func (o *InlineObject31) HasPath() bool`

HasPath returns a boolean if a field has been set.

### GetParam

`func (o *InlineObject31) GetParam() string`

GetParam returns the Param field if non-nil, zero value otherwise.

### GetParamOk

`func (o *InlineObject31) GetParamOk() (*string, bool)`

GetParamOk returns a tuple with the Param field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParam

`func (o *InlineObject31) SetParam(v string)`

SetParam sets Param field to given value.

### HasParam

`func (o *InlineObject31) HasParam() bool`

HasParam returns a boolean if a field has been set.

### GetMaxBytes

`func (o *InlineObject31) GetMaxBytes() int32`

GetMaxBytes returns the MaxBytes field if non-nil, zero value otherwise.

### GetMaxBytesOk

`func (o *InlineObject31) GetMaxBytesOk() (*int32, bool)`

GetMaxBytesOk returns a tuple with the MaxBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxBytes

`func (o *InlineObject31) SetMaxBytes(v int32)`

SetMaxBytes sets MaxBytes field to given value.

### HasMaxBytes

`func (o *InlineObject31) HasMaxBytes() bool`

HasMaxBytes returns a boolean if a field has been set.

### GetTimeoutMs

`func (o *InlineObject31) GetTimeoutMs() int32`

GetTimeoutMs returns the TimeoutMs field if non-nil, zero value otherwise.

### GetTimeoutMsOk

`func (o *InlineObject31) GetTimeoutMsOk() (*int32, bool)`

GetTimeoutMsOk returns a tuple with the TimeoutMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeoutMs

`func (o *InlineObject31) SetTimeoutMs(v int32)`

SetTimeoutMs sets TimeoutMs field to given value.

### HasTimeoutMs

`func (o *InlineObject31) HasTimeoutMs() bool`

HasTimeoutMs returns a boolean if a field has been set.

### GetAllowRestricted

`func (o *InlineObject31) GetAllowRestricted() bool`

GetAllowRestricted returns the AllowRestricted field if non-nil, zero value otherwise.

### GetAllowRestrictedOk

`func (o *InlineObject31) GetAllowRestrictedOk() (*bool, bool)`

GetAllowRestrictedOk returns a tuple with the AllowRestricted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowRestricted

`func (o *InlineObject31) SetAllowRestricted(v bool)`

SetAllowRestricted sets AllowRestricted field to given value.

### HasAllowRestricted

`func (o *InlineObject31) HasAllowRestricted() bool`

HasAllowRestricted returns a boolean if a field has been set.

### GetPurpose

`func (o *InlineObject31) GetPurpose() string`

GetPurpose returns the Purpose field if non-nil, zero value otherwise.

### GetPurposeOk

`func (o *InlineObject31) GetPurposeOk() (*string, bool)`

GetPurposeOk returns a tuple with the Purpose field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPurpose

`func (o *InlineObject31) SetPurpose(v string)`

SetPurpose sets Purpose field to given value.

### HasPurpose

`func (o *InlineObject31) HasPurpose() bool`

HasPurpose returns a boolean if a field has been set.

### GetCallback

`func (o *InlineObject31) GetCallback() DevicesSerialLiveToolsArpTableCallback`

GetCallback returns the Callback field if non-nil, zero value otherwise.

### GetCallbackOk

`func (o *InlineObject31) GetCallbackOk() (*DevicesSerialLiveToolsArpTableCallback, bool)`

GetCallbackOk returns a tuple with the Callback field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCallback

`func (o *InlineObject31) SetCallback(v DevicesSerialLiveToolsArpTableCallback)`

SetCallback sets Callback field to given value.

### HasCallback

`func (o *InlineObject31) HasCallback() bool`

HasCallback returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


