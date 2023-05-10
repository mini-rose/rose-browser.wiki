The main config file is `~/.config/rose/init.lua`

# Options
In rose you can configure anything you want, 

we are working to implement all possible things.  

## Searching
```lua
rose.startpage = "https://duckduckgo.com"
```

## Window
```lua
rose.window = {
    height = 720,
    width = 1280
}
```

## Application
```lua
rose.settings = {
   darkmode = true,
   animations = true
}
```

## Webkit settings
```lua
rose.webkit.settings = {
   gestures = true,
   allow_file_access_from_urls = false,
   developer_extras = true,
   webgl = true,
   smooth_scrolling = true
}
```

## Keymaps
```lua
rose.keymap.set("c-r", rose.webview.reload)
rose.keymap.set("c-equal", rose.webview.zoomin)
rose.keymap.set("c-minus", rose.webview.zoomout)
```