# Cursor – AWS Bedrock integráció

Cél: a Cursorban Amazon Bedrock modelleket használni a saját AWS fiók hozzáférési kulcsával (BYOK), egyéni Cursor csomagon.

A felületek feliratai verziónként változhatnak. Egyéni csomagon a Cursor az IDE **AWS Bedrock** részében **Access Key ID** és **Secret Access Key** mezőket vár.

## Tartalomjegyzék

- [0. Amit érdemes előre tudni](#0-amit-érdemes-előre-tudni)
- [1. AWS fiók és régió előkészítése](#1-aws-fiók-és-régió-előkészítése)
- [2. Modell hozzáférés](#2-modell-hozzáférés)
- [3. Hitelesítés a Cursorhoz](#3-hitelesítés-a-cursorhoz)
  - [Policy létrehozása](#policy-létrehozása)
  - [Hozzáférési kulcs](#hozzáférési-kulcs)
- [4. Kvóta és rate limit](#4-kvóta-és-rate-limit)
- [5. Költségkontroll](#5-költségkontroll)
- [6. Beállítás a Cursorban](#6-beállítás-a-cursorban)
- [7. Ellenőrzés](#7-ellenőrzés)
- [8. Hibaelhárítás](#8-hibaelhárítás)
- [Források](#források)

---

## 0. Amit érdemes előre tudni

- A Cursor **AWS Bedrock** mezője **IAM hozzáférési kulcsot** vár: **Access Key ID** és **Secret Access Key**. Az Amazon Bedrock konzol **API keys** oldalán generált Bedrock API-kulcs ettől külön hitelesítő adat. A Cursor egyéni BYOK útmutatója az AWS hozzáférési kulcsot dokumentálja.
- Az IDE **AWS Bedrock** részében **Access Key ID**, **Secret Access Key**, **Region** és **Test Model** mezők vannak. A **Test Model** mezőbe létező **inference profile ID** kell, például `eu.amazon.nova-2-lite-v1:0`. Az inference profile ID a **régi Bedrock konzolon** látható. AWS profil, IAM Identity Center (SSO) és session token mező nincs. Ideiglenes SSO-kulcsokkal a hívás `The security token included in the request is invalid` hibával állhat le.
- A kérések a **Cursor szerverein** mennek át. A Cursor a Bedrock nyilvános regionális végpontját hívja. VPC endpoint vagy PrivateLink a Cursor szervereit kizárja. A hozzáférési kulcsra **ne állíts be IP-korlátozást** a saját géped címére.
- Ha a kulcs, a régió és a Test Model rendben van, a bekapcsolás után a modellválasztóban megjelennek az elérhető Bedrock modellek. A választóban a nyers Bedrock ID kell. A szokásos modellnév és az **Auto** a Cursor saját készletén marad.
- Az **AWS Bedrock** kapcsoló globális override, ugyanúgy, mint az Azure OpenAI kapcsoló: bekapcsolása után a nem AWS-es modellek, például a Composer, a Grok és az Auto, hibát adnak. Ilyenkor a chatben Bedrock ID-t válassz, vagy kapcsold ki a kapcsolót. A kulcs a kikapcsolás után megmarad.
- A választóban megjelenő Bedrock modell még nem jelenti, hogy a fiók meghívhatja. Ha account szinten nincs jog, vagy a modell nincs aktiválva, a Cursor 400-as hibát ad.
- A BYOK **fizetős Cursor csomagot** igényel (Pro vagy magasabb). Free csomagon a modellválasztó zárolt.
- A saját kulcs a **chat és az Agent** kéréseire vonatkozik. A Tab kiegészítés a Cursor saját modelljét használja.
- A Bedrock számlázása **használatarányos** (tokenenként), az AWS fiókon. On-demand inference a Cursorhoz a szokásos út. A Provisioned Throughput óránként számláz, forgalomtól függetlenül.
- Egyéni Cursor csomagon a saját kulcsos kérések a szolgáltatót terhelik, és a Cursor kereten kívül maradnak.
- A Cursor Zero Data Retention szabályzata a saját kulcsos kérésekre nem vonatkozik. Az adatkezelés az AWS / Bedrock feltételeit követi.

---

## 1. AWS fiók és régió előkészítése

Dedikált IAM felhasználót használj, hogy a kulcs, a kvóta és a költség elkülönüljön a többi AWS munkától.

1. AWS Console > jelentkezz be olyan identitással, amely IAM felhasználót és policy-t tud létrehozni. A root felhasználó hozzáférési kulcsát ne használd.
2. Válassz olyan **régiót**, ahonnan a Test Model inference profile hívható. EU profilhoz EU régió kell. A kipróbált régiók: `eu-north-1` és `eu-central-1`.
3. Nyisd meg az **Amazon Bedrock** konzolt ugyanebben a régióban.
4. Ellenőrizd, hogy a fiókon van érvényes fizetési mód. A Marketplace-en keresztül értékesített modellek első használatához ez kell.
5. Hálózat: a Cursor BYOK-hoz a Bedrock nyilvános végpontjának elérhetőnek kell lennie a Cursor szerverei felől.

Szükséges jog a beállításhoz: IAM felhasználó és policy létrehozása, Bedrock modell meghívása, és az első Marketplace-modellhez `aws-marketplace:Subscribe`, `aws-marketplace:Unsubscribe`, `aws-marketplace:ViewSubscriptions`. Billing budgethez Cost Management jog kell (5. lépés).

---

## 2. Modell hozzáférés

Kereskedelmi AWS régiókban a **Model access** oldal helyét a **Model catalog** vette át. A legtöbb modell az első meghíváskor aktiválódik a fiókban.

1. Amazon Bedrock konzol > **Model catalog**.
2. Nyisd meg a használni kívánt chat modellt. A Test Modelhez olyan modell kell, amelynek van inference profile ID-ja. Példa: **Nova 2 Lite**.
3. Anthropic modelleknél, a Claude Opus 4.7 előtti modelleknél, töltsd ki a **First Time Use** űrlapot, ha a fiók még nem tette meg. Az űrlap webes URL-t kér; egyéni fejlesztőnél GitHub-profil vagy projektoldal is megadható.
4. **Open in Playground** > küldj egy rövid kérést. Ez indítja a fiókszintű aktiválást. Az első Marketplace-előfizetés akár ~15 percig tarthat. Hiányzó Marketplace-jog vagy fizetési mód után a későbbi hívások `AccessDeniedException` hibát adnak.
5. Ha a playground sem válaszol, a Cursor sem fog.
6. Az inference profile ID a **régi Bedrock konzolon** látható. Nyisd meg a régi konzolt, bal oldali menü > **Cross-Region inference**, és másold ki a profil ID-t. EU régióhoz például `eu.amazon.nova-2-lite-v1:0`. US régióhoz `us.`, APAC-nál `apac.`, Kanadánál `ca.`. A Cursor **Test Model** mezőjébe ez a profil ID kell.

Az első meghíváshoz a hívó identitásnak Marketplace-joga kell, ha a modell Marketplace-termék. Az aktiválás után a meghíváshoz ez a Marketplace-jog már nem kell. Amazon, DeepSeek, Google, Meta, Mistral, Moonshot AI és több más szolgáltató modellje nem Marketplace-termék.

Ha a modell a régióban támogatott, az aktiválás kész, és a hívás mégis `AccessDeniedException`, a fióknak további, fiókszintű hozzáférésre lehet szüksége. Ezt az AWS Sales tudja megadni.

---

## 3. Hitelesítés a Cursorhoz

Egyéni csomagon a Cursor IAM hozzáférési kulcsot vár. Hozd létre a `<cursor-bedrock-policy>` customer managed policy-t. A felhasználó minden foundation modelt és inference profile-t meghívhat:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "BedrockInvokeAllModels",
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream"
      ],
      "Resource": [
        "arn:aws:bedrock:*::foundation-model/*",
        "arn:aws:bedrock:*:*:inference-profile/*",
        "arn:aws:bedrock:*:*:application-inference-profile/*"
      ]
    },
    {
      "Sid": "BedrockInferenceProfiles",
      "Effect": "Allow",
      "Action": [
        "bedrock:GetInferenceProfile",
        "bedrock:ListInferenceProfiles"
      ],
      "Resource": "*"
    },
    {
      "Sid": "MarketplaceFirstActivation",
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:Subscribe",
        "aws-marketplace:Unsubscribe",
        "aws-marketplace:ViewSubscriptions"
      ],
      "Resource": "*"
    }
  ]
}
```

Az inference profile ARN-ben a fiókazonosító kell (`:*:`). A foundation model ARN-ben a fiók helyén üres rész van (`::`). A profil meghívása mindkét ARN-t ellenőrzi. A `foundation-model/*` a közvetlen modell ID-kat fedi. Az `inference-profile/*` a régióelőtagos profilokat fedi, például `eu.amazon.nova-2-lite-v1:0`.

A Cursor chat streaminget használ, ezért az `InvokeModelWithResponseStream` is kell. A `Converse` hívást a `bedrock:InvokeModel` jog fedi. A Marketplace jog az első, Marketplace-es modellaktiváláshoz kell.

### Policy létrehozása

1. Nyisd meg az IAM konzolt: [https://console.aws.amazon.com/iam/](https://console.aws.amazon.com/iam/).
2. Bal oldali menü > **Policies**.
3. **Create policy**.
4. **Policy editor** > válaszd a **JSON** nézetet.
5. Töröld a szerkesztő tartalmát, és illeszd be a fenti JSON-t.
6. Javítsd a validálás hibáit, majd **Next**.
7. **Policy name:** `<cursor-bedrock-policy>`.
8. **Create policy**.

A policy ezután csatolható a felhasználóhoz.

### Hozzáférési kulcs

Hosszú élettartamú IAM user access key. A Cursor ezt a kulcspárt küldi a saját szervereire minden kéréssel. Dedikált IAM felhasználót használj, a `<cursor-bedrock-policy>` joggal.

1. Hozd létre a policy-t a fenti **Policy létrehozása** lépésekkel, ha még nincs meg.
2. IAM konzol > **Users** > **Create user**.
3. Név: `<cursor-bedrock-user>`. Konzoljelszót ne adj neki.
4. Jogosultság: **Attach policies directly** > csatold a `<cursor-bedrock-policy>` policy-t.
5. A felhasználó > **Security credentials** > **Create access key**.
6. Use case: **Other** > **Next** > **Create access key**.
7. Másold ki az **Access key ID** és a **Secret access key** értékét. A secretet a konzol később nem mutatja újra. Töltsd le a `.csv` fájlt, és tedd biztonságos helyre.
8. A kulcsot ne tedd gitbe, chatbe vagy képernyőképre. Csak a Cursor beállításaiba illeszd.
9. Egy IAM felhasználónak legfeljebb két access key-je lehet. Rotálás: hozd létre a másodikat, állítsd át a Cursort, majd deaktiváld és töröld a régit.

A hozzáférési kulcs a felhasználó összes jogát viszi. Ezért maradjon a policy a Bedrock invoke műveleteknél.

---

## 4. Kvóta és rate limit

A kvóta **átviteli korlát** (TPM / RPM), fiókonként, régiónként és modellenként. A havi költséget az 5. lépés fogja meg. A `bedrock-runtime` végponton a bemeneti és a kimeneti token együtt számít. A limit elérésekor a további kérések throttlinggal térnek vissza (`ThrottlingException`, a Cursorban gyakran 429 / rate limit).

A Cursor Agent első kérése nagy promptot visz, és minden tool lépés újra elküldi a beszélgetést. Alacsony TPM mellett ez gyorsan eléri a kvótát.

1. AWS Console > **Service Quotas** > **Amazon Bedrock**.
2. Keresd a használt modell **On-demand InvokeModel tokens per minute** kvótáját. Cross-region profilnál a **Cross-Region InvokeModel tokens per minute** a mérvadó.
3. Nézd meg a fiókra érvényes értéket. Az alapértelmezett lista és a fiók saját kvótája eltérhet.
4. Ha a Cursor rate limit hibát ad, kérj emelést a Service Quotas oldalon, ha a kvóta adjustable. A kérelem elbírálásra kerül, automatikusan nem teljesül. Legacy vagy Deprecated modellre emelés nem jár.
5. Cross-region inference profile nagyobb átvitelt ad, mert a kérés a földrajzi profil régiói között oszlik el. Ehhez a Cursorban a profil ID kell (`us.` / `eu.` / `apac.` / `ca.` előtaggal).

A kvóta megtekintéséhez Service Quotas olvasási jog kell. Emelés kéréséhez a kvóta módosításához szükséges jog.

---

## 5. Költségkontroll

A Bedrock modellek használata az AWS fiókon jelenik meg, tokenenként. A Cost Explorer adatai jellemzően órákkal a használat után látszanak. Az **AI cost budget** a tokenáras inferenciát perceken belül követi.

1. AWS Console > **Billing and Cost Management** > **Budgets** > **Create budget**.
2. Havi költségvetés a fiókra, Amazon Bedrock szűrővel, ha a konzol ezt felajánlja. Állíts be riasztási küszöböket (pl. 80% és 100%), és adj meg e-mail címet.
3. A klasszikus Budget riasztást küld. A kérések ettől tovább futnak.
4. **AI cost budget:** **Create budget** > **Customize (advanced)** > **AI cost budget**. Szolgáltatás: **Bedrock: Inference Model (Token)**. Ez a tokenáras inferenciát követi, a Provisioned Throughput és a Guardrails költségét nem.
5. Cost Explorer: a Bedrock költség modell, szolgáltató és inference type szerint is bontható, ahol a product attribute dimenzió elérhető.

Költség megtekintéséhez Billing / Cost Explorer olvasási jog. Budget létrehozásához Budgets írási jog.

A költség három rétegben kezelhető:

| Réteg | Mit fog meg | Megjegyzés |
| --- | --- | --- |
| TPM / RPM kvóta | Percenkénti terhelés | Throttling, ha a modell limitje elfogy |
| AWS Budgets / Cost Explorer | Havi költség | Riaszt, késleltetett számlaadattal |
| AI cost budget | Tokenáras Bedrock költség | Perceken belül követ és riaszt |

---

## 6. Beállítás a Cursorban

1. **Cursor Settings > Models**.
2. Keresd az **AWS Bedrock** részt.
3. Töltsd ki a mezőket:
   - **Access Key ID:** a 3. lépés access key ID-ja
   - **Secret Access Key:** a secret access key
   - **Region:** olyan régió, ahonnan a Test Model profil hívható. EU profilhoz például `eu-north-1` vagy `eu-central-1`.
   - **Test Model:** létező inference profile ID a régi Bedrock konzolról, például `eu.amazon.nova-2-lite-v1:0`
4. Kapcsold be az **AWS Bedrock** kapcsolót.
5. A megerősítő ablakban kattints az **Enable AWS Bedrock API Key** gombra. Ez a mentés.
6. Ha a bejelentkezési adatok jók, a modellválasztóban megjelennek az elérhető Bedrock modellek.
7. Új chatben válassz ki egy Bedrock ID-t, majd küldj egy rövid kérést. A **Composer**, a Cursor **Grok** modelljei és az **Auto** a saját AWS-kulcsot nem használják. Ilyenkor a kérés hibát ad.
8. Modellváltáshoz a választóban másik Bedrock ID-t válassz. A **Region** előtagja egyezzen a választott profiléval.

Ha a kapcsoló üres kulcsmezőkkel van bekapcsolva, a Bedrock kérések hibáznak. Előbb töltsd ki a mezőket, utána kapcsold be.

A választóban megjelenő modellhez AWS oldalon is kell jog. Account szintű hiányzó hozzáférésnél a Cursor 400-as hibát ad.

---

## 7. Ellenőrzés

1. Először a Bedrock playground: **Model catalog** > a modell > rövid kérés. Ha ez sem megy, a 2. lépés.
2. Új chat a Cursorban, Bedrock ID kiválasztva (ne Composer, Grok vagy Auto), rövid kérés.
3. CloudWatch > **Metrics** > **AWS/Bedrock** namespace: az **InputTokenCount** és **OutputTokenCount** metrikán megjelenik a kérés. A metrika néhány percet késhet, és csak akkor látszik, ha már volt forgalom. A throttling az **InvocationThrottles** soron látszik.
4. **Cursor dashboard > Usage:** a kérés a Cursor kereten kívül marad, User API Key jelleggel. A modellköltség a Cursorban közel nulla; a tényleges díj az AWS számlán van.
5. **Cost Explorer** / **AI cost budget:** a költség a számla feldolgozása után jelenik meg. Az aznapi ellenőrzéshez a CloudWatch metrika a mérvadó.
6. Ha a Cursor válaszol, és a CloudWatch `AWS/Bedrock` metrikán nincs forgalom, a Cursor a saját készletét használta: ellenőrizd a kapcsolót, a kiválasztott Bedrock ID-t és a régiót.

---

## 8. Hibaelhárítás

| Tünet | Valószínű ok | Teendő |
| --- | --- | --- |
| `The security token included in the request is invalid` | SSO / session token került az Access Key mezőkbe | 0. és 3. lépés: hosszú élettartamú IAM access key |
| 401 / érvénytelen kulcs | Rossz, deaktivált vagy rotált access key | 3. lépés |
| AccessDeniedException a playgroundon vagy a Cursorban | Modell nincs aktiválva, hiányzik a Marketplace-jog vagy az Anthropic FTU, vagy a policy nem lett csatolva | 2. és 3. lépés |
| 400 a Cursorban egy megjelenő Bedrock modellnél | A modell a választóban látszik, AWS account szinten viszont nincs hozzáférés | 2. lépés: playground, modellaktiválás, fiókszintű jog |
| Model not found / rossz modell ID | A Test Model nem létező inference profile ID, vagy az előtag nem egyezik a régióval | 2. és 6. lépés: a régi Bedrock konzol **Cross-Region inference** listája, például `eu.amazon.nova-2-lite-v1:0` |
| Az inference profile ID nem látszik a konzolon | Az új Bedrock konzol van nyitva | Régi Bedrock konzol > **Cross-Region inference** |
| Region error | A profil a választott régióból nem hívható | 1. és 6. lépés |
| "Selected model is not supported by bedrock" | A Test Model vagy a választott ID nem a Cursor által várt Bedrock inference profile, például in-region ID profil nélkül | 6. lépés: létező inference profile ID |
| Nem AWS-es modell hibája, például "This model does not support custom API keys" | A chatben Composer, Cursor Grok, Auto, vagy más Cursor-hosted modell van kiválasztva, miközben az AWS Bedrock be van kapcsolva | A chatben Bedrock ID választása, vagy az **AWS Bedrock** kapcsoló kikapcsolása; a kulcs megmarad |
| A Cursor válaszol, a CloudWatch Bedrock metrika üres | Szokásos modellnév vagy Auto volt kiválasztva | 6. és 7. lépés |
| Rate Limit Exceeded / ThrottlingException / 429 | Alacsony TPM a modell kvótáján | 4. lépés |
| A kérés AccessDenied, és a policy Invoke joga megvan | A policy nincs a felhasználóhoz csatolva, vagy a Bedrock végpont nem érhető el nyilvánosan | 0. és 3. lépés |
| A modellválasztóban csak Auto és Upgrade | Free Cursor csomag | Fizetős csomag kell a BYOK-hoz |

---

## Források

- Cursor BYOK: <https://cursor.com/docs/settings/api-keys>
- Cursor AWS Bedrock: <https://cursor.com/docs/customizing/aws-bedrock>
- Bedrock modell hozzáférés: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html>
- Nova 2 Lite model card: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-2-lite.html>
- Inference profile megtekintése: <https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-view.html>
- Bedrock inference előfeltételek: <https://docs.aws.amazon.com/bedrock/latest/userguide/inference-prereq.html>
- Inference profile előfeltételek: <https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-prereq.html>
- Cross-region inference: <https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html>
- Bedrock kvóták: <https://docs.aws.amazon.com/bedrock/latest/userguide/quotas.html>
- Runtime kvóták: <https://docs.aws.amazon.com/bedrock/latest/userguide/quotas-runtime.html>
- IAM policy létrehozása: <https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_create-console.html>
- IAM access key: <https://docs.aws.amazon.com/IAM/latest/UserGuide/access-keys-admin-managed.html>
- Bedrock költségkövetés: <https://docs.aws.amazon.com/bedrock/latest/userguide/cost-management.html>
- AI cost budget: <https://docs.aws.amazon.com/cost-management/latest/userguide/create-ai-cost-budget.html>
- CloudWatch runtime metrikák: <https://docs.aws.amazon.com/bedrock/latest/userguide/monitoring-runtime-metrics.html>
- Bedrock API keys: <https://docs.aws.amazon.com/bedrock/latest/userguide/api-keys-how.html>
