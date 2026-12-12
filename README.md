# Blackjack des cousins

Un blackjack à jouer à plusieurs, chacun sur son téléphone, sur le même Wi-Fi.

**Jouer :** https://liortrabelsi2-stack.github.io/blackjack-cousins/

## Comment jouer
1. Un joueur touche **Créer une table** : son téléphone devient la table et affiche un code de 4 lettres. Il doit rester allumé.
2. Les autres ouvrent le même lien, écrivent leur prénom et le code, puis touchent **Rejoindre**.
3. Celui qui a créé la table choisit **qui est la banque** : l'ordinateur ou un des joueurs.
4. Chacun mise, puis joue : Tirer, Rester, Doubler, Séparer. La banque tire jusqu'à 16 et reste à 17. Le Blackjack paie 3 pour 2.

Il y a aussi un mode **un seul téléphone**, où l'on se passe l'appareil.

Tout le jeu tient dans `index.html`. Les téléphones se connectent entre eux avec [PeerJS](https://peerjs.com/) (inclus dans le fichier).
