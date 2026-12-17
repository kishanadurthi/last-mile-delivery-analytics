# Last-Mile Delivery Analytics Dataset

Synthetic fictional dataset for portfolio and learning use. It contains no real customer, company, or Amazon data. Fixed random seed makes the dataset reproducible.

## Files and grain
- orders.csv: 75,000 rows; one row per order (main fact table).
- customers.csv: 15,000 rows; one row per customer.
- delivery_partners.csv: 800 rows; one row per delivery partner.
- delivery_stations.csv: 60 rows; one row per delivery station.
- delivery_attempts.csv: one row per delivery attempt; an order can have multiple attempts.

## Relationships
- orders.customer_id -> customers.customer_id
- orders.delivery_partner_id -> delivery_partners.partner_id
- orders.station_id -> delivery_stations.station_id
- delivery_partners.home_station_id -> delivery_stations.station_id
- delivery_attempts.order_id -> orders.order_id

## Key definitions
- On-time delivery rate = delivered orders with actual_delivery_timestamp <= promised_delivery_timestamp / all delivered orders.
- Average delivery duration = average(actual_delivery_timestamp - order_timestamp) for delivered orders.
- Late delivery rate = late delivered orders / all delivered orders.
- Failed order rate = Failed orders / all orders.
- Cancellation rate = Cancelled orders / all orders.
- First-attempt success rate = orders whose first attempt succeeded / orders with at least one attempt.
- Average order value = average order_value_inr; state whether all orders or delivered orders are used.

## Important cautions
- Dataset covers simulated 2025 activity across ten Indian city labels.
- Partner allocation and operational outcomes are simulated; do not claim causal conclusions.
- Apply minimum sample-size thresholds before comparing partners.
- failure_reason is populated only for Failed orders; cancellations/returns do not have reason fields.
- Aggregate delivery_attempts to one row per order before joining to orders, or order-level metrics may be duplicated.
- Parse timestamps as datetime before calculating durations.
