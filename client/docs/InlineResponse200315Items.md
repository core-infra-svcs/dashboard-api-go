# InlineResponse200315Items

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Source** | [**InlineResponse200315Source**](InlineResponse200315Source.md) |  | 
**Hub** | [**InlineResponse200315Hub**](InlineResponse200315Hub.md) |  | 
**Vrfs** | [**[]InlineResponse200315Vrfs**](InlineResponse200315Vrfs.md) | The mapped VRFs. A mapping without VRFs returns an empty array. | 

## Methods

### NewInlineResponse200315Items

`func NewInlineResponse200315Items(source InlineResponse200315Source, hub InlineResponse200315Hub, vrfs []InlineResponse200315Vrfs, ) *InlineResponse200315Items`

NewInlineResponse200315Items instantiates a new InlineResponse200315Items object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200315ItemsWithDefaults

`func NewInlineResponse200315ItemsWithDefaults() *InlineResponse200315Items`

NewInlineResponse200315ItemsWithDefaults instantiates a new InlineResponse200315Items object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSource

`func (o *InlineResponse200315Items) GetSource() InlineResponse200315Source`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *InlineResponse200315Items) GetSourceOk() (*InlineResponse200315Source, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *InlineResponse200315Items) SetSource(v InlineResponse200315Source)`

SetSource sets Source field to given value.


### GetHub

`func (o *InlineResponse200315Items) GetHub() InlineResponse200315Hub`

GetHub returns the Hub field if non-nil, zero value otherwise.

### GetHubOk

`func (o *InlineResponse200315Items) GetHubOk() (*InlineResponse200315Hub, bool)`

GetHubOk returns a tuple with the Hub field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHub

`func (o *InlineResponse200315Items) SetHub(v InlineResponse200315Hub)`

SetHub sets Hub field to given value.


### GetVrfs

`func (o *InlineResponse200315Items) GetVrfs() []InlineResponse200315Vrfs`

GetVrfs returns the Vrfs field if non-nil, zero value otherwise.

### GetVrfsOk

`func (o *InlineResponse200315Items) GetVrfsOk() (*[]InlineResponse200315Vrfs, bool)`

GetVrfsOk returns a tuple with the Vrfs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVrfs

`func (o *InlineResponse200315Items) SetVrfs(v []InlineResponse200315Vrfs)`

SetVrfs sets Vrfs field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


