## Deployment
* Two things to understand 
  * The Native code
    * manages the native stuff, written in objective-c(ios) jave(android)
    * react native exposes many native APIs to us
  * The JS code
    * the majority of you work, where you get to write most things and use different APIs to interact with native implementations
* How to update
  * OTA (over-the-air)
    * send an update out, user downloads it, app updates. much like the web  
    * Tool for OTA, 
      * CodePush, developed by Microsoft to quickly manage and update productions of React Native js bundles.
      * Fastlane, helps automate repetitive tasks with building native apps, like a tool belt with tools for different pieces of the native dev puzzle
      * Bitrise/CircleCI, allows for automation of the build/deploy process. 
  * App store
    * upload update to the store,  is a recompile ofo the native code and rebundle of the js. Shipping 100% new code 

