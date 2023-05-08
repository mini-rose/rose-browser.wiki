# Introduction to Lua C API for the Rose Browser
Lua is a popular scripting language used in many projects, including web browsers. Lua can be embedded in C or C++ code using the Lua C API, which allows you to call Lua functions and manipulate Lua values from C code.

In the context of a web browser, Lua can be used to implement scripting functionality and interact with the DOM. This can be useful for implementing custom behavior and interactivity in web pages.

To use Lua in a web browser, you first need to embed the Lua runtime in your C or C++ code. This can be done by including the Lua headers and linking with the Lua library. Once you have embedded Lua, you can use the Lua C API to interact with Lua.

The Lua C API provides a set of functions for manipulating Lua values, including creating new Lua values, getting and setting the values of Lua variables, and calling Lua functions. You can also manipulate Lua tables and userdata, and create and manage Lua coroutines.

In addition to the basic Lua C API, Lua provides a set of libraries that can be loaded into the Lua state to provide additional functionality, such as string manipulation, regular expressions, and networking.

Overall, the Lua C API provides a powerful and flexible way to integrate Lua scripting into a web browser, allowing you to implement custom behavior and interactivity in your web pages.

# Configuring rose

Configuration files works like in a neovim. Rose loads `~/.config/rose/init.lua` file.

## Example configuration
```lua
rose.startpage = "https://duckduckgo.com"

rose.settings = {
    startpage = "https://duckduckgo.com",
    darkmode = true,
    animations = true
}

rose.webview = {
     gestures = true,
     webgl = true,
     allow_file_access_from_urls = true,
     developer_extras = true,
     smooth_scrolling
}
```
