## Motivation
When writing CLI tools, I usually use [tools.cli](https://github.com/clojure/tools.cli) to parse arguments.   
That's great enough.  

However, I sometimes feel that it's too rich to provide internal tools or tools for myself.  
In such cases, as I already know what arguments the target function needs, rich parsers or validations are not needed.   
I just run the program and fix parameters when errors/exceptions happen.  

With `fire`, you can skip the process of writing argument parsers and can focus on realising your idea.  
Of course we Clojurians mainly use REPL to develop tools/apps and have less chance to use CLI,  
but this tool would give you another handy option in your development process.  
This tool is designed to cover many common cases, but not all. If you need richer functionality,  
it should be time to use `tools.cli`.

## ToC

 - [[Tutorial|tutorial]]
 - [[Usage|Usage]]