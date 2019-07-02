## Hashtables
* are a data structure that utilize key value pairs. meaning every node or bucket has both a key and a value
* some terminology
  * Hash
    * a hash is the result of some algorithm taking an incoming string and converting it into a value that could be used for either security or some other purpose. In the case of a  hash table it is used to determine the index of the array.
  * Buckets
    * a bucket is what is contained in each index of the array of the hashtable. Each indicie is a bucket. An indicie could potentially contain multiple key/value pairs if a collision occurs. 
  * Collisions
    * A collision is what happens when more than one key gets hashed to the same location of the hashtable. 
* the basic idea of a hashtable is to store the key in the data structure and quickly retrieve the value. 
* hash the key to a specific location on the map so we can grab straight from where it is
* Hash code should never have randomness they are deterministic 
* traditionally hashtables are created from arrays
* create the array, do some sort of logic to turn the "key" into a numeric value
* each index of the array contains "buckets" that hold one key/value pair. when no entry is in the bucket value = null
* Collision occur when more than one key hashes to the same index in an array. 
* collisions are solved by changing the initial state of the buckets. instead of null we can initilize a linkedlist in each one, so if there is a collision is can be stored as a node in a list
* important to store the entire key/value pair in the bucket!
