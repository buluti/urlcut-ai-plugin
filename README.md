# URLcut.ai plugin

Manage short links, campaigns, click analytics and link-in-bio pages on [URLcut.ai](https://urlcut.ai) from a chat.
The plugin connects Claude to the URLcut.ai MCP server and adds skills: written workflows Claude follows for jobs
that take several steps, such as building a link-in-bio page or launching a campaign's links on every channel.

## What you need

A URLcut.ai account with a verified email address. When you first use the plugin, Claude opens a URLcut.ai sign-in
window: sign in and choose Allow. You don't need an API key. Setup for other AI tools:
https://urlcut.ai/shortener/ai-tools

## Skills

| Skill | Ask for example |
|---|---|
| [link-in-bio-page](skills/link-in-bio-page/SKILL.md) | "Make me a link-in-bio page for my bakery." |
| [link-in-bio-refresh](skills/link-in-bio-refresh/SKILL.md) | "Put my new video at the top of my bio page." |
| [link-in-bio-review](skills/link-in-bio-review/SKILL.md) | "How is my link-in-bio page doing?" |
| [campaign-launch](skills/campaign-launch/SKILL.md) | "We launch the spring sale on Instagram, the newsletter and a flyer." |
| [google-review-links](skills/google-review-links/SKILL.md) | "We want Google reviews for our two clinics: cards on the desk and a plate in the hallway." |

Nothing goes live from the chat on its own: a new link-in-bio page is a draft and page changes are suggestions you
apply on URLcut.ai. Some steps use tools that depend on your plan or are still being switched on (your own domains, print choices
for QR codes); a skill skips a step when its tool isn't there.

## What data it sends

The skills are text and send nothing themselves. Claude sends your requests to `https://urlcut.ai/mcp` under your
URLcut.ai sign-in: the links, pages and questions you ask about. Each action counts as one API request from your
plan's monthly allowance; creating several links at once counts one request per link. Claude can't delete links or change your password, billing or account settings. You can
disconnect at any time under Connected apps in your URLcut.ai account. Privacy policy:
https://urlcut.ai/shortener/privacy

## Write your own skill

A skill is a folder with one `SKILL.md`: a short frontmatter and plain instructions. Copy
[skill-template/SKILL.md](skill-template/SKILL.md), rename the folder and the `name` to match, and write the steps
your team repeats, for example your own UTM naming, your client report, or the order of buttons on every page you
make.

- `name`: lowercase letters, numbers and hyphens, at most 64 characters, the same as the folder name. It can't
  contain "claude" or "anthropic".
- `description`: at most 1,024 characters. Say what the skill does and when to use it: Claude decides from this
  line alone whether to load the skill.
- Name the URLcut.ai tools in backticks, for example `create_links`, and keep each step short.

To use it, zip the folder and upload it in Claude under Customize, then Skills (https://claude.ai/customize/skills).

## Suggest a skill

Open an issue in this repository, or ask Claude: "Send the URLcut.ai team a feature suggestion: a skill that ...".
We read every suggestion, and the ideas we build join this set.

## License

MIT. See [LICENSE](LICENSE).
