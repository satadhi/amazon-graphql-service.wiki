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

----

## Product DB

Note that while the products DB is a large table, we can partition it as much as we need
1. only one person writing to a product Id at a time
2. Single leader replication should be fine here
Also, 
1. NoSQL is nice here for flexible datamodel
2. DB should be of type B-Tree (in theory) for faster reads



