# Overveiw

The command filed has a numerical value indicating what type of message it is.

|Code|Type|Description|
|----|----|-----------|
|<0|`INT`|PL2 to PL2 only|
|0|`CLEAR`|Clears output from client|
|1|`SET`|Sets a value on the remote|
|2|`SET-P`|Sets value `V0` to `V1`|
|3-99|`SET-C`*|Custom `SET`|
|100|[RSV]|Reserved for Future use|
|101|`GET`|Gets a value from the remote|
|102|`GET-P`|Parameterized `GET`, gets value `V0`|
|103-199|`GET-C`*|Custom `GET`|
|200|[RSV]|Reserved for Future use|
|201|`GET-R`|Return from `GET`|
|202|`GET-P-R`|Return from `GET-P`|
|203-299|`GET-C-R`*|Return from `GET-C`**|
|300-1000|[RSV]|Reserved for Future use|
|1001-9999|`CSTM`***|Custom commands|

\* The `C` may be replaced with the last 2 digits if the code (ie. code `124` could be `GET-24`)

\*\* `GET-C-R` code should be 100 more than the `GET-C` code that it is a response to

\*\*\* Any name can by used for these commands, and naming is not standardized for this section

# Handling

Stuff will go here soon