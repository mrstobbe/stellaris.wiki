# Events
Events run arbitrary effects and/or display an interactable dialog at predetermined times. They may be triggered by "global events", or triggered manually.

## Contents
* [Overview](#overview)
* [Definition Syntax](#syntax)
  * [Simple Example of a Dialog Box Event](#simple-example-of-a-dialog-box-event)
* [Triggers](#triggers)

## Overview
Events are stored in `/events/*.txt` and can have one of several different scopes: `global`, `country`, `planet`, `fleet`, or `ship` (TODO: Others?).

## Definition Syntax
New events must be namespaced to be valid. If a namespace isn't specified, `logs/errors.log` will include a line about an invalid event ID (it took me forever to figure out this).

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

Now, every time **any** planet is invaded, the mymod_capital.1 event will have it's `trigger` block evaluated, and, if the result is `true` (aka `yes`), then the dialog box will display with the two options for the user to select.


## Triggers
### Manual Triggers
To manually
