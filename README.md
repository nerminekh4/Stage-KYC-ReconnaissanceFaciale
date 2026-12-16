# Stage KYC — vérifier qu'une image est bien une pièce d'identité

Stage de développement IA chez **TALYS** (été 2025).

L'application KYC de l'entreprise comparait déjà le selfie d'un utilisateur avec la photo qu'il envoyait (via Face++). Mais **rien ne vérifiait que cette photo était une vraie pièce d'identité** : n'importe quelle image passait. Ce dépôt contient la brique que j'ai développée pour combler ce trou : lire le document, reconnaître son type et en extraire les informations utiles.

> Le front Angular et la comparaison faciale font partie de l'application de l'entreprise et ne sont pas publiés ici. Ce dépôt contient l'API de lecture des documents, le workflow n8n et le schéma de la base.

## Le flux

```mermaid
flowchart LR
    U[Utilisateur<br/>envoie sa pièce d'identité] --> F[Application KYC<br/>front Angular]
    F -->|image en base64| API[API Flask<br/>/api/validate-document-ocr]
    subgraph API_OCR [backend/document_validation_api.py]
        direction LR
        P[Prétraitement<br/>gris · CLAHE · débruitage] --> O[OCR EasyOCR<br/>français + anglais]
        O --> T[Type de document<br/>motifs reconnus]
        O --> X[Extraction<br/>nom · prénom · naissance · numéro]
    end
    API --> P
    T & X --> R[Réponse JSON<br/>valide ? type · confiance · champs]
    R --> F
    F --> DB[(PostgreSQL<br/>kyc_verifications)]
    F -.->|autre voie| N[Workflow n8n<br/>webhook → GPT-4 Vision → accepté / refusé]
```

## Ce que fait l'API

`backend/document_validation_api.py` est un serveur Flask (port 5001) :

1. **Décode** l'image reçue en base64.
2. **La prépare pour l'OCR** : passage en niveaux de gris, égalisation locale du contraste (CLAHE), puis débruitage (`fastNlMeansDenoising`). Une photo prise au téléphone, de nuit ou de biais, se lit beaucoup mieux après ces étapes.
3. **Lit le texte** avec EasyOCR (français et anglais).
4. **Reconnaît le type de document** en cherchant des motifs connus dans le texte lu :
   - carte nationale d'identité française ;
   - passeport, français ou tunisien (mentions de la République, ligne `P<FRA` / `P<TUN`…) ;
   - permis de conduire.
5. **Extrait les champs** quand ils sont présents : nom, prénom, date de naissance (remise au format `AAAA-MM-JJ`) et numéro du document.
6. **Rend un verdict** : le document est jugé valide si son type est reconnu avec une confiance suffisante. Chaque champ extrait augmente la confiance, et les erreurs sont listées en clair (image illisible, type non reconnu…).

### Exemple de requête

```bash
# avec un spécimen ou une image de test, jamais une vraie pièce d'identité
IMG=$(base64 -w0 specimen.jpg)        # macOS : base64 -i specimen.jpg
curl -s -X POST http://localhost:5001/api/validate-document-ocr \
     -H "Content-Type: application/json" \
     -d "{\"image\": \"$IMG\"}"
```

### Format de la réponse

| Champ | Type | Contenu |
|---|---|---|
| `isValidDocument` | booléen | `true` si le type est reconnu avec une confiance suffisante |
| `documentType` | texte | `carte_identite`, `passeport`, `permis_conduire`, `inconnu`, `illisible` ou `erreur` |
| `confidence` | nombre (0–100) | part des motifs trouvés, augmentée par les champs extraits |
| `extractedData` | objet ou `null` | `nom`, `prenom`, `date_naissance`, `numero_id` (ceux qui ont été trouvés) |
| `errors` | liste ou `null` | raisons d'un refus, en français |
| `debugInfo` | objet | longueur du texte lu, nombre de blocs OCR |

`GET /api/health` répond `{"status": "OK", ...}` pour vérifier que le service tourne.

## Le workflow n8n

`backend/n8n-workflow.json` est un second chemin, à importer dans n8n : un **webhook** `POST /kyc-verification` reçoit le prénom, le nom, l'adresse et l'image. Un nœud construit la consigne, **GPT-4 Vision** compare l'image aux informations saisies, et un dernier nœud traduit la réponse en `accepted` ou `rejected`. Le workflow est livré désactivé, et la clé OpenAI est à configurer dans n8n.

## La base

`database/init.sql` crée la table `kyc_verifications` (PostgreSQL) : nom, prénom, date de naissance, statut, commentaire et date de création de chaque vérification.

## Lancer le projet

```bash
# API OCR (Python 3.10 ou 3.11 conseillé pour ces versions de dépendances)
cd backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python document_validation_api.py      # http://localhost:5001

# n8n en local (facultatif), puis importer backend/n8n-workflow.json
npm install
npx n8n
```

Au premier lancement, EasyOCR télécharge ses modèles de détection et de reconnaissance.

`main.py` est un petit script de test : il affiche une image et la liste brute des textes lus par EasyOCR, avec leur score.

## Organisation

```
backend/
  document_validation_api.py   API Flask : prétraitement, OCR, type, extraction
  n8n-workflow.json            workflow n8n : webhook → GPT-4 Vision → statut
  requirements.txt
database/
  init.sql                     table kyc_verifications
main.py                        script de test de l'OCR sur une image
package.json                   n8n pour un lancement local
```

## Pile technique

Python · Flask · OpenCV (CLAHE, débruitage) · EasyOCR · n8n · GPT-4 Vision · PostgreSQL

## Ce que ça m'a appris

- Sur un projet de vision, une grande partie du travail se joue **avant le modèle** : si l'image est mauvaise, l'OCR ne rattrape rien.
- Un système qui décide à la place de quelqu'un doit savoir dire « je ne suis pas sûr ». Une confiance faible renvoie des erreurs explicites, plutôt qu'un oui ou un non à l'aveugle.

## Pistes d'amélioration

- Remplacer `gpt-4-vision-preview`, retiré par OpenAI, par un modèle de vision actuel dans le workflow n8n.
- Lire la bande MRZ des passeports avec un analyseur dédié plutôt qu'avec des expressions régulières.
- Désactiver le mode `debug` de Flask hors développement, et restreindre le CORS aux domaines de production.
- Ajouter des tests automatiques sur des spécimens officiels.
