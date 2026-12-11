# System Prompt Formatting

This page documents the system prompt formatting observed in use by janitorai when using a proxy as of December 2026. It's possible that this will change without notice or warning, as this is generally considered an internal implementation detail.

# The system prompt

The system prompt, on janitorai (and most other similar roleplaying platforms) will contain a number of things:

- The custom user prompt
- The character definition (and associated lorebook entries)
- The character scenario (and associated lorebook entries)
- The character example dialogues (and associated lorebook entries)
- The user's persona

The order of things is relevant because of something that I call the "lost middle" effect. Essentially, when presented with many instructions, especially instructions that conflict, LLMs try to prioritize the ones given first (because the model's training data contains many examples of texts where important things are said first) and the ones given last (because they are the most "recent" things fed into the model).

## The system prompt format

The format, derived from inspecting requests made by janitorai, is as follows:

```
%%GLOBALPROMPT%%

%%CUSTOMPROMPT%%
<%%CHARNAME%%'s Persona>%%CHARACTERPERSONA%%</%%CHARNAME%%'s Persona>
<Scenario>%%SCENARIO%%</Scenario>
<UserPersona>%%USERPERSONA%%</UserPersona>
<example_dialogs>%%DIALOGUES%%</example_dialogs>
```

Anything between double-percent signs (`%%`) is replaced by the actual provided text, but note that the html-like tags are literal (e.g. the prompt will actually contain `<summary>` at that point). (Yes the inconsistency in casing and format for the faux-html tags is that way in the site, I don't know why some things are CamelCase, others are snake_case, and still others use Title Case with spaces, nor why Scenario is capitalized but summary is not.)

Sections that are left blank are omitted entirely, so if you don't put anything in the `scenario` in your character definition (for example), that section will be omitted.

Lorebook entries can be placed in the "default" location (the context section, see below) or attached to the character persona, scenario, or example dialogues.

Since the default location has been moved to the context section, if you want lorebook entries in the system prompt, consider switching their location to the scenario instead of the default location.

Of these sections, these are controlled by the user:
- The custom prompt (which is first, and therefore has the most primacy)
- The user persona

The other sections are controlled by the bot creator:
- The scenario
- The character persona
- The example dialogues
- The currently active lorebook entries

In other words, this means that the user has control of the "first-instruction" prioritized instructions, but the bot creator has control of the "recent-instruction" prioritized instructions (via lorebooks). I speculate that this is why some creators have had greater success including parts of the character definition in lorebooks, rather than in the normal definition.

### A note on tags

The faux-HTML tags are a technique recommended by LLM developers to organize information and encapsulate it for the LLM. Janitorai puts tags around the character definition, scenario, example dialogues, user persona, and chat summary, but it notably does *not* put any tags around the lorebook entries or the user's custom prompt. You can add tags to your lorebook entries if you would like, it might help to keep the LLM on-task, but I haven't experimented with that much. I personally tend to just write lorebook entries in `Label: Description goes here` format, so that they are fairly self-contained without needing the extra tokens brought in by HTML-like tags.

# Context

Formerly placed in the system prompt, as of 2026-12-05, the chat memory has been moved. It is now placed at the *beginning* of the latest user-mode message, in a new `<context>` section, like so:

```
<context>
<summary>%%SUMMARY%%</summary>
%%LOREBOOKENTRIES%%
</context>

%%USER MESSAGE%%
```

The context section also includes the *default* lorebook entry location. Formerly, these entries were placed at the end of the system prompt. It is important to note that this means that the LLM will interpret lorebook entries as *things the USER has told it*, since the context section is placed in the user-role message (rather than a system-role message). This means that it may be more difficult to countermand or overwrite lorebook entries, since they will show up in your user-mode message.
