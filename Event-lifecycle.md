# Mod states lifecycle
Here described order of functions called during all states.

## Event selection start
Before entering `G.STATES.SHOP` (after Cash Out) or `G.STATES.BLIND_SELECT` (after leaving shop)<br/>
↓<br/>
`TheEncounter.should_encounter(): boolean` - check should start Event selection phase instead<br/>
↓<br/>
`G.STATE = G.STATES.ENC_EVENT_SELECT`<br/>
↓<br/>
Check `G.GAME.TheEncounter_choices: { domain_key: string, scenario_key?: string }[]`<br/>If not present, generating new ones: `G.GAME.TheEncounter_choices = TheEncounter.poll_choices()`<br/>
↓<br/>
Creating and displaying choices: `G.TheEncounter_blind_choices = UIBox(TheEncounter.UI.event_choices_render(G.GAME.TheEncounter_choices))`<br/>
Setting up prompt box ("Select your next blind" text in vanilla): `G.TheEncounter_prompt_box = UIBox(TheEncounter.UI.prompt_box_render())`<br/>
↓<br/>
Displaying them: `TheEncounter.UI.set_event_choices()` and `TheEncounter.UI.set_prompt_box()`<br/>
↓<br/>
State is done, waiting for player to select choice.<br/>
↓<br/>
Set selected choice: `G.GAME.TheEncounter_choice: { domain_key: string, scenario_key: string } = TheEncounter.select_choice(scenario, domain)`<br/>
↓<br/>
Hiding event select UI and prompt box: `TheEncounter.UI.remove_event_choices()` and `TheEncounter.UI.remove_prompt_box()`<br/>
↓<br/>
`G.STATE = G.STATES.ENC_EVENT`