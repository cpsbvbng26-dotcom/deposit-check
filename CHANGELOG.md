# Changelog

## Unreleased

- The JOSS paper's one affiliation no longer names a university; it is the form decided on 2026-12-17 at the operator's request, written in the paper's affiliation line. The sentence saying that the tool is not a project of the university is gone, and the paper names no university. The Acknowledgements add that the tool runs on Node.js and its standard library alone and reads what was registered with DataCite, Crossref and JaLC. The checks hold the one affiliation and the absence of a university's name, and broken copies fail.
- The README says, in English and Japanese, that those who run the tool call DataCite, Crossref, JaLC, ORCID and OpenAlex under each service's own terms, that ORCID's Public APIs Terms of Service allow non-commercial use only, and that the MIT licence of this code grants nothing about those services (2026-12-17). It also says that running the tool on another person's iD and publishing the report is the choice and the responsibility of the one who runs it. The legal audit records both as omissions, and the checks pin the sentences.
- The last section of the report is “Where each field is changed”, in place of “What to do” (2026-11-25). For each rule raised it says, as facts, which record holds the field (the DOI metadata at the repository, the ORCID record at orcid.org, or OpenAlex) and where that record is changed; the texts of the rules had given the reader instructions, and the operator’s rule is that Claude assigns no task to anyone. The README, the paper and the example say the same. The checks see that every rule raised is there with its id, and only those, that each text names its record, and that no sentence of the section begins with an instruction or addresses the reader; each copy they break on purpose fails. The report of the run of 2026-11-11 in `docs/runs/` stays as that run wrote it.
- The run against the live APIs (`.github/workflows/run.yml`) is once a month, on the 9th, instead of once a week (2026-11-13). The issue of the run says "Monthly run" and "updated each month". The checks read the cadence from the cron of `run.yml`, and fail when the issue, the README, the comment of `run.yml`, the paper, the scripts, the notes of the fixtures or this part of the changelog name another.
- `docs/joss.md` records, in Japanese, the state of each of JOSS's gates before review, of each item of its review checklist, of the paper's format and of the size of the tool, with JOSS's words. The checks compare its dates, sizes and quotations with the code and the README.
- The JOSS paper follows JOSS's current guide: the eight sections in order, from Summary to References, in 750 to 1750 words. The state of the field compares the tools that assess metadata, with a reason to build rather than contribute; the research impact gives only the author's own use and that of Sophaxis. Each DOI in `paper/paper.bib` was read at Crossref or DataCite, and `verification/paper-dois.json` records the title and year each gave. The checks follow the guide, and each broken copy of the paper that they make fails.
- `.github/workflows/draft-pdf.yml` builds the draft PDF of the paper with the Open Journals action when `paper/` changes.
- The README says how to install the tool from GitHub with npm or npx, and lists the fields of the JSON report. The checks see that npm packs every file the command loads.
- A rule, `identical-unlinked`: a copy of the same text elsewhere (an SSRN copy of a Zenodo paper, for example) that neither record links with IsIdenticalTo. The copies are given in a JSON file with `--expect-identical`, or the action's `expect-identical` input; each DOI in the file is checked as well. One side of the link is enough, and copies given for one version hold for the version that is checked.
- The monthly run also reads every DOI in the catalogue of the author's works (`catalog.json` in cpsbvbng26-dotcom, read from GitHub), with the types and the copies the catalogue gives (`scripts/catalog-inputs.js`). The report is kept as an artifact of the run.
- The issue of the monthly run keeps the findings of the last report. When they change, a comment names the findings that are gone and the ones that are new; before, it compared the counts only.
- The workflows check out without leaving credentials behind, and the checks see that no workflow commits or pushes.
- A rule, `type-unexpected`: the resource type registered at DataCite (`resourceTypeGeneral`) differs from the type expected for the DOI. The expected types are given in a JSON file with `--expect-types`, or the action's `expect-types` input; each DOI in the file is checked as well. A type given for the DOI of all versions holds for each version.
- `--answers` reads the answers of the APIs from a JSON file instead of the network.
- `examples/`: made-up deposits, their recorded answers and the report, to try the tool in a minute without the network. The checks run the example and compare the report.
- The CI uses the action on the repository itself, on the example: it passes, and it fails once warnings count.
- The README gives the type and status of the repository, a figure of what goes in and what comes out, a table of releases and their DOIs, and that only the standard library of Node.js is used. The checks compare each with the repository.
- The checks break a complete record once for each rule that reads a single record, and the README gives their number.
- A bug report form (`.github/ISSUE_TEMPLATE/bug_report.yml`) that asks for the steps to reproduce, the version and the environment.

## 0.1.0 (2026-11-07)

- Released on GitHub and archived at Zenodo: version DOI 10.5281/zenodo.24033082, and 10.5281/zenodo.24033081 for every version. The README, in both languages, and `CITATION.cff` give both.

- A draft of the JOSS paper, `paper/paper.md` and `paper/paper.bib`.
- Two rules read OpenAlex (#7): `openalex-missing` (the index does not hold the work) and `openalex-abstract-missing` (the DOI metadata has an abstract and the index has none). An OpenAlex that cannot be read gives no finding.
- `CONTRIBUTING.md` (#6): where each kind of contribution goes, and how to check a change.
- The README records that a submission to JOSS is planned, from 2027-05-03 at the earliest (#5).
- The weekly run keeps one open issue for the author's own iD, comments when the counts change, and closes it when no error or warning is left. `--json-out` writes the JSON report beside another format (#3).

After the first run against the live APIs (#2):

- The DataCite search asks for the iD both bare and as a URL. Zenodo stores the bare iD; the URL alone found 4 of one author's 34 DOIs, none of them at Zenodo.
- Of the versions of one work, only the latest is checked, and a work missing from the ORCID record is reported once. Figshare versions, tied by their DOIs, are not flagged as unlinked.

The first version (#1):

- The works of an ORCID iD, from the ORCID record and from the DataCite and Crossref metadata that carries the iD.
- The metadata of a DOI from DataCite, Crossref or JaLC.
- The rules listed in the README, a report in Markdown or JSON, and a GitHub Action.
- Checks that run without the network, on made-up records.
