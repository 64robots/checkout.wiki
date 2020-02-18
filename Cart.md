## Get Cart

`GET /api/carts/{cart_token}`

```
// standard cart response
response: {
  "success": true,
  "data": {
      "cart_token": "5f607f7c-5a24-4e14-ba20-f8f0b12fdfa8",
      "items_subtotal": "10.00",
      "tax_rate": "0.00",
      "tax": "0.00",
      "total": "10.00",
      "discount": "0.00",
      "shipping": "0.00",
      "customer_email": null,
      "shipping_first_name": null,
      "shipping_last_name": null,
      "shipping_address_line1": null,
      "shipping_address_line2": null,
      "shipping_address_city": null,
      "shipping_address_region": null,
      "shipping_address_zipcode": null,
      "shipping_address_phone": null,
      "billing_same": true,
      "billing_first_name": null,
      "billing_last_name": null,
      "billing_address_line1": null,
      "billing_address_line2": null,
      "billing_address_city": null,
      "billing_address_region": null,
      "billing_address_zipcode": null,
      "billing_address_phone": null,
      "customer_notes": null,
      "cart_items": [{
          "cart_item_token": "c10a4e87-378a-49b5-8388-33b25376fe2c"
          "price": "10.00"
          "quantity": "1"
          "customer_note": null
          "product": {
            "name": "Name"
            "image": null
            "price": "10.00"
          }
      }]
  }
}
```

## Create Cart

`GET /api/carts`

```
optional parameters: {
  product_id: 1,
  quantity: 1
}

response: {...} // standard cart response
```

## Update Cart

`PUT /api/carts/{cart-token}`

```
optional paramenters: {
  coupon_code: string,
  'customer_email': string|email,
  'customer_notes': string,
  'shipping_first_name': string,
  'shipping_last_name': string,
  'shipping_address_line1': string,
  'shipping_address_line2': string,
  'shipping_address_city': string,
  'shipping_address_region': string,
  'shipping_address_zipcode': string,
  'shipping_address_phone': string,
  'billing_same': 'boolean,
  'billing_first_name': string,
  'billing_last_name': string,
  'billing_address_line1': string,
  'billing_address_line2': string,
  'billing_address_city': string,
  'billing_address_region': string,
  'billing_address_zipcode': string,
  'billing_address_phone': string
}

response: {...} // standard cart response
```

## Update Cart

`DELETE /api/carts/{cart-token}`

```
response: {
  "success": true
}
```