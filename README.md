# Food delivery platform: MongoDB data model

Semester project for Advanced Databases (NoSQL), Astana IT University, 2026–27 term 1.
Topic 2: a food delivery platform (restaurants, menus, customers, couriers, orders).

## Assignment 3: data modeling

- `docs/a3/erd.png`: conceptual ERD (10 entities); `erd.drawio` is its draw.io source.
- `docs/a3/crd.png`: Collection Relationship Diagram (5 collections); `crd.drawio` is its draw.io source.
- `data/samples/`: one sample document per collection, in MongoDB Extended JSON.

| Collection | Holds | Patterns |
|---|---|---|
| `restaurants` | restaurant with its embedded menu | Computed (`rating`) |
| `customers` | customer with embedded saved addresses | |
| `couriers` | courier with current position | Computed (`rating`) |
| `orders` | order with embedded items, status history and review | Extended Reference (customer, restaurant, courier) |
| `courier_locations` | GPS points, one document per courier per hour | Bucket, TTL 30 days |

Load the samples into a local database:

```
mongoimport --db food_delivery --collection restaurants --file data/samples/restaurants.json
mongoimport --db food_delivery --collection customers --file data/samples/customers.json
mongoimport --db food_delivery --collection couriers --file data/samples/couriers.json
mongoimport --db food_delivery --collection orders --file data/samples/orders.json
mongoimport --db food_delivery --collection courier_locations --file data/samples/courier_locations.json
```
