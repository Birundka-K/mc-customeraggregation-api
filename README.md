# MC Customer Aggregation API

A MuleSoft Experience API that aggregates customer information from multiple backend systems using the Scatter-Gather pattern. The API retrieves customer details from Salesforce, order information from MySQL, and customer analytics from Snowflake, then combines the results into a single response.

---

## Features

- Customer Data Aggregation
- Scatter-Gather Processing
- Salesforce Integration
- MySQL Integration
- Snowflake Integration
- Partial Success Handling

---

## API Endpoint

### Get Customer Details

```
GET /api/customer/{customerId}
```

Example

```
GET /api/customer/C1001
```

---

## Sample Response

```json
{
  "customer": {
    "CustomerId__c": "C1001",
    "Name": "John Doe"
  },
  "orders": [
    {
      "order_id": "O1001",
      "amount": 2500,
      "currency": "USD"
    }
  ],
  "analytics": {
    "CUSTOMER_ID": "C1001",
    "TOTAL_ORDERS": 15,
    "TOTAL_SPEND": 45000
  }
}
```

---

## Functional Flow

1. Receive Customer ID.
2. Execute Scatter-Gather.
3. Fetch Customer Details from Salesforce.
4. Fetch Customer Orders from MySQL.
5. Fetch Customer Analytics from Snowflake.
6. Aggregate all successful responses.
7. Return a unified customer response.

---

## Error Handling

The API provides dedicated error handling for:

- OAuth Authentication Errors
- Salesforce Connectivity Errors
- Salesforce Query Errors
- Database Connectivity Errors
- Database Query Errors
- Snowflake Connectivity Errors
- Snowflake Query Errors
- APIKit Routing Errors
- Internal Server Errors

Each Scatter-Gather route handles failures independently, allowing the API to return available data from other backend systems even if one source is unavailable.

---

## Author

Birundha K
