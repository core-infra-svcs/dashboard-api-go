# InlineResponse200461Shipping

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Shipments** | Pointer to [**[]InlineResponse200461ShippingShipments**](InlineResponse200461ShippingShipments.md) | Hardware shipments for this order | [optional] 
**Pending** | Pointer to [**InlineResponse200461ShippingPending**](InlineResponse200461ShippingPending.md) |  | [optional] 

## Methods

### NewInlineResponse200461Shipping

`func NewInlineResponse200461Shipping() *InlineResponse200461Shipping`

NewInlineResponse200461Shipping instantiates a new InlineResponse200461Shipping object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200461ShippingWithDefaults

`func NewInlineResponse200461ShippingWithDefaults() *InlineResponse200461Shipping`

NewInlineResponse200461ShippingWithDefaults instantiates a new InlineResponse200461Shipping object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetShipments

`func (o *InlineResponse200461Shipping) GetShipments() []InlineResponse200461ShippingShipments`

GetShipments returns the Shipments field if non-nil, zero value otherwise.

### GetShipmentsOk

`func (o *InlineResponse200461Shipping) GetShipmentsOk() (*[]InlineResponse200461ShippingShipments, bool)`

GetShipmentsOk returns a tuple with the Shipments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShipments

`func (o *InlineResponse200461Shipping) SetShipments(v []InlineResponse200461ShippingShipments)`

SetShipments sets Shipments field to given value.

### HasShipments

`func (o *InlineResponse200461Shipping) HasShipments() bool`

HasShipments returns a boolean if a field has been set.

### GetPending

`func (o *InlineResponse200461Shipping) GetPending() InlineResponse200461ShippingPending`

GetPending returns the Pending field if non-nil, zero value otherwise.

### GetPendingOk

`func (o *InlineResponse200461Shipping) GetPendingOk() (*InlineResponse200461ShippingPending, bool)`

GetPendingOk returns a tuple with the Pending field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPending

`func (o *InlineResponse200461Shipping) SetPending(v InlineResponse200461ShippingPending)`

SetPending sets Pending field to given value.

### HasPending

`func (o *InlineResponse200461Shipping) HasPending() bool`

HasPending returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


