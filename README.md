# matematic-reviewer

A grumpy senior editor for your copy. It reads what you just wrote, gives a verdict and lists
what is wrong, each charge anchored to `file:line`. It never rewrites and never praises:
"ok" is the rarest verdict, so when it comes, it means something.

| Skill | Language | Language-specific layer |
|---|---|---|
| `reviewer-en` | English | English waffle, hype words and AI tropes |
| `marko-pl-content` | Polish | Polish marketing waffle and AI tropes, spelling outdated by the 2026 reform |
| `reviewer-pt` | Portuguese (pt-BR default, pt-PT on request) | gerundism, pronominal "mesmo", variant mixing, legal terms translated word for word |

All three share one format:

```
**Verdict:** {disaster | weak | mediocre | ok}

{One sentence: what dominates.}

1. `file:line` - {one concrete charge}.
2. `file:line` - {one concrete charge}.
```

At most eight charges. The charges name the problem, not the fix: pair the reviewer with a
writer or with the matematic-humanizer plugin
when you want the text changed.

## What it reviews

Paste the text, or name a file. With neither, inside a git repository it reviews the uncommitted
changes in `.md`, `.html` and `.txt` files, then the content files edited in the session.
Say "reviewer, look at this", "marko?" or "revisa isso".

## House style is a default

Each edition ships one opinionated default: hyphens only, no em dash. If you give Claude your
own style guide, yours wins. The other charges apply either way.

## Where to get it

Find Matematic Reviewer in the Claude plugin directory. In Claude Code you can also add this
repository, matematicsolutions/matematic-reviewer, as a plugin marketplace.

Single-skill zips, no plugin needed, are on the MateMatic Boutique in English, Polish and
Portuguese.

## Data

The skills have no connectors and make no network calls of their own. They read files in
your project and the text in your conversation, which Claude processes the same way as any
other message you send it. This edition ships text files only: no scripts and no programs.

## Licence

MIT. Adapted from Marko by julianmemberstack (GitHub: julianmemberstack/marko, MIT);
see `NOTICE.txt` for full attribution.
