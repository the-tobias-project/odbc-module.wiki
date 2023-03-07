2023/03/07
=========================
- Major changes to fix bugs in paths that were overwrited during install (eg, MODULEPATH, others)
- Added group level installation option

2023/03/03
=========================
- Removed direnv requirement. The .env exports are now loaded via a source ~/.bashrc. 
- Updated installation and configuation scripts and files to allow a streamlined installation
- Updated R package installation and added .Renviron
- Added documentation inside installation scripts (scripts folder)
- Added make clean method. For example, removing ~/.bashrc added fields and reverting the rest of modifications performed during install.