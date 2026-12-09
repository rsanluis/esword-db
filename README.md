# esword-db

### Description

This utility creates an e-Sword database file: **kjv+matches.bbli**

- Derived from the **kjv+.bbli** database file used in the e-Sword X Mac edition
- To be used within the **e-sword-cli** project 
  - [https://github.com/rsanluis/esword-cli] (https://github.com/rsanluis/esword-cli)
- Includes WordMatches tables for the entire Bible, Daniel, Revelation, and a combined DanRev (Daniel/Revelation)
- WordMatches data generation code located within **e-sword-cli**
  - [https://github.com/rsanluis/esword-cli] (https://github.com/rsanluis/esword-cli)
- Generated using Flyway (migrations in `src/main/resources/db/migration`)

### Runtime Instructions

**For Mac Users**

`./build.sh`

**For Windows Users**

`build.bat`

### Releases

Pushing a tag builds **kjv+matches.bbli** with GitHub Actions
([.github/workflows/release.yml](.github/workflows/release.yml)) and publishes it on the
[Releases](https://github.com/rsanluis/esword-db/releases) page, together with a zipped copy and `SHA256SUMS.txt`.

```
git tag 1.0.4
git push origin 1.0.4
```

To rebuild an existing tag, run the **Release** workflow by hand from the Actions tab and enter the tag.
