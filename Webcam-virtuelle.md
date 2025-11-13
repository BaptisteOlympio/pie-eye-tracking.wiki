# La webcam virtuelle
L'application utilise pour l'instant une caméra virtuelle sur l'ordinateur. On va pouvoir utiliser `FeatureExtraction` sur cette caméra virtuelle et mettre n'importe quelle frame sur cette caméra pour avec la même fonction, analyser les images ou les vidéos webcam.  

# Petit tuto pour permettre d'utiliser une caméra virtuelle.
Dans l'architecture de l'application, il est nécessaire de pouvoir créer une caméra virtuelle. Pour cela j'utilise le projet https://github.com/v4l2loopback/v4l2loopback. Sur linux, les webcams ont leur chemin d'accès, on peut les retrouver sur `/dev/video*`, `*` est un nombre. v4l2loopback va nous permettre de créer une webcam virtuelle à l'emplacement `/dev/video*`. On pourra ensuite écrire et lire dans cette webcam comme si c'était une vraie. 

## Prérequis
Pour directement installer v4l2loopback et l'utiliser, il faut que la distribution linux de **l'ordinateur hôte** supporte le traitement de périphérique de streaming. Si vous utiliser linux directement sur votre ordinateur, une machine virtuelle (comme VirtualBox) ou un mac, vous devriez avoir ce module nativement. Un des moyens de tester et de rentrer la commande `ls /dev/video*`, si vous avez des options écrites (`/dev/video5` par exemple) c'est bon (_à vérifier_). Si vous utiliser WSL, il faut installer les modules. **Tout ce tutoriel s'applique pour la machine hôte, pas pour les containers**, en effet, contrairement aux machines virtuelles qui ont leur prorpres OS indépendant de l'OS hôte, Docker utilise une partie de l'OS hôte pour fonctionner. Il faut donc rendre accessible l'utilisation de la webcam à l'OS hôte pour qu'il puisse la partager aux containers.

## Cas WSL
Le cas WSL est un peu tricky vu que j'ai même pas accès à la webcam normal. Je détaille donc toutes les étapes pour installer v4l2loopback. 

### Rendre n'importe quelle caméra accéssible
Je suis le tutoriel du 2e commentaire : https://askubuntu.com/questions/1405903/capturing-webcam-video-with-opencv-in-wsl2. Le tutoriel est très bien. 