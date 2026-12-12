# Blackjack des cousins

Un blackjack à jouer à plusieurs, chacun sur son téléphone, sur le même Wi-Fi.

**Jouer :** https://liortrabelsi2-stack.github.io/blackjack-cousins/

## Comment jouer
1. Un joueur touche **Créer une table** : son téléphone devient la table et affiche un code de 4 lettres. Il doit rester allumé.
2. Les autres ouvrent le même lien, écrivent leur prénom et le code, puis touchent **Rejoindre**.
3. Celui qui a créé la table choisit **qui est la banque** : l'ordinateur ou un des joueurs.
4. Chacun mise, puis joue : Tirer, Rester, Doubler, Séparer. La banque tire jusqu'à 16 et reste à 17. Le Blackjack paie 3 pour 2.

**Plus de jetons = éliminé** : il n'y a pas de recave. Seule la banque peut décider de donner ou prêter des jetons à un joueur. Quand tout le monde est éliminé, la banque a gagné.

Il y a aussi un mode **un seul téléphone**, où l'on se passe l'appareil.

## Options (bouton Menu)
- **Classement de la soirée** : podium et trophées (Roi du Blackjack, plus gros gain, le plus de mains gagnées).
- **Donner ou prêter des jetons** : la banque peut offrir ou prêter des jetons à un joueur. Une dette s'affiche à côté de son nom, et il peut **rembourser** depuis son menu.
- **Son** : sons de casino (cartes, jetons, fanfare). Activé par défaut.
- **Conseils** : le jeu suggère la meilleure action (stratégie de base) et explique pourquoi.
- **Assurance** : proposée quand la banque montre un As ; elle paie 2 pour 1 si la banque a un Blackjack.
- **Chrono par tour** (dans le salon) : aucun, 20 s, 30 s ou 45 s. Passé ce délai, le joueur reste automatiquement.

Tout le jeu tient dans `index.html`. Les appareils communiquent par des serveurs de messagerie publics et gratuits (MQTT sur WebSocket : EMQX, HiveMQ et Mosquitto, utilisés en même temps pour qu'une panne de l'un ne bloque rien). Les messages sont chiffrés avec le code de la table. Ça marche aussi bien en Wi-Fi qu'en 4G/5G.
