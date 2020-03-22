These are the special objects that are available on the server and the client. They share data and provide a remote procedure call (RPC) interface.

## General structure

As explained in the [setup](Setting-up-the-environment) tutorial these must be declared in a special directory called `net_objects`. You may only declare **one** object per file, the object is created for you and you just have to describe it. The name is the same in every file and will always be `OBJECT`.

For example the following code is a valid replicated object declaration.

```lua
OBJECT.Properties = { 
    NotReplicatedProperty = "Hi I am not replicated !",
    ReplicatedStringWithCallback = { Replicates = true, Default = "toto", 
        OnRep = function (self) 
            print("ReplicatedStringWithCallback was modified !")
        end
    },
    ReplicatedBool = { Replicates = true, Default = true },
    ReplicatedInt = { Replicates = true, Default = 45 },
    ReplicatedFloat = { Replicates = true, Default = 12.345 }
}

OBJECT.NetRPCs = {
    TestRpc = {
        OnMaster = function(self, a, b, c) 
            print("master received TestRpc(" .. a .. ", " .. b .. ", " .. c .. ")")
            return true
        end,
        OnProxy = function(self, a, b, c) 
            print("proxy received TestRpc(" .. a .. ", " .. b .. ", " .. c .. ")")
        end
    }
}

function OBJECT:OnActivate()
    self.NetRPCs.TestRpc(12, 24, "test")
end
```