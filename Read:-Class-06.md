* HTTP: The protocol every dev must know (part 1)
  * Basics
    * Allows for communication between a variety of hosts and clients
    * Is a stateless protocol
    * communication occurs via a request/response pair
  * URLS
    * Uniformed Resource Locators, the request message
    * Made up of
      * protcol
      * host
      * port
      * request path
      * query
    * Verbs in requests
      * GET: fetch an existing resouce
      * POST: create a new resource
      * PUT: update an existing resource
      * DELETE: delete and existing resource
      * HEAD: similar to get bu without the message body (lesser used)
      * TRACE: used to retrieve the hops that request takes to round trip from the serve (lesser used)
      * OPTIONs: used to retrieve the serve capabilities (lesser used)
  *Status Codes 
    * the servers responses with codes and message payloads, tells the client how to interpret the server response.  
    * 1xx: informational messages
      * purely provisional, tells the client to continues sending the remainder of the request, or ignore if it has already sent it.  
    * 2xx: successful
      * tells the client that the request was successfully processed. The most common is 200 OK
    * 3xx: Redirection 
      * requires the client to take additional action, most common use-case is to jump to a different URL to fetch a resource
    * 4xx: Client Error
      * Used when the server thinks that the client is a fault for invalid resource or bad request. Most common is the 404 not found
    * 5xx: server error
      * used to indicate a server failure while processing the request.
  *Entity Header
    * provide mete-information about the content 
  *Tools to View HTTP Traffic
    * Chrome/Webkit inspector
    * Fiddle (debbugging proxie)
    * CURL / tcpdump / tshark (for monitoring HTTP traffic)
  * Using HTTP In web frameworks and libraries
    * ExpressJS
      *originally inspired by a ruby web framework called sinatra
      * the one we work with! 