Stranded format for writing out PL2 messages is:
`{adr,cmd,org,V0,V1,V2,V3,V4,V5,V6,V7,V8,V9}`

`V0` through `V9` are optional, and do not need to be included if their values have not effect.

Ex: `{188,1,101,13}`, sends a `SET` command to device `188` with a value `13`, from device `101`