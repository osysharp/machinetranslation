# Osysharp.MachineTranslation — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `DefaultProfiles()` → `LanguageProfile.Defaults()`
  - `IsLanguageTag(…)` → `ModelTranslator.IsLanguageTag(…)`
  - `ModelKeyIsSet(…)` → `TranslatorKey.IsSet(…)`
  - `SameLanguage(…)` → `ModelTranslator.SameLanguage(…)`
- No longer public: `ModelTranslator.TranslatePrompt(…)` and `ModelTranslator.DetectPrompt(…)`, the prompts the translator writes for its own model calls. They are private to `ModelTranslator`; the missing-key sentence (`TranslatorKey.Missing`) is the package's own.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.MachineTranslation@1;`, then the calls above.
