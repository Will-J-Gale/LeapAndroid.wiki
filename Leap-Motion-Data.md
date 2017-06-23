Inside server.js there is a function called:

    controller.on('deviceFrame', function(frame){
        //Here sends the hand data
    })

By default it loops through all available hands and
sends an object to all clients called **"handData"** containing:

* Hand Type
* Palm position
* Array of Fingers/bones and all their positions
* Grab Strength
* Pinch Strength
* Pitch
* Roll
* Yaw

If you want to add/remove any components just add/remove them from this object
