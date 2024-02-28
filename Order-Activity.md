## Activity 1

    Order Id: HWMDEMO1000
    Order Status: Created
    Order Items: any two products from catalog.
    Order Items Status: Created
    Customer Name: Mark Tailor
    Shipping Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT, USA
    Zip: 84101
    Phone: 877.736.4080
    Email Address: mark.tailor@hotwaxmedia.com
    Shipping Method: UPS Ground
    Billing Method: Credit Card - Visa 4111 1111 1111 1111
    Billing Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT, USA
    Zip: 84101
    Phone: 877.736.4080

### XML Code
```xml
<entity-engine-xml>

<Party partyId="ofbizSam" partyTypeId="PERSON"/>

<Person firstName="Mark" gender="M" lastName="Tailor" partyId="ofbizSam"/> 

<PartyRole partyId="ofbizSam" roleTypeId="CUSTOMER"/>

<OrderHeader currencyUom="USD" entryDate="2024-02-05 00:00:00.0" orderDate="2024-02-04 03:00:00.0" orderId="HWMDEMO1000" orderName="New Sales Order" orderTypeId="SALES_ORDER" statusId="ORDER_CREATED"/>

<OrderRole orderId="HWMDEMO1000" partyId="ofbizSam" roleTypeId="CUSTOMER"/> 

<OrderItem orderId="HWMDEMO1000" orderItemSeqId="00001" itemDescription="Square Gizmo" productId="GZ-2002" quantity="1.00" statusId="ITEM_CREATED" unitListPrice="48.000" unitPrice="47.990"/> 

<OrderItem orderId="HWMDEMO1000" orderItemSeqId="00002" itemDescription="Rainbow Gizmo" productId="GZ-1004" quantity="1.00" statusId="ITEM_CREATED" unitListPrice="24.99" unitPrice="25.99"/>

<ContactMech contactMechId="ShipSamAdd" contactMechTypeId="POSTAL_ADDRESS" /> 
<PostalAddress address1="136 S MAIN ST #A200" address2="Salt Lake City" contactMechId="ShipSamAdd" countryGeoId="USA" postalCode="84101" stateProvinceGeoId="UT" toName="HotWax Media Inc."/>
<PartyContactMech contactMechId="ShipSamAdd" fromDate="2024-02-04 00:00:00.0" partyId="ofbizSam"/>
<PartyContactMechPurpose contactMechId="ShipSamAdd" contactMechPurposeTypeId="SHIPPING_LOCATION" fromDate="2024-02-04 00:00:00.0" partyId="ofbizSam"/>
<OrderContactMech contactMechId="ShipSamAdd" contactMechPurposeTypeId="SHIPPING_LOCATION" orderId="HWMDEMO1000"/>

<ContactMech contactMechId="phoneSam" contactMechTypeId="TELECOM_NUMBER" /> 
<TelecomNumber areaCode="877" contactMechId="phoneSam" contactNumber="7364080" countryCode="+91" />
<PartyContactMech contactMechId="phoneSam" fromDate="2024-02-04 00:00:00.0" partyId="ofbizSam"/>  
<OrderContactMech contactMechId="phoneSam" contactMechPurposeTypeId="PHONE_BILLING" orderId="HWMDEMO1000"/>

<ContactMech contactMechId="emailSam" contactMechTypeId="EMAIL_ADDRESS" infoString="mark.tailor@hotwaxmedia.com" />
<OrderContactMech contactMechId="emailSam" contactMechPurposeTypeId="ORDER_EMAIL" orderId="HWMDEMO1000"/> 
<PartyContactMech contactMechId="emailSam" fromDate="2024-02-04 00:00:00.0" partyId="ofbizSam"/>

<OrderItemShipGroup carrierPartyId="UPS" carrierRoleTypeId="CARRIER" contactMechId="ShipSamAdd" orderId="HWMDEMO1000" shipGroupSeqId="00001" shipmentMethodTypeId="GROUND"/>
<OrderItemShipGroupAssoc orderId="HWMDEMO1000" orderItemSeqId="00001" quantity="1.000000" shipGroupSeqId="00001"/>
<OrderItemShipGroupAssoc orderId="HWMDEMO1000" orderItemSeqId="00002" quantity="1.000000" shipGroupSeqId="00001"/>

<PaymentMethod partyId="ofbizSam" paymentMethodId="CreditSam" paymentMethodTypeId="CREDIT_CARD"/> 
<CreditCard cardNumber="4111111111111111" cardType="CCT_VISA" expireDate="02/2100" firstNameOnCard="Mark" lastNameOnCard="Tailor" paymentMethodId="CreditSam"/>
<OrderPaymentPreference orderId="HWMDEMO1000" orderPaymentPreferenceId="samPref" paymentMethodId="CreditSam" paymentMethodTypeId="CREDIT_CARD" statusId="PAYMENT_AUTHORIZED"/>

<PartyContactMechPurpose contactMechId="ShipSamAdd" contactMechPurposeTypeId="BILLING_LOCATION" fromDate="2024-02-04 00:00:00.0" partyId="ofbizSam"/>
<OrderContactMech contactMechId="ShipSamAdd" contactMechPurposeTypeId="BILLING_LOCATION" orderId="HWMDEMO1000"/>

</entity-engine-xml>
```
#### Activity 1 Images

![image](https://github.com/dextro19/Training_Assignment/assets/157474091/178e6a7f-e03d-4137-bb5d-21a5a0b06313)
![image](https://github.com/dextro19/Training_Assignment/assets/157474091/5af08d7d-957c-4e52-95fa-411d2a77be25)
![image](https://github.com/dextro19/Training_Assignment/assets/157474091/e7532758-0f24-47ce-a690-e2ba34db8160)
![image](https://github.com/dextro19/Training_Assignment/assets/157474091/9471266c-8443-4999-ad51-d99fe4ed271e)
![image](https://github.com/dextro19/Training_Assignment/assets/157474091/394176cb-b286-41c3-aae2-4bdf944576ff)
![image](https://github.com/dextro19/Training_Assignment/assets/157474091/16a1bb52-5353-4f58-8528-8835b542013f)
![image](https://github.com/dextro19/Training_Assignment/assets/157474091/7f55e1b0-2c84-4569-acac-7116c788618e)
![image](https://github.com/dextro19/Training_Assignment/assets/157474091/19ad6cc6-ada6-4fef-a097-b5d636d482b3)


## Activity 2

    Order Id: HWMDEMO1001
    Order Status: Approved
    Order Items: any two products from catalog.
    Order Items Status: Approved
    Customer Name: Mark Tailor
    Shipping Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT,USA
    Zip: 84101
    Phone: 877.736.4080
    Email Address: mark.tailor@hotwaxmedia.com
    Shipping Method: UPS Ground
    Billing Method: Credit Card - Discover
    Billing Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT, USA
    Zip: 84101
    Phone: 877.736.4080

### XML Code

```xml
<entity-engine-xml>

<OrderHeader currencyUom="USD" entryDate="2024-02-05 00:00:00.0" orderDate="2024-02-04 03:00:00.0" orderId="HWMDEMO1001" orderName="New Sales Order" orderTypeId="SALES_ORDER" statusId="ORDER_APPROVED"/>

<OrderRole orderId="HWMDEMO1001" partyId="ofbizSam" roleTypeId="CUSTOMER"/> 

<OrderItem itemDescription="Purple Gizmo" orderId="HWMDEMO1001" orderItemSeqId="00001" productId="GZ-5005" quantity="1.00" statusId="ITEM_APPROVED" unitListPrice="40.000" unitPrice="47.990"/>

<OrderItem itemDescription="NIT Gizmo" orderId="HWMDEMO1001" orderItemSeqId="00002" productId="GZ-1005" quantity="1.00" statusId="ITEM_APPROVED" unitListPrice="48.000" unitPrice="47.990"/>  

<OrderContactMech contactMechId="ShipSamAdd" contactMechPurposeTypeId="SHIPPING_LOCATION" orderId="HWMDEMO1001"/>

<OrderContactMech contactMechId="phoneSam" contactMechPurposeTypeId="PHONE_BILLING" orderId="HWMDEMO1001"/>

<OrderContactMech contactMechId="emailSam" contactMechPurposeTypeId="ORDER_EMAIL" orderId="HWMDEMO1001"/> 

<OrderItemShipGroup carrierPartyId="UPS" carrierRoleTypeId="CARRIER" contactMechId="ShipSamAdd" orderId="HWMDEMO1001" shipGroupSeqId="00001" shipmentMethodTypeId="GROUND"/>
<OrderItemShipGroupAssoc orderId="HWMDEMO1001" orderItemSeqId="00001" quantity="1.00" shipGroupSeqId="00001"/>
<OrderItemShipGroupAssoc orderId="HWMDEMO1001" orderItemSeqId="00002" quantity="1.00" shipGroupSeqId="00001"/>

<PaymentMethod partyId="ofbizSam" paymentMethodId="CreditSam2" paymentMethodTypeId="CREDIT_CARD"/> 
<CreditCard cardType="DISCOVER" expireDate="02/2100" firstNameOnCard="Mark" lastNameOnCard="Tailor" paymentMethodId="CreditSam2"/>
<OrderPaymentPreference orderId="HWMDEMO1001" orderPaymentPreferenceId="samPref2" paymentMethodId="CreditSam2" paymentMethodTypeId="CREDIT_CARD" statusId="PAYMENT_SETTLED"/>

<OrderContactMech contactMechId="ShipSamAdd" contactMechPurposeTypeId="BILLING_LOCATION" orderId="HWMDEMO1001"/>

</entity-engine-xml>
```
#### Activity 2 Images

![image](https://github.com/dextro19/Training_Assignment/assets/157474091/8fe4fd9a-8ad0-46c7-b04c-44bf90e31f40)
![image](https://github.com/dextro19/Training_Assignment/assets/157474091/1be74b0e-458e-4a79-b7ca-b54b291715d5)
![image](https://github.com/dextro19/Training_Assignment/assets/157474091/836b8f1d-4bbd-4c6a-bd2f-59345c28387d)
![image](https://github.com/dextro19/Training_Assignment/assets/157474091/fc950d05-7a86-4bb2-8509-66092a7d08f2)
![image](https://github.com/dextro19/Training_Assignment/assets/157474091/653dce55-22a9-4845-b0bf-a4953cd22305)


## Activity 3

    Order Id: HWMDEMO1002
    Order Status: Cancelled
    Order Items: any two products from catalog.
    Order Items Status: Cancelled
    Customer Name: Mark Tailor
    Shipping Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT, USA
    Zip: 84101
    Phone: 877.736.4080
    Email Address: mark.tailor@hotwaxmedia.com
    Shipping Method: FEDEX Ground
    Billing Method: COD
    Billing Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT, USA
    Zip: 84101
    Phone: 877.736.4080

### XML Code
```xml
<entity-engine-xml>

<OrderHeader currencyUom="USD" entryDate="2024-02-05 00:00:00.0" orderDate="2024-02-04 03:00:00.0" orderId="HWMDEMO1002" orderName="New Sales Order" orderTypeId="SALES_ORDER" statusId="ORDER_CANCELLED"/>

<OrderRole orderId="HWMDEMO1002" partyId="ofbizSam" roleTypeId="CUSTOMER"/> 

<OrderItem itemDescription="Purple Gizmo" orderId="HWMDEMO1002" orderItemSeqId="00001" productId="GZ-5005" quantity="1.00" statusId="ITEM_CANCELLED" unitListPrice="40.000" unitPrice="47.990"/>

<OrderItem itemDescription="NIT Gizmo" orderId="HWMDEMO1002" orderItemSeqId="00002" productId="GZ-1005" quantity="1.00" statusId="ITEM_CANCELLED" unitListPrice="48.000" unitPrice="47.990"/>  

<OrderContactMech contactMechId="ShipSamAdd" contactMechPurposeTypeId="SHIPPING_LOCATION" orderId="HWMDEMO1002"/>

<OrderContactMech contactMechId="phoneSam" contactMechPurposeTypeId="PHONE_BILLING" orderId="HWMDEMO1002"/>

<OrderContactMech contactMechId="emailSam" contactMechPurposeTypeId="ORDER_EMAIL" orderId="HWMDEMO1002"/> 

<OrderItemShipGroup carrierPartyId="FEDEX" carrierRoleTypeId="CARRIER" contactMechId="ShipSamAdd" orderId="HWMDEMO1002" shipGroupSeqId="00001" shipmentMethodTypeId="GROUND"/>
<OrderItemShipGroupAssoc orderId="HWMDEMO1002" orderItemSeqId="00001" quantity="1.00" shipGroupSeqId="00001"/>
<OrderItemShipGroupAssoc orderId="HWMDEMO1002" orderItemSeqId="00002" quantity="1.00" shipGroupSeqId="00001"/>

<PaymentMethod partyId="ofbizSam" paymentMethodId="CashSam" paymentMethodTypeId="CASH"/> 
<OrderPaymentPreference orderId="HWMDEMO1002" orderPaymentPreferenceId="samPref3" paymentMethodId="CashSam" paymentMethodTypeId="CASH" statusId="PAYMENT_NOT_RECEIVED"/>

<OrderContactMech contactMechId="ShipSamAdd" contactMechPurposeTypeId="BILLING_LOCATION" orderId="HWMDEMO1002"/>

</entity-engine-xml>
```
#### Activity 3 Images

![image](https://github.com/dextro19/Training_Assignment/assets/157474091/562dc1db-d9c5-4539-bda8-9f8979a9ce9a)
![image](https://github.com/dextro19/Training_Assignment/assets/157474091/418d02af-fb1b-4fd1-97a9-bfde70fc03f8)
![image](https://github.com/dextro19/Training_Assignment/assets/157474091/ff2bf0c3-9777-409a-997d-5168dd16ce49)
![image](https://github.com/dextro19/Training_Assignment/assets/157474091/029c072a-7963-45cc-8766-1d1ca7dff0fb)
![image](https://github.com/dextro19/Training_Assignment/assets/157474091/53c50f94-7bfa-4ea3-a1cc-18af7c49b4c3)


## Activity 4

    Order Id: HWMDEMO1001
    Order Status: Completed
    Order Items: any two products from catalog.
    Order Items Status: Completed
    Customer Name: Mark Tailor
    Shipping Address:
    HotWax Media Inc.
    307 W 200 S
    Suite 4003
    Salt Lake City, UT
    Zip: 84101
    Phone: 888.405.2667
    Email Address: mark.tailor@hotwaxmedia.com
    Shipping Method: UPS Ground
    Billing Method: Credit Card - AMEX
    Billing Address:
    HotWax Media Inc.
    307 W 200 S
    Suite 4003
    Salt Lake City, UT
    Zip: 84101
    Phone: 888.405.2667

    OrderShipment:

    shipmentId: HwmDemo1000

### XML Code
```xml
<entity-engine-xml>

<OrderHeader currencyUom="USD" entryDate="2024-02-05 00:00:00.0" orderDate="2024-02-04 03:00:00.0" orderId="HWMDEMO1003" orderName="New Sales Order" orderTypeId="SALES_ORDER" statusId="ORDER_COMPLETED"/>

<OrderRole orderId="HWMDEMO1003" partyId="ofbizSam" roleTypeId="CUSTOMER"/> 

<OrderItem itemDescription="Purple Gizmo" orderId="HWMDEMO1003" orderItemSeqId="00001" productId="GZ-5005" quantity="1.00" statusId="ITEM_COMPLETED" unitListPrice="40.000" unitPrice="47.990"/>

<OrderItem itemDescription="NIT Gizmo" orderId="HWMDEMO1003" orderItemSeqId="00002" productId="GZ-1005" quantity="1.00" statusId="ITEM_COMPLETED" unitListPrice="48.000" unitPrice="47.990"/>  

<ContactMech contactMechId="ShipSamAdd2" contactMechTypeId="POSTAL_ADDRESS" /> 
<PostalAddress address1="307 W 200 S Suite 4003" address2="Salt Lake City" contactMechId="ShipSamAdd2" countryGeoId="USA" postalCode="84101" stateProvinceGeoId="UT" toName="HotWax Media Inc."/>
<OrderContactMech contactMechId="ShipSamAdd2" contactMechPurposeTypeId="SHIPPING_LOCATION" orderId="HWMDEMO1003"/>

<ContactMech contactMechId="phoneSam2" contactMechTypeId="TELECOM_NUMBER" /> 
<TelecomNumber areaCode="888" contactMechId="phoneSam2" contactNumber="4052667" countryCode="+91" />
<OrderContactMech contactMechId="phoneSam2" contactMechPurposeTypeId="PHONE_BILLING" orderId="HWMDEMO1003"/>

<OrderContactMech contactMechId="emailSam" contactMechPurposeTypeId="ORDER_EMAIL" orderId="HWMDEMO1003"/> 

<OrderItemShipGroup carrierPartyId="UPS" carrierRoleTypeId="CARRIER" contactMechId="ShipSamAdd2" orderId="HWMDEMO1003" shipGroupSeqId="00001" shipmentMethodTypeId="GROUND"/>
<OrderItemShipGroupAssoc orderId="HWMDEMO1003" orderItemSeqId="00001" quantity="1.00" shipGroupSeqId="00001"/>
<OrderItemShipGroupAssoc orderId="HWMDEMO1003" orderItemSeqId="00002" quantity="1.00" shipGroupSeqId="00001"/>

<PaymentMethod partyId="ofbizSam" paymentMethodId="CreditAmex" paymentMethodTypeId="CREDIT_CARD"/> 
<CreditCard cardType="AMEX" firstNameOnCard="Mark" lastNameOnCard="Tailor" paymentMethodId="CreditAmex"/>
<OrderPaymentPreference orderId="HWMDEMO1003" orderPaymentPreferenceId="samAmex" paymentMethodId="CreditAmex" paymentMethodTypeId="CREDIT_CARD" statusId="PAYMENT_SETTLED"/>

<OrderContactMech contactMechId="ShipSamAdd2" contactMechPurposeTypeId="BILLING_LOCATION" orderId="HWMDEMO1003"/>

<Shipment createdDate="2024-02-05 00:00:00.0" destinationContactMechId="ShipSamAdd2" destinationTelecomNumberId="phoneSam2" primaryOrderId="HWMDEMO1003" primaryShipGroupSeqId="00001" shipmentId="HwmDemo1000" shipmentTypeId="SALES_SHIPMENT" statusId="SHIPMENT_SHIPPED"/>

<ShipmentItem productId="GZ-5005" quantity="1.000000" shipmentId="HwmDemo1000" shipmentItemSeqId="00001"/>
<ShipmentItem productId="GZ-1005" quantity="1.000000" shipmentId="HwmDemo1000" shipmentItemSeqId="00002"/> 

<OrderShipment orderId="HWMDEMO1003" orderItemSeqId="00001" quantity="1.000000" shipGroupSeqId="00001" shipmentId="HwmDemo1000"/>
<OrderShipment orderId="HWMDEMO1003" orderItemSeqId="00002" quantity="1.000000" shipGroupSeqId="00001" shipmentId="HwmDemo1000"/> 

</entity-engine-xml>
```
#### Activity 4 Images
![image](https://github.com/dextro19/Training_Assignment/assets/157474091/c4409f2f-b15f-4f45-96dc-5d9c856e74fb)
![image](https://github.com/dextro19/Training_Assignment/assets/157474091/cb692ef3-7dcf-4d00-af97-34f5246523c5)
![image](https://github.com/dextro19/Training_Assignment/assets/157474091/40955685-0620-441c-aac3-2f0a52ca132e)
![image](https://github.com/dextro19/Training_Assignment/assets/157474091/7c81aaf9-d58e-4be0-b245-833886d43b2f)
![image](https://github.com/dextro19/Training_Assignment/assets/157474091/b6032a3d-6635-4ffd-86d3-1bf275811371)
