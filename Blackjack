import random

def tirer_valeur_carte():
    """
    Tirer une carte aléatoire et retourner sa valeur.
    """

    valeur_carte = random.randint(1, 13)

    return valeur_carte


def tirer_couleur_carte():
    """
    Tirer une carte aléatoire et retourner sa couleur.
    """

    # Assigner chaque couleur à un numéro.
    couleur_carte = random.randint(1, 4)
    match couleur_carte:
      case 1:
        couleur_carte = '♥'
      case 2:
        couleur_carte = '♦'
      case 3:
        couleur_carte = '♣'
      case 4:
        couleur_carte = '♠'

    return couleur_carte

def afficher_carte(valeur_carte_affichable, couleur_carte_affichable):
    """
    Afficher la valeur et la couleur de la carte tirée.
    """

    # Assigner les lettres A, J, Q et K aux numéros 1, 11, 12 et 13 respectivement.
    if valeur_carte_affichable == 11:
      valeur_carte_affichable = 'J'
    elif valeur_carte_affichable == 12:
      valeur_carte_affichable = 'Q'
    elif valeur_carte_affichable == 13:
      valeur_carte_affichable = 'K'
    elif valeur_carte_affichable == 1:
     valeur_carte_affichable = 'A'

    # Afficher la carte avec le format demandé par le prof.
    print(f"______\n|    |\n|{valeur_carte_affichable:>2}{couleur_carte_affichable} |\n|    |\n------")

def jouer_blackjack():
    """
    Commencer le jeu, afficher le score du joueur et lui donner le choix entre tirer une nouvelle carte (oui) ou s'arrêter (non). S'il décide de s'arrêter, la banque commence à jouer jusqu'à ce qu'elle gagne ou perde.
    """
    # Afficher la carte tirée et le score du joueur.
    print("C'est à votre tour de jouer.")
    score_total_joueur = 0
    score_total_banque = 0
    valeur_carte = tirer_valeur_carte()
    couleur_carte = tirer_couleur_carte()
    afficher_carte(valeur_carte, couleur_carte)
    score_total_joueur += valeur_carte
    print(f"Votre score actuel est de {score_total_joueur}.")

    # Donner au joueur le choix de tirer une nouvelle carte tant que son score ne dépasse pas 21 et que la banque n'a pas commencé à jouer.
    while score_total_joueur <= 21 and score_total_banque == 0:
      choix_tirer_autre_carte = input('Voulez-vous tirer une carte? (oui/non) ')

      # Le joueur décide de tirer une nouvelle carte.
      if choix_tirer_autre_carte == 'oui':
        valeur_carte = tirer_valeur_carte()
        couleur_carte = tirer_couleur_carte()
        afficher_carte(valeur_carte, couleur_carte)
        score_total_joueur += valeur_carte
        print(f"Votre score actuel est de {score_total_joueur}.")

      # Le joueur décide d'arrêter de jouer et laisse la banque jouer.
      elif choix_tirer_autre_carte == 'non':
        print("\nC'est au tour de la banque de jouer.")

        # La banque continue de tirer une nouvelle carte tant que son score est inférieur à celui du joueur et ne dépasse pas 21. Sa carte et son score sont affichés à chaque tirage.
        while score_total_banque <= 21 and score_total_banque <= score_total_joueur:
          valeur_carte = tirer_valeur_carte()
          couleur_carte = tirer_couleur_carte()
          afficher_carte(valeur_carte, couleur_carte)
          score_total_banque += valeur_carte
          print(f"Le score de la banque est de {score_total_banque}.")

          # La banque arrête de jouer si son score dépasse 21 et le joueur gagne.
          if score_total_banque > 21:
            print('Vous avez gagné ! La banque a dépassé 21.')

          # La banque arrête de jouer si elle dépasse le score du joueur, sans dépasser 21, et elle gagne.
          elif score_total_banque > score_total_joueur and score_total_banque <= 21:
            print(f'Vous avez perdu ! La banque a gagné avec un score de {score_total_banque}.')

    # Le joueur perd si son score dépasse 21.
    if score_total_joueur > 21:
      print('Vous avez perdu ! Vous avez dépassé 21.')

# Içi pour jouer:
jouer_blackjack()
