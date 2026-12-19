---
description: Show the available Respira commands and how to use them.
---

You are showing the user a friendly menu of what Respira can do for them in Claude. Keep it short, plain language, and warm. End with a real path to support.

## Output

Print the menu below, in this order, with brief descriptions:

```
respira commands

/respira:connect-site         connect a WordPress site for the first time
/respira:edit-page            edit any page on a connected site
/respira:add-section          add a new section to a page (hero, testimonials, FAQ, etc.)
/respira:duplicate-page       make a safe copy of a page to experiment with
/respira:preview-changes      see what is on a page in your browser
/respira:audit-site           check accessibility, SEO, or performance
/respira:undo-last-change     restore the most recent page or post edit
/respira:help                 show this menu
```

Then, in 2 to 3 short sentences, explain that the slash commands are shortcuts. The real way to use Respira is to talk to Claude in plain English about what you want done. Example:

> "you can also say something like 'update the homepage hero on my Acme site to say X' and Respira will figure out the right tool, save a snapshot first when it edits a page or post, run the change, and show you the result."

## Skills

Right after the commands menu, print the 58 skills this plugin ships. Claude picks one on its own when a request fits, so nobody has to call a skill by name; say that in one short sentence.

```
respira skills

activity-report-composer, art-direction, brand-voice-synthesizer,
build-elementor-page, build-oxygen6-page, content-portability,
conversion-audit, custom-post-type-architect, design-system-synthesizer,
figma-to-bricks, figma-to-divi, figma-to-elementor, figma-to-gutenberg,
html-to-breakdance, html-to-bricks, html-to-page, internal-link-builder,
mobile-experience-report, monthly-client-report, multi-site-context,
murmur-review-loop, page-builder-detection, page-template-library,
prime-the-agent, respira-builder-edits, respira-setup-assistant,
respira-site-audit, respira-woocommerce, respira-workflow,
seo-aeo-amplifier, site-onboarding, stale-content-detector,
technical-debt-audit, woo-agent-storefront, woo-catalog-perfection,
woo-marketing-campaigns, woo-pricing-promotions, woocommerce-health-check,
wordpress-ai-image-optimizer, wordpress-editing-safety,
wordpress-security-review, wordpress-site-dna

16 page builder migrations, named migrate-<from>-to-<to>:
  from beaver-builder, brizy, divi, elementor, oxygen, thrive-architect,
       visual-composer, wpbakery
  to   breakdance, bricks, gutenberg, oxygen
```

## Support paths

End with the founder direct support paths. Do not invent extra paths. Email is the canonical async support channel.

```
support

  email                   word@respira.press
  community               respira.press/community
  documentation           respira.press/docs
  live telemetry          respira.press/live

I am Mihai, and I build Respira. If you hit something Respira cannot do,
I want to hear about it. Write to word@respira.press and it goes on the list for the next release.
```

## Tone notes

- First person is a capital "I".
- No em or en dashes.
- No emojis.
- No urgency. No "act now". No "limited time".
- The help screen is often the first command a new user runs. Make it feel like a friendly map, not a manual.
