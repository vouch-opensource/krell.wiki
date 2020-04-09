## How it works

Krell simply extends the functionality of `cljs.main`. As `cljs.main` and the supporting `cljs.cli` namespaces were written with extensibility in mind, Krell need only provide a few key customizations. 

First Krell defines some build defaults which might at first glance seem a bit odd. For example, `:target` is `:nodejs` and `:npm-deps` is `true`. Targeting React Native is really like targeting Node.js - libraries will be found in `node_modules` and for these libraries we want to emit `require("foo")` instead of `goog.require("foo")`.  The Metro bundle will handle these `require` statements for us.

There are some things for the standard Node.js target that we do not need, so Krell also sets `:node-rt` to `false` which eliminates some runtime support for Node.js that isn't relevant in React Native. It also supplies a custom `:target-fn`, a new ClojureScript extension point. Under `:none` optimizations, `:target-fn` will generate the `:output-to` file. This file includes anything needed to bootstrap a development mode where source files will be loaded dynamically at runtime. In the case of Krell this bootstrap launches a REPL service that the Clojure Krell REPL can connect to and uses the value return by `-main` in your `:main` namespace as the root component.

When using optimizations higher than `:advanced`, `:output-to` is simply the concatenated potentially optimized single output file.

