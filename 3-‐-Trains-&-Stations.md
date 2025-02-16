# Accessing Trains
Trains, stations, platforms, and tracks are all accessed by connecting a LAN cable to a train station, then accessing them through the station object. All stations and trains connected by tracks will be accessible through the single station attached to the LAN.

'''lua
--start by accessing the station connected to the LAN. Using classes since this computer will only need to connect to one station,
local station = component.proxy(component.findComponent(classes.TrainPlatform))[1]

--from there, we can use the _getTrackGraph()_ function to get all stations and all trains connected by tracks to the original station
local stations = station:getTrackGraph():getStations()
local trains = station:getTrackGraph():getTrains()
```

# Accessing Tracks
 
```lua
trackList = {} --contains a list of all tracks found in the rail network. Uses track hash as index. Only grows, nothing is destroyed.
hashIndex = {} --hashIndex[i]=hash, used to track what remains to be explored. Items removed as tracks are explored, acting like a FIFO queue
trackCount = 0 --for statistics reporting only

function AddQueue(thisTrack) --adds track to both the list and hashIndex queue, but only if we haven't seen it before
    if trackList[thisTrack.hash] == nil then --this track hash was not found in the list
        trackCount = trackCount + 1 --we can't use #hashIndex to size the queue because it is indexed on hash so size is inaccurate
        hashIndex[#hashIndex+1]=thisTrack.hash --add the new track to the end of our FIFO queue     
        trackList[thisTrack.hash] = thisTrack --permanently store the track in the trackList
    end
end

--Lets start by finding the station connected to the computer
local station = component.proxy(component.findComponent(classes.TrainPlatform))[1]
local stations = station:getTrackGraph():getStations()

AddQueue(stations[1]:getTrackPos()) --we only need the first station

while (#hashIndex>0) do --the hashIndex starts with 1 track but expands, then eventually empties
    -- take the first track in the AddQueue and get its connections on both ends of the rail
    local currenttrack = trackList[hashIndex[1]] --always the first one, because we're removing explored hashes from the top
    --get all tracks connected to either end fo the current track
    local conns0 = currenttrack:getConnection(0):GetConnections()
    local conns1 = currenttrack:getConnection(1):GetConnections()  
    --iterate through the connections and add them to the hashIndex table (and the trackList)
    for _,c in pairs(conns0) do
      AddQueue(c:getTrackPos())
    end
    for _,c in pairs(conns1) do
      AddQueue(c:getTrackPos())
    end
    --remove this track hash from the hashIndex because we're done processing it
    table.remove(hashIndex,1)
end

--print the hashes for all the tracks to prove they're in the list
for _,t in pairs(trackList) do
     print(t.hash)
end
```
