# CRM et espace client

![Du script Python au CRM en ligne](couverture.jpg)

[Portfolio de Bruno Biolzi](https://github.com/BB-DIGITAL-FRANCE) · [Étude de cas complète](https://bb-digital-solutions.web.app/realisations/python-crm-coffre-comptable)

## Partager une facture avec son comptable

Un client dépose ses justificatifs au fil du mois. À la clôture, il veut transmettre certaines pièces au cabinet tout en gardant les autres privées. J’ai séparé **le dépôt d’un document** et **la décision de le partager**.

![Coffre comptable vide, formulaire de dépôt privé et invitation du cabinet](capture.jpg)

1. Le client renseigne le fournisseur, la date et la nature de la pièce.
2. Il dépose son PDF, JPEG ou WebP dans son espace privé.
3. Il invite son cabinet puis choisit les pièces à partager. Le cabinet les consulte en lecture seule.

## Comment vérifier le parcours

| Situation à tester | Comportement attendu |
| --- | --- |
| Un cabinet vient d’être invité | Aucun justificatif partagé automatiquement |
| Le client partage une facture sur deux | Seule la facture sélectionnée est consultable par le cabinet |
| Le cabinet consulte la facture | La modification et la suppression restent réservées au propriétaire |
| Le client recherche un fournisseur | Le filtre réduit la liste des pièces affichées |

Ces critères décrivent le parcours attendu. La capture montre le formulaire avant tout dépôt.

## Développement

J’ai utilisé React et TypeScript pour les écrans, Tailwind CSS pour la mise en page, Firebase Authentication pour les comptes et Cloud Firestore pour les données métier. Le coffre s’inscrit dans un espace qui regroupe aussi contrats, validations, rendez-vous et messagerie.

[Voir le traitement CSV en Python](https://github.com/BB-DIGITAL-FRANCE/prospection-b2b-python) · [Voir l’audit SEO](https://github.com/BB-DIGITAL-FRANCE/audit-seo-firebase)
