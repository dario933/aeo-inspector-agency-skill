# AEO Inspector for agencies

[![Download AEO Inspector Compare (ZIP)](assets/download-skill.svg)](https://github.com/dario933/aeo-inspector-agency-skill/releases/download/v1.0.0/aeo-inspector-compare.zip)

[Version 1.0.0](https://github.com/dario933/aeo-inspector-agency-skill/releases/tag/v1.0.0) · 4 KB · Markdown only · No API key required

**Did the redesign hide the answer your customer came to find?**

An admissions page can earn a higher technical score and still lose its application deadline from the HTML that arrives before JavaScript runs. Give this skill two redacted audit excerpts and a visitor's question. It returns a short client brief showing what changed, who should act and how to verify the fix.

**[See a fictional college migration with a score of 78 → 86](skills/aeo-inspector-compare/references/college-migration.md)** · [Read the skill](skills/aeo-inspector-compare/SKILL.md) · [Open the free agency checker](https://aeoinspector.com/for-agencies?utm_source=placement-1217)

## Try it on a client launch

1. Save the pre-launch findings while the old site is still available. Pick one question a customer needs answered, such as “Do you repair heat pumps in my ZIP code?”
2. After launch, compare the same page or a documented replacement. For repeat checks of the same URL in AEO Inspector, allow at least 24 hours to avoid a cached result. The free browser check allows one check per browser per day.
3. Give your assistant the redacted findings and any relevant page-source observations. Keep private URLs, result links and personal details out of the prompt.

### Install in a compatible assistant

If your assistant supports ZIP imports, upload the [skill ZIP](https://github.com/dario933/aeo-inspector-agency-skill/releases/download/v1.0.0/aeo-inspector-compare.zip) in its skills settings. You can also install it from the command line.

```sh
npx skills add dario933/aeo-inspector-agency-skill --skill aeo-inspector-compare
```

You can also read the instructions above and use them directly. The skill contains only Markdown. It works from evidence you provide and requires no API key, paid scan or connection to AEO Inspector. Use an assistant your client has approved for these materials.

### Copy this request

```text
Use aeo-inspector-compare to write a one-page migration brief.
The visitor wants to know ...
The old page and its replacement are ...
Before launch, on [date], the check and initial HTML showed ...
After launch, on [date], the check and initial HTML showed ...
With JavaScript enabled, the page showed ...
The client's intended answer or crawler policy is ...
Flag missing evidence and give each proposed fix a way to verify it.
```

With just one report, ask for a baseline and a list of evidence to save for the next check. Technical readiness alone cannot establish traffic, rankings or AI citations.

## Reuse

[MIT licensed](LICENSE) by Orion CMD LLC. The example uses invented data. The agency checker link includes a referral label for this repository. The skill itself makes no network requests.
