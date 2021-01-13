Cache - https://www.youtube.com/watch?v=d0ui0x4Sw2w&list=PLq3uEqRnr_2HY6LMQsbvsK4btj51sWhBS&index=1&ab_channel=GreenLearner
* Sits between client and server
* Cache keeps frequently accessed data, and avoid going to server everytime.
* Spring Boot Cache :
* * @EnableCaching
* * @Cachable(cacheNames="contracts",keys="#contract.id",conditions="#contract.vin > 32",sync= true) - Storing the cache - caches store in contracts and keys where it will search and conditions we can add an sync to true where add and update happens once at a time
* * Cache Manager and CacheResolver - We can customise the cache
* * @CachePut(cacheName="Contrats",keys="#contract.id") - Update the cache
* * @CacheEvict(cacheName="contracts",AllEntries= true) - Remove all 

* Different Implementation of Cache Providers : 
* * JDK COncurrentHashMap based Cache
* * EH Cache
* * * Java's Most widely used cache system
* * *  Used in Hibernate 2nd level cache
* * * Key Terms : 
* * * * Cache Hit - Record found in the cache

* * * * cache Miss - Record not found in the cache
* * * * System of record - collection of records in the cache
* * Redis - Remote Dictionary server
* * * In memory Database 
* * * Key - value 
* * * Built in replication,LRU(Least Recently used) eviction,transactions,disk-level persistence
* * * It can be used as database,cache and Message Broker
