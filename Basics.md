Cache
* Sits between client and server
* Cache keeps frequently accessed data, and avoid going to server everytime.
* Spring Boot Cache :
* * @EnableCaching
* * @Cachable(cacheNames="contracts",keys="#contract.id") - Storing the cache - caches store in contracts and keys where it will search
* * update
* * 
