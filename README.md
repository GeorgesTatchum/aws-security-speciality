# aws-security-specialty

Préparation à l'AWS Certified Security – Specialty (SCS-C03). Examen visé : samedi 8 mai 2027.

## Règles
- Dépôt privé jusqu'à anonymisation complète.
- Aucune donnée de l'employeur, aucun identifiant de compte, aucune clé, aucun état Terraform.
- Compte AWS personnel avec alerte budget. `terraform destroy` après chaque lab.

## Contenu
- `errors.md` : chaque question ratée, avec sa cause. Source des cartes Anki.
- `notes/` : un fichier par domaine de l'examen.
- `labs/` : un dossier par lab, copié depuis `labs/_template`.

## Boucle d'un week-end (6 h)
Samedi : cours (2 h) + 15 à 20 questions (1 h). Dimanche : lab Terraform (2 h) + Anki et suivi des heures (1 h).
Les heures se saisissent dans le classeur Excel, onglet « Suivi d'évolution ».

## Labs
| Sem. | Lab | Dossier |
| --- | --- | --- |
| 1 | Alerte budget | `labs/01-budget-alert` |
| 2 | Organisation + SCP de région | à créer |
| 3 | Identity Center + permission set | à créer |
| 4 | Boundary imposée à la création de rôles | à créer |
| 5 | Rôle d'audit via StackSets | à créer |
| 6 | Règles Config + agrégateur | à créer |
| 7 | Agrégation Security Hub / GuardDuty | à créer |
| 8 | Access Analyzer + Inspector | à créer |
| 10 | Trail + table Athena | à créer |
| 11 | Flow Logs + requêtes | à créer |
| 12 | Finding GuardDuty vers SNS | à créer |
| 13 | Runbook d'isolation EC2 | à créer |
| 14 | Rétention des snapshots de preuve | à créer |
| 16 | DNS Firewall + WAF | à créer |
| 17 | Endpoints VPC + politique | à créer |
