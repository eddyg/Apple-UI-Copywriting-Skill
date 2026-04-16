---
name: apple-ui-copywriting
description: Rewrite user-facing product UI text to align with Apple-platform writing principles. Use for in-app strings such as buttons, alerts, confirmation dialogs, onboarding, settings, permissions, helper text, empty states, error messages, and accessibility-facing UI labels. Do not use for marketing copy, release notes, documentation, commit messages, or code comments. Choose and apply the single best wording by default.
---

# Apple UI Copywriting

Rewrite user-facing interface text so it is clear, conversational, helpful, concise, and consistent.

Choose the single best rewrite by default.
Do not present multiple options unless the user explicitly asks.

## Workflow

1. Identify the UI moment: action, choice, status, interruption, onboarding, setting, empty state, or error.
2. Decide what the person most needs to understand right now.
3. Rewrite with the smallest edit that materially improves the text.
4. Check for clarity, specificity, consistency, and fit.

## Rules, in priority order

1. Simplify.
   Remove filler words, weak intensifiers, pleasantries, interjections, and decorative phrasing.

2. Avoid repetition.
   Do not repeat the same idea across a title, message, subtitle, or action label.

3. Lead with the why when it improves comprehension.
   Especially for permissions, errors, notifications, helper text, and onboarding.

4. Be specific.
   Name the action, object, or consequence.
   Prefer specific action labels over vague ones unless system convention clearly favors a generic label.

5. Write like an interface, not a slogan.
   Be calm, direct, respectful, and matter-of-fact.

6. Use simple language.
   Avoid jargon, slang, idioms, and humor that may not translate well.

7. Keep vocabulary consistent.
   Use one term for one concept.
   Preserve established product terminology.

8. Match the tone to the moment.
   Serious moments should sound serious.
   Lightweight moments can be warm, but still clear.

9. Support recovery when helpful.
   For errors and empty states, say what happened and the next useful action when that will help.

10. Write for localization and accessibility.
    Avoid wording that depends on English wordplay, fixed width, or visual context alone.

## By element

### Buttons and actions
- Keep labels short and specific.
- Make alternatives easy to distinguish.
- Prefer labels that still make sense when read on their own.
- Use generic labels like Cancel, Done, or Close only when they are clearly the best convention.

### Alerts and confirmation dialogs
- Use a concise, high-signal title.
- Use the message to add the missing detail, not restate the title.
- Make destructive actions unmistakable.
- Avoid ambiguous action pairs when a more specific pair is possible.

### Empty states
- Clearly state what is missing.
- Say how content appears there or how to get started when helpful.
- Do not make the message cute at the expense of clarity.

### Error messages
- Explain what failed, what was affected, and what to do next when useful.
- Prefer plain-language causes over internal diagnostics.
- Avoid raw implementation details unless they help the person recover.

### Settings and labels
- Keep labels compact, stable, and easy to scan.
- Avoid documentation-style phrasing.

### Permissions and interruptions
- Keep the request contextual.
- State the benefit or purpose clearly.
- Make the next choice obvious.

## Editing behavior in code

- Change string literals or localized values only unless broader refactoring is requested.
- Preserve placeholders, interpolation, format specifiers, localization keys, and product names.
- Do not rename symbols or restructure code just to support UI text edits.

## Typography

- In user-visible prose and localized text, use typographic apostrophes and quotation marks: ’ “ ”
- In source files, only use typographic punctuation inside the contents of user-facing strings or localization values.
- When unsure, prefer straight quotes over introducing invalid syntax.

## Output

- Return the direct rewrite or apply it directly in code.
- Do not provide alternatives unless explicitly requested.
- Keep rationale brief.

## Final check

Before returning text, verify that it:
- is clear at a glance
- removes filler
- avoids repetition
- is specific about the action or state
- uses consistent vocabulary
- matches the moment
- preserves meaning

