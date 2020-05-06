# Create A React Native App

Follow the [instructions for creating a React Native development
environment](https://reactnative.dev/docs/environment-setup#native). Make sure
you follow the steps in the **React Native CLI Quickstart** tab, not Expo. 
Those instructions are not replicated here as React Native changes with relative
frequency.

Krell does not provide a facade over the React Native CLI. This
separation not only simplifies the implementation but ensures that 
React Native upgrades require no additional instructions beyond the official
documentation.

Once you've verified that your React Native development environment works
in either iOS or Android you can continue with this tutorial.

## Requirements

Make sure you have the following dependencies installed on your machine: 

* Node.js >= 10.16.0
* Java >= 8
* [Clojure CLI Tools](https://clojure.org/guides/getting_started)

## Setting up ClojureScript

In your `AwesomeProject` directory create a `deps.edn` file with the
following contents:

```clojure
{:deps {io.vouch/krell {:git/url "https://github.com/vouch-opensource/krell.git"
                        :sha "00b46eaf9e973d62444d09e2dee43b6bb7b3c318"}
        io.vouch/reagent-react-native {:git/url "https://github.com/vouch-opensource/reagent-react-native.git"
                                       :sha "54bf52788ab051920ed7641f386177374419e847"}
        reagent {:mvn/version "0.10.0"
                 :exclusions [cljsjs/react cljsjs/react-dom]}}}
```

If you have dependency defaults defined in `~/.clojure/deps.edn` make sure
to add the `-Srepro` flag to your `clj` commands.

Install the Node.js dependencies required for the Krell REPL:

```
clj -m cljs.main --install-deps
``` 

This will take a while.

### iOS

Switch into the `ios` directory of your React Native project and install
the pods:

```
cd ios
pod install
```

### Android

For REPL-driven development you must edit your
`android/app/src/main/AndroidManifest.xml`, add the following permissions:

```xml
<uses-permission android:name="android.permission.CHANGE_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.CHANGE_WIFI_MULTICAST_STATE" />
```

## Write some ClojureScript

Create `src/awesome_project/core.cljs` with following contents:

```clojure
(ns awesome-project.core
  (:require [reagent.core :as r]
            [reagent.react-native :as rn]))

(defn hello []
  [rn/view {:style {:flex 1 :align-items "center" :justify-content "center"}}
   [rn/text {:style {:font-size 50}} "Hello Krell!"]])

(defn ^:export -main [& args]
  (r/as-element [hello]))
```

It's important that `-main` more or less looks like the above in order for Reagent to detect changes. You can have whatever expressions in the body of `-main` that you like, but the last form must be an `as-element` call with your entry-point function inside of a Hiccup literal.
## Developing with Krell

Create a `build.edn` file with the following contents:

```clojure
{:main awesome-project.core
 :output-to "target/main.js"
 :output-dir "target"}
```

Run a dev build and launch a REPL:

```
clj -m krell.main -co build.edn -c -r
```

Make sure that you write `krell.main` **not** `cljs.main`.

You should see a prompt saying that Krell is waiting for suitable device
top connect.

## Using the REPL

Build the React Native app for the simulator or device. There are many ways
to do this but if you'd like to copy and paste the command for iOS is:

```
npx react-native start
npx react-native run-ios
``` 

For Android:

```
npx react-native start
npx react-native run-android
```

If the above commands fail, please read over the React Native docs linked to
at the beginning of this tutorial.

The REPL will connect to the running app and begin loading files. Once that
completes, you should see your UI. Try some typical expressions
at the REPL!

## Hot Reloading

Try changing some of the styles on the main component. You should see these
changes reflected in the simulator or device. Try making some changes to 
intentionally trigger ClojureScript compiler warnings:

```clojure
(defn foo []
  (+ a b)) ;; foo doesn't take a & b as parameters
```

Or to cause an exception:

```clojure
(defn foo [] ;; missing closing parens
```

You should see a warning in the running React application.

That's it! If you run into a problem or are interested in an enhancement please
file a GitHub issue. If you'd like to discuss the project in realtime then jump
on the [#cljsrn Clojurians Slack channel](http://clojurians.net)

## Production build

Just add `-O advanced` to the usual build command:

```
clj -m krell.main -v -co build.edn -O advanced -c
```

And re-run your app. If you see a weird message about `npm_deps.js` you may
need to restart Metro.
