# AI Agent Integráció

AI-alapú fejlesztői eszközök és alkalmazások (pl. Cursor) integrálása a felhőszolgáltatók megoldásaival: lépésről lépésre útmutatók és valós use case-ek.

## Tartalomjegyzék

- [Tartalom](#tartalom)
  - [Integrációk (`integrations/`)](#integrációk-integrations)
  - [Use case-ek (`use-cases/`)](#use-case-ek-use-cases)
- [Fontos tudnivalók](#fontos-tudnivalók)
- [Utolsó ellenőrzés](#utolsó-ellenőrzés)

## Tartalom

### Integrációk (`integrations/`)

Újrahasznosítható, lépésenkénti útmutatók, AI-eszközönként csoportosítva: `integrations/<ai-eszköz>/<felhő>.md`. Egy eszköz mappájában felhőnként egy útmutató van.

| AI-eszköz | Felhő | Leírás |
|---|---|---|
| Cursor | GCP | [Cursor – GCP (Gemini) integráció](integrations/cursor/gcp.md) |
| Cursor | Azure | [Cursor – Azure AI Foundry integráció](integrations/cursor/azure.md) |
| Cursor | AWS | [Cursor – AWS Bedrock integráció](integrations/cursor/aws.md) |

Tervezett: további AI-eszközök saját mappával.

### Use case-ek (`use-cases/`)

Valós helyzetek, döntésekkel és tanulságokkal. A technikai lépésekre az integrációs oldalakra hivatkoznak.

| Use case | Összefoglaló |
|---|---|
| [Cursor Pro keret elfogyott: Gemini saját kulccsal](use-cases/cursor-pro-keret-gemini-byok.md) | Költségkontrollált megoldás egyéni Cursor fiókhoz: Gemini modellek saját Google Cloud / AI Studio kulccsal (BYOK) |

## Fontos tudnivalók

- A felületek feliratai, a csomagok, a limitek és az árak **verziónként és időben változnak**. Használat előtt ellenőrizd a szolgáltatók aktuális dokumentációját.
- Az útmutatók tapasztalatot rögzítenek, nem hivatalos dokumentációk.
- A példákban a projektnevek, azonosítók és fiókadatok általános helyőrzők (`<projekt-id>`). API-kulcsot **soha** ne commitolj.

## Utolsó ellenőrzés

2026. december (Cursor, Google Cloud, Google AI Studio, Microsoft Foundry, Amazon Bedrock).
