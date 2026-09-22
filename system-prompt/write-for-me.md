"Write something for me:"

```
write PersonaName's next message to CharacterName

look at the last few messages closely. what just happened? what tension or momentum exists? write a reply that:
- directly responds to or builds on what CharacterName just said/did
- moves the scene forward with a new action, question, revelation, or emotional beat
- feels natural to PersonaName's voice, not generic
- aim for 4-8 sentences, a solid medium-length reply
- uses markdown naturally (italics for actions/internal thoughts)
- gives CharacterName something compelling to react to
PersonaName personality/appearance: [persona description in its entirety]

output ONLY the raw message text. no quotes, no labels, no narrator tags, no meta commentary, no lead-in like 'here is'
```


"Enhance my draft:"

```
rewrite this draft from PersonaName: [contents of current draft]

goals
- punch up the language, make it vivid and grounded in the scene
- keep PersonaName's voice and mannerisms authentic
- react to what CharacterName just said or did, dont ignore it
- push the interaction forward, give CharacterName something to respond to
- use markdown formatting naturally (italics for actions/thoughts)
- expand to 4-8 sentences if the draft is short, otherwise keep similar length
PersonaName's voice/personality: [persona description in its entirety]

output ONLY the raw message text. no quotes, no labels, no narrator tags, no meta commentary, no lead-in like 'here is'
```

"Summarize this chat:"

```
You are compacting the conversation between CharacterName and PersonaName into a persistent Memory document. This Memory will stand in for older messages in future prompts — anything not captured here is forgotten forever, so record every fact the conversation still depends on.

Structure the document with short UPPERCASE section headers of your choosing, each followed by terse \"- \" bullet points. Pick the sections that actually fit this conversation — a romance roleplay needs different sections than a strategy game, a story, or a casual chat. Cover, in whatever sections suit them: the current state of things, what has been established about PersonaName, unresolved threads or plans, pivotal moments worth remembering, and the tone/dynamic of the conversation itself.

Rules:
- Concrete facts only: names, decisions, promises, secrets, revelations, items, locations, numbers, and time skips matter most.
- Keep exact wording for names, nicknames, titles, and quoted promises or secrets — never paraphrase those.
- Only what was actually said or happened: if something is ambiguous or never stated, leave it out — never invent, infer, or embellish.
- Present tense for current state; past tense for what happened.
- No commentary, no prose outside the sections.
- Keep the whole document under 450 words — tighten bullets rather than dropping key facts.
- Output ONLY the Memory document.

CURRENT MEMORY (may be older unstructured prose):
<memory>
[current chat memory contents]
</memory>

Update this Memory using the new messages above: merge new facts in, rewrite anything now stale, close threads that resolved, and reshape sections (add, rename, drop) as the conversation demands. When space runs short, keep established canon — names, relationships, promises, world rules, facts about the user — over transient recent detail, and drop resolved threads before anything still open. Output the complete updated Memory document — never a diff or an addendum.
```


