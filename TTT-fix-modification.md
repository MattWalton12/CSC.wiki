While using the csc we had some issues on the send message to be shown multiple times on our server. So I changed the Lua a little.

# the cl_csc_init.lua for the server where alive players are NOT allowed to see it (TTT)

    csc = {}
    csc.config = {}
    
    include("cl_csc_config.lua")
    local wait
    
    net.Receive("csc.newMessage", function()
    if LocalPlayer():Alive() ~= nil then
    if not wait and not LocalPlayer():Alive() then 
    wait = true
    local id = net.ReadString()
    local name = net.ReadString()
    local text = net.ReadString()
    chat.AddText(Color(25, 25, 220), "["..id.."] ", Color(25, 220, 25), name..": ", Color(235, 235, 235), text)
    timer.Simple( 5, SetWait, false )
    end
    end
    end)
    
    function SetWait( shouldwait )
    wait = shouldwait
    end

The Timer is there to stop the function from being executed multiple times.


***


#the cl_csc_init.lua for the server where everyone is allowed to see it (build / RP)

## This is not required, and is rather stupid. In other words just use the top one.

    csc = {}
    csc.config = {}

    include("cl_csc_config.lua")
    local wait
    
    net.Receive("csc.newMessage", function()
    if not wait then
    wait = true
    local id = net.ReadString()
    local name = net.ReadString()
    local text = net.ReadString()
    chat.AddText(Color(25, 25, 220), "["..id.."] ", Color(25, 220, 25), name..": ", Color(235, 235, 235), text)
    timer.Simple( 5, SetWait, false )
    end
    end)
    
    function SetWait( shouldwait )
    wait = shouldwait
    end


source: [https://github.com/MattWalton12/CSC/issues/1](https://github.com/MattWalton12/CSC/issues/1)