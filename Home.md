# [SmilesDB](https://www.smilesdb.org)
A SMILES-first molecular database API

![screenshot](https://i.imgur.com/Zms4VHs.png)
Available at [smilesdb.org](https://smilesdb.org).

## Statement of Need
SMILES strings are a compact, powerful format for storing molecule data. They are widely supported and backed by an extensive realm of theory and software. However, the SMILES specification is not generally adopted in large molecular databases and is usually provided as a property of stored molecules.

SmilesDB was built to address that issue - an efficient, diverse database of SMILES strings with associated molecule information.

## License
The code of SmilesDB (including the web-app in `api.py`, the processing code under `processing/`, and the interface in `static/` and `templates/`) are licensed under the MIT license.

The data of the SmilesDB database (stored in `data/`) is licensed under a Creative Commons Attribution-Share Alike 3.0 Unported License (https://creativecommons.org/licenses/by-sa/3.0/). This allows use, redistribution, and adaption of SmilesDB as long as appropriate attribution is given and any adaptations are redistributed under the same license.
