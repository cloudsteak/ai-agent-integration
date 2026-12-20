# Cursor – Azure AI Foundry integráció

Cél: a Cursorban Azure OpenAI modelleket használni a saját Microsoft Foundry (korábban Azure AI Foundry) erőforrás kulcsával (BYOK).

A felületek feliratai verziónként változhatnak. A Microsoft a szolgáltatást ma **Microsoft Foundry** néven dokumentálja. Az alábbi Foundry-lépések a magyar portal feliratait követik (**Build**, **Kezelés**, **Modellek**, **Kezdőlap**). A kulcs és az Azure OpenAI végpont az Azure Portalon van: a Foundry erőforrás **Keys and Endpoint** oldalán (**KEY 1**, **KEY 2**).

## Tartalomjegyzék

- [0. Amit érdemes előre tudni](#0-amit-érdemes-előre-tudni)
- [1. Foundry erőforrás és projekt előkészítése](#1-foundry-erőforrás-és-projekt-előkészítése)
- [2. Modell telepítése](#2-modell-telepítése)
- [3. Végpont és API-kulcs](#3-végpont-és-api-kulcs)
- [4. Kvóta és rate limit](#4-kvóta-és-rate-limit)
- [5. Költségkontroll](#5-költségkontroll)
- [6. Beállítás a Cursorban](#6-beállítás-a-cursorban)
- [7. Ellenőrzés](#7-ellenőrzés)
- [8. Hibaelhárítás](#8-hibaelhárítás)
- [Források](#források)

---

## 0. Amit érdemes előre tudni

- A Cursor **Azure OpenAI** mezője az Azure OpenAI végpontot várja: `https://<erőforrás>.openai.azure.com`. A Base URL csak ez a host legyen; a Cursor a további útvonalat maga fűzi hozzá. A Foundry projektvégpont formája `https://<erőforrás>.services.ai.azure.com/api/projects/<projekt>`; a Cursor jelenlegi BYOK útmutatója ezt a projektvégpontot nem támogatja.
- A Cursor **API-kulcsot** vár. A Microsoft Entra ID (kulcs nélküli) hitelesítést a Cursor BYOK tudomásom szerint nem támogatja natívan, ezt a Cursor aktuális dokumentációjában érdemes ellenőrizni.
- A Cursor egyszerre **egy deployment nevet** fogad. A kérések erre a deploymentre mennek. Más modellhez a deployment nevet kell átírni.
- A dokumentált út az **Azure OpenAI** modellekre vonatkozik, amelyeket a Foundry erőforráson telepítesz. A Cursor Azure mezője az Azure OpenAI Chat Completions útvonalat használja.
- A BYOK **fizetős Cursor csomagot** igényel (Pro vagy magasabb). Free csomagon a modellválasztó zárolt.
- A saját kulcs a **chat és az Agent** kéréseire vonatkozik. A Tab kiegészítés a Cursor saját modelljét használja. Ellenőrzéshez GPT modellt válassz a pickerben. Az **Auto**, a Composer és a Cursor saját Grok modelljei a saját kulcsos útvonalon kívül esnek, vagy visszautasítják (`This model does not support custom API keys`).
- Az **Azure OpenAI** kapcsoló globális override: ha be van kapcsolva, a Cursor-hosted modellek, például a Composer és a Grok, nem használhatók vele együtt. Ilyenkor a saját kulcsot átmenetileg ki kell kapcsolni, ha Cursor-modellt akarsz használni.
- A kérések a **Cursor szerverein** mennek át. Az erőforrásnak nyilvános végponton elérhetőnek kell lennie (**All networks**). Private endpoint, VPN vagy csak kijelölt hálózatok a Cursor szervereit kizárják.
- A Foundry számlázása **használatarányos** (tokenenként), az Azure előfizetésen.
- Egyéni Cursor csomagon a saját kulcsos kérések a szolgáltatót terhelik, és a Cursor kereten kívül maradnak. Teams / Enterprise csomagon a Cursor Token Rate továbbra is vonatkozhat. Ezt a Cursor aktuális BYOK dokumentációja mondja meg.

---

## 1. Foundry erőforrás és projekt előkészítése

Dedikált erőforrást használj, hogy a kulcs, a kvóta és a költség elkülönüljön a többi Azure munkától.

1. Azure Portal > hozz létre (vagy válassz) egy resource groupot: `<erőforrás-csoport>`.
2. Hozd létre a Foundry erőforrást. Egyik út: Foundry portal (`ai.azure.com`) > **Create a new project** > **Advanced options** > resource group és régió. Másik út: Azure Portal > [Foundry resource létrehozása](https://portal.azure.com/#create/Microsoft.CognitiveServicesAIFoundry).
3. Név: `<erőforrás>`. A név globálisan egyedi, és ez lesz a végpont első része.
4. Régió: olyan régió, ahol a használni kívánt modell elérhető. A modellek regionális elérhetősége eltér.
5. Hálózat: a Cursor BYOK-hoz a nyilvános végpontnak elérhetőnek kell lennie (**All networks**). **Selected networks** és private endpoint mellett a Cursor szerverei a végpontot nem érik el.
6. Várd meg, amíg a projekt overview oldala megjelenik.

Szükséges jog az erőforrás létrehozásához: **Contributor**, **Owner**, vagy Foundry **Account Owner** / **Owner** a subscriptionön vagy a resource groupon. A Foundry szerepkörök átnevezése folyamatban van: a korábbi nevek **Azure AI User**, **Azure AI Owner**, **Azure AI Account Owner**.

Ha a subscription nem engedi a Foundry erőforrást, a `Microsoft.CognitiveServices` resource providert regisztrálni kell. Ehhez Owner vagy Admin jog kell.

---

## 2. Modell telepítése

A Cursor a **deployment nevét** használja. A deploymentet ne az alapértelmezett modellnévvel hozd létre: adj neki egy egyedi nevet, különben összeakadhat a Cursor saját modellneveivel. A Cursorba ezt az egyedi deployment nevet kell beírni.

1. Foundry portal > **Build** > **Modellek**.
2. **Üzembe helyezések**.
3. **Üzembe helyezés** > **Alapmodell üzembe helyezése**.
4. Válassz egy Azure OpenAI chat modellt, amely a régiódban elérhető. A Foundry quickstart példája: `gpt-5-mini`. A Cursor BYOK egyes reasoning modelleknél a Chat Completions útvonalon elutasíthatja a tool hívásokat; ha ilyet látsz, válassz másik, a katalógusban elérhető Azure OpenAI chat modellt, és ellenőrizd a Cursor aktuális feltételeit.
5. Az üzembe helyezés beállításainál adj meg egy egyedi deployment / üzembe helyezés nevet, például `azure-<model>-<purpose>`. Ne hagyd meg az alapértelmezett modellnevet (`<model>`), mert az összeakadhat a Cursor saját modellneveivel. A Cursor **Deployment Name** mezőjébe ezt az egyedi deployment nevet írd.
6. **Deployment type:** Standard / Global Standard a használatarányos (token) számlázáshoz. A Provisioned (PTU) óránként számláz, forgalomtól függetlenül.
7. Állíts be a Cursorhoz elég **tokens per minute (TPM)** kapacitást. A Cursor Agent első kérése nagy promptot visz, és minden tool lépés újra elküldi a beszélgetést. Alacsony TPM mellett a deployment **HTTP 429**-cel válaszol.
8. Várd meg a sikeres állapotot, majd az **Üzembe helyezések** listában nyisd meg a deploymentet, és küldj egy rövid kérést. Ha itt sem válaszol, a Cursor sem fog.

Azure OpenAI modellekhez (Foundry Models sold by Azure) a telepítés Marketplace-előfizetés nélkül megy. Partner- és közösségi modelleknél Marketplace-előfizetés kell.

Szükséges jog a deploymenthez: **Contributor**, **Owner**, **Cognitive Services Contributor**, vagy Foundry **Account Owner** / **Owner**. Ezek a szerepkörök a modell kezeléséhez kellenek. A projektben való kipróbáláshoz (playground, ügynök) **Foundry-felhasználó** kell.

### Ha a Foundry ügynökjogot kér

Tünet az üzembe helyezés után: _"Nincs engedélye ügynökök létrehozására ebben a projektben. Ügynökök létrehozásához kérje meg a rendszergazdát, hogy rendelje Önhöz a Foundry-felhasználó szerepkört."_

Ok: az Azure **Owner** szerepkör projektet hozhat létre, modellt telepíthet, és szerepkört oszthat ki. A projekt adatjogait (ügynök, playground) az Owner sem tartalmazza. Ehhez **Foundry User** kell. A Foundry portal Owner mellett gyakran automatikusan hozzárendeli, ez az automatikus lépés viszont elmaradhat. Ilyenkor az IAM-en ellenőrizd, és ha hiányzik, rendeld hozzá magadnak. A szerepkör korábbi neve: **Azure AI User**. A portálon **Foundry-felhasználó** néven is megjelenhet.

Teendő:

1. Azure Portal > a Foundry erőforrás > **Access control (IAM)** > **Add role assignment**.
2. Szerepkör: **Foundry User** (Foundry-felhasználó).
3. Members: a saját felhasználód.
4. **Review + assign**. A Foundry portalon ugyanez a **Kezelés** alatt is megadható.
5. Frissítsd a Foundry portált, és nyisd meg újra a deploymentet.

Ownerként ezt a szerepkört magadnak is kioszthatod. Ha a szerepkör-kiosztási jog hiányzik, a subscription vagy a resource group adminjától kell kérni.

Jog nélküli csapattagnak, aki a projektben dolgozik (playground, ügynök, kész deployment használata), a **Foundry User** a belépő szerepkör. A Microsoft ajánlása: **Foundry User** a projekten, és **Reader** a Foundry erőforráson. A Foundry User projektet nem hoz létre, modellt nem telepít, és szerepkört nem oszt ki. Modelltelepítéshez **Contributor**, **Cognitive Services Contributor**, vagy Foundry **Account Owner** / **Owner** kell. Ha valaki csak kész ügynököt hív, a szűkebb szerepkör a **Foundry Agent Consumer**.

A Cursor BYOK az API-kulcsot használja. A Foundry-felhasználó a Foundry portalos kipróbáláshoz kell. A **KEY 1** / **KEY 2** és a végpont az Azure Portal **Keys and Endpoint** oldalán van.

---

## 3. Végpont és API-kulcs

A Foundry erőforrásnak több végpontja van. A Cursorhoz az **Azure OpenAI** végpont kell.

| Végpont           | Forma                                           | Cursor BYOK                                               |
| ----------------- | ----------------------------------------------- | --------------------------------------------------------- |
| Azure OpenAI      | `https://<erőforrás>.openai.azure.com`          | Ezt add meg Base URL-nek                                  |
| Foundry / projekt | `https://<erőforrás>.services.ai.azure.com/...` | A Cursor jelenlegi BYOK útmutatója szerint nem támogatott |

A kulcsok az Azure Portalon vannak. A Foundry **Kezdőlap** egyetlen **Kulcs** mezőt mutat; a **KEY 1** és a **KEY 2** a portál **Keys and Endpoint** oldalán látszik.

1. Azure Portal > a Foundry erőforrás > **Resource Management** > **Keys and Endpoint**.
2. Kattints a **Show Keys** gombra. Itt látszik a **KEY 1** és a **KEY 2**.
3. Másold ki a **KEY 1** vagy a **KEY 2** értékét. Próbához a KEY 2 kényelmes: utána ezt lehet rotálni, a KEY 1-et használó más kliens közben megy tovább.
4. Nyisd meg az **OpenAI** fület. Másold ki a **Language APIs** végpontot. Ez a forma: `https://<resource>.openai.azure.com/`. A Cursor **Base URL** mezőjébe a host kerül: `https://<resource>.openai.azure.com`.
5. A **Foundry** fül projektvégpontja (`https://<erőforrás>.services.ai.azure.com`) a Foundry saját klienseihez kell. A Cursor Base URL-jébe az OpenAI host kell.
6. A Foundry portal **Kezdőlapján** ugyanez a kulcs egyetlen **Kulcs** mezőben jelenik meg. A Cursorba a portál **KEY 1** vagy **KEY 2** értékét illeszd. Ha a Foundry az **Azure OpenAI-végpontot** `/openai/v1` végződéssel mutatja, a Cursor **Base URL** mezőjébe akkor is csak a host kerül.
7. A kulcsot ne tedd gitbe, chatbe vagy képernyőképre. Csak a Cursor beállításaiba illeszd.
8. A két kulcs a rotálást szolgálja: állítsd át a Cursort a másik kulcsra, majd regeneráld a régit (**Regenerate Key1** / **Regenerate Key2**).

A kulcs a teljes Foundry erőforráshoz hozzáférést ad. A hívás a Cursor szervereiről jön, ezért a tűzfalat a saját géped IP-címére szűkíteni nem lehet.

---

## 4. Kvóta és rate limit

A kvóta **átviteli korlát** (TPM / RPM). A havi költséget az 5. lépés fogja meg. A kvóta a subscriptionön modell és deployment típus szerint van kiosztva. Telepítéskor a deployment megkapja a TPM-jét, ez lesz a percenkénti tokenlimit. A limit elérésekor a további kérések **HTTP 429**-cel térnek vissza, amíg a kapacitás fel nem szabadul.

1. Foundry portal > **Kezelés** > **Quota** (kvóta).
2. **Token per minute** fül: nézd meg a deploymenthez rendelt TPM-et és a szabad kvótát.
3. Ha a Cursor `Rate Limit Exceeded` hibát ad, emeld a deployment TPM-jét, vagy csoportosíts át kvótát egy másik, azonos modellű deploymentről.
4. Ha a subscription kvótája elfogyott: **Request quota**. A kérelem elbírálásra kerül. Free tier (Tier 0) subscription kvótaemelésre a feltételek szerint nem jogosult.
5. A kvótaváltozás érvényesülése akár ~15 percet is késhet.

A kvóta megtekintéséhez **Cognitive Services Usages Reader** kell subscription szinten. A kvóta szerkesztéséhez **Cognitive Services Contributor** és Usages Reader. Emelés kéréséhez **Owner** vagy **Contributor** a subscriptionön.

---

## 5. Költségkontroll

A Foundry modellek használata az Azure előfizetésen jelenik meg, tokenenként. A Cost Management adatai **8–24 órával** a használat után látszanak.

1. Azure Portal > **Cost Management** > **Budgets** > hozz létre havi budgetet a resource groupra vagy a Foundry erőforrásra.
2. Állíts be riasztási küszöböket (pl. 80% és 100%), és adj meg e-mail címet.
3. A Cost Management budget riasztást küld. A kérések ettől tovább futnak.
4. Foundry portal > **Kezelés** > **Cost** > **Cost Control** (preview): spending vagy token budget, **Send alert** és **Block usage** küszöbbel. A Block a kéréseket megállítja. A preview feltételei és a támogatott modellek (GPT és o-series) változhatnak; a Cost Management mellett ezt is ellenőrizd.
5. A Foundry cost control változása akár ~15 percet késhet. A cost control saját számlálója preview alatt a számlától kis mértékben eltérhet.

Költség megtekintéséhez **Cost Management Reader**. Budget létrehozásához **Cost Management Contributor** vagy **Contributor**.

A költség három rétegben kezelhető:

| Réteg                          | Mit fog meg          | Megjegyzés                                      |
| ------------------------------ | -------------------- | ----------------------------------------------- |
| TPM / kvóta                    | Percenkénti terhelés | 429, ha a deployment limitje elfogy             |
| Cost Management budget         | Havi költség         | Riaszt, 8–24 óra késéssel                       |
| Foundry cost control (preview) | Spending vagy token  | Block usage küszöbbel a kéréseket is megállítja |

---

## 6. Beállítás a Cursorban

1. **Cursor Settings > Models**.
2. Keresd az **Azure OpenAI** részt (API Keys).
3. Töltsd ki a három mezőt:
   - **Base URL:** `https://<resource>.openai.azure.com`
   - **Deployment Name:** `azure-<model>-<purpose>`
   - **API Key:** a portál **KEY 1** vagy **KEY 2** értéke
4. Kapcsold be az **Azure OpenAI** / **Use Azure OpenAI** kapcsolót.
5. A megerősítő ablakban kattints az **Enable Azure OpenAI API Key** gombra. Ez a mentés.
6. A **Models** oldalon nyisd meg a **More models** részt, majd válaszd az **Add Custom Model** lehetőséget. Ettől fog megjelenni a saját modell a listában.
7. Add hozzá pontosan ugyanazt az egyedi nevet, amelyet a Foundryban deployment névként megadtál: `azure-<model>-<purpose>`. Engedélyezd a modellt.
8. Új chatben a modellválasztóból válaszd ki az `azure-<model>-<purpose>` custom modellt, majd küldj egy rövid kérést. A **Composer**, a Cursor **Grok** modelljei és az **Auto** a saját Azure-kulcsot nem használják. Composer vagy Grok mellett a kérés hibája: *"This model does not support custom API keys"*.
9. Egyszerre egy deployment él. Modellváltáshoz írd át a **Deployment Name** mezőt, mentsd, frissítsd a custom model nevét, majd válaszd ki az új modellt egy új chatben.

Ha a kapcsoló üres Base URL-lel van bekapcsolva, a többi modell is hibázhat. Előbb töltsd ki a mezőket, utána kapcsold be.

---

## 7. Ellenőrzés

1. Először a Foundry portal: **Modellek** > **Üzembe helyezések** > a deployment megnyitása, rövid kérés. Ha ügynökjogot kér, a 2. lépés Foundry-felhasználó része.
2. Új chat a Cursorban, GPT modell kiválasztva (ne Composer, Grok vagy Auto), rövid kérés.
3. Foundry / Azure Monitor: a deployment metrikáin megjelenik a kérés. A metrika néhány percet késhet. A 401 és 404 válaszok gyakran nem jelennek meg a metrikában.
4. **Cursor dashboard > Usage:** egyéni csomagon a kérés a Cursor kereten kívül marad.
5. **Cost Management:** a költség 8–24 óra múlva jelenik meg. Az aznapi ellenőrzéshez a Monitor metrika a mérvadó.
6. Ha a Cursor válaszol, és a Foundry metrikán nincs forgalom, a Cursor a saját készletét használta: ellenőrizd a kapcsolót, a Base URL-t, a deployment nevet, és a kiválasztott GPT modellt.

---

## 8. Hibaelhárítás

| Tünet                                                       | Valószínű ok                                                                                     | Teendő                                                                                              |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| Network Error / nem éri el a providert                      | Rossz vagy nem mentett Base URL; Foundry projektvégpont; private endpoint vagy Selected networks | 0., 1. és 3. lépés: `https://<erőforrás>.openai.azure.com`, nyilvános végpont, Settings újranyitása |
| "We're having trouble finding the resource you requested" / 404 | A Deployment Name a modell neve (pl. `<model>`), nem az üzembe helyezés neve (pl. `azure-<model>-<purpose>`), vagy a Base URL tartalmazza a `/openai/v1` útvonalat | Deployment Name: az **Üzembe helyezések** lista neve. Base URL: `https://<resource>.openai.azure.com` |
| "Nincs engedélye ügynökök létrehozására ebben a projektben" | Hiányzik a Foundry User (Foundry-felhasználó) szerepkör                                          | 2. lépés: Foundry-felhasználó hozzárendelése                                                        |
| 401 / érvénytelen kulcs                                     | Rossz vagy rotált kulcs                                                                          | 3. lépés                                                                                            |
| 403 "Access denied due to Virtual Network/Firewall rules"   | Tűzfal vagy private endpoint                                                                     | 1. lépés: a Cursor szervereinek el kell érniük a végpontot                                          |
| "User Provided API Key Rate Limit Exceeded" / 429           | Alacsony TPM a deploymenten                                                                      | 4. lépés                                                                                            |
| "Budget exceeded for cost control" / 429                    | Foundry cost control elérte a Block küszöböt                                                     | 5. lépés                                                                                            |
| A beállítás mentése után a kérés hibázik                    | A kapcsoló bekapcsolása előtt a mezők hiányosak, vagy a Settings nem mentette az értékeket       | 6. lépés: mezők kitöltése, kapcsoló be, Settings újranyitása                                        |
| A modellválasztóban csak Auto és Upgrade                    | Free Cursor csomag                                                                               | Fizetős csomag kell a BYOK-hoz                                                                      |
| "This model does not support custom API keys"               | A chatben Composer, Cursor Grok, vagy más Cursor-hosted modell van kiválasztva, miközben az Azure OpenAI be van kapcsolva | Ez a kapcsoló globális override. A chatben GPT modell választása, vagy a **Use Azure OpenAI** kapcsoló kikapcsolása; a kulcs megmarad |
| A Foundry deployment válaszol, a Cursor nem                 | Base URL útvonallal, projektvégpont, vagy a Settings nem mentette az értékeket                   | 3. és 6. lépés                                                                                      |
| Reasoning modell, tool hívás, 400                           | A modell a Cursor Chat Completions kérését elutasítja                                            | Másik Azure OpenAI chat modell, vagy a Cursor aktuális BYOK feltételei                              |
| Claude deployment                                           | A Cursor Azure mezője Azure OpenAI Chat Completions útvonalat használ                            | Azure OpenAI modell a Foundry erőforráson                                                           |

---

## Források

- Cursor BYOK: <https://cursor.com/docs/settings/api-keys>
- Cursor Azure Base URL (staff): <https://forum.cursor.com/t/using-azure-openai-api-key/162214>
- Foundry erőforrás létrehozása: <https://learn.microsoft.com/azure/ai-services/multi-service-resource>
- Foundry projekt és modell: <https://learn.microsoft.com/azure/foundry/tutorials/quickstart-create-foundry-resources>
- Modell telepítése: <https://learn.microsoft.com/azure/foundry/foundry-models/how-to/deploy-foundry-models>
- Foundry RBAC: <https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry>
- Végpontok: <https://learn.microsoft.com/azure/foundry/foundry-models/concepts/endpoints>
- Hálózat: <https://learn.microsoft.com/azure/ai-services/cognitive-services-virtual-networks>
- Kvóta: <https://learn.microsoft.com/azure/foundry/how-to/quota>
- Költségek: <https://learn.microsoft.com/azure/foundry/how-to/analyze-costs-cost-management>
- Foundry cost controls (preview): <https://learn.microsoft.com/azure/foundry/concepts/cost-controls>
