REQUIREMENTS:

* Store list of IF **PATTERN** THEN **DATA** entries.
* Each entry must be **TAGGED** by all **required** tags, either directly or by belonging to a **TAGGED** group
* **PATTERNS** can be collected into **TAGGED** groups
* **PATTERN** **TAGS** should not override the containing **GROUP'S** tags.
* Given a set of **TAGS** every **PATTERN** with that set must be unique

Required TAGS: Compiler_Vendor,Compiler_Version,Compiler_Language,Target_Machine,Target_Endianness

EBNF-like definition for PATTERN definition
```ebnf
PATTERN :  ("Offset" Number (MATCH_BYTES | SYM_REF_NAME))+;
MATCH_BYTES : (HEX_BYTE | WILDCARD)+;
HEXBYTE : "0x" HEX_DIGIT HEX_DIGIT;
WILDCARD : "." | "?";
SYM_REF_NAME : Ident;
```

* TODO: Specify cross-decompiler Target_Machine enum  ( maybe use part of gcc/clang compiler triple ? )
* TODO: Specify cross-decompiler Target_Endianness enum ()

```json
{
"Group": {
  "Tags": [
    { "Compiler_Vendor": "Borland" },
    { "Compiler_Language": "C" },
    { "Compiler_Version": "Turbo C 2.0" },
    { "Target_Machine": "x86-16" },
    { "Target_Endianness": "Little" },
  ],
  "Patterns": [
    { 
      "Tags": [],
      "If": {},
      "Then": {}
    }
   ]
}
}
```