This class allows you to call `gm` functions with wrapped RMT objects passed in as arguments.  
e.g., `GM.instance_create(x, y, Object.find("ror-lizard"))`, where the third argument is an Object object.  

Additionally, it allows you to call with the `:` syntax using wrapped Instance objects.  
e.g., `actor:recalculate_stats()`, where `actor` is an Actor object.