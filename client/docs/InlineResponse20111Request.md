# InlineResponse20111Request

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Command** | Pointer to **string** | Command executed by the readFile live tool. | [optional] 
**FilePath** | Pointer to **string** | Path of the file requested from the device for cat/readFile commands. | [optional] 
**ClickHandler** | Pointer to **string** | Allowlisted click_read handler when command is click_read. | [optional] 
**Args** | Pointer to **string** | Optional click_read parameter string. | [optional] 
**Filter** | Pointer to **string** | Optional case-insensitive literal output filter. | [optional] 
**Lines** | Pointer to **int32** | Maximum lines returned by head. | [optional] 
**Flags** | Pointer to **string** | Optional grep or ls flags. | [optional] 
**Purpose** | Pointer to **string** | Optional caller-provided metadata describing why the readFile request was submitted. | [optional] 

## Methods

### NewInlineResponse20111Request

`func NewInlineResponse20111Request() *InlineResponse20111Request`

NewInlineResponse20111Request instantiates a new InlineResponse20111Request object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse20111RequestWithDefaults

`func NewInlineResponse20111RequestWithDefaults() *InlineResponse20111Request`

NewInlineResponse20111RequestWithDefaults instantiates a new InlineResponse20111Request object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCommand

`func (o *InlineResponse20111Request) GetCommand() string`

GetCommand returns the Command field if non-nil, zero value otherwise.

### GetCommandOk

`func (o *InlineResponse20111Request) GetCommandOk() (*string, bool)`

GetCommandOk returns a tuple with the Command field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommand

`func (o *InlineResponse20111Request) SetCommand(v string)`

SetCommand sets Command field to given value.

### HasCommand

`func (o *InlineResponse20111Request) HasCommand() bool`

HasCommand returns a boolean if a field has been set.

### GetFilePath

`func (o *InlineResponse20111Request) GetFilePath() string`

GetFilePath returns the FilePath field if non-nil, zero value otherwise.

### GetFilePathOk

`func (o *InlineResponse20111Request) GetFilePathOk() (*string, bool)`

GetFilePathOk returns a tuple with the FilePath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilePath

`func (o *InlineResponse20111Request) SetFilePath(v string)`

SetFilePath sets FilePath field to given value.

### HasFilePath

`func (o *InlineResponse20111Request) HasFilePath() bool`

HasFilePath returns a boolean if a field has been set.

### GetClickHandler

`func (o *InlineResponse20111Request) GetClickHandler() string`

GetClickHandler returns the ClickHandler field if non-nil, zero value otherwise.

### GetClickHandlerOk

`func (o *InlineResponse20111Request) GetClickHandlerOk() (*string, bool)`

GetClickHandlerOk returns a tuple with the ClickHandler field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClickHandler

`func (o *InlineResponse20111Request) SetClickHandler(v string)`

SetClickHandler sets ClickHandler field to given value.

### HasClickHandler

`func (o *InlineResponse20111Request) HasClickHandler() bool`

HasClickHandler returns a boolean if a field has been set.

### GetArgs

`func (o *InlineResponse20111Request) GetArgs() string`

GetArgs returns the Args field if non-nil, zero value otherwise.

### GetArgsOk

`func (o *InlineResponse20111Request) GetArgsOk() (*string, bool)`

GetArgsOk returns a tuple with the Args field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArgs

`func (o *InlineResponse20111Request) SetArgs(v string)`

SetArgs sets Args field to given value.

### HasArgs

`func (o *InlineResponse20111Request) HasArgs() bool`

HasArgs returns a boolean if a field has been set.

### GetFilter

`func (o *InlineResponse20111Request) GetFilter() string`

GetFilter returns the Filter field if non-nil, zero value otherwise.

### GetFilterOk

`func (o *InlineResponse20111Request) GetFilterOk() (*string, bool)`

GetFilterOk returns a tuple with the Filter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilter

`func (o *InlineResponse20111Request) SetFilter(v string)`

SetFilter sets Filter field to given value.

### HasFilter

`func (o *InlineResponse20111Request) HasFilter() bool`

HasFilter returns a boolean if a field has been set.

### GetLines

`func (o *InlineResponse20111Request) GetLines() int32`

GetLines returns the Lines field if non-nil, zero value otherwise.

### GetLinesOk

`func (o *InlineResponse20111Request) GetLinesOk() (*int32, bool)`

GetLinesOk returns a tuple with the Lines field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLines

`func (o *InlineResponse20111Request) SetLines(v int32)`

SetLines sets Lines field to given value.

### HasLines

`func (o *InlineResponse20111Request) HasLines() bool`

HasLines returns a boolean if a field has been set.

### GetFlags

`func (o *InlineResponse20111Request) GetFlags() string`

GetFlags returns the Flags field if non-nil, zero value otherwise.

### GetFlagsOk

`func (o *InlineResponse20111Request) GetFlagsOk() (*string, bool)`

GetFlagsOk returns a tuple with the Flags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFlags

`func (o *InlineResponse20111Request) SetFlags(v string)`

SetFlags sets Flags field to given value.

### HasFlags

`func (o *InlineResponse20111Request) HasFlags() bool`

HasFlags returns a boolean if a field has been set.

### GetPurpose

`func (o *InlineResponse20111Request) GetPurpose() string`

GetPurpose returns the Purpose field if non-nil, zero value otherwise.

### GetPurposeOk

`func (o *InlineResponse20111Request) GetPurposeOk() (*string, bool)`

GetPurposeOk returns a tuple with the Purpose field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPurpose

`func (o *InlineResponse20111Request) SetPurpose(v string)`

SetPurpose sets Purpose field to given value.

### HasPurpose

`func (o *InlineResponse20111Request) HasPurpose() bool`

HasPurpose returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


