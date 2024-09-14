RMT methods will wrap many values in a lua table, allowing methods to be called on them through the `:` notation (e.g., `item:create()`).

For wrapped Instances, getting variables directly (e.g., `instance.hp`) will automatically wrap Instances and GameMaker Arrays.  
You can also set wrapped values directly, and they will automatically unwrap.