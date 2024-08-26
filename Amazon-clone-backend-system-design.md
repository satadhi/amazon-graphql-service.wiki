# Amazon clone backend system design


## Functional Requirement

1. Quickly search for prodcuts based on text
2. Complete and order with a given list of products
3. Deal with concurrent cart updates 
4. Deal with inventory management, including when items go out of stock

**Not covered**
1. review
2. payments
3. user/sellers related customer services

## Capacity estimates

1. 350 million uqinue products on amazon
2. 10 million orders per day -> 100 orders per seconds
3. seems reasonable to estimate around 1MB of data per product, 350 million * 1MB = 1PB (approx), need to partition out products table
    1.Recall that each products has images as well

## High Level overview

A 100ms delay in load times can hurt conversion rates by 7% (source: internet :))
1. we want to make _reads as fast as possible_
2. Writes fast too; if possible

## Table of contents: 

1. Product DB
2. Cart service
3. Placing order
4. Optimizing reads


***


## Product DB

Note that while the products DB is a large table, we can partition it as much as we need
1. only one person writing to a product Id at a time
2. Single leader replication should be fine here
Also, 
1. NoSQL is nice here for flexible datamodel
    1. Products can be of different type so we can have potentially different kind of information associated with the products resulting in having different fields.
2. DB should be of type B-Tree (in theory) for faster reads.
3. No need of normalization and joins.

**Conclusion: **
Let's use MongoDB with an entry per product.


## Building a CART

Ideally, if we have multiple people at the same time editing a cart, we can do this in a performant manner

**Send full product list from client-side and overwrite the exsiting cart list.**

_status: bad idea._

It will essentially follow last write win which is wrong.

```
Person 1            Person 2
  |                    |
 "eggs, ham"         "milk, carrots"
  |                    |
  |--------------------|
         Basket
           |
   "milk, carrots"  <-- Last write wins
           |
       Final Output
```

**Storing cart as a list `['milk', 'carrot']`**

_status: bad _

when we want to append at the end. The list will be locked by the Person 1 till the time he finishes write Person 2 cannot access the variable. We we have tons of people we will have lots of contention for the lock.

**By representing our cart as a set of items we can avoid grabbing locks**

**state: good**

### Shopping Cart Items

```
| Cart ID | Product ID |
|---------|------------|
| 1001    | 2001       |
| 1001    | 2002       |
| 1002    | 2003       |

```
we can mimic set in mongodb suing  MongoDB's `$addToSet` Operator
Unless.., we want to delete items, 
- Is there really even going to be a lots of adds and removes of the same item within a second ? Probably not
- But let's imagine that there was !

**Avoiding contention ??**

**Deal with it later approach, throw every operation in a kafka process one at a time.**

Not good here, if I add an item in my cart and then checkout right after; there will be race condition as kafka will work in async, therefor I would'nt buy that item even though I have added it the cart.

_So we definately want something sync._


**Multiple database leaders for the cart DB**

basically we spread the write across different DB replications 

How can we ensure that all the databasese will eventually agree with one another ? _Use a set CRDT_

How can we handle multiple addition and delete of items in out set CRDT ? _Use an Observe Remove Set_.

**NOTE:** User should write and read from the same leader so they see their own item checks out. 


**what is Observe Remove Set ?**

- This is operation based CRDT
    - I.e; I will not send the whole of the version vector set but rather just the changed value
- Add unique tag to product when adding and removing from the cart.
- using that tags to correctly identify the item on which the operation will take place.




## Order service

When creating orders, we need to check whether there is a stock for it
- This means we need to check some counter to see if there is enough quantity, and decrement it if there is
- whenever we have a counter we ned to lock on it, or else we can lose updates
- In reality this probably isn't so bad since we haev 100 orders per second across all products.
- So for a given product, the number of contentions will be rather low.
- Lets say if the contentions where very high for example during the season sale time !

## Avoiding contentions on orders

### Multiple leader/ counter CRDT

- This would allow us to see the remaining quantity of orders eventually convergent on each leader
- However, we only actually find out if we are out of stock once they perform entropy. That is overselling it.

How we solve the problem ?

### Kafka + stream processing

- Orders go into kafka queue partitioned by productId
- we email users once we know if we can fill their order


## design

```mermaid
graph TD;
    A[Order Service] -->|Ensures Atomicity| B[Order Splitter]
    B -->|Splits Orders by Product ID| C[Kafka Shard by Product ID - 10: 3 quantity ]
    C --> D[Product ID: Quantity Remaining]
    D -->|Triggers Email Notification| E[Email Service]
    D --> F[Kafka Shard by Product ID]
    F --> G[Inventory Changes]
    G --> H[Out of Stock?]
    H --> I[Product DB]

    subgraph Kafka Queues
        C
        F
        G
    end

    style A fill:#fff,stroke:#000,stroke-width:2px;
    style B fill:#fff,stroke:#000,stroke-width:2px;
    style C fill:#fff,stroke:#000,stroke-width:2px;
    style D fill:#fff,stroke:#000,stroke-width:2px;
    style E fill:#fff,stroke:#000,stroke-width:2px;
    style F fill:#fff,stroke:#000,stroke-width:2px;
    style G fill:#fff,stroke:#000,stroke-width:2px;
    style H fill:#fff,stroke:#000,stroke-width:2px;
    style I fill:#fff,stroke:#000,stroke-width:2px;


```
## Optimizing Reads - Popular Items 

While we want to keep all reads fasts, for popular products it is even more important that we keep them fast

How do we know which items are popular ?

- Keep track of number of click per item
- stream processing, aggregate in spark Streaming
- once per day, export to HDFS
- Run a spark job to calculate the top x% of items (can weight exponentially)

Once we know our popular items we can populate our caches with their mongoDB and their S3 images in a CON.


## Optimizing Read-search Indexes 

One of Amazon's most important features is its search index.
- inverted index allowes us to see products with given term
- some data denormalization to allow getting all data from index.

How do we partition our index ?

- Global term based partitioning likely not possible
    - Too much data, would have to keep copy of product description forr each term

## search index local indexing

idea: Assign a set of products to each partition and index them









