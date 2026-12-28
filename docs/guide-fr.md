🌍 [Deutsch](guide-de.md) ∙ [English](guide-en.md) ∙ **Français** ∙ [Accueil](../README.md)

# Supprimer les pics de lag des CPL devolo Magic

Ce guide explique comment savoir si vos CPL provoquent vos micro-coupures, et comment les corriger en désactivant leur mode d'économie d'énergie.

> [!TIP]
> **Pressé ?** Ouvrez la page web de **chaque** boîtier, allez dans **Système > Gestion**, décochez **Mode d'économie d'énergie activé**, puis enregistrez. Le détail est à l'[étape 2](#étape-2--désactiver-léconomie-dénergie).

- [Ce guide est-il pour vous ?](#ce-guide-est-il-pour-vous-)
- [Modèles concernés](#modèles-concernés)
- [D'où vient le problème](#doù-vient-le-problème)
- [Étape 1 : mesurer avant de changer quoi que ce soit](#étape-1--mesurer-avant-de-changer-quoi-que-ce-soit)
- [Étape 2 : désactiver l'économie d'énergie](#étape-2--désactiver-léconomie-dénergie)
- [Étape 3 : mesurer à nouveau](#étape-3--mesurer-à-nouveau)
- [Nos résultats](#nos-résultats)
- [Toujours du lag ?](#toujours-du-lag-)
- [Ce qui n'a rien changé](#ce-qui-na-rien-changé)
- [Revenir en arrière](#revenir-en-arrière)
- [FAQ](#faq)
- [Sources](#sources)

## Ce guide est-il pour vous ?

Oui, si :

- votre PC ou votre console est relié à la box par des CPL devolo Magic ;
- votre jeu se fige ou affiche une icône de lag une fraction de seconde, encore et encore ;
- votre débit de téléchargement est bon.

Nous l'avons testé sur cette installation :

| Emplacement | Boîtier | Microprogramme |
|---|---|---|
| Côté box | devolo Magic 1 LAN 1-1 | 7.12.9.142 |
| Côté PC | devolo Magic 1 WiFi 2-1 | 6.0.1 |

Le jeu était Overwatch, sous Windows 10 avec une connexion fibre.

## Modèles concernés

Les manuels de ces modèles décrivent le même réglage, et presque tous préviennent que la latence peut en souffrir. Nous n'avons fait des mesures que sur deux modèles.

| Modèle | Statut | Économie d'énergie d'origine, selon le manuel |
|---|---|---|
| Magic 1 LAN 1-1 | ✅ Testé | [2018](https://www.avxperten.dk/files/179523/mmo_62343043_1542640444_7673_1294.pdf) : **activée**<br>[édition plus récente](https://manuals.plus/m/2632798a6e080abc1bd605b765d27009933d9c4baff962d655dcbccfb9fc1a7f) : **désactivée** |
| Magic 1 WiFi 2-1 | ✅ Testé | [2018](https://www.avxperten.dk/files/179519/mmo_62343046_1542618984_1914_27473.pdf) : pas clair¹<br>[2021](https://gzhls.at/blob/ldb/1/4/d/b/00d99cffc8207f0d111ad56a334b22cdbdc8.pdf) : **désactivée** |
| Magic 1 WiFi mini | 📖 D'après le manuel | [manuel](https://m.media-amazon.com/images/I/B1kAgo6H3qS.pdf) : **désactivée** |
| Magic 2 LAN 1-1 | 📖 D'après le manuel | [2018](https://asset.conrad.com/media10/add/160267/c1/-/de/001826344ML01/bedienungsanleitung-1826344-devolo-magic-2-lan-powerline-erweiterungsadapter-8255-ch-powerline-2400-mbits.pdf) : **activée**<br>[édition actuelle](https://www.devolo.de/media/ab/ba/ea/1753864023/Manual_devolo_Magic_2_LAN_DE_EN_FR_NL.pdf) : **désactivée** |
| Magic 2 LAN triple | 📖 D'après le manuel | [manuel](https://asset.conrad.com/media10/add/160267/c1/-/en/002150839ML00/upute-za-rukovanje-2150839-devolo-magic-2-lan-triple-starter-kit-powerline-pocetni-komplet-8517-eu-powerline-2400-mbits.pdf) : **désactivée** |
| Magic 2 LAN DINrail | 📖 D'après le manuel | [manuel](https://gzhls.at/blob/ldb/6/5/c/2/4c34171483691f74e40ce8256bcd869835ec.pdf) : **désactivée** |
| Magic 2 WiFi next | 📖 D'après le manuel | [manuel](https://www.devolo.pl/media/30/b3/76/1753864182/Manual_devolo_Magic_2_WiFi_next_DE_EN_FR_NL.pdf) : **désactivée** |
| Magic 2 WiFi 6 next | 📖 D'après le manuel | [manuel](https://www.devolo.de/media/fa/30/62/1779284429/devolo_Magic_2_WiFi_6_next_DE_EN_ES_FR_NL.pdf) : **désactivée** |
| Magic 2 WiFi 2-1 | 📖 D'après le manuel | [2018](https://images-eu.ssl-images-amazon.com/images/I/A1yG6-hfvDS.pdf) : pas clair¹<br>2021 : **désactivée** |

<sub>¹ Les manuels WiFi de 2018 appellent « PowerSave » le mode veille. Ils ne permettent donc pas de conclure.</sub>

Ne vous fiez pas au réglage d'origine : l'économie d'énergie était activée sur nos deux boîtiers. **Vérifiez toujours le vôtre**, même sur un Magic 2. Vous avez un modèle que nous n'avons pas testé ? [Partagez vos mesures](../../../issues).

## D'où vient le problème

```mermaid
flowchart LR
    PC[PC] -- Ethernet --> A[Boîtier<br>côté PC]
    A -- "Fils électriques<br>⚠️ le retard apparaît ici" --> B[Boîtier<br>côté box]
    B -- Ethernet --> R[Box]
    R --> I((Internet))
```

Le mode d'économie d'énergie se déclenche quand peu de données passent par le boîtier. La page de réglages de devolo prévient elle-même que la latence peut en souffrir.

Un jeu en ligne envoie de petits paquets, plusieurs dizaines de fois par seconde. Cela représente très peu de données : le boîtier peut donc passer en économie d'énergie **pendant que vous jouez**. Les paquets ne sont pas perdus, ils arrivent en retard.

Un test de débit envoie beaucoup de données, donc il ne déclenche sans doute jamais ce mode. Voilà pourquoi votre débit peut sembler parfait alors que votre jeu saccade.

## Étape 1 : mesurer avant de changer quoi que ce soit

1. Trouvez l'adresse de votre box. C'est souvent `192.168.1.1`. Sous Windows, lancez `ipconfig` et cherchez **Passerelle par défaut**.
2. Arrêtez vos téléchargements, puis envoyez 100 pings à la box.

   Windows :
   ```powershell
   ping -n 100 192.168.1.1
   ```
   macOS ou Linux :
   ```bash
   ping -c 100 192.168.1.1
   ```
3. Notez la **moyenne** et le **maximum**.

Si le maximum est très au-dessus de la moyenne, quelque chose ajoute du retard entre votre PC et votre box. Si les résultats sont bas et réguliers, vos CPL ne sont probablement pas en cause : passez à [Toujours du lag ?](#toujours-du-lag-)

## Étape 2 : désactiver l'économie d'énergie

> [!IMPORTANT]
> Faites-le sur **tous** les boîtiers, pas seulement sur celui du PC.

1. Trouvez l'adresse de chaque boîtier dans la liste des appareils connectés de votre box. L'application gratuite **devolo Home Network** et le logiciel **devolo Cockpit** permettent aussi d'ouvrir la page du boîtier.
2. Ouvrez cette adresse dans votre navigateur, par exemple `http://192.168.1.10`.
3. Allez dans **Système > Gestion**.
4. Décochez **Mode d'économie d'énergie activé**. Sur certains modèles, la case s'appelle **Activer**, sous le titre **Mode d'économie d'énergie**.
5. Cliquez sur le bouton vert d'**enregistrement** (icône de disquette).
6. Rechargez la page et vérifiez que la case est toujours décochée.
7. Recommencez sur les autres boîtiers.

> [!CAUTION]
> Sur la page **CPL**, ne cliquez pas sur **Quitter le réseau CPL**. Cela dissocierait le boîtier et couperait votre connexion.

Vous pouvez laisser le **mode veille** activé. Il ne se déclenche que si aucun appareil allumé n'est branché sur le boîtier.

## Étape 3 : mesurer à nouveau

Relancez la même commande qu'à l'[étape 1](#étape-1--mesurer-avant-de-changer-quoi-que-ce-soit) et comparez. C'est surtout le maximum qui doit baisser.

Jouez ensuite quelques parties : c'est le test qui compte vraiment.

## Nos résultats

Chaque colonne correspond à une minute de mesure sur un PC au repos, avec 750 à 860 pings par destination.

| | Avant | Sans économie d'énergie |
|---|---|---|
| Ping vers la box, médiane | 5 ms | **1 ms** |
| Ping vers la box, pire valeur | 115 ms | **17 ms** |
| Ping vers Internet, médiane | 13 ms | **6 ms** |
| Ping vers Internet, pire valeur | 119 ms | **20 ms** |
| Pings Internet au-dessus de 20 ms | 5,7 % | **0 %** |
| Pings perdus | 0 | 0 |

> [!NOTE]
> Ces chiffres viennent d'un seul logement, jeu fermé. Nous n'avons pas encore enregistré de partie complète depuis le changement.

## Toujours du lag ?

Essayez dans cet ordre :

1. **Branchez les boîtiers directement au mur**, jamais sur une multiprise. Une prise seule vaut mieux qu'une prise au milieu d'une rangée.
2. **Branchez votre multiprise sur la prise intégrée du boîtier**, s'il en a une. Son filtre réduit les parasites des alimentations. Respectez la puissance maximale indiquée sur le boîtier.
3. **Surveillez votre processeur.** Sur notre PC, certains gels venaient du processeur, qui montait à 100 %. Limiter le nombre d'images par seconde dans le jeu le soulage.
4. **Essayez un long câble Ethernet** entre le PC et la box le temps d'une soirée. Si le lag disparaît, c'est bien la liaison CPL.
5. **Gardez le câble** si vous le pouvez. C'est la seule solution qui supprime complètement le retard du CPL.

## Ce qui n'a rien changé

**La pleine puissance.** La page **CPL** propose un mode de compatibilité qui réduit le signal pour protéger les lignes VDSL. Nous sommes passés du mode automatique à **Pleine puissance** : l'écart est trop faible pour compter.

| | Sans économie d'énergie | + Pleine puissance |
|---|---|---|
| Ping vers la box, médiane | 1 ms | 2 ms |
| Ping vers la box, pire valeur | 17 ms | 14 ms |

Si vous ou vos voisins êtes en VDSL, gardez le mode automatique.

**Acheter de nouveaux CPL.** Nous avons failli le faire. Vérifiez d'abord ce réglage, c'est gratuit.

## Revenir en arrière

Retournez dans **Système > Gestion** sur chaque boîtier, recochez la case d'économie d'énergie, puis enregistrez.

## FAQ

**Ma facture d'électricité va-t-elle augmenter ?**
À peine. Le manuel du Magic 1 LAN annonce 3,2 W au maximum.

**Ce réglage est-il activé d'origine ?**
Cela dépend du modèle et de son âge, voir [Modèles concernés](#modèles-concernés). Vérifiez le vôtre.

**Le réglage peut-il revenir tout seul ?**
Oui, après une réinitialisation. Appuyer plus de 10 secondes sur le bouton du boîtier efface vos réglages.

**Est-ce que ça marche avec d'autres marques ?**
Nous n'avons testé que des devolo Magic 1. Si vos CPL ont une option d'économie d'énergie, le même test avant/après s'applique.

## Sources

- [Manuel du devolo Magic 1 LAN](https://www.devolo.com/media/73/84/36/1753864013/Manual_devolo_Magic_1_LAN_DE_EN_FR_NL.pdf) (édition actuelle, PDF)
- [Manuel du devolo Magic 2 LAN](https://www.devolo.fr/media/ab/ba/ea/1753864023/Manual_devolo_Magic_2_LAN_DE_EN_FR_NL.pdf) (édition actuelle, PDF)
- Manuel du devolo Magic 1 LAN, version 1.0, septembre 2018 : économie d'énergie et veille (p. 28), prises électriques (p. 16 et 30)
- [Édition plus récente du manuel du Magic 1 LAN](https://manuals.plus/m/2632798a6e080abc1bd605b765d27009933d9c4baff962d655dcbccfb9fc1a7f) (en anglais), où l'économie d'énergie est désactivée d'origine
