```javascript
{
    "guideline_id": "guideLineId",
    "header": {
        "id": "id",
        "document_name": "documentName",
        "document_type_code": "docTypeCode",
        "issue_date_time": 12345678,
        "purpose": "purpose",
        "purpose_code": "purposeCode",
        "creation_date_time": 12345678,
        "remark": "remark"
    },
    "trade_agreement": {
        "buyer": {
            "dealer_id": "dealerId",
            "global_id": "globalId",
            "name": "name",
            "tax_payer_id": "taxPayerId",
            "uri": "uri",
            "email": "email",
            "address": {
                "postal_code": "123",
                "building_name": "building",
                "lane": "lane",
                "village_name": "village",
                "village_number": "456",
                "street_name": "sukhumvit",
                "district_code": "district",
                "sub_district_code": "asjdh",
                "country_code": "thailand",
                "country_sub_division_code": "bangkok",
                "building_number": "789"
            }
        },
        "seller": {
            "dealer_id": "dealerId",
            "global_id": "globalId",
            "name": "name",
            "tax_payer_id": "taxPayerId",
            "uri": "uri",
            "email": "email",
            "address": {
                "postal_code": "123",
                "building_name": "building",
                "lane": "lane",
                "village_name": "village",
                "village_number": "456",
                "street_name": "sukhumvit",
                "district_code": "district",
                "sub_district_code": "asjdh",
                "country_code": "thailand",
                "country_sub_division_code": "bangkok",
                "building_number": "789"
            }
        },
        "delivery_type_code": "D123",
        "order_reference": {
            "id": "id1",
            "created_date": 1234567890,
            "reference_type_code": "CODE1"
        },
        "additional_reference": {
            "id": "id1",
            "created_date": 1234567890,
            "reference_type_code": "CODE2"
        }
    },
    "delivery_detail": {
        "sender": {
            "sender_id": "senderId",
            "global_id": "globalId",
            "name": "name",
            "delivery_date": 12345678
        },
        "receiver": {
            "receiver_id": "receieverId",
            "global_id": "globalId",
            "name": "name",
            "department": "department",
            "uri": "uri",
            "phone_number": "0812345678",
            "address": {
                "postal_code": "123",
                "building_name": "building",
                "lane": "lane",
                "village_name": "village",
                "village_number": "456",
                "street_name": "sukhumvit",
                "district_code": "district",
                "sub_district_code": "asjdh",
                "country_code": "thailand",
                "country_sub_division_code": "bangkok",
                "building_number": "789"
            }
        },
        "payment_detail": {
            "currency_code": "currencyCode",
            "tax_type_code": "taxTypeCode",
            "tax_rate": 5,
            "basis_amount": 1000,
            "is_charged": false,
            "charge_amount": 10,
            "charge_type_code": "chargeTypeCode",
            "payment_term_type_code": "paymenyTerm",
            "original_amount": 990,
            "total_amount": 1010,
            "difference_sale_amount": 20,
            "total_allowance_amount": 50,
            "total_tax_amount": 1060,
            "grand_total_amount": 1070
        }
    },
    "items": [{
        "line_id": "lineId",
        "item_amount_per_unit": 5,
        "item_quantity": 1000,
        "tax_type_code": "taxTypeCode",
        "tax_rate": 5,
        "total_tax_amount": 5000,
        "total_basis_amount": 500,
        "grand_total_amount": 100000,
        "item_id": "1",
        "item_name": "Lays"
    }, {
        "line_id": "lineId",
        "item_amount_per_unit": 15,
        "item_quantity": 1500,
        "tax_type_code": "taxTypeCode",
        "tax_rate": 7,
        "total_tax_amount": 400,
        "total_basis_amount": 35,
        "grand_total_amount": 80000,
        "item_id": "2",
        "item_name": "Pocky"
    }, {
        "line_id": "lineId",
        "item_amount_per_unit": 500,
        "item_quantity": 1000,
        "tax_type_code": "taxTypeCode",
        "tax_rate": 5,
        "total_tax_amount": 100000,
        "total_basis_amount": 700,
        "grand_total_amount": 700000,
        "item_id": "3",
        "item_name": "KitKat"
    }]
}
```