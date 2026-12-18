# Other Hub Settings

These top-level options are located in the **Hub** tab alongside [Timings](https://github.com/RandomGuy155/DynamaxBot.Net/wiki/Timings), [Dynamax Adventure](https://github.com/RandomGuy155/DynamaxBot.Net/wiki/Dynamax-Adventure), and [Discord Integration](https://github.com/RandomGuy155/DynamaxBot.Net/wiki/Discord-Integration).

## Screen Detection & Language (`FeatureToggle`)
| Setting | Default | Description |
| :--- | :--- | :--- |
| `ScreenDetection` | `ConsoleLanguageSpecific` | Method used to detect the overworld and game screens. `ConsoleLanguageSpecific` uses language-specific offsets and is recommended; `Original` uses the legacy fallback check. |
| `ConsoleLanguage` | `English` | Must match your Switch's system language when `ScreenDetection` is `ConsoleLanguageSpecific`. Supported values: `English`, `French`, `German`, `Spanish`, `Italian`, `Dutch`, `Portuguese`, `Russian`, `Japanese`, `ChineseTraditional`, `ChineseSimplified`, `Korean`. All connected consoles must use the same language. |

## Debug (`Debug`)
| Setting | Default | Description |
| :--- | :--- | :--- |
| `SkipConsoleBotCreation` | `false` | Skips initializing Switch bot connections on startup. Useful for testing Discord integration or configuration changes without a Switch connected. |