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












