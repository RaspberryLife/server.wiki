## Message style

```java
        //Base
        if(commands[0].equalsIgnoreCase("module")){

            // Socket module
            if(commands[1].equalsIgnoreCase("socket")){
                if(commands[2].equalsIgnoreCase("on")){
                    Log.add(DEBUG_TAG, "Turning module:socket on");
                    SerialConnector.send("0\n");
                } else if(commands[2].equalsIgnoreCase("off")){
                    Log.add(DEBUG_TAG, "Turning module:socket off");
                    SerialConnector.send("1\n");
                }else{
                    Log.add(DEBUG_TAG, "No instruction set for module:socket");
                    client.sendMessage(serialFailed);
                }
                // Reed Switch
            }else if(commands[1].equalsIgnoreCase("reed")){
                if(commands[2].equalsIgnoreCase("switch")){
                    Log.add(DEBUG_TAG, "Switching reed");
                    SerialConnector.send("3\n");
                }else {
                    Log.add(DEBUG_TAG, "No instruction set for module:reed");
                    client.sendMessage(serialFailed);
                }
                // Temp request
            } else if(commands[1].equalsIgnoreCase("temp")){
                Log.add(DEBUG_TAG, "Requesting module:temp");
                SerialConnector.send("2\n");
            }

        }
```