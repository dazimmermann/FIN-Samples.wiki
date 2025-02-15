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
```
