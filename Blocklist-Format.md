Additional Placements makes extensive use of "Blocklists" (a play on Block Blacklist/Whitelist) to allow users to customize their experience.
These take the form of a string list of entries that may blacklist or whitelist the entire list of blocks, a mod, a tag, or individual blocks.  
NOTE: tag entries cannot be used for STARTUP lists!  
Entries later in the list take precedence over earlier ones.
Generally, a Blocklist should begin with either "+*" or "-*" to denote the "default" value - omitting this is technically allowed but the behavior of a list missing this entry is undefined.

`+*`/`-*`  
whitelists/blacklists all blocks  
`+<mod>:*`/`-<mod>:*`  
whitelists/blacklists all blocks from the mod with id `<mod>`  
`+#<tag>`/`-#<tag>`  
whitelists/blacklists all blocks with the tag `<tag>`  
`+<block>`/`-<block>`  
whitelists/blacklists the block with id `<block>`  

Example:

`example = ["+*", "-exmod:*", "-#exmod2:modtag", "+exmod:block"]`  
whitelists all blocks *except* blocks from the mod "exmod" or containing tag "exmod2:modtag", but explicitly whitelists "exmod:block"