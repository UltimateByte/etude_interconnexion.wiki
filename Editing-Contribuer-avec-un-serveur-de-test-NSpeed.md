# Profil type du contributeur

* Vous disposez d'un ou plusieurs serveurs Linux, connectés à internet en gigabit ou plus, chez vous ou chez un fournisseur de serveur
* Vous avez un nom de domaine (ou sous-domaine ou rDNS fourni par votre hébergeur) pointant vers son IPv4 (entrée DNS A) et son IPv6 (AAAA)
* Vous êtes OK pour partager de la bande passante

# Comment contribuer

* Installez NSpeed et lancez-le.
* Assurez-vous que le service soit accessible sur internet (port par défaut 7333). Idéalement en IPv4 et IPv6
* Fournissez le hostname ou nom de domaine pointant vers le serveur, ou son IPv4 et IPv6, pour ajout à la liste.

Par simplicité, le serveur doit tourner sur le port par défaut : 7333.

# Installation

Sous Linux: 

```bash
wget https://dl.nspeed.app/nspeed-client/preview/nspeed_linux_amd64_v1/nspeed
chmod +x nspeed
```

# Lancement
Lancement conseillé dans TMUX

```bash
./nspeed server -p 7333 -a=""
```


# Lancement manuel en arrière-plan (via tmux,)
Vous pouvez lancer le serveur NSpeed manuellement sans avoir besoin de laisser la console ouverte avec tmux. Notez qu'en cas de redémarrage de la machine, il faudra réitérer l'opération.

## Lancer le serveur dans un tmux
```bash
tmux new
./nspeed server -p 7333 -a=""
```


## Pour les débutants TMUX
### Installer TMUX
En root :
```bash
apt install tmux
```
En sudoer : 
```bash
sudo apt install tmux
```

### Fonctionnement de TMUX
Créer une session TMUX :
```bash
tmux new
```
Fermer une session TMUX : 
- Raccourci clavier : `ctrl +d`
- Ou commande : `exit`

Détacher de la fenêtre tmux : 
- Entrez en mode raccourci avec `ctrl + b`, puis faites la touche `d` (pour "detach").

Retrouvez une session tmux détachée :
```bash
tmux a
```

