# InlineResponse200391CampusGateways

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | MCG name | 
**Priority** | **int32** | CG priority for this AP (0 &#x3D; primary, 1 &#x3D; secondary) | 
**Serial** | **string** | MCG serial | 
**Mac** | **string** | MCG mac address | 
**Tunnel** | [**InlineResponse200391Tunnel**](InlineResponse200391Tunnel.md) |  | 
**Data** | [**InlineResponse200391Data**](InlineResponse200391Data.md) |  | 
**Url** | **string** | Link to campus gateway details page | 
**Cluster** | [**InlineResponse200391Cluster**](InlineResponse200391Cluster.md) |  | 

## Methods

### NewInlineResponse200391CampusGateways

`func NewInlineResponse200391CampusGateways(name string, priority int32, serial string, mac string, tunnel InlineResponse200391Tunnel, data InlineResponse200391Data, url string, cluster InlineResponse200391Cluster, ) *InlineResponse200391CampusGateways`

NewInlineResponse200391CampusGateways instantiates a new InlineResponse200391CampusGateways object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200391CampusGatewaysWithDefaults

`func NewInlineResponse200391CampusGatewaysWithDefaults() *InlineResponse200391CampusGateways`

NewInlineResponse200391CampusGatewaysWithDefaults instantiates a new InlineResponse200391CampusGateways object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *InlineResponse200391CampusGateways) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InlineResponse200391CampusGateways) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InlineResponse200391CampusGateways) SetName(v string)`

SetName sets Name field to given value.


### GetPriority

`func (o *InlineResponse200391CampusGateways) GetPriority() int32`

GetPriority returns the Priority field if non-nil, zero value otherwise.

### GetPriorityOk

`func (o *InlineResponse200391CampusGateways) GetPriorityOk() (*int32, bool)`

GetPriorityOk returns a tuple with the Priority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPriority

`func (o *InlineResponse200391CampusGateways) SetPriority(v int32)`

SetPriority sets Priority field to given value.


### GetSerial

`func (o *InlineResponse200391CampusGateways) GetSerial() string`

GetSerial returns the Serial field if non-nil, zero value otherwise.

### GetSerialOk

`func (o *InlineResponse200391CampusGateways) GetSerialOk() (*string, bool)`

GetSerialOk returns a tuple with the Serial field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSerial

`func (o *InlineResponse200391CampusGateways) SetSerial(v string)`

SetSerial sets Serial field to given value.


### GetMac

`func (o *InlineResponse200391CampusGateways) GetMac() string`

GetMac returns the Mac field if non-nil, zero value otherwise.

### GetMacOk

`func (o *InlineResponse200391CampusGateways) GetMacOk() (*string, bool)`

GetMacOk returns a tuple with the Mac field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMac

`func (o *InlineResponse200391CampusGateways) SetMac(v string)`

SetMac sets Mac field to given value.


### GetTunnel

`func (o *InlineResponse200391CampusGateways) GetTunnel() InlineResponse200391Tunnel`

GetTunnel returns the Tunnel field if non-nil, zero value otherwise.

### GetTunnelOk

`func (o *InlineResponse200391CampusGateways) GetTunnelOk() (*InlineResponse200391Tunnel, bool)`

GetTunnelOk returns a tuple with the Tunnel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTunnel

`func (o *InlineResponse200391CampusGateways) SetTunnel(v InlineResponse200391Tunnel)`

SetTunnel sets Tunnel field to given value.


### GetData

`func (o *InlineResponse200391CampusGateways) GetData() InlineResponse200391Data`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *InlineResponse200391CampusGateways) GetDataOk() (*InlineResponse200391Data, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *InlineResponse200391CampusGateways) SetData(v InlineResponse200391Data)`

SetData sets Data field to given value.


### GetUrl

`func (o *InlineResponse200391CampusGateways) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *InlineResponse200391CampusGateways) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *InlineResponse200391CampusGateways) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetCluster

`func (o *InlineResponse200391CampusGateways) GetCluster() InlineResponse200391Cluster`

GetCluster returns the Cluster field if non-nil, zero value otherwise.

### GetClusterOk

`func (o *InlineResponse200391CampusGateways) GetClusterOk() (*InlineResponse200391Cluster, bool)`

GetClusterOk returns a tuple with the Cluster field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCluster

`func (o *InlineResponse200391CampusGateways) SetCluster(v InlineResponse200391Cluster)`

SetCluster sets Cluster field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


