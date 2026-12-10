# -RevenueGuard
An end-to-end batch and real-time data engineering platform for financial reconciliation, revenue leakage detection and automated data quality monitoring using Python, PySpark, SQL, Databricks, Delta Lake, AWS S3, Apache Kafka and Apache Airflow.


## Entity Relationship Diagram

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    PRODUCTS ||--o{ ORDERS : contains
    PROMOTIONS o|--o{ ORDERS : applies
    ORDERS ||--o{ PAYMENTS : receives
    ORDERS ||--o| INVOICES : generates
    PAYMENTS ||--o{ REFUNDS : returns
    PAYMENTS ||--o{ SETTLEMENTS : settles

    CUSTOMERS {
        string customer_id PK
        string customer_name
        string email
        string city
        string state
        date registration_date
        string customer_segment
        boolean is_active
    }

    PRODUCTS {
        string product_id PK
        string product_name
        string category
        string sub_category
        decimal cost_price
        decimal selling_price
        decimal gst_percent
        date created_date
        boolean is_active
    }

    PROMOTIONS {
        string promotion_id PK
        string promotion_name
        string discount_type
        decimal discount_value
        decimal min_order_amount
        decimal max_discount
        string applicable_category
        date start_date
        date end_date
        boolean is_active
    }

    ORDERS {
        string order_id PK
        string customer_id FK
        string product_id FK
        string promotion_id FK
        timestamp order_date
        int quantity
        decimal unit_price
        decimal gross_amount
        decimal discount_amount
        decimal tax_amount
        decimal shipping_amount
        decimal order_amount
        string order_status
    }

    PAYMENTS {
        string payment_id PK
        string order_id FK
        timestamp payment_date
        decimal payment_amount
        string payment_method
        string payment_status
        string payment_gateway
        string transaction_reference
    }

    INVOICES {
        string invoice_id PK
        string order_id FK
        timestamp invoice_date
        decimal subtotal
        decimal discount_amount
        decimal tax_amount
        decimal shipping_amount
        decimal invoice_amount
        string invoice_status
    }

    REFUNDS {
        string refund_id PK
        string payment_id FK
        timestamp refund_date
        decimal refund_amount
        string refund_reason
        string refund_status
        string refund_type
        string refund_reference
    }

    SETTLEMENTS {
        string settlement_id PK
        string payment_id FK
        timestamp settlement_date
        timestamp expected_settlement_date
        decimal gross_amount
        decimal gateway_fee
        decimal adjustment_amount
        decimal settlement_amount
        string settlement_status
        string bank_reference
    }
```
