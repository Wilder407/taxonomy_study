## Results from GBIF and NCIB test on edge case names:   

| Index| common name | scientific name | phylum | class |
| --- | --- | --- | --- | --- |
| 0 | bottlenose dolphin   |    Tursiops truncatus   |    Chordata  |  Mammalia  | 
| 1  |        jellyfish    |  Sanderia malayensis     |  Cnidaria   | Scyphozoa   |
| 2  |             koala  | Phascolarctos cinereus    |   Chordata   | Mammalia   |
| 3  |          starfish | Acodontaster conspicuus  | Echinodermata  | Asteroidea   |
| 4  |               cow  |             Bos taurus    |   Chordata   |  Mammalia   |

|      Index |     order        |   family | ncbi_tax_id  |
|--- | --- | --- | --- |
| 0 |       Cetacea |     Delphinidae  |       9739 |   
| 1 | Semaeostomeae |     Pelagiidae   |    128131  | 
| 2 | Diprotodontia | Phascolarctidae  |      38626 |  
| 3 |           NaN |  Odontasteridae  |     331078 |  
| 4 |  Artiodactyla |         Bovidae  |       9913 |  


| Index  | ncbi_parents | needs_review |
| --- | --- | --- |
| 0 | 1;131567;2759;33154;33208;6072;33213;33511;771...    |     False  |
| 1 | 1;131567;2759;33154;33208;**6072;6073**;6142;6143;...    |     False  |
| 2 | 1;131567;2759;33154;33208;6072;33213;33511;771...    |     False  |
| 3 | 1;131567;2759;33154;33208;6072;33213;33511;758...    |      True  |
| 4 | 1;131567;2759;33154;33208;6072;33213;33511;771...    |     False  |

|    | vernacular_name    | scientific_name         | phylum        | class      | order         | family          |   ncbi_tax_id | ncbi_parents                                                                                                                                                             | needs_review   |
|---:|:-------------------|:------------------------|:--------------|:-----------|:--------------|:----------------|--------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------|
|  0 | bottlenose dolphin | Tursiops truncatus      | Chordata      | Mammalia   | Cetacea       | Delphinidae     |          9739 | 1;131567;2759;33154;33208;6072;33213;33511;7711;89593;7742;7776;117570;117571;8287;1338369;32523;32524;40674;32525;9347;1437010;314145;91561;2653789;9721;9722;9726;9738 | False          |
|  1 | jellyfish          | Sanderia malayensis     | Cnidaria      | Scyphozoa  | Semaeostomeae | Pelagiidae      |        128131 | 1;131567;2759;33154;33208;6072;6073;6142;6143;6146;128130                                                                                                                | False          |
|  2 | koala              | Phascolarctos cinereus  | Chordata      | Mammalia   | Diprotodontia | Phascolarctidae |         38626 | 1;131567;2759;33154;33208;6072;33213;33511;7711;89593;7742;7776;117570;117571;8287;1338369;32523;32524;40674;32525;9263;38609;38624;38625                                | False          |
|  3 | starfish           | Acodontaster conspicuus | Echinodermata | Asteroidea | nan           | Odontasteridae  |        331078 | 1;131567;2759;33154;33208;6072;33213;33511;7586;133551;7587;7588;41243;41166;315489;331077                                                                               | True           |
|  4 | cow                | Bos taurus              | Chordata      | Mammalia   | Artiodactyla  | Bovidae         |          9913 | 1;131567;2759;33154;33208;6072;33213;33511;7711;89593;7742;7776;117570;117571;8287;1338369;32523;32524;40674;32525;9347;1437010;314145;91561;9845;35500;9895;27592;9903  | False          |