# InlineResponse200575SsidAddressing

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Mode** | Pointer to **string** | Addressing mode | [optional] 
**AdultContentFiltering** | Pointer to [**InlineResponse200575SsidAddressingAdultContentFiltering**](InlineResponse200575SsidAddressingAdultContentFiltering.md) |  | [optional] 
**DnsRewrite** | Pointer to [**InlineResponse200575SsidAddressingDnsRewrite**](InlineResponse200575SsidAddressingDnsRewrite.md) |  | [optional] 
**BonjourForwarding** | Pointer to [**InlineResponse200575SsidAddressingBonjourForwarding**](InlineResponse200575SsidAddressingBonjourForwarding.md) |  | [optional] 
**Mdns** | Pointer to [**InlineResponse200575SsidAddressingMdns**](InlineResponse200575SsidAddressingMdns.md) |  | [optional] 
**Radius** | Pointer to [**InlineResponse200575SsidAddressingRadius**](InlineResponse200575SsidAddressingRadius.md) |  | [optional] 

## Methods

### NewInlineResponse200575SsidAddressing

`func NewInlineResponse200575SsidAddressing() *InlineResponse200575SsidAddressing`

NewInlineResponse200575SsidAddressing instantiates a new InlineResponse200575SsidAddressing object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse200575SsidAddressingWithDefaults

`func NewInlineResponse200575SsidAddressingWithDefaults() *InlineResponse200575SsidAddressing`

NewInlineResponse200575SsidAddressingWithDefaults instantiates a new InlineResponse200575SsidAddressing object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMode

`func (o *InlineResponse200575SsidAddressing) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *InlineResponse200575SsidAddressing) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *InlineResponse200575SsidAddressing) SetMode(v string)`

SetMode sets Mode field to given value.

### HasMode

`func (o *InlineResponse200575SsidAddressing) HasMode() bool`

HasMode returns a boolean if a field has been set.

### GetAdultContentFiltering

`func (o *InlineResponse200575SsidAddressing) GetAdultContentFiltering() InlineResponse200575SsidAddressingAdultContentFiltering`

GetAdultContentFiltering returns the AdultContentFiltering field if non-nil, zero value otherwise.

### GetAdultContentFilteringOk

`func (o *InlineResponse200575SsidAddressing) GetAdultContentFilteringOk() (*InlineResponse200575SsidAddressingAdultContentFiltering, bool)`

GetAdultContentFilteringOk returns a tuple with the AdultContentFiltering field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdultContentFiltering

`func (o *InlineResponse200575SsidAddressing) SetAdultContentFiltering(v InlineResponse200575SsidAddressingAdultContentFiltering)`

SetAdultContentFiltering sets AdultContentFiltering field to given value.

### HasAdultContentFiltering

`func (o *InlineResponse200575SsidAddressing) HasAdultContentFiltering() bool`

HasAdultContentFiltering returns a boolean if a field has been set.

### GetDnsRewrite

`func (o *InlineResponse200575SsidAddressing) GetDnsRewrite() InlineResponse200575SsidAddressingDnsRewrite`

GetDnsRewrite returns the DnsRewrite field if non-nil, zero value otherwise.

### GetDnsRewriteOk

`func (o *InlineResponse200575SsidAddressing) GetDnsRewriteOk() (*InlineResponse200575SsidAddressingDnsRewrite, bool)`

GetDnsRewriteOk returns a tuple with the DnsRewrite field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsRewrite

`func (o *InlineResponse200575SsidAddressing) SetDnsRewrite(v InlineResponse200575SsidAddressingDnsRewrite)`

SetDnsRewrite sets DnsRewrite field to given value.

### HasDnsRewrite

`func (o *InlineResponse200575SsidAddressing) HasDnsRewrite() bool`

HasDnsRewrite returns a boolean if a field has been set.

### GetBonjourForwarding

`func (o *InlineResponse200575SsidAddressing) GetBonjourForwarding() InlineResponse200575SsidAddressingBonjourForwarding`

GetBonjourForwarding returns the BonjourForwarding field if non-nil, zero value otherwise.

### GetBonjourForwardingOk

`func (o *InlineResponse200575SsidAddressing) GetBonjourForwardingOk() (*InlineResponse200575SsidAddressingBonjourForwarding, bool)`

GetBonjourForwardingOk returns a tuple with the BonjourForwarding field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBonjourForwarding

`func (o *InlineResponse200575SsidAddressing) SetBonjourForwarding(v InlineResponse200575SsidAddressingBonjourForwarding)`

SetBonjourForwarding sets BonjourForwarding field to given value.

### HasBonjourForwarding

`func (o *InlineResponse200575SsidAddressing) HasBonjourForwarding() bool`

HasBonjourForwarding returns a boolean if a field has been set.

### GetMdns

`func (o *InlineResponse200575SsidAddressing) GetMdns() InlineResponse200575SsidAddressingMdns`

GetMdns returns the Mdns field if non-nil, zero value otherwise.

### GetMdnsOk

`func (o *InlineResponse200575SsidAddressing) GetMdnsOk() (*InlineResponse200575SsidAddressingMdns, bool)`

GetMdnsOk returns a tuple with the Mdns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMdns

`func (o *InlineResponse200575SsidAddressing) SetMdns(v InlineResponse200575SsidAddressingMdns)`

SetMdns sets Mdns field to given value.

### HasMdns

`func (o *InlineResponse200575SsidAddressing) HasMdns() bool`

HasMdns returns a boolean if a field has been set.

### GetRadius

`func (o *InlineResponse200575SsidAddressing) GetRadius() InlineResponse200575SsidAddressingRadius`

GetRadius returns the Radius field if non-nil, zero value otherwise.

### GetRadiusOk

`func (o *InlineResponse200575SsidAddressing) GetRadiusOk() (*InlineResponse200575SsidAddressingRadius, bool)`

GetRadiusOk returns a tuple with the Radius field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRadius

`func (o *InlineResponse200575SsidAddressing) SetRadius(v InlineResponse200575SsidAddressingRadius)`

SetRadius sets Radius field to given value.

### HasRadius

`func (o *InlineResponse200575SsidAddressing) HasRadius() bool`

HasRadius returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


