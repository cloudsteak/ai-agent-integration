# Use case: elfogyott a Cursor Pro keret – Gemini saját kulccsal

## Tartalomjegyzék

- [Cél](#cél)
- [Hatókör](#hatókör)
- [Kiinduló helyzet](#kiinduló-helyzet)
- [A megoldás röviden](#a-megoldás-röviden)
- [Lépések](#lépések)
- [Költségkontroll működés közben](#költségkontroll-működés-közben)
- [Tanulságok](#tanulságok)
- [Amit ez a megoldás nem old meg](#amit-ez-a-megoldás-nem-old-meg)
- [Kapcsolódó](#kapcsolódó)

## Cél

Ha a Cursor Pro keret elfogy, a Gemini modelleket a saját Google Cloud / AI Studio kulccsal (BYOK) használni, költségkontrollal.

## Hatókör

Egyéni Cursor fiók, Google Cloud projekt saját szervezet alatt. A felületek feliratai verziónként változhatnak.

## Kiinduló helyzet

- Egyéni Cursor Pro előfizetés (a használati keret a hónap vége előtt elfogy).
- A magasabb Cursor csomag drága ehhez a használati mintához.
- Cél: ne kelljen magasabb csomagra váltani, és a plusz költség előre ismert, felülről korlátozott legyen.

## A megoldás röviden

A költség három rétegben épül fel, mindegyiknek külön plafonja van:

| Réteg | Mi fut itt | Hogyan korlátozott |
|---|---|---|
| 1. Cursor Pro keret | Cursor beépített modellek | Csomag része |
| 2. Cursor on-demand | Pro keret felett, minden modell | Havi spend limit (egyéni fióknál ez a védelem) |
| 3. Gemini saját kulccsal | Csak Gemini modellek | AI Studio prepay kredit + spend cap |

**Munkamegosztás:**
- Gemini modell kiválasztva > a saját GCP kulcs, prepay kreditből.
- Bármi más (Claude, GPT stb.) > Cursor keret, majd on-demand.

## Lépések

1. **Cursor on-demand bekapcsolása havi limittel.** Cursor dashboard > *Allow additional usage* + *Monthly spend limit*. Egyéni fióknál nincs e-mailes spend alert (csak csapatfióknál), ezért a kemény limit a védelem.
2. **Gemini integráció a Google Cloud-dal:** részletes útmutató: [integrations/cursor/gcp.md](../integrations/cursor/gcp.md).
3. **Költségkontroll beállítása:** prepay kredit minimális összeggel, auto-reload kikapcsolva (vagy alacsony limittel), spend cap az AI Studióban.
4. **Ellenőrzés:** egy Gemini kérés megjelenik az AI Studio Usage oldalon, és nem fogyaszt a Cursor keretből.

## Költségkontroll működés közben

- **Felső korlát:** Cursor on-demand limit + a feltöltött Gemini kredit. Együtt ez a havi plusz költség maximuma a Pro előfizetés mellett.
- **Figyelés:** hetente nézd meg az AI Studio *Dashboard > Usage* és a Cursor *Usage* oldalt, és finomhangold a limiteket.
- **Leállás kezelése:** ha a Gemini kredit eléri a 0-t, a kulcs leáll (HTTP 402). Ez nem hiba, hanem a plafon működése, de előre érdemes feltölteni.

## Tanulságok

1. **A Gemini API kulcs ≠ Gemini platform (korábban Vertex AI) kulcs.** A Cursor a Gemini API kulcsot várja.
2. **Az org policy alapból tilthatja az API-kulcsot.** Dedikált projekten, projektszintű kivétellel megoldható, de ez biztonsági kompromisszum, ezt tudatosan kell meghozni.
3. **A Gemini API prepay, nem a Cloud Billing része.** A 402 hibát az üres kredit okozza, és a Cloud Billing budget alert ezt nem fedi.
4. **Két jogosultsági réteg van:** a projekt Owner (IAM) nem elég a kreditvásárláshoz, a számlázási fiók / fizetési profil jogát a számlázási fiók adminjától kell kérni.
5. **A kérések a Cursor szerverein mennek át,** ezért a kulcsra nem használható IP-korlátozás, a kulcsot viszont API-korlátozással érdemes védeni.

## Amit ez a megoldás nem old meg

- Csak a Gemini modellekre vonatkozik, a Claude és GPT használat a Cursor keretet viszi.
- A BYOK nem minden Cursor funkcióra vonatkozik (pl. a Tab kiegészítés a Cursor saját modelljét használhatja), ezt a Cursor aktuális dokumentációja mondja meg.
- Az árak, limitek és csomagok változnak: használat előtt ellenőrizd a Cursor és a Google aktuális feltételeit.

## Kapcsolódó

- [Cursor – GCP (Gemini) integráció](../integrations/cursor/gcp.md)
