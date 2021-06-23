## Tutorial

The easiest way to use 'fire' is just calling `(fire)` in your `*.clj` file.  

```clojure
(fire)
```

Now it's ready to call your functions. Just specify a function name via command line. (and pass args if needed)  
Here we use a built-in sample program `src/fire/examples/basics_bb.clj` with [babashka].
(See babashka home page for the details)

```bash
$ src/fire/examples/basics_bb.clj hello
Hello

$ src/fire/examples/basics_bb.clj hello-world
Hello World
```

Looks good, but what if no function is specified?

```bash
$ src/fire/examples/basics_bb.clj
hello ([])
Say hello!!

hello-world ([& {:or {name "World"}, :keys [name]}])
Target can be specified with :name

add ([[x y]] [x y])

multi ([x y & vs])

area ([{:keys [x y]}])
Calc area from x and y

echo ([& opts])

```

`fire` gives you the list of public functions with its arg-list and docstrings (if they exist).  

Next, let's call `add` which has multi-arity.

```bash
$ src/fire/examples/basics_bb.clj add 2 3
5
$ src/fire/examples/basics_bb.clj add "[2 3]"
5
```

Nothing special, but note that the type of arguments passed to `add` are casted properly in the second case. 
`fire` converts the types of args under the food, so you no longer need to be bothered by type casting.  

`area` will be another good example to see how to pass a map.

```bash
$ src/fire/examples/basics_bb.clj area --x=2 --y=3
6
$ src/fire/examples/basics_bb.clj area "{:x 2 :y 3}"
6
```

Options with `-` or `--` will be mapped to a `hash-map`.  
For example, when `-x` or `--x` is used, `x` will be the key of an item in a map.
So in the first case of the above example, `--x=2` and `--y=3` are mapped to `{:x 2}` and `{:y 3}` respectively, then merged into a map and the map `{:x 2 :y 3}`is passed to the target function.  
The second case takes a different way. It passes the string "{:x 2 :y 3}" and that is parsed as the map `{:x 2 :y 3}` (not string) and passed to `area`. As a result, it's destructured to 2 and 3.  

As the last example, let's take a look of the case that contains both positional args and options.

```bash
$ src/fire/examples/basics_bb.clj echo 1 "[1 2 3]" "{:x 4 :y 5}" -x=6 --y="[7 8 9]" -z="{:a foo}"
(1 [1 2 3] {:x 4, :y 5} {:x 6, :y [7 8 9], :z {:a foo}})
```

