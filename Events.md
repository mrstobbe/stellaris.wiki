# Events
Events run arbitrary effects and/or display an interactable dialog at predetermined times. They may be triggered by "global events", or triggered manually.

## Contents
* [Overview](#overview)
* [Definition Syntax](#syntax)
  * [Simple Syntax Example](#simple-syntax-example)
* [Triggers](#triggers)

## Overview
Events are stored in `/events/*.txt` and can have one of several different scopes: `global`, `country`, `planet`, `fleet`, or `ship` (TODO: Others?).

## Definition Syntax
New events must be namespaced to be valid. If a namespace isn't specified, `logs/errors.log` will include a line about an invalid event ID (it took me forever to figure out this).

### Simple Syntax Example
Let's say you have an event definition file called `events/mymod_capital_events.txt`. It might look like:

    namespace = mymod_capital

    planet_event = {
       id = mymod_capital.1
       is_triggered_only = yes
       title = {

       }
    }

## Triggers
### Manual Triggers
To manually
