* Buffer in Node.js
  * Buffer!
    * buffer class was introduce to manipulate/interact with streams of binary data
    * each 1 and 0 in a set are a bit
    * characters get converted to number, then number converts to binary
    * character sets are defined rules of what numbers represent what character
    * the popular ones are unicode and ASCII
    * character encoding is the set of rules defining how many bits to use to represent a number in binary
    * UTF-8 is a set of rules that state characters should be encoded in bytes (set of eight bits)
  * THE STREAM
    * stream is a sequence of data being moved from one point to anotehr over time
    * big data is broken down and set chunk by chunk
    * if data arrives faster than it is consumed it needs a place to wait
    * if data is consumed faster than it arrives the data that arrives earlier need to wait for a certain amount of data to join it before processing
    * the waiting area is the buffer!
    * (usually in RAM)
    * like a bus station 
  * Interacting with a buffer
    *  node.js atomatically creates on during a stream
     *  or you can make one! `_Create a buffer with contentconst buf2 = Buffer.from(_hello buffer_)`
    * then you can interact with it all sorts of ways https://nodejs.org/dist/latest-v8.x/docs/api/buffer.html official doc link right there