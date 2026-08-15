# To build ISO file:
## 1. Copy repo to disk and go into it
`git clone https://github.com/Igi11111/ArqOS`
`cd ArqOS`
## 2. Change user in "pacman.conf" file in [arqrepo] section by changing "igi" to your user in file path
## 3. Building ISO
`sudo mkarchiso -v -r -w ./work -o ./out .`
## That will make ISO file in "out" directory and remove work directory after building