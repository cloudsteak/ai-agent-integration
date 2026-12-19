# Cursor – Google Cloud (Gemini) integráció

Cél: a Cursorban Gemini modelleket használni a saját Google Cloud / AI Studio kulccsal (BYOK).

A felületek feliratai verziónként változhatnak. Valós alkalmazás: [Cursor Pro keret elfogyott](../../use-cases/cursor-pro-keret-gemini-byok.md).

## Tartalomjegyzék

- [0. Amit érdemes előre tudni](#0-amit-érdemes-előre-tudni)
- [1. Google Cloud projekt előkészítése](#1-google-cloud-projekt-előkészítése)
- [2. Organization Policy – ha az API-kulcs tiltott](#2-organization-policy--ha-az-api-kulcs-tiltott)
- [3. API-kulcs létrehozása](#3-api-kulcs-létrehozása)
- [4. Gemini API számlázás (Prepay)](#4-gemini-api-számlázás-prepay)
- [5. Jogosultság a kreditvásárláshoz](#5-jogosultság-a-kreditvásárláshoz)
- [6. Beállítás a Cursorban](#6-beállítás-a-cursorban)
- [7. Ellenőrzés](#7-ellenőrzés)
- [8. Hibaelhárítás](#8-hibaelhárítás)
- [Források](#források)

---

## 0. Amit érdemes előre tudni

- A Cursor **Google API Key** mezője a **Gemini API** kulcsot várja (`generativelanguage.googleapis.com`). A **Gemini platform** (korábban Vertex AI; ADC, service account) kulcsát a Cursor BYOK tudomásom szerint nem támogatja natívan, ezt a Cursor aktuális dokumentációjában érdemes ellenőrizni.
- Csak a **Gemini modellek** futnak a saját kulcsodon. A többi szolgáltató modelljei (Claude, GPT stb.) a Cursor saját keretéből mennek.
- A kérések a **Cursor szerverein** mennek át, nem közvetlenül a gépedről. Ezért a kulcsra **ne állíts be IP- vagy referrer-korlátozást**.
- A Gemini API számlázása **prepay** (előre fizetett kredit) az AI Studióban, külön a Google Cloud Billingtől.

---

## 1. Google Cloud projekt előkészítése

1. Console > válaszd ki (vagy hozd létre) a dedikált projektet: `<projekt-id>`.
2. **APIs & Services > Library** > keresd a **Gemini API** (Generative Language API) szolgáltatást > **Enable**.

---

## 2. Organization Policy – ha az API-kulcs tiltott

Tünet: *"API Keys are Disallowed – Your organization's security policy disallows API keys. Please use Application Default Credentials (ADC) instead."*

Ok: az `iam.managed.disableServiceAccountApiKeyCreation` managed constraint (*Block service account API key bindings*) enforced. A Google dokumentációja szerint ez a constraint alapértelmezetten be van kapcsolva.

Teendő (**csak a dedikált projektre**, ne az egész szervezetre):

1. Console > **IAM & Admin > Organization Policies** > szűrj a `disableServiceAccountApiKeyCreation` névre.
2. **Manage policy** / **Edit policy**.
3. **Policy source:** *Override parent's policy*.
4. **Add a rule** > **Enforcement: Off**. (Szabály nélkül ez a hiba jön: *"At least one rule is required in organization policies."*)
5. **Set policy**.

Szükséges jog: **Organization Policy Administrator**, ezt szervezeti szinten kell megadni.

> Biztonsági megjegyzés: ez a szervezeti biztonsági alapbeállítás lazítása a projekten. Csak dedikált projekten tedd, a kulcsot korlátozd (3. lépés), és mérlegeld, hogy a szervezet szabályzata engedi-e. Visszaállítás: *Inherit parent's policy*. Munkahelyi (céges) szervezet policyját ne kerüld meg.

---

## 3. API-kulcs létrehozása

1. Útvonal (egyik): **aistudio.google.com/apikey** > **Create API key** > válaszd a projektet.
   Másik: Console > **APIs & Services > Credentials > Create credentials > API key**.
2. Név: egy beszédes, általános név (pl. `<kulcs-neve>`), ami elárulja a használati célt.
3. **API restrictions:** *Restrict key* > csak **Generative Language API**.
4. **Application restrictions:** ne állíts be.
5. A korlátozás érvényesülése eltarthat pár percig.
6. A kulcsot ne tedd gitbe, chatbe vagy képernyőképre. Csak a Cursor beállításaiba illeszd.

---

## 4. Gemini API számlázás (Prepay)

A Gemini API alapértelmezetten **Prepay** tervet használ: előre vásárolsz kreditet az AI Studióban, és a használat ebből vonódik le. Ha az egyenleg eléri a 0-t, a számlázási fiókhoz kapcsolt **összes projekt kulcsa** leáll, és a kérések **HTTP 402** hibával buknak (*"Your prepayment credits are depleted"*).

1. **aistudio.google.com/billing** > válaszd a projektet.
2. Ellenőrizd a tier-t és a kredit egyenleget.
3. **Buy credits** > kezdj a minimális összeggel (a dokumentáció nyelvi változatai $5 vagy $10 minimumot írnak, a képernyőn látod a pontosat).
4. **Auto-reload:** hagyd kikapcsolva, vagy állíts be alacsony havi auto-charge limitet.
5. **Spend cap:** állíts be havi plafont a projektre / számlázási fiókra az AI Studióban.
6. A számlázási adatok feldolgozása akár ~10 percet is késhet.

Fontos különbségek:

- A prepay egyenleg **nem** a Cloud Console Billingben tölthető fel, és a Cloud Billing budget alert nem védi.
- A Google Cloud promóciós kreditek csak aktív prepay egyenleg mellett használhatók a Gemini API-ra.
- Postpayre váltás csak a Tier 3 feltételek teljesítése után lehetséges, és visszaváltani nem lehet.

---

## 5. Jogosultság a kreditvásárláshoz

Tünet (*Buy credits* gomb): *"You don't have permission to do this – You'll need edit access on this payments profile…"*

Ok: a kreditvásárlás a **számlázási fiókhoz és fizetési profilhoz** kötődik. A projekten lévő Owner (IAM) szerep ehhez nem elég.

Teendő:

1. Console > **Billing** > a projekthez linkelt számlázási fiók > **Account management / IAM**: nézd meg a saját szerepedet a számlázási fiókon.
2. **Payment settings:** nézd meg a *Payments profile* nevét, és a pay.google.com > Settings > Manage users alatt, hogy admin vagy-e rajta.
3. Kérj jogot a **számlázási fiók fő adminjától**. A pontos szerepet (pl. Billing Account Administrator, vagy fizetési profil szerkesztési jog) a szervezet adminja dönti el.
4. Alternatíva: az AI Studio linkelési folyamatában az *Add new billing account* új számlázási fiókot hoz létre a saját profilod alatt.

---

## 6. Beállítás a Cursorban

1. **Cursor Settings > Models**.
2. **Google API Key** mező > illeszd be a kulcsot > **Verify**.
3. A modelllistában kapcsold be a használni kívánt Gemini modellt. Ha nincs a listán, az **Add model** gombbal add hozzá a pontos nevét (az AI Studio modelllistájában találod).

---

## 7. Ellenőrzés

1. Új chat a Cursorban, Gemini modell kiválasztva, rövid kérés.
2. **AI Studio > Dashboard > Usage:** a kérés megjelenik a fogyasztásban.
3. **Cursor dashboard > Usage:** a kérés nem fogyaszt a Cursor keretből.
4. Ha az AI Studio fogyasztásban nem látszik, a Cursor a saját Gemini készletét használta: ellenőrizd a Verify állapotot és hogy a modell be van-e kapcsolva.

---

## 8. Hibaelhárítás

| Tünet | Valószínű ok | Teendő |
|---|---|---|
| "API Keys are Disallowed… use ADC" | Org policy tiltja az API-kulcsot | 2. lépés |
| "At least one rule is required" | A policy szerkesztésénél nincs szabály | 2. lépés, 4. pont |
| 402 "prepayment credits are depleted" | Üres prepay egyenleg | 4. lépés |
| "You don't have permission to do this" (Buy credits) | Nincs jog a számlázási fiókon / fizetési profilon | 5. lépés |
| Verify sikertelen | API nincs engedélyezve, vagy a korlátozás még nem érvényesült | 1. és 3. lépés, várj pár percet |
| API nem választható a kulcs korlátozásánál | A Gemini API nincs engedélyezve a projekten | 1. lépés |

---

## Források

- Gemini API billing: <https://ai.google.dev/gemini-api/docs/billing>
- Restrict IAM service account usage: <https://docs.cloud.google.com/organization-policy/restrict-service-accounts>
- Cursor spend limits: <https://cursor.com/docs/account/billing/spend-limits>
