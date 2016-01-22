The atomic universe contains numerous data frames of potentially related information (the three types of DataFrames used are inherited from exa's base data frame classes, see exa-analytics/exa Wiki). Here is a layout of how this new organizational structure applies to the atomic package:

| Concept      | utility   | class          | type       | index   | foreign keys |  attributes              |
|:------------:|:---------:|:--------------:|:----------:|:-------:|:------------:|:------------------------:|
| frame        | public    | Frame          | DataFrame  | frame   | -            | atom_count               |
| atom         | public    | Atom           | DataFrame  | atom    | frame        | x, y, z, symbol, label   |
| unitatom     | private   | UnitAtom       | Updater    | atom    | -            | x, y, z                  |
| superatom    | private   | SuperAtom      | DataFrame  | satom   | frame, atom  | x, y, z, symbol          |
| vizatom      | private   | VizAtom        | Updater    | atom    | -            | x, y, z                  |
| two          | public    | TwoBody        | DataFrame  | two     | frame        | distance, bond, symbols  |
| supertwo     | private   | SuperTwo       | DataFrame  | stwo    | frame        | distance, bond, symbols  |
| atomtwo      | private   | AtomTwo        | ManyToMany | -       | atom, two    | -                        |
| satomstwo    | private   | SAtomSTwo      | ManyToMany | -       | satom, stwo  | -                        |
| orbital      | public    | Orbital        | DataFrame  | orbital | frame        | occupation, energy       |


What about:

| Concept        | utility   | class          | type       | index   | foreign keys |  attributes              |
|:--------------:|:---------:|:--------------:|:----------:|:-------:|:------------:|:------------------------:|
| frame          | public    | Frame          | DataFrame  | frame   | -            | atom_count               |
| atom           | public    | Atom           | DataFrame  | atom    | frame        | x, y, z, symbol, label   |
| atom_unit      | private   | UnitAtom       | Updater    | atom    | -            | x, y, z                  |
| atom_sc        | private   | SuperAtom      | DataFrame  | satom   | frame, atom  | x, y, z, symbol          |
| atom_viz       | private   | VizAtom        | Updater    | atom    | -            | x, y, z                  |
| two            | public    | TwoBody        | DataFrame  | two     | frame        | distance, bond, symbols  |
| two_sc         | private   | SuperTwo       | DataFrame  | stwo    | frame        | distance, bond, symbols  |
| atomtwo        | private   | AtomTwo        | ManyToMany | -       | atom, two    | -                        |
| atom_sc_two_sc | private   | SuperAtomTwo   | ManyToMany | -       | satom, stwo  | -                        |
| orbital        | public    | Orbital        | DataFrame  | orbital | frame        | occupation, energy       |


