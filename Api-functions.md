## Tabs
```lua
-- Open new tab
rose.tab.new()

-- Close current tab
rose.tab.close()

-- Show next tab
rose.tab.next()

-- Show previous tab
rose.tab.prev()
```

## Webview
```lua
-- Reload current tab
rose.webview.reload()

-- Force reload current tab (without cache)
rose.webview.force_reload()

-- Go back
rose.webview.back()

-- Go forward
rose.webview.forward()

-- Open url (https://|file://)
rose.webview.open("https://github.com")

-- Zoom-in
rose.webview.zoomin()

-- Zoom-out
rose.webview.zoomout()

-- Search prompt
rose.webview.search()
```

## Keymaps
```lua

--[[
In tools/ you can find tool named keyname, 
compile it to see what names of keys rose uses as alias.

Keymap string:
    - (modifier)-(keyname), for example "c-r" means control+r

Modifiers:
    - Control "c"
    - Shift "s"

Using control + shift + key:
    - "c-K"
]]

-- Set keymap
rose.keymap.set("c-equal", rose.webview.zoomin)

-- Delete keymap
rose.keymap.del("c-equal")
```

## Window
```lua

-- Toggle fullscreen
rose.window.toggle.fullscreen()

-- Toggle minimize
rose.window.toggle.minimize()

-- Toggle maximize
rose.window.toggle.maximize()

-- Vertical split
rose.window.vsplit()

-- Horizontal split
rose.window.hsplit()

-- Close split
rose.window.split_close()
```