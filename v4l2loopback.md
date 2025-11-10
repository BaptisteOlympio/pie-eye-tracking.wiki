# Petit tuto pour permettre d'utiliser une caméra virtuelle.
Dans l'architecture de l'application, il est nécessaire de pouvoir créer une caméra virtuelle. Pour cela j'utilise le projet https://github.com/v4l2loopback/v4l2loopback. 

## Cas WSL
Le cas WSL est un peu tricky vu que j'ai même pas accès à la webcam normal. Je détaille donc toutes les étapes pour installer v4l2loopback. 

### Rendre n'importe quelle caméra accéssible
Je suis le tutoriel du 2e commentaire : https://askubuntu.com/questions/1405903/capturing-webcam-video-with-opencv-in-wsl2. Le tutoriel est très bien. 