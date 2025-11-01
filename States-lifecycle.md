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
Check current choices. If not present, generating new ones by using specified amount and arguments.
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
Set selected choice and hide choices UI and prompt box:
```lua
G.GAME.TheEncounter_choice = TheEncounter.select_choice(scenario or nil, domain)
TheEncounter.UI.remove_event_choices()
TheEncounter.UI.remove_prompt_box()
```
↓<br/>
Start event:
```lua
G.STATE = G.STATES.ENC_EVENT
```