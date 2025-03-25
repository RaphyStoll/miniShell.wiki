# conseil expansion de variable GPT

## Table des matières

- [Que fait le symbole `$` en shell ?](#que-fait-le-symbole--en-shell-)
  - [C'est quoi une expansion de variable](#cest-quoi-une-expansion-de-variable-)
  - [Utilisations classiques](#utilisations-classiques)
  - [Cas spéciaux](#cas-sp%C3%A9ciaux)
  - [Comportement avec les quotes](#comportement-avec-les-quotes)
  - [En résume](#en-r%C3%A9sum%C3%A9)
- [Implémentation dans Minishell](#impl%C3%A9mentation-dans-minishell)
  - [A faire pour gérer correctement lexpansion](#%C3%A0-faire-pour-g%C3%A9rer-correctement-lexpansion-)
  - [Exemples a gérer](#exemples-%C3%A0-g%C3%A9rer-)
  - [Suggestion d'implémentation](#suggestion-dimpl%C3%A9mentation)

## Que fait le symbole `$` en shell ?

Le symbole `$` sert à **l'expansion de variables** dans un shell comme Bash ou Minishell.

---

### C’est quoi une expansion de variable ?

L’**expansion de variable** signifie que le shell va **remplacer** une variable (écrite avec `$`) par **sa valeur réelle** avant d’exécuter la commande.

> 👉 C’est comme une **substitution automatique**.

#### Exemple :

Si la variable `HOME` contient `/home/raphy` :
```bash
echo $HOME
```
devient :
``` bash
echo /home/user
```
Le shell détecte $HOME, cherche sa valeur dans l’environnement, et remplace automatiquement

### Utilisations classiques
	•	$NOM : affiche la valeur d’une variable d’environnement.
	•	Exemple : echo $HOME → affiche le chemin du dossier utilisateur.
### Cas spéciaux
	•	$? : code de retour de la dernière commande.
	•	$$ : PID (Process ID) du shell courant.
	•	$! : PID du dernier processus lancé en arrière-plan.
	•	$0, $1, etc. : paramètres d’un script shell.
### Comportement avec les quotes
	•	'quotes simples' : pas d’expansion ('$HOME' reste $HOME).
	•	"quotes doubles" : expansion activée ("$HOME" devient /home/raphy).
	•	<<'EOF' (heredoc entre quotes) : pas d’expansion.

### En résumé
	•	$ est un métacaractère qui sert à accéder dynamiquement à des valeurs.
	•	Le shell remplace automatiquement la variable avant d’exécuter la commande.

## Implémentation dans Minishell

l’expansion de variables est une fonctionnalité obligatoire :
> *"Handle environment variables (`$` followed by a sequence of characters) which should expand to their values."* — *Minishell subject*

### À faire pour gérer correctement l’expansion :
- Ne pas effectuer l’expansion pendant le parsing ou dans l’AST perte du coter dynamique d'un shell.
- Marquer les zones contenant des variables à expanser, puis les traiter **juste avant l’exécution**.
- Prendre en compte les cas spéciaux suivants :
  - `$?` : doit être remplacé par le code de retour de la dernière commande.
  - **Heredoc** : aucune expansion si le délimiteur est entre quotes.
  - **Quotes simples** : empêcher toute expansion (`'$VAR'` reste littéral).
  - **Quotes doubles** : autoriser l’expansion (`"$VAR"` → valeur réelle).

### Exemples à gérer :
```bash
export NAME=User
echo "$NAME"     # affiche : User
echo '$NAME'     # affiche : $NAME
echo $UNDEF      # affiche une chaîne vide
echo $?          # affiche le code de retour de la dernière commande
```
### Suggestion d’implémentation
```C
char *expand_variables(const char *input, t_env *env);
```
Cette fonction peut être appelée sur chaque argument juste avant l’exécution de la commande, après avoir évalué les quotes et le contexte (ex : heredoc ou non).
> ⚠️ Attention à ne pas faire l’expansion dans un heredoc entre quotes, ni à modifier les arguments à ce stade si ce n’est pas nécessaire.