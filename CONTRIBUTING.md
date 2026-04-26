# Contributing to Awesome Padel

Thank you for helping make this the best open padel data resource in the world. 🎾

---

## What We're Looking For

We welcome contributions in two categories:

**1. README entries** — new links to add to the curated list
**2. Dataset contributions** — new data, fixes, or extensions to the CSV datasets

---

## Adding a README Entry

Before submitting, check that your entry:

- [ ] Is publicly accessible (no paywalls or login walls)
- [ ] Is genuinely useful to padel data scientists, analysts, or developers
- [ ] Is not already listed
- [ ] Has a clear, accurate one-to-two sentence description
- [ ] Is placed in the most relevant section
- [ ] Follows the format: `**[Name](url)** — Description.`

**To add an entry:**
1. Fork this repository
2. Edit `README.md`
3. Add your entry in the correct section, keeping entries roughly alphabetical
4. Open a pull request with the title: `Add: [Name of resource]`

---

## Contributing to the Dataset

The dataset lives in `/data/processed/`. If you want to add data or fix errors:

1. Fork the repository
2. Make changes to the relevant CSV in `/data/raw/` or `/data/processed/`
3. Document what you changed in your pull request
4. Include your data source and verification method

**Data quality standards:**
- No personally identifiable information (PII)
- All fields must match the schema documented in `/docs/data_dictionary.md`
- Sources must be publicly accessible

---

## Reporting Issues

Found a broken link? Bad data? Open an issue using the appropriate template:

- **Broken link** → use the `broken-link` issue template
- **Data error** → use the `data-error` issue template
- **Feature request** → use the `feature-request` issue template

---

## Code of Conduct

Be respectful. This is an open community for padel and data enthusiasts of all skill levels.
