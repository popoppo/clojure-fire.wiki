`fire` gives you several features.

### Listing callable functions

To get the list of fuctions, just call `fire` witout arguments.

```clojure
(fire)
```

and passes no parameters from CLI, then the list of available functions are shown with arg-list and docstrings (if it exists).

```bash
$ src/fire/examples/basics_bb.clj
hello ([])
No docstrings

hello-world ([& {:or {name "World"}, :keys [name]}])
No docstrings

add ([[x y]] [x y])
No docstrings

multi ([x y & vs])
No docstrings

area ([{:keys [x y]}])
No docstrings

echo ([& opts])
No docstrings

```

### With no args

This is the simplest/esiest way to go. Just call `fire` in your program.

```clojure
(fire)
```

Then specify a target function name and pass arguments from CLI as needed. If no args are given, the list of callable functions will be printed as described above.

### With fn name

If you want to call a specific function with arbitrary arguments, call `fire` with the function name, symbol or keyword.

```clojure
(fire 'echo)
(fire "echo")
(fire :echo)
```

and passes any arguments from CLI according to the signature of the target function.

```bash
$ src/fire/examples/basics_bb.clj foo -x
(foo {:x nil})
```

You can also specify a function name with a map.

```clojure
(fire {:fn 'echo})
```

### Command line arguments

Here is an example of how some basic data types are parsed.
(Assuming `(fire 'echo)` is put in your program)

```bash
$ src/fire/examples/basics_bb.clj 1 "[1 2 3]" "{:x 4 :y 5}" -a --b -x=6 --y="[7 8 9]" -z="{:a foo}"
(1 [1 2 3] {:x 4, :y 5} {:a nil :b nil :x 6, :y [7 8 9], :z {:a foo}})
```

All arguments which do not have hyphens are treated as positional arguments. The order of the params are kept and passed to your target function. An exception will be thrown if there are inconsistencies between the number of positional args and the signature/arity of target function.

As you can see in the above example, you can pass any type of data by wrapping the values with `"..."`. `fire` casts the type appropriately. But how?  
`fire` uses `clojure.edn/read-string` to parse arguments. If the args follow the spec of edn, they are transformed properly, but if it's not edn data (e.g. JSON), it falls back to plain string. For example, `{"foo": 123}` is JSON data and not valid edn data (you'll get an error when you eval it in your repl). `fire` tries to parse it with `clojure.edn/read-string` but fails, then handle it as string. Here are some examples that might cause problems.

```bash
$ src/fire/examples/basics_bb.clj "1,2,3" "\"1,2,3\"" ",,," " " "\" \""
(1 1,2,3 nil nil  )
```

Options with `-` or `--` are used as keys in a map. (The number of hyphens doesn't matter)

```bash
$ src/fire/examples/basics_bb.clj -x --y
{:x nil :y nil}
```

If you want to associate values to the keys, you NEED to use `=`. White spaces ` ` are not allowed . ("not allowed" means that it works but brings unexpected results to you)

```bash
$ src/fire/examples/basics_bb.clj -x=1 --y 2 -z
{2 :x 1 :y nil :z nil}
```

When the same key appears several times, they are merged into the same key. (Again, the number of hyphens doesn't matter)

```bash
$ src/fire/examples/basics_bb.clj -x=1 --y=2 --x=2 -z=foo --x="[9 8 7]"
({:x (1 2 [9 8 7]), :y 2, :z foo})
```

The following example might confuse you a bit.

```bash
$ src/fire/examples/basics_bb.clj "{:x 1 :y 2}" -x=1 --y=2
({:x 1, :y 2} {:x 1, :y 2})

```

The first argument is parsed as a positional arg as it doesn't have hyphens. The second and third args are parsed as `{:x 1}` and `{:y 2}` respectively and merged it into the same one. So the options will be merged into a map but postional args won't. 

### With parsers

All arguments are parsed by using `clojure.edn/read-string` and I believe it works in most of all cases. On the other hand, there would be cases which `clojure.edn/read-string` doesn't fit. For such cases, you can customize argument parsers by yourself.

Before having your own one, let's look at the default parser.

```clojure
[[#".+" #(clojure.edn/read-string %)]]
```

The parsers consists of items (only 1 item is there by default though) and each item must have a regex pattern and a function. `fire` apllies the pattern to all values and call the function if the pattern matches. The function must take 1 argument which is a string that matched the pattern. By default, the pattern matches all values and parsed by `read-string`. If a value cannot be parsed, it is treated as string. Like this.

```clojure
(try
  (f matched-str) ;; f is the second item in the list. clojure.edn/read-string by default.
  (catch Exception e v))
```

You can customize the parser anyway you want by using `parsers` parameter. The default behavior is equivalent to the following code.

```clojure
(fire {:parsers [[#".+" #(clojure.edn/read-string %)]]})
```

If you want to handle data which contains commas as string, another item should be added before the default one.

```clojure
(fire {:fn 'echo
       :parsers [[#".*,.*" #(identity %)]
                 [#".+" #(clojure.edn/read-string %)]]})
```

The result should be

```bash
$ src/fire/examples/basics_bb.clj "1,2,3" "\"1,2,3\"" ",,," " " "\" \""
(1,2,3 "1,2,3" ,,, nil  )
```

The order of items is important.   
`fire` uses the items in order from top to bottom. Once a pattern matches, the following patters are not used. 
If your setup your parsers like this

```clojure
[[#".+" #(clojure.edn/read-string %)]
 [#".*,.*" #(identity %)]]
```

the first item will catch all string and no one will be handled with the second item.  
Note that even if a value is invalid for the first item, that will be passed to the following items. That is, it's always safer to add your parsers before the default one and keep the default one as the last item so that the default one will work as like `:else` clause.

It's also allowed to have no parsers. (don't pass `nil` but a list or vector)

```clojure
(fire {:parsers []})
```

Then a white space can be passed as it is.

```bash
# src/fire/examples/basics_bb.clj echo " "
( )
```
