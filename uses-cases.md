# Use case 1 : Installation et configuration de l'extension

## Acteur

* Utilisateur

## Scénario principal

1. L'utilisateur ouvre le site Web de l'extension et clique sur le bouton "Installer".
2. L'extension est installée dans le navigateur de l'utilisateur.
3. L'utilisateur ouvre les paramètres de l'extension et configure les options souhaitées.
4. L'extension est prête à être utilisée.

## Extensions

* L'extension doit fournir un lien clair et facile à trouver pour l'installation.
* L'extension doit être compatible avec les principaux navigateurs Web.
* L'extension doit fournir un processus d'installation rapide et facile.
* L'extension doit fournir des paramètres clairs et faciles à comprendre.

## Détails supplémentaires

* Le lien d'installation doit être clair et concis, et il doit être bien visible sur le site Web de l'extension.
* L'extension doit être compatible avec les principaux navigateurs Web, tels que Chrome, Firefox et Safari.
* Le processus d'installation doit être rapide et facile. L'extension ne doit pas nécessiter de compétences techniques ou de connaissances particulières pour être installée.
* Les paramètres de l'extension doivent être clairs et faciles à comprendre. Les utilisateurs doivent pouvoir configurer facilement les fonctionnalités de l'extension en fonction de leurs besoins.

## Exemple

L'utilisateur ouvre le site Web de l'extension et clique sur le bouton "Installer". Le navigateur Web télécharge l'extension et l'installe automatiquement. L'utilisateur ouvre les paramètres de l'extension et configure les options souhaitées, telles que le niveau de sécurité souhaité et les fonctionnalités de protection de la vie privée. L'extension est prête à être utilisée.

## Critères de réussite

* L'extension est installée avec succès dans le navigateur de l'utilisateur.
* L'utilisateur peut configurer facilement les fonctionnalités de l'extension en fonction de ses besoins.

## Critères d'échec

* L'extension ne s'installe pas correctement dans le navigateur de l'utilisateur.
* L'utilisateur ne peut pas configurer les fonctionnalités de l'extension.

## Cas d'utilisation alternatif

L'utilisateur peut également installer l'extension à partir du magasin d'applications du navigateur Web. Dans ce cas, le processus d'installation est similaire.

# Use case 2 : Mise à jour automatique de l'extension

## Acteur

- Système (l'extension elle-même)

## Scénario principal

1. L'extension vérifie périodiquement la disponibilité des mises à jour en arrière-plan.
2. Si une mise à jour est disponible, l'extension télécharge et installe automatiquement la mise à jour sans interruption de l'utilisateur.
3. Une notification s'affiche pour informer l'utilisateur que l'extension a été mise à jour.
4. L'utilisateur peut cliquer sur la notification pour voir les détails de la mise à jour ou continuer à utiliser le navigateur comme d'habitude.

## Extensions

- L'extension doit permettre à l'utilisateur de régler la fréquence des vérifications de mise à jour.
- L'extension doit informer l'utilisateur avant de redémarrer si nécessaire.
- L'extension doit fournir un historique des mises à jour avec les améliorations et corrections apportées.

## Détails supplémentaires

- La vérification des mises à jour doit être effectuée de manière à ne pas ralentir le navigateur ou l'ordinateur de l'utilisateur.
- Les notifications de mise à jour ne doivent pas être intrusives et doivent être facilement dismissibles.
- L'extension doit avoir la capacité de revenir à une version antérieure en cas de problème avec la mise à jour.

## Exemple

Le système (l'extension) effectue une vérification de mise à jour et trouve une nouvelle version disponible. Il télécharge la mise à jour en arrière-plan. Une fois la mise à jour installée, une notification discrète informe l'utilisateur de la mise à jour réussie et des nouvelles fonctionnalités ou corrections de bugs.

## Critères de réussite

- L'extension se met à jour automatiquement sans action requise de la part de l'utilisateur.
- L'utilisateur est correctement informé des mises à jour et de leurs contenus.

## Critères d'échec

- L'extension ne parvient pas à se mettre à jour automatiquement.
- L'utilisateur n'est pas informé des mises à jour ou trouve les notifications intrusives.

## Cas d'utilisation alternatif

Si l'utilisateur préfère, il peut désactiver les mises à jour automatiques et choisir de les installer manuellement après avoir reçu une notification de disponibilité d'une mise à jour.

# Use case 3 : Blocage des sites Web dangereux

## Acteur

* Utilisateur

## Scénario principal

1. L'utilisateur navigue sur un site Web potentiellement dangereux.
2. L'extension vérifie si ce site Web répond aux critères de sécurité.
3. L'extension bloque l'accès à ce site s'il est dangereux.

## Extensions

* L'extension doit utiliser une variété de méthodes pour vérifier la sécurité des sites Web, telles que l'analyse des listes noires et des listes blanches, l'analyse des certificats SSL et l'analyse du code HTML.
* L'extension doit fournir une réponse claire et concise aux utilisateurs si un site Web est dangereux.
* L'extension doit fournir une option aux utilisateurs pour continuer à visiter un site Web dangereux.

## Détails supplémentaires

* L'extension doit utiliser une variété de méthodes pour identifier les sites Web dangereux. Ces méthodes peuvent inclure :
    * L'analyse des listes noires de sites Web connus pour être dangereux.
    * L'analyse des certificats SSL pour détecter les certificats invalides ou expirés.
    * L'analyse du code HTML des sites Web pour détecter les signes de logiciels malveillants ou de phishing.
* L'extension doit fournir une réponse claire et concise aux utilisateurs si un site Web est dangereux. La réponse doit indiquer clairement à l'utilisateur si le site Web est sûr ou non. Par exemple, l'extension peut afficher un message indiquant "Ce site Web est dangereux. Voulez-vous continuer ?"
* L'extension doit fournir une option aux utilisateurs pour continuer à visiter un site Web dangereux. Les utilisateurs doivent avoir la possibilité de prendre leur propre décision quant à la visite d'un site Web dangereux.

## Exemple

L'utilisateur navigue sur un site Web qui prétend être la page de connexion d'une banque. L'extension analyse le site Web et détecte des signes de phishing. L'extension affiche un message indiquant "Ce site Web est dangereux. Voulez-vous continuer ?" L'utilisateur clique sur "Non" et le site Web est bloqué.

## Critères de réussite

* L'extension identifie et bloque les sites Web dangereux avec précision.
* L'extension fournit une réponse claire et concise aux utilisateurs si un site Web est dangereux.
* L'extension fournit une option aux utilisateurs pour continuer à visiter un site Web dangereux.

## Critères d'échec

* L'extension ne parvient pas à identifier les sites Web dangereux.
* L'extension ne fournit pas une réponse claire et concise aux utilisateurs si un site Web est dangereux.
* L'extension ne fournit pas une option aux utilisateurs pour continuer à visiter un site Web dangereux.

## Cas d'utilisation alternatif

* L'utilisateur peut également configurer l'extension pour qu'elle bloque automatiquement les sites Web dangereux. Dans ce cas, l'utilisateur n'aura pas besoin de prendre une décision quant à la visite d'un site Web dangereux.

# Use case 4 : Avertissement des utilisateurs sur les sites Web dangereux

## Acteur

* Utilisateur

## Scénario principal

1. L'utilisateur visite un site Web dangereux.
2. L'extension affiche une notification pop-up ou une alerte pour avertir l'utilisateur.
3. L'utilisateur peut choisir de poursuivre la visite ou de quitter le site Web.

## Extensions

* L'extension doit utiliser une variété de méthodes pour identifier les sites Web dangereux.
* L'extension doit afficher une notification claire et concise aux utilisateurs si un site Web est dangereux.
* L'extension doit fournir une option aux utilisateurs pour continuer à visiter un site Web dangereux.

## Détails supplémentaires

* L'extension doit utiliser une variété de méthodes pour identifier les sites Web dangereux, telles que :
    * L'analyse des listes noires de sites Web connus pour être dangereux.
    * L'analyse des certificats SSL pour détecter les certificats invalides ou expirés.
    * L'analyse du code HTML des sites Web pour détecter les signes de logiciels malveillants ou de phishing.
* La notification doit indiquer clairement à l'utilisateur que le site Web est dangereux et qu'il peut être risqué de le visiter. Par exemple, la notification peut afficher un message indiquant "Ce site Web est dangereux. Voulez-vous continuer ?"
* L'utilisateur a la possibilité de poursuivre la visite si l'il le souhaite.

## Exemple

L'utilisateur visite un site Web qui prétend être la page de connexion d'une banque. L'extension analyse le site Web et détecte des signes de phishing. L'extension affiche une notification indiquant "Ce site Web est dangereux. Voulez-vous continuer ?" L'utilisateur clique sur "Non" et le site Web est bloqué.

## Critères de réussite

* L'extension identifie et avertit les utilisateurs des sites Web dangereux avec précision.
* La notification est claire et concise.
* L'utilisateur a la possibilité de poursuivre la visite.

## Critères d'échec

* L'extension ne parvient pas à identifier les sites Web dangereux.
* La notification n'est pas claire ou concise.
* L'utilisateur n'a pas la possibilité de poursuivre la visite.

## Cas d'utilisation alternatif

L'utilisateur peut également configurer l'extension pour qu'elle bloque automatiquement les sites Web dangereux. Dans ce cas, l'utilisateur n'aura pas besoin de prendre une décision quant à la visite d'un site Web dangereux.

**Commentaires**

Ce use case est important car il permet aux utilisateurs de prendre conscience des risques associés à la visite de sites Web dangereux. Il permet également aux utilisateurs de prendre leur propre décision quant à la visite de ces sites Web.

# Use case 5 : Blocage des attaques de phishing

## Acteur

* Utilisateur

## Scénario principal

1. L'utilisateur reçoit un lien malveillant par e-mail.
2. L'extension bloque l'ouverture du lien.
3. L'utilisateur est averti que le lien est dangereux.

## Extensions

* L'extension doit utiliser une variété de méthodes pour identifier les liens malveillants.
* L'extension doit bloquer l'ouverture des liens malveillants.
* L'extension doit avertir l'utilisateur que le lien est dangereux.

## Détails supplémentaires

* L'extension doit utiliser une variété de méthodes pour identifier les liens malveillants, telles que :
    * L'analyse des listes noires de liens connus pour être malveillants.
    * L'analyse des certificats SSL pour détecter les certificats invalides ou expirés.
    * L'analyse du code HTML des liens pour détecter les signes de phishing.
* L'extension doit bloquer l'ouverture des liens malveillants en empêchant le navigateur Web de charger la page Web associée au lien.
* L'extension doit avertir l'utilisateur que le lien est dangereux en affichant une fenêtre contextuelle ou un message d'erreur.

## Exemple

L'utilisateur reçoit un e-mail d'une banque qui lui demande de cliquer sur un lien pour réinitialiser son mot de passe. L'extension analyse le lien et détecte des signes de phishing. L'extension bloque l'ouverture du lien et affiche un message d'avertissement indiquant "Ce lien est dangereux. Ne cliquez pas dessus."

## Critères de réussite

* L'extension identifie et bloque les liens malveillants avec précision.
* L'extension avertit les utilisateurs des liens malveillants.

## Critères d'échec

* L'extension ne parvient pas à identifier les liens malveillants.
* L'extension ne bloque pas les liens malveillants.
* L'extension n'avertit pas les utilisateurs des liens malveillants.

## Cas d'utilisation alternatif

L'utilisateur peut également configurer l'extension pour qu'elle bloque automatiquement les liens malveillants. Dans ce cas, l'utilisateur n'aura pas besoin de prendre une décision quant à l'ouverture d'un lien malveillant.

**Commentaires**

Ce use case est important car il permet de protéger les utilisateurs contre les attaques de phishing.

Les attaques de phishing sont une forme de cybercriminalité qui consiste à envoyer des e-mails ou des messages texte frauduleux qui semblent provenir d'une source fiable, telle qu'une banque ou une entreprise. Ces e-mails ou messages texte contiennent souvent un lien qui, lorsqu'il est cliqué, dirige l'utilisateur vers un site Web malveillant qui peut lui voler des informations personnelles.

Le blocage des liens malveillants est une mesure importante pour protéger les utilisateurs contre ces attaques.


# Use case 6 : Création d'un compte

## Acteur

* Utilisateur

## Scénario principal

1. L'utilisateur ouvre l'extension du gestionnaire de mots de passe.
2. L'utilisateur clique sur le bouton "Créer un compte".
3. L'utilisateur saisit ses informations personnelles, telles que son nom, son adresse e-mail et un mot de passe.
4. L'utilisateur clique sur le bouton "Créer un compte".

## Extensions

* L'extension doit fournir un formulaire pour que les utilisateurs saisissent leurs informations personnelles.
* L'extension doit vérifier que les informations personnelles saisies sont correctes.
* L'extension doit créer un compte pour l'utilisateur.

## Détails supplémentaires

* L'extension doit fournir un formulaire pour que les utilisateurs saisissent leurs informations personnelles, telles que leur nom, leur adresse e-mail et un mot de passe. Les informations personnelles doivent être cryptées pour les protéger.
* L'extension doit vérifier que les informations personnelles saisies sont correctes. Si les informations sont incorrectes, l'extension doit afficher un message d'erreur.
* L'extension doit créer un compte pour l'utilisateur. Le compte doit inclure les informations personnelles saisies par l'utilisateur, ainsi qu'un mot de passe principal.

## Exemple

L'utilisateur ouvre l'extension du gestionnaire de mots de passe. L'utilisateur clique sur le bouton "Créer un compte". L'utilisateur saisit son nom, son adresse e-mail et un mot de passe. L'utilisateur clique sur le bouton "Créer un compte". L'extension vérifie que les informations saisies sont correctes. L'extension crée un compte pour l'utilisateur.

## Critères de réussite

* L'utilisateur crée un compte avec succès.

## Critères d'échec

* L'utilisateur ne saisit pas les informations personnelles correctes.
* L'extension ne peut pas créer un compte pour l'utilisateur.

# Use case 7 : Stockage des mots de passe

## Acteur

* Utilisateur

## Scénario principal

1. L'utilisateur ouvre l'extension du gestionnaire de mots de passe.
2. L'utilisateur saisit son nom d'utilisateur et son mot de passe principal.
3. L'utilisateur clique sur le bouton "Se connecter".
4. L'utilisateur saisit le nom du site Web, le nom d'utilisateur et le mot de passe.
5. L'utilisateur clique sur le bouton "Enregistrer".

## Extensions

* L'extension doit fournir un formulaire pour que les utilisateurs saisissent les informations de connexion.
* L'extension doit crypter les informations de connexion avant de les stocker.

## Détails supplémentaires

* L'extension doit fournir un formulaire pour que les utilisateurs saisissent les informations de connexion. Les informations de connexion doivent inclure le nom du site Web, le nom d'utilisateur et le mot de passe.
* L'extension doit crypter les informations de connexion avant de les stocker. Cela permet de protéger les informations de connexion des personnes non autorisées.

## Exemple

L'utilisateur ouvre l'extension du gestionnaire de mots de passe. L'utilisateur saisit son nom d'utilisateur et son mot de passe principal. L'utilisateur clique sur le bouton "Se connecter". L'utilisateur saisit le nom du site Web "Facebook", le nom d'utilisateur "johndoe" et le mot de passe "password123". L'utilisateur clique sur le bouton "Enregistrer". L'extension crypte les informations de connexion et les stocke dans le compte de l'utilisateur.

## Critères de réussite

* Les informations de connexion sont stockées avec succès.

## Critères d'échec

* L'utilisateur ne saisit pas les informations de connexion correctes.
* L'extension ne peut pas crypter les informations de connexion.

# Use case 8 : Génération de mots de passe forts et uniques

## Acteur

* Utilisateur

## Scénario principal

1. L'utilisateur ouvre l'extension du gestionnaire de mots de passe.
2. L'utilisateur saisit le nom du site Web.
3. L'utilisateur clique sur le bouton "Générer un mot de passe".
4. L'extension affiche un mot de passe fort et unique.

## Extensions

* L'extension doit générer des mots de passe qui répondent aux critères de sécurité suivants :
    * Au moins 12 caractères de long
    * Incluent

# Use case 9 : Activation des fonctionnalités de protection de la vie privée

## Acteur

* Utilisateur

## Scénario principal

1. L'utilisateur ouvre l'extension du gestionnaire de mots de passe.
2. L'utilisateur clique sur le bouton "Paramètres".
3. L'utilisateur active les fonctionnalités de protection de la vie privée.

## Extensions

* L'extension doit fournir un menu de paramètres qui permet aux utilisateurs d'activer ou de désactiver les fonctionnalités de protection de la vie privée.

## Détails supplémentaires

* L'extension doit fournir un menu de paramètres qui permet aux utilisateurs d'activer ou de désactiver les fonctionnalités de protection de la vie privée suivantes :
    * Masquage de l'adresse IP
    * Blocage des trackers

## Exemple

L'utilisateur ouvre l'extension du gestionnaire de mots de passe. L'utilisateur clique sur le bouton "Paramètres". L'utilisateur active les fonctionnalités de protection de la vie privée. L'extension masque l'adresse IP de l'utilisateur et bloque les trackers.

## Critères de réussite

* Les fonctionnalités de protection de la vie privée sont activées avec succès.

## Critères d'échec

* L'utilisateur ne parvient pas à trouver les paramètres de protection de la vie privée.
* L'utilisateur ne parvient pas à activer les fonctionnalités de protection de la vie privée.

# Use case 10 : Masquage de l'adresse IP

## Acteur

* Utilisateur

## Scénario principal

1. L'utilisateur active la fonctionnalité de masquage de l'adresse IP.
2. L'extension utilise un service VPN pour masquer l'adresse IP de l'utilisateur.
3. L'utilisateur peut naviguer sur le Web de manière anonyme.

## Extensions

* L'extension doit utiliser un service VPN pour masquer l'adresse IP de l'utilisateur.

## Détails supplémentaires

* L'extension doit utiliser un service VPN fiable qui offre une bonne protection de la vie privée.

## Exemple

L'utilisateur active la fonctionnalité de masquage de l'adresse IP. L'extension utilise un service VPN pour masquer l'adresse IP de l'utilisateur. L'utilisateur peut naviguer sur le Web de manière anonyme.

## Critères de réussite

* L'adresse IP de l'utilisateur est masquée avec succès.

## Critères d'échec

* L'extension ne parvient pas à utiliser le service VPN.
* L'extension ne parvient pas à masquer l'adresse IP de l'utilisateur.

# Use case 11 : Blocage des trackers

## Acteur

* Utilisateur

## Scénario principal

1. L'utilisateur active la fonctionnalité de blocage des trackers.
2. L'extension utilise une liste de filtres pour bloquer les trackers.
3. L'utilisateur peut naviguer sur le Web sans être suivi.

## Extensions

* L'extension doit utiliser une liste de filtres pour bloquer les trackers.

## Détails supplémentaires

* L'extension doit utiliser une liste de filtres à jour qui inclut les derniers trackers connus.

## Exemple

L'utilisateur active la fonctionnalité de blocage des trackers. L'extension utilise une liste de filtres pour bloquer les trackers. L'utilisateur peut naviguer sur le Web sans être suivi.

## Critères de réussite

* Les trackers sont bloqués avec succès.

## Critères d'échec

* L'extension ne parvient pas à utiliser la liste de filtres.
* L'extension ne parvient pas à bloquer les trackers.

**Commentaires**

Ces use cases couvrent les principales fonctionnalités de protection de la vie privée offertes par l'extension. En activant ces fonctionnalités, les utilisateurs peuvent naviguer sur le Web de manière anonyme et sans être suivis.

Il est important de noter que ces fonctionnalités ne sont pas infaillibles. Les trackers sont constamment mis à jour et peuvent parfois contourner les protections de l'extension. Cependant, ces fonctionnalités offrent une bonne protection de la vie privée et peuvent aider les utilisateurs à réduire le risque d'être suivis en ligne.

