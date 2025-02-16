# Function for Abbreviating Parts

When displaying many parts such as in a warehouse, it is often necessary to shorten the parts' names to prevent ambiguity. Here are some abbreviations and the code I used to generate abbreviated names for vanilla production parts.

```lua
Abbreviations = {
    {word="Adaptive",abbr="Adap"},
    {word="Aluminum",abbr="Alum"},
    {word="Assembly",abbr="Assy"},
    {word="Automated",abbr="Auto"},
    {word="Connector",abbr="Conn"},
    {word="Control",abbr="Ctrl"},
    {word="Director",abbr="Dir"},
    {word="Electro",abbr="Elec"},
    {word="Fluctuator", abbr="Fluct"},
    {word="Generator",abbr="Gen"},
    {word="Industrial",abbr="Ind"},
    {word="Magnetic",abbr="Mag"},
    {word="magnetic",abbr="Mag"}, --special case for electromagnetic
    {word="Matrix",abbr="Matx"},
    {word="Medicinal", abbr="Med"},
    {word="Modular",abbr="Mod"},
    {word="Nitrogen", abbr="Nitro"},
    {word="Nuclear",abbr="Nuc"},
    {word="Quantum-Neural", abbr="QuantNeur"},
    {word="Oscillator",abbr="Osc"},
    {word="Packaged",abbr="Pkgd"},
    {word="Photonic", abbr="Photo"},
    {word="Plutonium", abbr="Plut"},
    {word="Power", abbr="Pwr"},
    {word="Pressure",abbr="Press"},
    {word="Processor", abbr="Proc"},
    {word="Propulsion", abbr="Prop"},
    {word="Reanimated", abbr="ReAnim"},
    {word="Residue", abbr="Res"},
    {word="Singularity", abbr="Sing"},
    {word="Superposition", abbr="SuperPos"},
    {word="Synthetic",abbr="Synth"}
}

function Abbreviate(s,max)
    --in Satisfactory, longest item name is 27 characters (electromechanical control rods)
    --longest single word is 14 (Quantum-Neural)

    --determine the excess length of s
    local excess = string.len(s)-max
    local shorts = s
    --print(s,"Original Length: ",string.len(s))

    if excess > 0 then
       -- first try replacements
       for index,rep in pairs(Abbreviations) do
        --print(rep.word,rep.abbr) 
        s = s:gsub(rep.word,rep.abbr)
     end
     excess = string.len(s)-max
     shorts = s
    end

    if excess > 0 then --only take action if we exceed the max length
        --determine if the string has spaces so we can abbreviate words
        if string.match(s," ") then -- split the string at the spaces into tokens
            --local maxcut = 5 -- maximum agressiveness (aka untouchable token length)
            local retain = 3 -- the last token will retain 3 chars, but we'll add one as we move toward first token
            local tokens = {} -- set up token table
            local longest = 0 --length of longest token
            local longone = 0 --index of longest token
            local tc = 0 --token count
            for substring in s:gmatch("%S+") do
                tc = tc + 1
                table.insert(tokens, substring)                
                --print("Token",tc,": ",tokens[tc])
                if string.len(substring)>longest then
                    longest = string.len(substring)
                    longone = tc
                end
            end
            local spacecount = tc-1 --there should be one less space than there are tokens
            excess = excess + spacecount --we will need to put spaces back, so excess must be removed from visible chars
            --print("Excess: ",excess)
            local i = tc
            while i > 0 and excess > 0 do
                --see if the excess is less than what we'd trim using the retain rule
                local retainsize = math.max(retain,string.len(tokens[i])-retain) --cut only what is needed
                local cutsize = string.len(tokens[i])-retainsize
                tokens[i] = string.sub(tokens[i],1,retainsize)
                retain = retain + 1
                excess = excess - cutsize                
                i = i-1 --move toward the first word
            end
            --reconstitute string
            local concatstring = ""
            for index,value in pairs(tokens) do
                concatstring = concatstring .. value .. " "
                --print("Assembling String:","'"..concatstring.."'")
            end
            --print("Assembled String:","'"..concatstring.."'")
            --trim that extra space from the end, then trim more if needed to reach goal
            shorts = concatstring.sub(concatstring,1,string.len(concatstring)-1)
            --print("Trimmed String:","'"..shorts.."'")
            shorts = string.sub(shorts,1,max)
           
        end
    end
    --do one final substring, regardless of the outcome to make sure its short enough
    shorts = string.sub(shorts,1,max)
    return shorts
  end
```

### List of 1.0 parts added to abbreviations:

* Alien Power Matrix
* Dark Matter Crystal
* Dark Matter Crystallization (alt)
* Dark Matter Trap (alt)
* Dark Matter Residue
* Diamonds
** Cloudy Diamonds (alt)
** Oil-Based Diamonds (alt)
** Petroleum Diamonds (alt)
** Pink Diamonds (alt)
** Turbo Diamonds (alt)
* Dark Ion Fuel (alt)
* Excited Photonic Matter
* Ficsite Ingot
** Ficsite Ingot - Caterium (alt)
** Ficsite Ingot - Aluminum (alt)
* Ficsite Trigon
* Ficsonium
* Ficsonium Fuel Rod
* Instant Plutonium Cell (alt)
* Ionized Fuel
* Neural-Quantum Processor
* Reanimated SAM
* Rocket Fuel
* SAM Fluctuator
* Singularity Cell
* Superposition Oscillator
* Synthetic Power Shard
* Time Crystal