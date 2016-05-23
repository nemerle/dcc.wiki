REQUIREMENTS:

* Store list of IF **PATTERN** THEN **DATA** entries.
* Each entry must be **TAGGED** by all **required** tags, either directly or by belonging to a **TAGGED** group
* **PATTERNS** can be collected into **TAGGED** groups
* **PATTERN** **TAGS** should not override the containing **GROUP'S** tags.
* Given a set of **TAGS** every **PATTERN** with that set must be unique

Required TAGS: Vendor,Version,Product,Source_Language,Compiler_Flags,Target_Machine,Target_Endianness

EBNF-like definition for PATTERN definition
```antlr
PATTERN :  PATTERN_ID? ("Offset" OFFSET_SPEC (MATCH_BYTES | SYM_REF_NAME))+ | "@" PATTERN_REF;
PATTERN_ID : Ident;
OFFSET_SPEC : Number | "$EntryPoint";
PATTERN_REF : Ident;
MATCH_BYTES : "[" (HEX_BYTE | WILDCARD)+ "]";
HEXBYTE : HEX_DIGIT HEX_DIGIT;
WILDCARD : "." | "?";
SYM_REF_NAME : Ident;
```
SYM_REF_NAME is used to disambiguate between same-byte patterns referencing different, known symbols.
As such, pattern matching should happen bottom-up ( where bottom is a set of non-ambiguous PATTERNs )

PATTERN_REF is used to reference named patterns, since some patterns might be the same between compiler versions/compiler flags.

_NOTE_: If decompiler does not handle disambiguation by SYM_REF_NAME it should discard all patterns differing by SYM_REF_NAME only.

EBNF-like definition for DATA definition
```antlr
DATA:          (SYMBOL_DEF META_DEF?) | META_DEF;
META_DEF:      "Meta" FREEFORM_DATA;
SYMBOL_DEF:    "Symbol" SYMBOL_NAME ("Typedef" C_TYPEDEF)?;
SYMBOL_NAME:   "Name" Ident; // Ident is a raw symbol name - no demangling should be done here
C_TYPEDEF:     QuotedString; // C typedef extended with custom calling convention attributes
FREEFORM_DATA: (Ident "=" QuotedString)+; // comments, links to documentation, etc.
```


* TODO: Specify cross-decompiler Target_Machine enum  ( maybe use part of gcc/clang compiler triple ? )
* TODO: Specify cross-decompiler Target_Endianness enum ()

```json
{
"Group": {
  "Tags": [
    { "Vendor": "Borland" },
    { "Source_Language": "C" },
    { "Product": "Turbo C" },
    { "Version": "2.0" },
    { "Target_Machine": "x86-16" },
    { "Target_Endianness": "Little" },
  ],
  "Patterns": [
    { 
      "Tags": [
        { "Compiler_Flags": "-ms" },
      ],
      "If": {},
      "Then": {}
    }
   ]
}
}
```