Here's described order in which various mod and object functions is called so you can find which one you need to hook to apply custom functionality properly.<br/>
Note that this list meant only to represent functions order, not exact arguments or conditions. Not all functions listed here too. For that, rely on mod source code.


## Event selection
- `TheEncounter.should_encounter()` checks should event selection starts
- `G.STATE = G.STATES.ENC_EVENT_SELECT`
- New choices polled by `TheEncounter.poll_choices()`
- *waiting for user choice*
- Selecting chosen domain or scenario `TheEncounter.select_choice(scenario or nil, domain)`
- `G.STATE = G.STATES.ENC_EVENT`

## Event
- Creating event object: `G.TheEncounter_event = TheEncounter.before_event_start()`
  - `event.STATE = event.STATES.PREPARE`
- Starting event sequence: `event:start()`
  - `event.STATE = event.STATES.SCENARIO_START`
  - `SMODS.calculate_context({ enc_scenario_start = true, event = event })`
  - If save table present: `event:load()`
    - `event.scenario:load()` `event.current_step:load()`
- Starting step: `event:enter_step()`
  - `event.STATE = event.STATES.STEP_START`
  - `SMODS.calculate_context({ enc_step_start = true, event = event })`
  - `event.scenario:start()` `event.current_step:start()`
  - If can save on current step: `event:save()`
    - `event.current_step:save()`, `event.scenario:save()`
- Waiting for user input
  - `event.STATE = event.STATES.STEP_IDLE`
- After user input, leaving step: `event:leave_step()`
  - `event.STATE = event.STATES.STEP_FINISH`
  - `SMODS.calculate_context({ enc_step_finish = true, event = event })`
  - `event.current_step:finish()`
- If `event:start_step()` was called -> Back to *Starting step*
- If `event:finish_scenario()` was called, finish scenario: `event:finish()`
  - `event.STATE = event.STATES.SCENARIO_FINISH`
  - `SMODS.calculate_context({ enc_scenario_finish = true, event = event })`
  - `event.scenario:finish()`
  - `G.FUNCS.draw_from_hand_to_deck()`
  - Calling all cleanup callbacks added by `event:before_remove_callback(callback)`
  - `TheEncounter.after_event_finish()`
    - Discovering encountered scenario
    - Removing event object from globals
    - Cleanup choices
  - `event.STATE = event.STATES.END`
- If callback was passed to `event:finish_scenario(callback)`, call it.
- If not, transition to next vanilla state. `G.STATES.SHOP` or `G.STATES.BLIND_SELECT`, depends on when event was started.