Here's described order in which various mod and object functions is called so you can find which one you need to hook to apply custom functionality properly.<br/>
Note that this list meant only to represent functions order, not exact arguments or conditions. Not all functions listed here too. For that, rely on mod source code.


## Event selection
Before entering `G.STATES.SHOP` (after Cash Out) or `G.STATES.BLIND_SELECT` (after leaving shop)<br/>
↓<br/>
Check should start Event selection phase instead. If so, store replaces state:
```lua
if TheEncounter.should_encounter() then
    G.GAME.TheEncounter_replaced_state = G.STATE
    G.STATE = G.STATES.ENC_EVENT_SELECT
end
```
↓<br/>
Check current choices. If not present, polling new ones by using specified amount and arguments.
```lua
--- @type number
G.GAME.TheEncounter_choices_amount: number = G.GAME.TheEncounter_choices_amount or 2
--- @type table
G.GAME.TheEncounter_choices_args: table = G.GAME.TheEncounter_choices_args or {
    increment_usage = true,
}
--- @type { domain_key: string, scenario_key?: string }[]
G.GAME.TheEncounter_choices = G.GAME.TheEncounter_choices or TheEncounter.poll_choices()
```
↓<br/>
Creating and displaying choices UI and prompt box ("Select your next blind" text in vanilla):
```lua
G.TheEncounter_blind_choices = UIBox(TheEncounter.UI.event_choices_render(G.GAME.TheEncounter_choices))
G.TheEncounter_prompt_box = UIBox(TheEncounter.UI.prompt_box_render())
TheEncounter.UI.set_event_choices()
TheEncounter.UI.set_prompt_box()
```
↓<br/>
State is done, waiting for player to select choice.<br/>
↓<br/>
Set selected choice, poll Scenario if needed, and hide choices UI and prompt box:
```lua
--- @type { domain_key: string, scenario_key: string }
G.GAME.TheEncounter_choice = TheEncounter.select_choice(scenario or nil, domain)
TheEncounter.UI.remove_event_choices()
TheEncounter.UI.remove_prompt_box()
```
↓<br/>
Start event:
```lua
G.STATE = G.STATES.ENC_EVENT
```

## Event
```lua
G.STATE = G.STATES.ENC_EVENT
```
↓<br/>
Creating and initializing Event object, colours and UI:
```lua
--- @type TheEncounter.Event
G.TheEncounter_event = TheEncounter.before_event_start()

local event = G.TheEncounter_event 
--- Starting state
event.STATE = event.STATES.PREPARE
--- Set colours (from lowest to highest): Domain -> Scenario -> Step
event:set_colours(true)
--- Rendering main event UI
TheEncounter.UI.event_panel(event)
```
↓<br/>
Starting event:
```lua
event:start()

--- New state
event.STATE = event.STATES.SCENARIO_START
--- Set ability as result of merging domain and scenario configs
event:set_ability()
--- Calculate context for triggering effects
SMODS.calculate_context({ enc_scenario_start = true, event = event })

if save_table then
    --- If event was saved, call load callbacks on objects
    event.scenario:load()
    event.current_step:load()
else
    --- Continue as normal
    event:move_forward()
end
```
↓<br/>
Enter step:
```lua
event:enter_step()

--- New state
event.STATE = event.STATES.STEP_START
--- Set ability as merging current event ability and current step config
event:set_ability()
--- Calculate context for triggering effects
SMODS.calculate_context({ enc_step_start = true, event = event})

--- Updating colours: applying current step colours
event:set_colours()
--- Prepare text lines to display
TheEncounter.UI.event_text_lines(event)
--- Call start callback on Step
event.current_step:start()

if can_save then
    --- Save event data in save_table and save_run
    G.GAME.TheEncounter_save_table = event:save()
    save_run()
end

--- Display all remaining text lines
TheEncounter.UI.event_show_all_text_lines(event)
--- Display all buttons
TheEncounter.UI.event_choices(event)

--- State is done, waiting for player input
event.STATE = event.STATES.STEP_IDLE
```
↓<br/>
Leaving step after player choice:
```lua
event:leave_step()

--- New state
event.STATE = event.STATES.STEP_FINISH
--- Calculate context for triggering effects
SMODS.calculate_context({ enc_step_finish = true, event = event })

--- Finish callback for current step
event.current_step:finish()
--- Cleanup text and choices UI from previous step
TheEncounter.UI.event_cleanup(event)

if finish then
    --- Finishing scenario, see "Event finish" state
    event:finish()
else
    --- Starting next step, back to "Enter step" state
    event:move_forward()
    event:enter_step()
end
```
↓<br/>
Event finish
```lua
event:finish()

--- New state
event.STATE = event.STATES.SCENARIO_FINISH
--- If some cards are in hand, draw then back to hand
G.FUNCS.draw_from_hand_to_deck()
self:move_forward()
--- Calculate context for triggering effects
SMODS.calculate_context({ enc_step_finish = true, event = event })

--- Remove event UI
TheEncounter.UI.event_finish(event)
--- Remove colours
self:clear_colours()

--- Cleanup
TheEncounter.after_event_finish(event)
event:remove()
```
↓<br/>
Transition to previously replaced state:
```lua
G.STATE = event.replaced_state or G.STATES.BLIND_SELECT
```