References reference other data by struct name and (optionally) key. If the value is a list it may also reference what index of the list it wants. They start with @ followed by the struct name, then if a key is used you must place a period followed by the key name, and finally if you need to address indexes you must place the number in brackets and append those to the end.

The final result is something like `@Example.text[0][0][0]`... of course you may remove or add any amount of indexes and/or remove the key.

When a key is not given, it uses what is called the **basic data** of that struct. If one is not defined it will return the struct name. For information on what the basic data of a struct is, look at that struct's page.