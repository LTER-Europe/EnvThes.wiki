# 🧩 How to propose a new term or modification (eLTER EnvThes)

The eLTER EnvThes vocabulary is a community-maintained resource. Researchers and contributors from the eLTER network and beyond are encouraged to suggest new terms, propose modifications, or request clarifications about definitions and structure.

---

## 🪪 Step 1 — Create or sign in to your GitHub account

If you don’t have a GitHub account yet:

1. Go to https://github.com/signup  
2. Create a free account  
3. Verify your email address

Once logged in, you can open, comment on, and track issues in this repository.

---

## 🗂️ Step 2 — Choose the appropriate issue type

Use one of the predefined templates depending on your contribution type.

**Open the template:**

| Type | Description | Link |
|---|---|---|
| 🆕 New term proposal | Suggest a new concept or term to be added to EnvThes. | [Open template →](https://github.com/LTER-Europe/EnvThes/issues/new?template=new_term.yml) |
| ✏️ Modify existing term | Propose an update or correction to an existing term. | [Open template →](https://github.com/LTER-Europe/EnvThes/issues/new?template=modification.yml) |
| 🧭 Clarification or comment | Ask a question or request clarification about a term. | [Open template →](https://github.com/LTER-Europe/EnvThes/issues/new?template=clarification.yml) |

Each form will guide you through the required details such as definitions, references, broader concepts, and reasoning.

---

## 🧾 Step 3 — Fill in the form

### 🆕 For new terms
Include:
- Proposed term (prefLabel)
- Definition (English preferred)
- Broader concept (if applicable)
- Source or reference (ontology, publication, etc.)
- Reason for inclusion
- Optional metadata (language, contributor ORCID, affiliation/project)

### ✏️ For modifications
Include:
- Term to be updated (Identifier or prefLabel)
- Current definition or attributes
- Proposed change
- Reason for change
- Supporting reference (if available)

### 🧭 For clarifications
Include:
- Term or section in question
- Specific doubt or comment
- Suggested clarification (if any)

---

## 🔍 Step 4 — Review and approval process

Once submitted, your proposal will:
1. Be reviewed by the EnvThes maintainers (currently [@OggioniAle](https://github.com/OggioniAle) and [@mabablue](https://github.com/mabablue))
2. Be discussed publicly in the corresponding GitHub Issue
3. Once approved, the change will be implemented in the Google Sheet source
4. The vocabulary will then be automatically regenerated and published via the sheet2rdf workflow

---

## ⚙️ Automated publication workflow

The sheet2rdf GitHub Action ensures that the EnvThes vocabulary remains FAIR, versioned, and synchronised with its authoritative source:
- Fetches the updated Google Sheet as .xlsx and .csv
- Converts it into RDF (Turtle) using xls2rdf
- Commits and versions the files in GitHub
- Publishes the updated vocabulary to Skosmos (https://vocabs.lter-europe.net/envthes/en/)

---

## 📜 License and credits

All contributions fall under the CC BY 4.0 license (https://creativecommons.org/licenses/by/4.0/).  
Approved contributors are recorded in the vocabulary metadata as dct:creator or dct:contributor.

---

## 💬 Need help?

- Comment on an existing Issue: https://github.com/LTER-Europe/EnvThes/issues  
- Tag a maintainer: [@OggioniAle](https://github.com/OggioniAle) and [@mabablue](https://github.com/mabablue)