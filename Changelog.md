2023/3/3
=========================
- Removed direnv requirement. The .env exports are now loaded via a source ~/.bashrc. 
- Updated installation and configuation scripts and files to allow a streamlined installation
- Updated R package installation and added .Renviron
- Added documentation inside installation scripts (scripts folder)
- Added make clean method. For example, removing ~/.bashrc added fields and reverting the rest of modifications performed during install.