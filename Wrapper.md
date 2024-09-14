RMT methods will wrap many values in a lua table, allowing methods to be called on them through the `:` notation (e.g., `item:create()`).

For wrapped Instances, getting and setting variables directly (e.g., `instance.hp`) will automatically wrap Instances and GameMaker Arrays, and unwrap all wrappers.