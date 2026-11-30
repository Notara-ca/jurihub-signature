# JuriHub — signature

Programme d’installation de la signature JuriHub pour Windows. Il permet à
l’extension JuriHub, dans Chrome ou Edge, de signer avec CertifiO Manager
sur le poste du notaire.

Téléchargez la dernière version depuis JuriHub ou depuis les
[versions publiées](https://github.com/Notara-ca/jurihub-signature/releases).
Chaque version porte son empreinte SHA-256 :

```powershell
Get-FileHash .\jurihub-signature-<version>.msi -Algorithm SHA256
```

L’installation se fait pour l’utilisateur courant, sans droits
d’administrateur. Pour la retirer : Paramètres Windows, « Applications
installées », « JuriHub — signature ».

Ce dépôt ne contient que les versions publiées. Le programme est développé
par Notara.
