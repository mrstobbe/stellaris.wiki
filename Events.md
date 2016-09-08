# Stellaris Modding: Events
Events run arbitrary effects and/or display an interactable dialog at predetermined times. They may be triggered by "`on_actions` events", triggered daily automatically, or triggered manually.

## Contents
* [Overview](#overview)
* [Definition Syntax](#syntax)
  * [Schema](#schema)
  * [Simple Example of a Dialog Box Event](#simple-example-of-a-dialog-box-event)
  * [Simple Example of a Hidden Event](#simple-example-of-a-hidden-event)
* [Triggers](#triggers)

## Overview
Events are stored in `/events/*.txt` and can have one of several different scopes: `global`, `country`, `planet`, `fleet`, or `ship` (TODO: Others?).

## Definition Syntax
New events must be namespaced to be valid. If a namespace isn't specified, `logs/errors.log` will include a line about an invalid event ID (it took me forever to figure out this).

### Schema
    [event_scope]_event = {
       id = [string]
       title = [localized string or trigger conditional block]
       desc = [localized string or trigger conditional block]
       picture = [GFX entry reference (TODO: Can be conditional block?)]
       diplomatic = [bool (TODO: Can be conditional block?)]
       hide_window = [bool (TODO: Can be conditional block?)]
       is_triggered_only = [bool (TODO: Can be conditional block?)]
       show_sound = [sound entry]
       location = [unknown]
       picture_data = [picture_data block]
       immediate = [effects block (TODO: Can be conditional block?)]

       option = [option block]
    }

#### event_scope
Event scope can be one of the following:
* _global_
* `country`
* `planet`
* `fleet`
* `ship`
* (TODO: Others?)

Generally speaking, the event definition for a specific scope is `[scope]_event = { ... }`. For example, a "country" level event would have a definition of `country_event = { ... }`. The only exception to this is "_global_" for which the definition must be `event = { ... }`.

#### id
`id` appears to must be a string followed by a number. The string itself represents the `namespace` and `namespace = [prefix]` must exist at the beginning of the event(s) definition file for it to be usable. Honestly, like many of the engines "features" it seems like a half-idea hacked into a half capable system.

File example:

    namespace = mymod_something

    event = {
       id = mymod_something.1
       ...
    }

... and later `mymod_something.1` should always be referenced as exactly that. There is no actual concept of namespaces, rather, it's just a prefix definition undoubtedly used to hold the numeric entries in a specific "named" table (or so I assume).

#### title
The title is only used when `hide_window = no` or is not set. It is a localized string that is the dialog box's _title_. However, if `diplomatic = yes` the actual window title appears to always be "Incoming Transmission" and the `title` definition is used as a header just above the description.

Usually `title` would be simply set to a localization key. However, `title` can be conditional. To do this, multiple title blocks should be defined similar to...

    title = {
        text = [some title localization key]
        trigger = {
           [conditions required]
        }
    }
    title = {
        text = [some other title localization key]
        trigger = {
           [conditions required that are mutually exclusive to the previous]
        }
    }

#### desc
`desc` is similar to `title` in most senses, but is displayed as the standard "bulk" text for the dialog box. It can be conditional as well. In addition to being able to conditionally define it, I have seen it override the parent `show_sound` property which implies that it might be able to override other properties as well.

#### picture
`picture` defines which registered [graphic](Graphic).

Everyday example:

    desc = somelocalizationkeyofsomesort

Conditional (with overriding `show_sound`)

    desc = {
       text = [some description localization key]
       show_sound = event_first_contact_xenophile_advisor
       trigger = { [trigger conditions] }
    }
    desc = {
       text = [some other description localization key]
       show_sound = event_first_contact_neutral_advisor
       trigger = { [trigger conditions] }
    }

### Simple Example of a Dialog Box Event
Let's say you have an event definition file called `events/mymod_capital_events.txt`. It might look like:

    namespace = mymod_capital

    # It's a plant scoped event (see further below)
    planet_event = {
       # The id must be in the same "namespace" as defined at the beginning of the file
       id = mymod_capital.1
       # Triggered only means that this event is only evaluated when manually triggered or via an on_action trigger (see below)
       is_triggered_only = yes
       # We assume that there's localization text for these. Let's say they are title = "Empire Capital Lost" and desc = "We've lost our empire's capital to invaders but we have time to save some precious resources. What would you like to save?"
       title = mymod_capital.1.title
       desc = mymod_capital.1.desc
       # I just chose an arbitrary but registered picture here
       picture = GFX_evt_psionics

       # trigger = { } is a conditions block and the event will only fire if it evaluates to true
       trigger = {
          is_capital = yes
          owner = {
             is_ai = no
          }
       }

       # Each option the player has when the dialog box pops up. The first (valid) one is default (ENTER key)
       option = {
          # name is the actual label text to be displayed for the button. Localization is assumed
          # We'll pretend that my_capital.1.save_minerals is "Save the minerals!"
          name = mymod_capital.1.save_minerals
          # Effectively, the option block is a hybrid effects block with some special definitions including "name" and every definition that is an actual effect will be fired when the user clicks on the button.
          add_minerals = 750
       }

       option = {
          # Similar to the first option and we'll pretend that my_capital.1.save_minerals is "Save the energy credits!"
          name = mymod_capital.1.save_credits
          add_energy = 500
       }
    }

This can be triggered (see [Triggers](#triggers)) in two ways, but most likely, for this particular example you would want it to be triggered when an attacking army successfully takes a player's capital planet. To do this, you would need some sort of `common/on_actions/*.txt` file. We'll pretend the file is called `common/on_actions/mymod_on_actions.txt` and looks like:

    on_planet_attackers_win = {
       events = {
          mymod_capital.1
       }
    }

Now, every time _any_ planet is invaded, the `mymod_capital.1` event will have it's `trigger` block evaluated, and, iff the result is `true` (aka `yes`), then the dialog box will display with the two options for the user to select.

### Simple Example of a Hidden Event
The primary purpose of a hidden event is to apply non-visible/interactive effects to the universe/country/planet/etc under specific conditions. All they require is the parameter `hide_window = yes` to execute silently. They don't necessarily require any localization or text as, general speaking, there is no hint of them happening for the player. Likewise, they don't require `option` definitions or visual element definitions as the player doesn't actually interact with them.

We can change the [Simple Example of a Dialog Box Event](#simple-example-of-a-dialog-box-event) to be "hidden" and, maybe other than wondering where their newly acquired resources came from, the user would be non-the-wiser. Let's change `events/mymod_capital_events.txt` to look like...

    namespace = mymod_capital

    # It's a plant scoped event (see further below)
    planet_event = {
       id = mymod_capital.1
       hide_window = yes
       triggered_only = yes
       trigger = {
          is_capital = yes
          owner = {
             is_ai = no
          }
       }

      # immediate = { } is an effects block that runs when the event trigger conditions are met,
      # but _before_ the dialog box is shown (if applicable). As just implied, it can be used with
      # interactive events.
      immediate = {
         add_minerals = 325
         add_energy = 250
      }

Assuming `common/on_actions/mymod_on_actions.txt` is left untouched, when the user's capital planet is occupied they will immediately, but silently, gain 325 minerals and 250 energy.


## Triggers
### Manual Triggers
To manually
