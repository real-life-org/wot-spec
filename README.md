# Web of Trust — Protokoll-Spezifikation

Ein Protokoll für dezentrale Vertrauensnetzwerke basierend auf echten Begegnungen.

**Status:** Draft. Diese Spezifikation ist oeffentlich einsehbar, aber noch nicht stabil und nicht produktionsreif. Breaking Changes sind bis `v1.0.0` ausdruecklich moeglich.

**Generation:** Diese Spezifikation ist die zweite Generation des Protokolls. Obwohl sie noch ein Entwurf ist, läuft ihre Implementierung bereits produktiv in der [Web-of-Trust-App](https://web-of-trust.de) und im Real Life Stack (Implementierung: [`real-life-org/web-of-trust`](https://github.com/real-life-org/web-of-trust)). Ihr Nachfolger ist das **Real Life Trust Protocol (RLTP)**, die dritte Generation, in [`real-life-org/trust-protocol`](https://github.com/real-life-org/trust-protocol). Diese Spezifikation wird gepflegt, solange ausgelieferte Apps auf ihr laufen; Reparaturen gehen in Richtung der dritten Generation.

Zwei Menschen treffen sich, verifizieren ihre Identität, und stellen sich gegenseitig signierte Aussagen aus — kryptographisch verifizierbar, offline-fähig, ohne zentrale Instanz.

Die Spezifikation ist die neutrale Protokollquelle. Referenzimplementierungen informieren sie, ersetzen sie aber nicht.

## Wie diese Spec gelesen wird

| Ebene | Zweck |
|---|---|
| Diese README | Gesamtueberblick: Was ist WoT, welche Dokumentfamilien gibt es, wo beginnt man? |
| Abschnitts-READMEs | Lesefuehrung innerhalb einer Dokumentfamilie, z.B. [WoT Identity](01-wot-identity/README.md). |
| Nummerierte Dokumente | Normative Detail-Spezifikation mit Regeln, Formaten und Verifikationsablaeufen. |

[Schemas](schemas/) und [Test-Vektoren](test-vectors/) machen Formate und Krypto-Werte pruefbar. [CONFORMANCE](CONFORMANCE.md) definiert abgeleitete Implementierungs-Claims wie `wot-identity@0.1`. [Forschung](#forschung) ist nicht normativ.

Wenn eine Architektur- oder Implementierungsarbeit eine unklare Regel findet, wird die normative Spec-Datei korrigiert. Uebersichten ueberstimmen die Spec nicht.

## Spec-Landkarte

```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "transparent", "primaryColor": "#f8fafc", "primaryTextColor": "#111827", "primaryBorderColor": "#64748b", "lineColor": "#94a3b8", "tertiaryColor": "#f8fafc", "fontFamily": "system-ui, sans-serif"}}}%%
flowchart TD
  Identity[WoT Identity]
  Trust[WoT Trust]
  Sync[WoT Sync]
  RLS[RLS Extension]
  HMC[HMC Extension]

  Identity --> Trust
  Identity --> Sync
  Trust --> RLS
  Trust --> HMC
  Sync --> HMC
```

| Dokumentfamilie | Kurzrolle | Einstieg |
|---|---|---|
| WoT Identity | Keys, DID, JWS/JCS, DID-Resolution. | [01-wot-identity/README.md](01-wot-identity/README.md) |
| WoT Trust | Attestations und reale Verifikation. | [02-wot-trust/README.md](02-wot-trust/README.md) |
| WoT Sync | Verschluesselter Local-First-Sync, Broker, Inbox, Spaces, Personal Doc. | [03-wot-sync/README.md](03-wot-sync/README.md) |
| RLS Extension | App-spezifische Badge-Erweiterung. | [04-rls-extensions/](04-rls-extensions/) |
| HMC Extension | Trust-Scores, Trust-Lists, Transactions, Gossip. | [05-hmc-extensions/](05-hmc-extensions/) |

## Standards

WoT definiert keine neuen Standards — es kombiniert bestehende Standards und bewusst begrenzte Kompatibilitaetsprofile:

| Standard | Verwendung |
|----------|-----------|
| [DID](https://www.w3.org/TR/did-core/) (W3C) | Dezentrale Identität (DID-Methoden-agnostisch, Phase 1: `did:key`) |
| [Verifiable Credentials](https://www.w3.org/TR/vc-data-model-2.0/) (W3C) | Signierte Aussagen (Attestations) |
| [DIDComm v2.1](https://identity.foundation/didcomm-messaging/spec/v2.1/) (DIF) | Kompatibles Plaintext-Transport-Framing in WoT Sync. Der Anspruch gilt nur fuer ephemere Envelopes, nicht fuer DIDComm-JWE/Authcrypt oder persistente WoT-Objekte. Details in [Sync 003](03-wot-sync/003-transport-und-broker.md). |
| [Ed25519](https://datatracker.ietf.org/doc/html/rfc8032) (RFC 8032) | Signaturen |
| [JWS](https://datatracker.ietf.org/doc/html/rfc7515) (RFC 7515) | Signaturformat |
| [JCS](https://datatracker.ietf.org/doc/html/rfc8785) (RFC 8785) | Kanonisierung |
| [BIP39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) | Mnemonic-Seed für Schlüsselableitung |
| [HKDF](https://datatracker.ietf.org/doc/html/rfc5869) (RFC 5869) | Schlüsselableitung |
| [X25519](https://datatracker.ietf.org/doc/html/rfc7748) (RFC 7748) | ECDH Key Agreement (ECIES) |
| [AES-256-GCM](https://csrc.nist.gov/publications/detail/sp/800-38d/final) (NIST) | Symmetrische Verschlüsselung |

## Governance

| Dokument | Beschreibung |
|----------|-------------|
| [ROADMAP](ROADMAP.md) | Milestones und naechste Arbeitsbloecke |
| [ARCHITECTURE](ARCHITECTURE.md) | Arbeitskompass fuer Spec-Leseschicht, Architekturfragen und TypeScript-Mapping |
| [IMPLEMENTATION-ARCHITECTURE](IMPLEMENTATION-ARCHITECTURE.md) | Nicht-normativer TypeScript-Mapping-Kompass fuer die Referenzimplementierung |
| [VERSIONING](VERSIONING.md) | Release-Versionen, Spec-Profile, Wire-Versionen |
| [CHANGELOG](CHANGELOG.md) | Nachvollziehbare Aenderungen zwischen Releases |
| [CONFORMANCE](CONFORMANCE.md) | Anforderungen fuer konforme Implementierungen |
| [Conformance Kit](conformance/) | Maschinenlesbares Profil-Manifest und Validierungsbefehle |
| [GLOSSARY](GLOSSARY.md) | Normative Begriffe und konsistente Terminologie |
| [CONTRIBUTING](CONTRIBUTING.md) | Beitragsregeln und PR-Erwartungen |
| [Test-Vektoren](test-vectors/) | Normative Krypto-Werte und Transport-Envelope-Validierung fuer Interoperabilitaets-Tests |

## Dokumente

### WoT Identity — Kryptographisches Fundament

Was jede Implementierung braucht, die WoT-DIDs, Signaturen oder DID-Dokumente verwendet.

Einstieg: [WoT Identity README](01-wot-identity/README.md).

| # | Dokument | Beschreibung |
|---|----------|-------------|
| 001 | [Identität und Schlüsselableitung](01-wot-identity/001-identitaet-und-schluesselableitung.md) | BIP39 → HKDF → Ed25519 + X25519 Schlüsselpaare |
| 002 | [Signaturen und Verifikation](01-wot-identity/002-signaturen-und-verifikation.md) | Ed25519, JWS, JCS, SHA-256 |
| 003 | [DID-Dokument und Resolution](01-wot-identity/003-did-resolution.md) | DID-Methoden-agnostisch, resolve()-Interface, did:key + did:webvh |
| 004 | [Device-Key-Delegation](01-wot-identity/004-device-key-delegation.md) | Geplantes Phase-2-Erweiterungsprofil der Identity-Dokumentfamilie; nicht Teil von `wot-identity@0.1` |

### WoT Trust — Vertrauenssemantik

Was Apps brauchen, die Attestations und reale Verifikation verwenden.

Einstieg: [WoT Trust README](02-wot-trust/README.md).

| # | Dokument | Beschreibung |
|---|----------|-------------|
| 001 | [Attestations](02-wot-trust/001-attestations.md) | W3C Verifiable Credentials 2.0, VC-JOSE-COSE |
| 002 | [Verifikation](02-wot-trust/002-verifikation.md) | QR-Code-Austausch, Nonce-basierte Verifikation, Offline-Fallback |

### WoT Sync — Verschlüsselte Infrastruktur

Nicht WoT-spezifisch — jede Local-First-App könnte das nutzen.

Einstieg: [WoT Sync README](03-wot-sync/README.md).

| # | Dokument | Beschreibung |
|---|----------|-------------|
| 001 | [Verschlüsselung](03-wot-sync/001-verschluesselung.md) | AES-256-GCM, ECIES, Gruppen-Verschlüsselung |
| 002 | [Sync-Protokoll](03-wot-sync/002-sync-protokoll.md) | Phase 1: Append-only Logs; Phase 2/3: Kompression und Reconciliation als Roadmap |
| 003 | [Transport und Broker](03-wot-sync/003-transport-und-broker.md) | Broker, Authentisierung, Transport-Framing, Capabilities, Inbox, Push |
| 004 | [Discovery](03-wot-sync/004-discovery.md) | Broker-Discovery, Profil-Service |
| 005 | [Gruppen und Mitgliedschaft](03-wot-sync/005-gruppen.md) | Rollen, Einladungen, Key Rotation |
| 006 | [Personal Doc und Cross-Device Sync](03-wot-sync/006-personal-doc.md) | Struktur, Key-Derivation, Device-Management |

### Extensions

| # | Dokument | Beschreibung |
|---|----------|-------------|
| R01 | [Badges](04-rls-extensions/R01-badges.md) | Badges (Emoji, Farbe, Form), Event- und Ortsbezüge |
| H01 | [Trust-Scores](05-hmc-extensions/H01-trust-scores.md) | Quantitative Vertrauensstufen, Propagation, Hop-Limits |
| H02 | [Transactions](05-hmc-extensions/H02-transactions.md) | Gutscheine, Double-Spend-Prevention, SecureContainer |
| H03 | [Gossip-Propagation](05-hmc-extensions/H03-gossip.md) | Trust-List-Verteilung über Inbox, Forward-Logik |

### Normative Artefakte

| Dokument | Beschreibung |
|----------|-------------|
| [Schemas](schemas/) | Geplante JSON Schemas fuer normative Payloads |
| [Test-Vektoren](test-vectors/) | Kanonische Krypto-Werte fuer Interoperabilitaets-Tests |
| [Conformance Kit](conformance/) | Profilzuordnung fuer Schemas, Testvektoren und Validatoren |

### Forschung

| Dokument | Beschreibung |
|----------|-------------|
| [Sync-Alternativen](research/sync-alternativen.md) | Landschafts-Recherche: 13+ Sync-Protokolle und Systeme als Inspirationsquellen |
| [Sync-Architektur](research/sync-architektur.md) | Drei-Schichten-Modell |
| [Identity Migration](research/identity-migration.md) | Schlüsselrotation bei DID-Wechsel |
| [Device Keys](research/device-keys.md) | Multi-Device-Signaturen: Shared Seed, Delegation, Sigchain, Pre-Rotation |
| [WoT Identity Vergleich](research/wot-identity-vergleich.md) | Related Work: DID-Methoden, KERI, OpenPGP, Keybase, SSI-Stacks und Abgrenzung |
| [Identitäts-Alternativen](research/identitaet-alternativen.md) | Exploration: NextGraph, CryptPad, Argent, Jazz, Passkeys, Hybrid-Vorschlag mit Guardian-Recovery |
| [Migrations-Roadmap](research/migration-roadmap.md) | Phasenplan für die Überführung der Implementierungen in die Spec |
| [Positionierung](research/positionierung.md) | Wo wir in der Landschaft stehen — für interne Klarheit und Outreach |
| [Briefing Sebastian](research/briefing-sebastian.md) | Zusammenfassung und offene Fragen für Sebastian |
| [Interop und Zielgruppe](research/interop-und-zielgruppe.md) | Standards (DIDComm, OpenID4VC), Zielgruppen, eIDAS-Kontext |
| [DIDComm Migration](research/didcomm-migration.md) | Analyse, Roadmap, fehlende Teile, Sicherheitsanalyse |
| [Verbreitungsstrategie](research/verbreitungsstrategie.md) | 5-Jahres-Vision, Schlüsselpartner, eIDAS-Kontext |
| [Public-Signed Spaces](research/public-signed-spaces.md) | Nicht normativer Draft fuer oeffentliche Link-/White-Label-Spaces mit signierten Updates |

## Implementierungen

Diese Spezifikation wird von zwei unabhängigen Implementierungen informiert:

- **[Web of Trust](https://github.com/real-life-org/web-of-trust)** — TypeScript, Web Crypto API
- **[Human Money Core](https://github.com/minutogit/human-money-core)** — Rust, Ed25519 (dalek)

Die Spec ist an keine der beiden Implementierungen gebunden. Abweichungen zwischen Spec und Implementierungen sind in den einzelnen Dokumenten dokumentiert.

## Status

Alle Dokumente sind im Status **Entwurf**. Dieses Repository ist die neutrale Spezifikationsquelle fuer WoT Identity, WoT Trust, WoT Sync und die dokumentierten Extensions. Normative Releases werden ueber Git-Tags und GitHub Releases versioniert; Details stehen in [VERSIONING.md](VERSIONING.md).

## Lizenz

Die Spezifikationstexte stehen unter
[Creative Commons Attribution 4.0](LICENSE) (CC BY 4.0). `schemas/`,
`test-vectors/`, `scripts/` und die JSON-Dateien in `conformance/` stehen unter
der [Apache License 2.0](LICENSE-CODE).
