# agent-skills

Skills für Claude und andere KI-Agenten. Inoffiziell, keine Verbindung zu Anthropic.

Agent skills for Claude and other AI agents. Unofficial, not affiliated with Anthropic.

[Deutsch](#deutsch) | [English](#english)

## Deutsch

### Enthaltene Skills

| Skill | Zweck | Version |
| --- | --- | --- |
| [before-installs](skills/before-installs/) | Prüft fremde Agent-Tools vor der Installation | 1.0.0 |

### before-installs

Der Skill führt einen Agenten durch die Prüfung eines fremden Tools, bevor es installiert wird: Skill, Plugin, MCP-Server, Connector, Hook oder Paket. Er antwortet auf Deutsch oder Englisch, je nach Sprache der Anfrage.

Der Ablauf:

1. Bedarf und Herkunft klären
2. Dateien in einen Quarantäne-Ordner laden, nichts ausführen
3. Zwei quelloffene Scanner lokal laufen lassen
4. Nach unsichtbaren Zeichen suchen und alle Dateien lesen
5. Rechte bewerten
6. Isolierten Test planen
7. Urteil mit Bericht: ablehnen, isoliert testen oder zur Freigabe vorlegen

Der Skill installiert nichts selbst und vergibt nie das Urteil „sicher“. Die Entscheidung trifft der Mensch.

### Grenzen

Der Skill senkt das Risiko, er beseitigt es nicht. Er ist eine Anweisung an den Agenten, keine technische Sperre. Scanner lassen sich umgehen, und ein Agent kann Anweisungen übersehen. Für sensible Daten braucht es zusätzlich Isolation, kleine Zugriffsrechte und im Zweifel eine fachkundige Sicherheitsprüfung.

Stand: erste Fassung, an Testbeispielen erprobt.

### Installation

Prüfe den Skill zuerst selbst. Er besteht aus drei Textdateien ohne mitgelieferte Skripte. Lies sie vollständig, gern nach seinem eigenen Ablauf.

Feste Version beziehen. Der Commit ist unveränderlich und entspricht before-installs 1.0.0:

```bash
git clone https://github.com/DRMBY/agent-skills
git -C agent-skills checkout 3929f6e548825a76e5a55d40cd43bcdc7c2970eb
```

Danach den Ordner `skills/before-installs` einbinden:

- **Claude Code:** nach `~/.claude/skills/` kopieren
- **Claude-App:** den Ordner als ZIP-Datei packen und in den Einstellungen unter Skills hochladen
- **Andere Agenten:** in den jeweiligen Skill-Ordner legen

### Voraussetzungen

Für die Vollprüfung braucht der Agent ein Terminal mit `git` und `python3`. Die Scanner sind optional und werden nur nach Rückfrage installiert:

- [NVIDIA SkillSpector](https://pypi.org/project/skillspector/)
- [Cisco Skill Scanner](https://pypi.org/project/cisco-ai-skill-scanner/)

Ohne Terminal, etwa am Telefon, läuft eine Kurzprüfung mit eingeschränktem Urteil.

### Selbstprüfung

Der Skill wurde am 25.12.2026 mit beiden Scannern geprüft. Cisco Skill Scanner meldete keinen Befund. SkillSpector stufte ihn als unauffällig ein und meldete drei Fehlalarme auf Sätze, die das Ausführen und Installieren gerade verbieten. Das ist kein Sicherheitsnachweis. Prüfe selbst.

### Sicherheitsproblem melden

Bitte nicht als öffentliches Issue. Nutze im Reiter „Security“ die Funktion „Report a vulnerability“.

### Änderungsprotokoll

- **before-installs 1.0.0** (25.12.2026): erste Veröffentlichung

### Lizenz

MIT, siehe [LICENSE](LICENSE).

## English

### Included skills

| Skill | Purpose | Version |
| --- | --- | --- |
| [before-installs](skills/before-installs/) | Vets third-party agent tools before installation | 1.0.0 |

### before-installs

This skill walks an agent through vetting a third-party tool before it is installed: a skill, plugin, MCP server, connector, hook, or package. It replies in German or English, depending on the language of the request.

The workflow:

1. Clarify the need and check provenance
2. Download the files into a quarantine folder and run nothing
3. Run two open-source scanners locally
4. Search for invisible characters and read every file
5. Review permissions
6. Plan an isolated test
7. Deliver a verdict with a report: reject, test in isolation, or submit for approval

The skill installs nothing itself and never returns the verdict "safe". A person makes the decision.

### Limits

The skill lowers risk; it does not remove it. It is an instruction to the agent, not a technical control. Scanners can be bypassed, and an agent can miss instructions. For sensitive data, you also need isolation, narrow permissions, and, when in doubt, an expert security review.

Status: first release, tested on sample cases.

### Installation

Review the skill yourself first. It consists of three text files with no bundled scripts. Read them in full, ideally by following the skill's own workflow.

Get a pinned version. The commit is immutable and corresponds to before-installs 1.0.0:

```bash
git clone https://github.com/DRMBY/agent-skills
git -C agent-skills checkout 3929f6e548825a76e5a55d40cd43bcdc7c2970eb
```

Then add the `skills/before-installs` folder:

- **Claude Code:** copy it to `~/.claude/skills/`
- **Claude app:** compress the folder as a ZIP file and upload it in the settings under Skills
- **Other agents:** place it in the agent's skill folder

### Requirements

For a full review, the agent needs a terminal with `git` and `python3`. The scanners are optional and are installed only after asking:

- [NVIDIA SkillSpector](https://pypi.org/project/skillspector/)
- [Cisco Skill Scanner](https://pypi.org/project/cisco-ai-skill-scanner/)

Without a terminal, for example on a phone, the skill runs a quick review with a limited verdict.

### Self-check

The skill was scanned with both scanners on December 25, 2026. Cisco Skill Scanner reported no findings. SkillSpector rated it as low risk and reported three false positives on sentences that forbid running and installing things. This is not proof of safety. Check for yourself.

### Report a security issue

Please do not open a public issue. Use "Report a vulnerability" on the Security tab.

### Changelog

- **before-installs 1.0.0** (December 25, 2026): first release

### License

MIT, see [LICENSE](LICENSE).
