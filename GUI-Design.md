# GUI Design Overview

GUIs in Minetest are made using [formspecs](https://minetest.gitlab.io/minetest/formspec/), which are specially formatted strings made using a custom markup language that can be read by Minetest (via [`minetest.show_formspec`](https://minetest.gitlab.io/minetest/minetest-namespace-reference/#formspec)) and turned into an GUI in-game.

Minetest Classroom uses a number of formspec templates and common element styles to streamline formspec design, all of which are listed below.

## Templates

The functions in [`mc_core/gui.lua`](https://github.com/ubc-minetest-classroom/minetest_classroom/blob/main/mods/mc_core/gui.lua) can be used to generate formspec templates, which are valid empty formspecs that can be used as desired. Minetest Classroom uses these to create formspecs with custom backgrounds for stylistic purposes.  
See [`mc_core/README.md`](https://github.com/ubc-minetest-classroom/minetest_classroom/blob/main/mods/mc_core/README.md#gui-templates-guilua) for more detailed documentation on all of the available formspec templates.

### `mc_core.draw_book_fs(width, height, options)`

- Notebook formspec: used for the teacher controller, student notebook, and tutorial book
- Contains 2 side-by-side `width/2` × `height` content areas, separated by an optional page divider
- Recommended size: `16.6` × `10.4`

```lua
-- blank notebook formspec
mc_core.draw_book_fs(16.6, 10.4, {divider = "#969696"})
```

<img src="https://github.com/ubc-minetest-classroom/minetest_classroom/assets/40923337/c9d2563d-b890-435f-b4fd-c7c19feb0749" alt="A blank, 16.6 by 10.4 notebook formspec with a visible divider" width="536" height="357">

### `mc_core.draw_note_fs(width, height, options)`

- Sticky note formspec: used for popups in the teacher controller
- Contains one `width` × `height` content area

```lua
-- blank sticky note formspec
mc_core.draw_note_fs(6, 5)
```

<img src="https://github.com/ubc-minetest-classroom/minetest_classroom/assets/40923337/03e49f3e-098c-4ddc-80e6-345aefaee70d" alt="A blank, 6 by 5 sticky note formspec" width="180" height="150">

## Spacing

Various spacers are used in formspec layouts to improve their apprearance by separating unrelated elements. Some of the common spacers are shown in the list and marked image below.

```ruby
0.10
- space between adjacent elements (buttons, lists, fields, etc.)
0.40
- space between a header and the element(s) directly below it
0.50
- top page margin for first header on page
0.55
- "text_spacer" ("mc_teacher.fs_t_spacer"): general page margin for "textarea" and "hypertext" elements
0.60
- "spacer" ("mc_teacher.fs_spacer"): general page margin for other formspec elements
```

<img src="https://github.com/ubc-minetest-classroom/minetest_classroom/assets/40923337/b28da946-6041-4d17-93fd-6a8a360569a2" alt="Diagram showing spacings on the map tab of the teacher controller" width="546" height="367">

## Element Styles

Some common formspec style conventions used in Minetest Classroom's GUI are listed below, along with `style_type` elements which can be used to apply them to formspecs.

`button` and `image_button`: borderless, flat near-black background image, monospaced bold white text

```lua
"style_type[button;border=false;font=mono,bold;bgimg=mc_pixel.png^[multiply:"..mc_core.col.b.default.."]"
```

`textarea` (header): monospaced bold black text, sentence case

```lua
"style_type[textarea;font=mono,bold;textcolor=#000000]"
```

`textarea` (non-header): monospaced non-bold black text

```lua
"style_type[textarea;font=mono;textcolor=#000000]"
```

`field`: monospaced non-bold white text

```lua
"style_type[field;font=mono;textcolor=#ffffff]"
```

## Style Constants

Various colour constants are defined in `mc_core.col`. All of the formspec-relevant ones are listed below.

```lua
mc_core.col = {
    b = {
        default = "#1E1E1E",
        blocked = "#ACACAC",
        selected = "#055C22",
        red = "#590C0C",
        orange = "#6E5205",
        green = "#055C22",
    },
    t = {
        selected = "#59A63A",
        red = "#F5627D",
        orange = "#F5C987",
        green = "#71EBA8",
        blue = "#ACABFF",
    },
}
```

<img src="https://github.com/ubc-minetest-classroom/minetest_classroom/assets/40923337/83c8b58a-018a-4ebc-a7f4-0d02df1f68f7" alt="Colour swatches for the colours in mc_teacher.col.b, in order from top to bottom" width="165" height="340"> <img src="https://github.com/ubc-minetest-classroom/minetest_classroom/assets/40923337/1b35757e-c0e2-4da2-b3aa-560356aaeb8d" alt="Colour swatches for the colours in mc_teacher.col.t, in order from top to bottom" width="485" height="340">

# Creating a GUI page

There's a lot that goes into creating a GUI page! Here's a step-by-step process to guide you through the process of adding a new GUI page to Minetest Classroom.

## Step 1: Design a basic layout

Tools like [luk3yz's online formspec editor](https://luk3yx.gitlab.io/minetest-formspec-editor/) or the [Minetest API documentation](https://minetest.gitlab.io/minetest/formspec/) may be helpful for you if you aren't familiar with doing this already.

While designing the basic layout, keep the following things in mind (this will make editing the formspec a lot easier in future steps):

- Place elements with [spacers](#spacing) in mind - make sure that there's enough space around the formspec edges and between formspec elements
- If you're planning on using a GUI template with multiple content areas, don't forget to take the divider between the two content areas into account and apply spacers accordingly
- If you're creating a page for an existing tabbed formspec (such as the teacher controller or student notebook), make sure that all of the formspec element names are unique - you may want to prefix them with the tab's name so that they're distinct from the names of elements on other tabs

Once you've created a basic layout for your formspec, copy it into the GUI file you're currently editing, and make it into a block comment (`--[[ comment ]]`). If you're integrating this into Minetest Classroom directly, this should either be `gui.lua` or `init.lua`, depending on the structure of the mod you're adding the formspec to.

## Step 2: Add the formspec to a function

If the formspec you've designed is a new page for an existing tabbed formspec (such as the teacher controller or student notebook), do the following:

- Add a new tab constant to the appropriate constant list (this will likely be in `init.lua`, in the mod table definition). This constant can have whatever name you'd like, though I'd recommend giving it a memorable name related to your formspec's purpose.
  - For demonstration purposes, suppose the new tab is being added to the teacher controller in `mc_teacher`. In this case, the tab constants are defined in `mc_teacher.TABS` in `init.lua`, so you'll want to add a new constant here.
  - The new constant should be set to the next sequential number in the list of constants, like so:
    ```lua
    mc_teacher.TABS = {
        OVERVIEW = "1",
        -- other tabs omitted
        HELP = "7",
        SERVER = "8",   -- this was previously last tab in the list
        NEW_TAB = "9",  -- this is the tab we added
    },
    ```
- Create a new entry in the tab map of the appropriate function, and **copy the commented formspec code** into the tab function, then uncomment it.
  - Keep the unmodified, commented code where it is - this will ensure that you have a clean copy of the formspec you designed in case something goes wrong, and will make it easier to redesign your formspec in the future (should you ever need to).
  - The new tab should be indexed with the newly-created tab constant (in this case, `mc_teacher.TABS.NEW_TAB`), and your formspec code should be placed into a local table that gets returned at the end of the tab's function (in this case, `fs`)
  - Once you've done that, the tab map code should look something like this:
    ```lua
    function mc_teacher.show_controller_fs(player, tab)
        -- irrelevant code omitted
        local tab_map = {
            -- other tabs omitted
            [mc_teacher.TABS.NEW_TAB] = function()
                local fs = {
                    formspec_version[...]
                    size[x,y]
                    first_element[...] -- YOUR FORMSPEC HERE
                }
                return fs
            end,
            -- other tabs omitted
        }
        -- irrelevant code omitted
    end

    --[[ YOUR FORMSPEC HERE ]]
    ```
- Surround the rest of each line of the formspec in quotation marks (`" "`), and add a comma to the end of each line
  - Before doing this, you can replace the `formspec_version` and `size` lines with a formspec template (if desired). Use the numbers inside of the `size[]` element as the first two arguments for your formspec template, and add any other arguments as desired
  - After this has been done, the tab map code should look something like this:
    ```lua
    [mc_teacher.TABS.NEW_TAB] = function()
        local fs = {
            minetest.draw_book_fs(x, y, ...),
            "first_element[...]", -- YOUR FORMSPEC HERE
        }
        return fs
    end,
    ```
- Add `style_type` elements as appropriate, and replace parts of formspec elements with dynamic content as appropriate
  - You may want to reference how some of the other tabs are designed when doing this
  - Since the formspec is in a table, you can add dynamic content (variables, tables, etc.) fairly easily! To do this, break an element into multiple strings using quotation marks (`" "`) where you want to add dynamic content, then add it between the strings (and add commas between each element in the table)
- Add the name of the tab you added to the `tabheader` element below the tab map table (in the teacher controller, this `tabheader` element is located in the local table `teacher_formtable`). This ensures that the new tab you added can be accessed.
  - Once that has been done, the `tabheader` element should look something like this:
    ```lua
    local teacher_formtable = {
        -- irrelevant code omitted 
        "style[tabheader;noclip=true]",
        "tabheader[0,-0.25;", controller_width, ",0.55;record_nav;Overview,...,Help,Server,NEW TAB",
        -- irrelevant code omitted
    }
    ```

Otherwise, add this formspec to a function as you would any other.

- If you want to use a formspec template, replace the `formspec_version` and `size` lines as mentioned in the steps above
- Add `style_type` elements as desired to format the formspec
- Once this has been done, you should have a function similar to the following:
    ```lua
    function mc_teacher.show_new_formspec(player, ...)
        -- irrelevant code omitted 
        local fs = {
            mc_core.draw_note_fs(x, y, ...),
            "style_type[textarea;font=mono,bold;textcolor=#000000]",
            "style_type[button;border=false;font=mono,bold;bgimg=mc_pixel.png^[multiply:", mc_core.col.b.default, "]",
            -- YOUR FORMSPEC HERE
        }
        minetest.show_formspec(player:get_player_name(), "mc_teacher:new_formspec", table.concat(fs, ""))
    end
    ```

## Step 3: Make it functional

Once the formspec has been added to the GUI, start adding functionality in the appropriate file. If you're integrating this formspec into Minetest Classroom directly, this should either be `callbacks.lua` or `init.lua`.

If you added a new page for an existing tabbed formspec, find the appropriate callback for that formspec and add your formspec's functionality within that callback's conditional block. For the teacher controller, this will be the conditional block that checks if `formname == "mc_teacher:controller_fs"`.

- Some tabbed formspecs have access to a player-specific `context` object, which can be used to store formspec-related data. This data will be cleared when the player leaves the server, but remain saved when they close and re-open the formspec. The `context` object can be used however you wish, but do be aware that all tabs have access to the same object, so you should make sure the names of any fields you add to `context` are unique (similar to names of formspec elements).
- Once that's been done, the callback code should look something like this:
    ```lua
    minetest.register_on_player_receive_fields(function(player, formname, fields)
        -- irrelevant code omitted
        if formname == "mc_teacher:controller_fs" then
            -- irrelevant code omitted
            -- YOUR NEW FORMSPEC CALLBACK CODE
            if fields.new_element then
                -- ...
            elseif fields.other_new_element then
                -- ...
            end
        end
    end)
    ```

Once you've implemented (and tested) your formspec's functionality, you should have a finished formspec (or formspec tab)!
