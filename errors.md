# Journal d'erreurs

Source : jeu officiel de 20 questions, 6 décembre 2026, score 7/20 (35 %). La colonne « Cause » est à remplir : concept ignoré, service confondu, piège de formulation, ou réponse au hasard.

Format d'une entrée : sujet, ma réponse, bonne réponse, cause, règle à retenir.

| Q | Sujet | Ma réponse | Bonne réponse | Cause | Règle à retenir |
| --- | --- | --- | --- | --- | --- |
| 1 | Détecter les buckets S3 publics dans une organisation, effort minimal | C (Detective) | A | | Security Hub (contrôles S3 intégrés) + EventBridge + SNS. Detective sert à investiguer après coup, pas à détecter. |
| 3 | Réponse aux incidents automatisée multi-comptes | D | B | | Security Hub dans l'organisation + EventBridge + runbooks Systems Manager Automation. Config + Lambda maison n'agrège pas et ne remédie pas de façon centralisée. |
| 4 | En-têtes de sécurité sur les réponses HTTPS | D | B | | Response headers policy CloudFront attachée à la distribution existante. |
| 5 | Rapport sur les invocations de Lambda au préfixe UpdProdCount | C | B | | Trail CloudTrail avec événements de données, sélecteurs avancés (type Lambda, modèle personnalisé), puis Athena. |
| 6 | SSO SAML avec Active Directory, accès multi-comptes par rôle | C | A | | IAM Identity Center fédéré avec ADFS, provisionnement SCIM, permission sets liés aux comptes et aux groupes AD. |
| 7 | Alerte sur surcoût EC2 après exfiltration | B | C | | Cost Anomaly Detection, moniteur de type services AWS dans chaque compte membre, abonnement d'alerte. |
| 9 | Rôle d'audit sur des centaines de comptes, effort minimal | C | D | | CloudFormation StackSets avec déploiement automatique à l'échelle de l'organisation. |
| 10 | GuardDuty Malware Protection + isolation EC2 | A, C | D, E | | Rétention des snapshots dans GuardDuty Malware Protection + Lambda déclenchée par EventBridge qui isole l'instance. |
| 12 | Associer sources de journaux et cas d'usage (association) | | | | À compléter depuis le détail de la question. |
| 14 | Limiter la résolution DNS d'une Lambda à un seul domaine | C | D | | Route 53 Resolver DNS Firewall : bloquer tout sauf le domaine du point de terminaison. |
| 16 | Tentatives de connexion root suspectes, sans bruit | C | B | | Surveillance du compte root de GuardDuty + règle EventBridge sur ces findings + Lambda qui filtre les échecs de connexion. |
| 18 | Empêcher l'escalade de privilèges à la création de rôles | C | B | | Permissions boundary + condition `iam:PermissionsBoundary` dans la policy qui autorise la création de rôles. |
| 19 | Centraliser GuardDuty dans Security Hub (ordre des étapes) | | | | À compléter depuis le détail de la question. |
