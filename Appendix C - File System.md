# File System

It is possible to write and read data to a file on the physical computer using Lua, but it will be restricted to within the 

## Writing Data To File
```lua
wfile = fs.open("test.txt","w")
wfile:write("test data into file")
wfile:close()
```

## Reading Data From File
```lua
rfile = fs.open("test.txt","r")
buffer = file:read(1024) --read 1024 bytes
line = string.sub(buffer,1,striing.find(buffer,"\n""))
print(line) --print the buffer
```