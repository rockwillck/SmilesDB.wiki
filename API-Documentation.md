SmilesDB contains only SMILES strings and no other data. It can be queried using `GET` endpoints.

# Endpoints
| Endpoint              | Description                                      |
|-----------------------|--------------------------------------------------|
| `/api/smiles/full`    | Gets the full list of SMILES strings as a JSON list. |
| `/api/smiles/random/n_` | Returns `n_` random SMILES strings.               |
| `/api/smiles/short/n_`  | Returns `n_` shortest SMILES strings.             |
| `/api/smiles/long/n_`   | Returns `n_` longest SMILES strings.              |


# Data Spec
Each JSON will have some (but not necessarily all) of the following:

| Field              | Description                             |
|--------------------|-----------------------------------------|
| `SMILES`           | SMILES string                           |
| `formula`          | Molecular formula                       |
| `weight`           | Molecular weight                        |
| `num_atoms`        | Number of atoms                         |
| `num_bonds`        | Number of bonds                         |
| `LogP`             | Wildman-Crippen LogP value              |
| `TPSA`             | Topological Polar Surface Area (TPSA)   |
| `rotatable_bonds`  | Number of rotatable bonds               |
| `hbond_donors`     | Number of H-bond donors                 |
| `hbond_acceptors`  | Number of H-bond acceptors              |