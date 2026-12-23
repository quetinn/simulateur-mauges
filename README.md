# Jusqu'où développer le solaire et l'éolien ? Le cas des Mauges

**Ouvrir le simulateur : https://quetinn.github.io/simulateur-mauges/**

![Accueil du simulateur](app/apercu.jpg)

Ce simulateur rejoue cinq années (2021 à 2025) de production et de consommation d'électricité de Mauges Communauté,
heure par heure. On y règle le solaire, l'éolien, les ballons d'eau chaude, la recharge des véhicules électriques et
la batterie, et on voit ce que deviennent la part couverte localement, les surplus et l'énergie perdue.

**Ce qu'on en retient.** L'éolien et le solaire se complètent. Avec 50 % d'éolien et 25 % de solaire en plus, et les
ballons d'eau chaude chauffés à midi, le taux de couverture (heure par heure) passe de 42 % à 55 % en moyenne sur les
cinq années, sans batterie, et l'énergie perdue reste sous 5 % chaque année.

**Cadre.** Projet réalisé à trois pour le cours Smart Grids de l'ESIEE Paris, automne 2026, animé par deux ingénieurs
de Sopra Steria. Le simulateur a été développé avec l'aide de Claude.

**Limites.** C'est un exercice de cours. Le volume de consommation est mesuré, mais sa forme horaire est reconstituée
à partir de données régionales. La production est calée sur le parc local. La vue Expert détaille la méthode, les
hypothèses et leurs sources.

## Contenu du dépôt

| Dossier | Contenu |
|---|---|
| `app/` | L'application : du HTML et du JavaScript sans dépendance à installer. Elle s'ouvre aussi hors ligne, en double-cliquant sur `app/index.html`. Détails dans [`app/README.md`](app/README.md). |
| `public/data/` | Données : séries horaires par année, communes, postes sources, paramètres et résultats précalculés |
| `reference-js/` | Version de référence du moteur de calcul en JavaScript |
| `tests/` | 135 cas de référence issus du modèle Python, et le contrôle qui les rejoue |
| `maquette/` | Première maquette, qui sert de référence pour vérifier que le moteur n'a pas changé |

Les scripts Python de préparation des données ne sont pas dans ce dépôt.

## Vérifier et publier

```bash
node tests/parite_app.mjs          # doit afficher 135/135 et PARITÉ : OK
sh app/scripts/publier_pages.sh    # met le site à jour (branche gh-pages)
```

## Sources

ODRÉ, Enedis, RTE Eco2Mix, Météo-France, INSEE, Caparéseau, IGN. Économie : NREL ATB 2025, RTE, CRE.
Fond de carte : Esri et contributeurs OpenStreetMap.
