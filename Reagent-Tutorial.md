# Create A React Native App

Follow the [instructions for creating a React Native development
environment](https://reactnative.dev/docs/environment-setup#native). Make sure
you follow the steps in the **React Native CLI Quickstart** tab, not Expo. 
Those instructions are not replicated here as React Native changes with relative
frequency.

Krell does not provide a facade over the React Native CLI. This
separation not only simplifies the implementation but ensures that 
React Native upgrades requires no additional instructions beyond the official
ones.  

Once you've verified that your React Native development environment works
in either iOS or Android you can continue with this tutorial.

## Requirements

Make sure you have the following dependencies installed on your machine: 

* Java >= 8
* [Clojure CLI Tools](https://clojure.org/guides/getting_started)

## Setting up ClojureScript

In your `AwesomeProject` directory create a `deps.edn` file with the
following contents:

```
{:deps {io.vouch/krell {:git/url "https://github.com/vouch-opensource/krell.git"
                        :sha "070c4653f055f3e693b8bacc8cf3c5cdb6ed7bda"}
        io.vouch/reagent-react-native {:git/url "https://github.com/vouch-opensource/reagent-react-native.git"
                                       :sha "275d02e21547667f49612f59c32164d0bbcb165b"}
        reagent {:mvn/version "0.10.0"}}}
```

Install the Node.js dependencies required for the Krell REPL:

```
clj -m cljs.main --install-deps
``` 

### iOS

Switch into the `ios` directory of your React Native project and install
the pods:

```
cd ios
pod install
```

### Android

For REPL-driven development you must edit your `AndroidManifest.xml`, add
the following permissions:

```
<uses-permission android:name="android.permission.CHANGE_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.CHANGE_WIFI_MULTICAST_STATE" />
```

## Write some ClojureScript

Create `src/awesome_project/core.cljs` with following contents:

```clojure
(ns awesome-project.core
  (:require [reagent.react-native :as rn]))

(defn ^:export -main [& args]
  [rn/view {:styles {:flex 1 :align-items "center" :justify-content "center"}}
    [rn/text {:styles {:font-size 50}} "Hello Krell!"]])
```


## The build

Create a `build.edn` file with the following contents:

## Running the REPL

### Android

## Hot Reloading
