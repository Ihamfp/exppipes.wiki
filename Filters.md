 * `D`: Default, will match if both stacks have the same item and metadata/durability.
 * `F`: Fuzzy, will match if both stacks have the same item, regardless of meta/durability
 * `S`: Strict, will match if both stacks have the same item, metadata and tags
 * `O`: Oredict, will match if both stacks have at least one common OreDictionary name
 * `OS`: Strict Oredict, will match if **all** oredict names are matching, in the same order.
 * `SH`: Shape, will match if the first word of all oredict entries match (i.e. an `ingotIron` reference will match any `ingot`)
 * `FL`: Fluid, will match if the contained fluid is the same for both stacks. Note that if the reference doesn't have fluid stored, it will never match.

If Thaumcraft is installed:
 * `A`: Aspect, will match if both stacks have at least on common aspect

If Nuclearcraft is installed:
 * `R>`: More Radioactive, will match if the stack is more radioactive than the reference
 * `R<`: Less Radioactive