# LAB-3-Observation-du-trafic-HTTP-S-Android-avec-Burp-Suite
**Auteur :** Zaynab Bellafrikh  
**Contexte :** 4ème année Ingénierie Cybersécurité & Réseaux (EMSI)  
**Environnement :** Machine Physique (Hôte) & Émulateur Android Studio (Cible)

---

## 🛠️ Configuration du Laboratoire

- **Outil d'analyse :** Burp Suite Community Edition
- **Cible :** Émulateur Android (AVD) intégré à Android Studio
- **Proxy Host :** `10.0.2.2`
- **Proxy Port :** `8080`

---

### Étape 1 : Préparation de Burp Suite
L'outil est lancé en mode passif. L'interception est désactivée pour permettre la validation initiale de la connectivité sans bloquer les services système d'Android.

<img width="933" height="700" alt="Capture d&#39;écran 2026-02-21 225115" src="https://github.com/user-attachments/assets/21038a7d-bb18-4e59-8e5a-d080be16121c" />

*Figure 1 : Lancement de Burp Suite.*

<img width="943" height="704" alt="Capture d&#39;écran 2026-02-21 225218" src="https://github.com/user-attachments/assets/ea41f0cd-1ffb-4306-941c-39afa3aefc74" />

*Figure 2 : Lancement un projet dans Burp Suite.*

<img width="1919" height="1022" alt="Capture d&#39;écran 2026-02-21 225305" src="https://github.com/user-attachments/assets/52179eb1-f12d-41a8-b4f5-43c00afb2bc8" />

*Figure 3 : Interface de Burp Suite montrant l'onglet Proxy avec l'état "Intercept is off".*


### Étape 2 — Vérifier le Proxy Listener (adresse et port)
Le listener est configuré pour écouter sur toutes les interfaces réseau afin d'être visible par l'interface virtuelle de l'émulateur.

<img width="1462" height="924" alt="Capture d&#39;écran 2026-02-21 230357" src="https://github.com/user-attachments/assets/5a09d676-73c8-4e2f-a42b-4179a038f9b5" />

*Figure 4 : Paramétrage de l'interface d'écoute de Burp Suite.*

<img width="823" height="545" alt="Capture d&#39;écran 2026-02-21 233053" src="https://github.com/user-attachments/assets/3930497f-fa83-4089-810b-a7e2da39ffa3" />

*Figure 5 : Fenêtre des réglages Proxy montrant le listener actif (Running) sur le port 8080.*

<img width="422" height="153" alt="Capture d&#39;écran 2026-02-21 233137" src="https://github.com/user-attachments/assets/97a7a3ad-ea48-4638-80e5-6055ed79c2b5" />

*Figure 6 : Confirmation des modifications.*


### Étape 3 — Identifier l’adresse réseau de la machine hôte
Pour l'émulateur Android Studio, l'adresse de la passerelle vers la machine hôte est identifiée.

<img width="1468" height="745" alt="Capture d&#39;écran 2026-02-24 172004" src="https://github.com/user-attachments/assets/c1dfca55-2b72-43de-858a-36c58f671493" />

*Figure 7 : Terminal de la machine physique affichant l'adresse IPv4. Note : Dans l'émulateur, l'alias 10.0.2.2 est utilisé.*

### Étape 4 — Configurer le proxy côté Android Emulator

<img width="365" height="807" alt="Capture d&#39;écran 2026-02-21 233647" src="https://github.com/user-attachments/assets/ae7efcd9-b67d-4501-bbae-f6f0c6748d2a" />

*Figure 8 : Paramétrage du proxy manuel sur l'émulateur Android.*

### Étape 5 — Premier test : capturer du HTTP (validation de base)
Validation de la chaîne de capture en naviguant sur une page non sécurisée.

<img width="372" src="https://github.com/user-attachments/assets/7fe20fb9-796a-4001-b85c-06f356475453" />
<br>

*Figure 9 : Lancement de navigateur pour test.*
<br><br>

<img width="367" src="https://github.com/user-attachments/assets/3931116c-435a-4e10-a94e-944db4f9d091" />
<br>

*Figure 10 : Test de connectivité via le navigateur Chrome.*

<img width="1919" height="692" alt="Capture d&#39;écran 2026-02-24 172514" src="https://github.com/user-attachments/assets/1f2be233-1247-4984-8926-4aefc61279c0" />

*Figure 11 : Validation de l'interception et analyse du flux de données.*

### Étape 6 — Lire une requête comme un analyste (sans modification)
Examen des métadonnées contenues dans une requête spécifique pour identifier le client.

<img width="1912" height="548" alt="Capture d&#39;écran 2026-02-24 175537" src="https://github.com/user-attachments/assets/868fb785-3db0-4548-998d-8192975c25e0" />

*Figure 12 : Vue détaillée d'une requête montrant le User-Agent et les en-têtes HTTP via le panneau Inspector.*

<img width="727" height="774" alt="Capture d&#39;écran 2026-02-24 175728" src="https://github.com/user-attachments/assets/e2d3a758-de43-4e29-bdd7-84f3cdea5382" />

*Figure 13 : Le panneau Inspector de Burp Suite.*

### Étape 7 — Interception contrôlée (mode pédagogique)
Suspension d'une requête en temps réel pour démontrer le pouvoir d'interception du proxy.

<img width="1918" height="267" alt="Capture d&#39;écran 2026-02-24 175843" src="https://github.com/user-attachments/assets/12fe403c-2f78-4813-aaab-d73190a93c08" />

*Figure 14 : Validation de l'interception et analyse du flux de données.*

<img width="395" height="825" alt="Capture d&#39;écran 2026-02-24 175929" src="https://github.com/user-attachments/assets/a38301a5-8710-4169-a449-4bdd52a5cf40" />

*Figure 15 : Test de connectivité via le navigateur Chrome.*

<img width="1915" height="1017" alt="Capture d&#39;écran 2026-02-24 180016" src="https://github.com/user-attachments/assets/318a9db1-91dd-4e79-a985-fba026f4cae7" />
*Figure 16 : Requête bloquée dans l'onglet "Intercept".*

### Étape 8 — HTTPS en laboratoire : principe du certificat CA (sans contournement)
Identification du menu de sécurité Android nécessaire pour l'importation d'une autorité de confiance.

<img width="369" height="816" alt="Capture d&#39;écran 2026-02-24 181231" src="https://github.com/user-attachments/assets/4a999455-0682-4e9d-b17a-097cbb8d7b0b" />

*Figure 17 : Accès aux paramètres de chiffrement et d'identification.*

<img width="360" height="810" alt="Capture d&#39;écran 2026-02-24 181254" src="https://github.com/user-attachments/assets/6445a490-ef81-48f3-9406-e12883e30af0" />

*Figure 18 : Interface de gestion des certificats système et utilisateur.*

<img width="362" height="802" alt="Capture d&#39;écran 2026-02-24 181520" src="https://github.com/user-attachments/assets/a2a82c0a-9e6f-47fb-a166-3cfe01b66d75" />

*Figure 19 : Menu "Installer un certificat CA" dans les paramètres de l'émulateur Android.*


## Conclusion
Ce laboratoire a permis de confirmer :
1. La bonne configuration du routage réseau entre l'émulateur et l'hôte.
2. La capacité à lire et analyser des requêtes HTTP en clair.
3. L'importance des mécanismes de confiance (Certificats CA) pour l'analyse des flux chiffrés.
