## Types
Each event consist of 4 object types:
- `Domain` - represents a type of events: Shop, Combat, Free Reward, Run killer, you name it
- `Scenario` - represents encounter itself, like specific Shop or specific Reward; always corresponds to `Domain`
- `Step` - represents a event "state", such a dialog step or cutscene; `Scenario` moves between them
- `Choice` - represents available option (button) for player to select which moves him between `Steps` and/or cause effects

Relation between them:
- `Domain` can contain multiple `Scenarios`
- `Scenario` can be assigned to multiple `Domains`
- `Scenario` contains at least one `Step` (specifically starting one)
- `Step` is independent, so can be reused in different `Scenarios`
- `Step` can contain multiple `Choices`
- `Choice` are independent, so can be reused in different `Steps`

## Hierarchy
Main rule: global types has less priority than more specific ones, and acts as fallbacks for each other:
`Choice` > `Step` > `Scenario` > `Domain`

For example, when `colour` value for button is selected, it checks is colour specified in `Choice` and use it. If not, checks `Step`, and then same for `Scenario` and `Domain`.

<table>
    <thead>
        <tr>
            <th>Property</th>
            <th>Choice</th>
            <th>Step</th>
            <th>Scenario</th>
            <th>Domain</th>
            <th>Note</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>Config/Ability</th>
            <td>✅</td>
            <td>➡️</td>
            <td>➡️</td>
            <td>✅</td>
            <td><code>Choice</code> has separate ability object</td>
        </tr>
        <tr>
            <th>Pool options</th>
            <td>❌</td>
            <td>❌</td>
            <td>✅</td>
            <td>✅</td>
            <td>Weight, repeating, once per run, soul rate, etc. is separate</td>
        </tr>
        <tr>
            <th>Colors</th>
            <td>➡️</td>
            <td>➡️</td>
            <td>➡️</td>
            <td>✅</td>
            <td>Colors for UI, text and background</td>
        </tr>
        <tr>
            <th>Atlas/Rarity/Reward</th>
            <td>❌</td>
            <td>❌</td>
            <td>➡️</td>
            <td>✅</td>
            <td><code>Scenario</code> will use values of <code>Domain</code> it used under</td>
        </tr>
    </tbody>
</table>
