# Tp_BigData_05_NoSQL_-MongoDB-_06_NoSQL_-Cassandra-

1. Liste de tous les restaurants 

~~~cql
cqlsh:resto_ny> SELECT * FROM Restaurant;

 id       | borough       | buildingnum | cuisinetype                                                      | name                                             | phone      | street                      | zipcode
----------+---------------+-------------+------------------------------------------------------------------+--------------------------------------------------+------------+-----------------------------+---------
 40786914 | STATEN ISLAND |        1465 |                                                         American |                                    BOSTON MARKET | 7188151198 |               FOREST AVENUE |   10302
 40366162 |        QUEENS |       11909 |                                                         American |                                 LENIHAN'S SALOON | 7188469770 |             ATLANTIC AVENUE |   11418
 41692194 |     MANHATTAN |         360 |                                                             Thai |                                    BANGKOK HOUSE | 2125415943 |            WEST   46 STREET |   10036
 41430956 |      BROOKLYN |        2225 |                                                        Caribbean |                                TJ'S TASTY CORNER | 7184844783 |               TILDEN AVENUE |   11226
 41395531 |        QUEENS |         126 |                                                         American |                                NATHAN'S HOT DOGS | 7185958100 |            ROOSEVELT AVENUE |   11368
 50005384 | STATEN ISLAND |         271 |                                                          Chinese |                                      YUMMY YUMMY | 7184425888 |           PORT RICHMOND AVE |   10302
 50005858 |      BROOKLYN |        6005 |                                                          Chinese |                                   KING'S KITCHEN | 7188531388 |          FORT HAMILTON PKWY |   11219
 40962612 |     MANHATTAN |         164 |                                                          Italian |                                            CESCA | 2127876300 |            WEST   75 STREET |   10023
 40995404 |     MANHATTAN |        4195 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                EL GUANACO RESTAURANT & PUPUSERIA | 2127955400 |                    BROADWAY |   10033
 40368763 |     MANHATTAN |         111 |                                                         American |                                        THE BROOK | 2127537020 |            EAST   54 STREET |   10022
 50019260 |      BROOKLYN |         604 |                                                     Delicatessen |                               LEO'S DELI & GRILL | 3474629400 |                  E 102ND ST |   11236
 50015473 |     MANHATTAN |          90 |                                                         Japanese |                        KAEDE JAPANESE RESTAURANT | 2127668686 |                 CHAMBERS ST |   10007
 41704055 |         BRONX |        1788 |                                                            Pizza |                                      JOHNS PIZZA | 7188220201 |          WESTCHESTER AVENUE |   10472
 40860476 |        QUEENS |        9109 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                           RICE & BEANS LECHONERA | 7187400265 |       SPRINGFIELD BOULEVARD |   11428
 50044741 | STATEN ISLAND |        1203 |                                                           Indian |                                   INDIAN EXPRESS | 7184426673 |                  HYLAN BLVD |   10305
 41630020 |     MANHATTAN |         341 |                                                      Continental |                         DOUBLETREE GREENHOUSE 36 | 2125428990 |            WEST   36 STREET |   10018
 41569081 |         BRONX |        2002 |                                                          Mexican |                                         VIDAELVA | 7186841333 |      CROSS BRONX EXPRESSWAY |   10472
 50048575 |        QUEENS |       16120 |                                                          Chinese |                        TK VILLAGE BAKERY COMPANY | 7183590015 |               NORTHERN BLVD |   11358
 41569184 |     MANHATTAN |         321 |                                                         American |                                              BKB | 2128611038 |            EAST   73 STREET |   10021
 41710788 |        QUEENS |      136-20 |                                                            Asian |                                           SPRING | 7183958073 |                   38 AVENUE |   11354
 41443240 |     MANHATTAN |          40 |                                                           Donuts |                                   DUNKIN' DONUTS | 2122542055 |           UNION SQUARE EAST |   10003
 41517701 |         BRONX |        5981 |                                                          Chicken |                                     PLANET WINGS | 7188849464 |                    BROADWAY |   10471
 50015747 |         BRONX |        3035 |                                                          Chinese |                    NEW CHINA RESTAURANT WANG INC | 7182922493 |                     3RD AVE |   10455
 50009349 |      BROOKLYN |        1708 |                                                            Asian |                                 JIN SUSHI & THAI | 7183363887 |                   E 16TH ST |   11229
 50011687 |        QUEENS |        1641 |                                                 Chinese/Japanese |                           JADE ASIAN EXPRESS INC | 7183818878 |                 WOODBINE ST |   11385
 41483427 |     MANHATTAN |        1109 |                                                          Italian |                                TIELLA RESTAURANT | 2125880100 |                    1 AVENUE |   10065
 41615509 |     MANHATTAN |         107 |                                   Sandwiches/Salads/Mixed Buffet |                                           SUBWAY | 2122217003 |            WEST   37 STREET |   10018
 41450562 |     MANHATTAN |         924 |                                                           French |                                          MATISSE | 2125469300 |                    2 AVENUE |   10022
 50037966 |         BRONX |        2449 |                                                          Spanish |                                     FRESH FRUTII | 3472718932 |                 CRESTON AVE |   10468
 40380628 |        QUEENS |        6568 |                                                    Pizza/Italian |                                    PISA PIZZERIA | 7183816368 |               MYRTLE AVENUE |   11385
 41376760 |     MANHATTAN |         187 |                                                           Bakery |                                PATISSERIE CLAUDE | 2122555911 |            WEST    4 STREET |   10014
 41332375 |     MANHATTAN |         233 |                                  Ice Cream, Gelato, Yogurt, Ices |                                             GROM | 2122061738 |             BLEECKER STREET |   10014
 41231284 |     MANHATTAN |         173 |                                                         American |                                        WESTVILLE | 2126772033 |                    AVENUE A |   10009
 41428195 |        QUEENS |       11136 |                                                            Pizza |                                 FARMERS PIZZERIA | 7184641500 |           FARMERS BOULEVARD |   11412
 50005784 |        QUEENS |        9706 |                                                          Spanish |     ORGANIC FOOD, NATURAL JUICES AND COFFEE SHOP | 9174201425 |               ROOSEVELT AVE |   11368
 41409366 |     MANHATTAN |          11 |                                                    Jewish/Kosher |                                          CAFE 11 | 2124252233 |                    BROADWAY |   10004
 50052502 |     MANHATTAN |         150 |                                                         American | COMMUNITY DINING HALL AT MCKEON HALL FORDAM UNIV | 6463465110 |                   W 62ND ST |   10023
 50001970 |      BROOKLYN |        1591 |                                                         American |                              CROWN FRIED CHICKEN | 7184536433 |                    BROADWAY |   11207
 50037419 |      BROOKLYN |           1 |                                                 CafÃ©/Coffee/Tea |                                  BROOKLYN CAFE 1 | 7184851111 |               BROOKDALE PLZ |   11212
 50046836 |        QUEENS |        6507 |                                                         American |                            MINT JUICERY AND YOGO | 3478134357 |              WOODHAVEN BLVD |   11374
 41642313 |         BRONX |        155B |                                                           Bakery |                                   LA ROSA BAKERY | 7182934153 |            EAST  170 STREET |   10452
 40388419 |     MANHATTAN |        2859 |                                                            Pizza |                         FAMOUS FAMIGLIA PIZZERIA | 2128651234 |                    BROADWAY |   10025
 41229180 |     MANHATTAN |         186 |                                                    Pizza/Italian |                               FRANCESCO PIZZERIA | 2127210066 |             COLUMBUS AVENUE |   10023
 50008086 |        QUEENS |       14615 |                                                          Chinese |                                 NO. 1 YUMMY TACO | 7188481288 |               ROCKAWAY BLVD |   11436
 41306360 |      BROOKLYN |        3325 |                                                          Mexican |                             CRESCENT COFFEE SHOP | 7182773780 |               FULTON STREET |   11208
 50046219 |      BROOKLYN |         492 |                                                    Mediterranean |                      LA ROYALE BEER BURGER HOUSE | 3476894378 |                     5TH AVE |   11215
 41298198 |        QUEENS |       13618 |                                                           Bakery |                                    FAY DA BAKERY | 7183211759 |                   39 AVENUE |   11354
 50033104 |     MANHATTAN |          83 |                                                         American |                                HILLTOP PERK DELI | 6466435187 |                   HAVEN AVE |   10032
 41685325 |      BROOKLYN |         615 |                                                         American |                               CONNECTICUT MUFFIN | 3473053872 |             NOSTRAND AVENUE |   11216
 41049219 |         BRONX |         941 |                                                          Chicken |                        KENNEDY CHICKEN AND PIZZA | 7188602295 |            INTERVALE AVENUE |   10459
 41567020 |      BROOKLYN |          67 |                                                           Salads |                              GREENSTREETS SALADS | 3474057956 |               IRVING AVENUE |   11237
 50050334 |     MANHATTAN |           1 |                                                            Other |                               BLUE BOTTLE COFFEE | 5106533394 |             ROCKEFELLER PLZ |   10020
 50041073 |      BROOKLYN |         251 |                                                         American |                                        THE TOPAZ | 3477707217 |                BUSHWICK AVE |   11206
 50033938 |     MANHATTAN |         109 |                                                          Mexican |                                     R & J LOUNGE | 6467855832 |                  E 116TH ST |   10029
 41583458 |     MANHATTAN |         780 |                                                           Bakery |                               SPRINKLES CUPCAKES | 2122078375 |            LEXINGTON AVENUE |   10065
 40969326 |      BROOKLYN |         369 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                                   LA GUARIDA BAR | 9179518643 |                   36 STREET |   11232
 50035012 |      BROOKLYN |       1876A |                                                        Soul Food |                               MAMA ROZ SOUL FOOD | 3477898135 |                   FULTON ST |   11233
 41688653 |     MANHATTAN |           1 |                                                 CafÃ©/Coffee/Tea |                                  STARBUCK COFFEE | 2123461283 |                  PACE PLAZA |   10038
 50054647 |      BROOKLYN |         807 |                                                           Bakery |                                 HONG KONG BAKERY | 9174557883 |                     42ND ST |   11232
 50032618 |        QUEENS |        4108 |                                                           Korean |                           DAEJI DAEJI KOREAN BBQ | 7188866797 |                    149TH PL |   11355
 50036072 |     MANHATTAN |        1351 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                                LUISA CHIMICHURRY | 2127811489 |          SAINT NICHOLAS AVE |   10033
 40700724 |     MANHATTAN |         165 |                                                          Italian |                                   SCALINI FEDELI | 2125280400 |                DUANE STREET |   10013
 50046157 |        QUEENS |        9245 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |      GREEN APPLE FOOD COURT /LATIN MEXICAN GRILL | 7186588887 |           GUY R BREWER BLVD |   11433
 41250691 |     MANHATTAN |         421 |                                                       Sandwiches |                                           SUBWAY | 2125322720 |                    2 AVENUE |   10010
 40371807 |        QUEENS |        4619 |                                                          Italian |                 AUNT BELLA'S REST OF LITTLE NECK | 7182254700 |            MARATHON PARKWAY |   11362
 41574344 |     MANHATTAN |          28 |                                                           French |                                          ALMANAC | 2129327566 |              7 AVENUE SOUTH |   10014
 41495616 |      BROOKLYN |         NKA |                                                         American |                       BROOKLYN BRIDGE GARDEN BAR | 3474248211 |        BROOKLYN BRIDGE PARK |   11201
 50037658 |     MANHATTAN |        1613 |                                                    Mediterranean |                                   HUMMUS KITCHEN | 2129880347 |                     2ND AVE |   10028
 41679915 | STATEN ISLAND |         272 |                                                          Mexican |                                 LA NUEVA CANASTA | 3474249647 |                   SAND LANE |   10305
 50048338 |        QUEENS |       13822 |                                                          Chinese |                                    DRAGON PALACE | 7187121300 |                FARMERS BLVD |   11434
 50007940 |     MANHATTAN |         225 |                                                         American |                                  LITTLE MUENSTER | 2127860186 |                  LIBERTY ST |   10281
 50013363 |         BRONX |        4513 |                                                         American |                        KELLY COMMONS MARKETPLACE | 7188627737 |      MANHATTAN COLLEGE PKWY |   10471
 40744238 |         BRONX |         151 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                           PICANTERIA EL BOTECITO | 7184017366 |          BRUCKNER BOULEVARD |   10454
 50012829 |      BROOKLYN |         232 |                                                 CafÃ©/Coffee/Tea |                                      THE CANTINE | 9175737765 |                      3RD ST |   11215
 40608422 |         BRONX |           1 |                                                         American |                        BEDFORD CAFE & RESTAURANT | 7183653416 | EAST BEDFORD PARK BOULEVARD |   10468
 41561546 |        QUEENS |         905 |                                                           Bakery |                                    RUDY'S BAKERY | 7188215890 |               SENECA AVENUE |   11385
 41576416 |     MANHATTAN |         237 |                                                         Japanese |                                            JUKAI | 2125889788 |            EAST   53 STREET |   10022
 40958136 |        QUEENS |           0 |                                                         American |                           SIX BLOCKS BAKERY CAFE | 7186519494 |           LAGUARDIA AIRPORT |   11369
 50007413 |        QUEENS |       16519 |                                                           Korean |                                FLUSHING BANGGANE | 7187622799 |               NORTHERN BLVD |   11358
 50009019 |     MANHATTAN |        1306 |                                                           Salads |                                       JUST SALAD | 2122441111 |                     1ST AVE |   10021
 50000419 |     MANHATTAN |       43-45 |                                                         American |                                      NATUREWORKS | 2123333020 |                 W 55 STREET |   10019
 41283984 | STATEN ISLAND |         150 |                                                       Sandwiches |                                           SUBWAY | 7187271777 |                  BAY STREET |   10301
 40364576 |     MANHATTAN |         311 |                                                           French |                                     TOUT VA BIEN | 2122650190 |            WEST   51 STREET |   10019
 40378774 |        QUEENS |        6967 |                                                         American |                                       FAME DINER | 7184784674 |                GRAND AVENUE |   11378
 50049009 |     MANHATTAN |          42 |                                                            Other |                        RESTAURANT ASSOCIATES LLC | 3477582694 |                    BROADWAY |   10004
 50049046 |        QUEENS |       15412 |                                                           Indian |                                     NAAN & GRILL | 7184134842 |               ROCKAWAY BLVD |   11434
 41718215 |     MANHATTAN |         251 |                                                         Japanese |                                   YAKITORI TOTTO | 2122454555 |            WEST   55 STREET |   10019
 50000095 |     MANHATTAN |         255 |                                                          Chinese |                          NEW JING HUI RESTAURANT | 2122838118 |                 W. 148TH ST |   10039
 50044781 |     MANHATTAN |         328 |                                                 CafÃ©/Coffee/Tea |                                 TERREMOTO COFFEE | 2122434300 |                   W 15TH ST |   10011
 50056581 |      BROOKLYN |         224 |                                                            Other |                                    THE GUMBO BRO | 2124016944 |                ATLANTIC AVE |   11201
 41362423 |        QUEENS |           0 |                                                         American |                      CIBO EXPRESS GOURMET MARKET | 6464835087 |           JFK INTL. AIRPORT |   11430
 41252214 |     MANHATTAN |         310 |                                                         American |                                       LAZY POINT | 2124637406 |               SPRING STREET |   10013
 41708947 |        QUEENS |        4914 |                                                         American |                         SECRETS GENTLEMAN'S CLUB | 6463533242 |            QUEENS BOULEVARD |   11377
 41350559 |         BRONX |          60 |                                                       Hamburgers |           BURGER KING, POPEYES LOUISIANA KITCHEN | 7188223678 |           METROPOLITAN OVAL |   10462
 50043150 |     MANHATTAN |         609 |                                                       Sandwiches |                                BETWEEN THE BREAD | 2127651687 |                   W 27TH ST |   10001
 50041565 |        QUEENS |        3125 |                                                            Pizza |                                 Sicilia Pizzeria | 3477068525 |                 THOMSON AVE |   11101
 50039126 |      BROOKLYN |         201 |                                  Ice Cream, Gelato, Yogurt, Ices |                                DAVEY'S ICE CREAM | 6462458414 |                 BEDFORD AVE |   11211
 41186217 |     MANHATTAN |          90 |                                                         American |                                   THE LITTLE OWL | 2127414695 |              BEDFORD STREET |   10014
 50044421 |     MANHATTAN |        4961 |                                                         Armenian |                                      GARDEN CAFE | 3478658750 |                    BROADWAY |   10034
 50051009 |         BRONX |        2367 |                                                    Pizza/Italian |                               BEST ITALIAN PIZZA | 7189336780 |             GRAND CONCOURSE |   10468

---MORE---
 id       | borough       | buildingnum | cuisinetype                                                      | name                                             | phone      | street                  | zipcode
----------+---------------+-------------+------------------------------------------------------------------+--------------------------------------------------+------------+-------------------------+---------
 41722442 |        QUEENS |        4508 |                                                         American |                            SIDETRACKS RESTAURANT | 7187863570 |        QUEENS BOULEVARD |   11104
 50014500 |      BROOKLYN |         332 |                                                         American |                              CROWN FRIED CHICKEN | 3475334461 |             CENTRAL AVE |   11221
 41550728 |      BROOKLYN |        3019 |                                                             Thai |                                      THAI TONY'S | 7184366932 |   FORT HAMILTON PARKWAY |   11218
 50015221 |      BROOKLYN |        1615 |                                                          Chinese |                                     CHINA DRAGON | 7188568656 |              CHURCH AVE |   11226
 40404074 |     MANHATTAN |         750 |                                                         American |                         MORGAN STANLEY CAFETERIA | 2127621841 |                7 AVENUE |   10019
 41408773 |        QUEENS |       19603 |                                                           Donuts |                                   DUNKIN' DONUTS | 7184641097 |   GRAND CENTRAL PARKWAY |   11423
 41015455 | STATEN ISLAND |         430 |                                                         American |                                       APPLEBEE'S | 7189807800 |           NEW DORP LANE |   10306
 40369958 |     MANHATTAN |         210 |                                                            Steak |                               SPARKS STEAK HOUSE | 2126874855 |        EAST   46 STREET |   10017
 50018503 |     MANHATTAN |          65 |                                                          Chinese |                                  VIVI BUBBLE TEA | 2126581588 |                W 8TH ST |   10011
 50010679 | STATEN ISLAND |        3945 |                                                          Chinese |                                    LUCKY FORTUNE | 7189841120 |                AMBOY RD |   10308
 41335678 |         BRONX |         980 |                                                           Donuts |                                   DUNKIN' DONUTS | 7182311132 |        EAST  233 STREET |   10466
 50036114 |     MANHATTAN |          59 |                                                         American |                                     LUCKY STRIKE | 2129410772 |                GRAND ST |   10013
 41693382 |     MANHATTAN |          96 |                                                 CafÃ©/Coffee/Tea |                                       FAIR FOLKS | 2154106821 |     WEST HOUSTON STREET |   10012
 50008566 |      BROOKLYN |        2145 |                                                     Delicatessen |                                 KNAPP BAGEL CAFE | 7189431525 |                KNAPP ST |   11229
 41634834 |        QUEENS |        4729 |                                                         American |                                KARAOKE CHRISTMAS | 7182242434 |          BELL BOULEVARD |   11361
 50017852 |     MANHATTAN |         115 |                                                           Indian |                                      CHOTE NAWAB | 2126794603 |           LEXINGTON AVE |   10016
 50038572 |        QUEENS |        7001 |                                                          Chinese |                          CHINA KINGS 70TH STREET | 7186348257 |        BEACH CHANNEL DR |   11692
 41244494 |      BROOKLYN |        1299 |                                                    Jewish/Kosher |                           SCHNITZI SCHNITZEL BAR | 7183384015 |        CONEY ISLAND AVE |   11230
 50053926 |     MANHATTAN |         243 |                                                            Other |                             HOT N JUICY CRAWFISH | 8176902311 |               W 14TH ST |   10011
 40834812 |     MANHATTAN |         166 |                                                         American |                             DANTE'S GOURMET FOOD | 2122332255 |          WILLIAM STREET |   10038
 40402893 |     MANHATTAN |           8 |                                                          Italian |                     COLUMBUS CITIZENS FOUNDATION | 2122499923 |        EAST   69 STREET |   10021
 41710099 |      BROOKLYN |        7102 |                                                         American |                                  INDIGO MURPHY'S | 7189211013 |   FORT HAMILTON PARKWAY |   11228
 41271436 |     MANHATTAN |         131 |                                                         Japanese |                                        MATSUNOYA | 6466928143 |          EAST 45 STREET |   10017
 41297316 |     MANHATTAN |         854 |                                                          Mexican |                           CHIPOTLE MEXICAN GRILL | 2127574312 |                8 AVENUE |   10019
 41081535 |      BROOKLYN |          40 |                                                         American |                          EDDIE JR'S SPORT LOUNGE | 7183848671 |            MARCY AVENUE |   11211
 50045140 |     MANHATTAN |         108 |                                                          Chinese |                        AUNTIE GUAN'S KITCHEN 108 | 2122068388 |               W 14TH ST |   10011
 40388901 |     MANHATTAN |         113 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                        EL CASTILLO DE JAGUA REST | 2129826412 |        RIVINGTON STREET |   10002
 41070415 |     MANHATTAN |         370 |                                                         Japanese |                                             GARI | 2123624816 |         COLUMBUS AVENUE |   10024
 50033976 |     MANHATTAN |         390 |                                                          Seafood |                                        SEAMORE'S | 2127306005 |               BROOME ST |   10013
 50043434 |     MANHATTAN |         859 |                                                         American |                                         RISE BAR | 9174057905 |                 9TH AVE |   10019
 41110973 |      BROOKLYN |        3175 |                                                          Spanish |                             EL GRAN MAR DE PLATA | 7188271717 |           FULTON STREET |   11208
 41387014 |      BROOKLYN |        6919 |                                                          Chinese |                                     MALAY BAKERY | 7182562626 |      NEW UTRECHT AVENUE |   11228
 50051543 |        QUEENS |        4113 |                                                            Other |                                  HARMONY KARAOKE | 9175631031 |                150TH ST |   11355
 41490270 |     MANHATTAN |         245 |                                                             Thai |                        BROADWAY THAI @TOM & TOON | 2122264565 |        WEST   51 STREET |   10019
 50017725 |        QUEENS |        9015 |                                   Juice, Smoothies, Fruit Salads |                                            TBAAR | 3473503522 |             QUEENS BLVD |   11373
 41702179 |      BROOKLYN |        3386 |                                                          Spanish |                      EL NUEVO BARZOLA RESTAURANT | 7184843332 |         ATLANTIC AVENUE |   11208
 50053174 |     MANHATTAN |         348 |                                                          Seafood |                                   SUSHI ON JONES | 5163765951 |                  BOWERY |   10012
 50011464 |     MANHATTAN |         882 |                                                           Donuts |                   DUNKIN' DONUTS, BASKIN ROBBINS | 6465900946 |           LEXINGTON AVE |   10065
 41177892 |     MANHATTAN |        2549 |                                                            Pizza |                                  LAKE COMO PIZZA | 2127400110 |        AMSTERDAM AVENUE |   10033
 50046510 |         BRONX |        3467 |                                                            Pizza |                                J & M BELLA PIZZA | 6463593492 |               BOSTON RD |   10469
 50041850 |      BROOKLYN |        1454 |                                                         Armenian |                               PURITAN RESTAURANT | 7186214714 |                 86TH ST |   11228
 41314155 |     MANHATTAN |        7680 |                                                         Moroccan |                                        THE KIOSK | 2123489010 |        EAST  116 STREET |   10029
 50007375 |     MANHATTAN |          16 |                                                          Seafood |                           RED HOOK LOBSTER POUND | 2127777225 |                EXTRA PL |   10003
 50050106 |      BROOKLYN |         733 |                                                          Mexican |                                EL CHARRO POBLANO | 7188857365 |              CHURCH AVE |   11218
 41631760 |     MANHATTAN |         312 |                                                          Chinese |                DONG CHUN HONG CHINESE RESTAURANT | 2122687888 |                5 AVENUE |   10001
 41659144 |        QUEENS |       13846 |                                                 CafÃ©/Coffee/Tea |                                           CAFE Y | 7186145357 |      NORTHERN BOULEVARD |   11354
 50032820 |      BROOKLYN |         625 |                                                      Continental |                              HOLIDAY INN EXPRESS | 7187971133 |                UNION ST |   11215
 50043715 |     MANHATTAN |           2 |                                                            Steak |                      PAT LAFRIEDA MEAT PURVEYORS | 9173352685 |                PENN PLZ |   10121
 41360136 |     MANHATTAN |         346 |                                                         American |                             BUTTERFIELD CATERING | 2127728782 |        EAST   92 STREET |   10128
 40717559 |        QUEENS |        7049 |                                                         American |                                 BILLIARD COMPANY | 7185207665 |           AUSTIN STREET |   11375
 50000504 |        QUEENS |        4209 |                                                         American |                                        MAMABITES | 3473617735 |               28 STREET |   11101
 50002295 |      BROOKLYN |        1501 |                                                       Sandwiches |                                           SUBWAY | 7183450381 |              PITKIN AVE |   11212
 41696147 |      BROOKLYN |         274 |                                                         American |                                BREUCKELEN COLONY | 7182220280 |                4 AVENUE |   11215
 50047842 | STATEN ISLAND |          79 |                                                            Other |                               THE BELVEDERE CLUB | 7184206040 |              HOWARD AVE |   10301
 41155515 |     MANHATTAN |         170 |                                                 CafÃ©/Coffee/Tea |                               BUTTERFIELD MARKET | 2122887800 |        EAST   70 STREET |   10021
 41547884 |     MANHATTAN |          13 |                                                          Chinese |                                   NOODLE VILLAGE | 2122330788 |             MOTT STREET |   10013
 41678642 |        QUEENS |        8506 |                                                          Chinese |                              NEW GOOD TASTE FOOD | 7182359585 |           PITKIN AVENUE |   11417
 50050701 |        QUEENS |      23316A |                                                            Other |                              FREDERICK SOUL HOLE | 9293563073 |            MERRICK BLVD |   11422
 50051927 |     MANHATTAN |        2232 |                                                          Chicken |                            KENNEDY FRIED CHICKEN | 7182106999 |                 3RD AVE |   10035
 50043883 |        QUEENS |        8101 |                                                          Spanish |                      SAL RESTAURANT BAR & LOUNGE | 7182551241 |           NORTHERN BLVD |   11372
 50012644 |      BROOKLYN |      599603 |                                                         Armenian |                                      SILENT BARN | 6462399288 |            BUSHWICK AVE |   11206
 50017303 |      BROOKLYN |        3021 |                                                   Middle Eastern |                                           BATATA | 3475991260 |      FORT HAMILTON PKWY |   11218
 50042174 |         BRONX |         517 |                                                          Spanish |                          DARY'S RESTAURANT & BAR | 7186187863 |              E 180TH ST |   10457
 40612297 |     MANHATTAN |          58 |                                                         Japanese |                                   ISE MENKUI-TEI | 2127078702 |        WEST   56 STREET |   10019
 50039445 |     MANHATTAN |         245 |                                                         American |            GUCKENHEIMER @ TWITTER NYC COFFEE BAR | 4135758865 |               W 17TH ST |   10011
 40369667 |      BROOKLYN |         846 |                                                       Hamburgers |                                     WHITE CASTLE | 7187563377 |        EMPIRE BOULEVARD |   11213
 50009313 | STATEN ISLAND |         677 |                                                          Chinese |                               NEW PHOENIX PALACE | 7182735228 |                  BAY ST |   10304
 41032444 |     MANHATTAN |         550 |                                                         Japanese |                                  THE PRIME GRILL | 2127291819 |          MADISON AVENUE |   10022
 40705487 |     MANHATTAN |        1090 |                                                     Delicatessen |                             STROKOS GOURMET DELI | 2126662121 |           AMSTERDAM AVE |   10025
 40910784 |     MANHATTAN |         117 |                                                         American |                         JIMBO'S HAMBURGER PALACE | 2129429769 |              DYCKMAN ST |   10040
 40935269 |     MANHATTAN |         665 |                                                          Mexican |                              TULCINGO RESTAURANT | 2122625510 |               10 AVENUE |   10036
 41582999 |     MANHATTAN |        1548 |                                                          Tex-Mex |                                   TACOS EL PAISA | 9175210972 |   SAINT NICHOLAS AVENUE |   10040
 50013317 |      BROOKLYN |        5411 |                                                          Chinese |                                BUBBLE TEA- B.B.Q | 7184353386 |                 7TH AVE |   11220
 41630837 |      BROOKLYN |        7108 |                                                          Chinese |                               RED SUN RESTAURANT | 7182348880 |               20 AVENUE |   11204
 41558918 |     MANHATTAN |         131 |                                                         American |                             ROGER WILLIAMS HOTEL | 2124487000 |          MADISON AVENUE |   10016
 41095477 |      BROOKLYN |        1014 |                                                 CafÃ©/Coffee/Tea |                                          OUTPOST | 7186361260 |           FULTON STREET |   11238
 41392820 |     MANHATTAN |         304 |                                                       Sandwiches |                                    QUIZNO'S SUBS | 2127364400 |          WEST 34 STREET |   10001
 41290194 |        QUEENS |       13536 |                                                        Caribbean |                          G'S RESTAURANT & BAKERY | 7185290290 |      ROCKAWAY BOULEVARD |   11420
 50032885 |     MANHATTAN |          39 |                                   Sandwiches/Salads/Mixed Buffet |                                       STOP & EAT | 2122169196 |               W 31ST ST |   10001
 40401513 |      BROOKLYN |         522 |                                                    Pizza/Italian |                                 ROCCO'S PIZZERIA | 7189968839 |          NEPTUNE AVENUE |   11224
 50047657 |     MANHATTAN |         404 |                                                          Mexican |                            CIPOTLE MEXICAN GRILL | 2122262172 |                BROADWAY |   10013
 50051036 |         BRONX |         469 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                      EL FAISAN DE ORO RESTAURANT | 3479727667 |              E 156TH ST |   10455
 41273539 |      BROOKLYN |        7812 |                                                         Japanese |                         SAPPORO JAPANESE CUISINE | 7187483322 |                3 AVENUE |   11209
 41184311 |     MANHATTAN |        1257 |                                                        Caribbean | WINSTON & TEE EXPRESS JERK CHICKEN AND CARIBBEAN | 2128606831 |             PARK AVENUE |   10029
 41427803 |        QUEENS |       10240 |                                                      Continental |                            HAMPTON INN LAGUARDIA | 7186726600 |       DITMARS BOULEVARD |   11369
 41372259 |         BRONX |        2407 |                                                          Italian |                          ANN & TONY'S RESTAURANT | 7189331469 |           ARTHUR AVENUE |   10458
 50004854 |     MANHATTAN |         235 |                                                 CafÃ©/Coffee/Tea |                                     A&E Networks | 2128576313 |               E 45TH ST |   10017
 50000965 |     MANHATTAN |         723 |                                                          Turkish |                                      ADANA GRILL | 2129050000 |              3RD AVENUE |   10017
 41689402 |     MANHATTAN |         752 |                                                             Thai |                                        KARE THAI | 2127657800 |               10 AVENUE |   10019
 41317244 |     MANHATTAN |         413 |                                                         American |                                      FIFTY PACES | 6466021300 |          EAST 12 STREET |   10009
 50046579 |         BRONX |         866 |                                                         American |                                     BIRCH COFFEE | 9178416564 |         HUNTS POINT AVE |   10474
 50008644 |     MANHATTAN |         537 |                                                           Bakery |                           COMPANY CATERED EVENTS | 2122650072 |           EDGECOMBE AVE |   10032
 41348434 |     MANHATTAN |          77 |                                                         American |                                       BINGO DELI | 2124879200 |            PEARL STREET |   10004
 50037329 |        QUEENS |        8602 |                                                          Spanish |                                           BACHUE | 7187797975 |                37TH AVE |   11372
 50051873 |        QUEENS |       13462 |                                                            Pizza |                                      BELLA PIZZA | 7185283900 |        SPRINGFIELD BLVD |   11413
 50005474 |      BROOKLYN |         358 |                                                         American |                                    CAMILA'S CAFE | 3473852394 |             COLUMBIA ST |   11231
 50047794 |         BRONX |        5523 |                                                          Spanish |                                   PARILLA LATINA | 7185436300 |                BROADWAY |   10463
 40990288 |     MANHATTAN |         210 |                                                         American |                      PUBLIC RESTAURANT/THE DAILY | 2123437011 |        ELIZABETH STREET |   10012
 41182162 |      BROOKLYN |         273 |                                                         American |                                       ZOMBIE HUT | 7188753433 |            SMITH STREET |   11231
 40401155 |        QUEENS |        3331 |                                                           Bakery |                                  D'AQUILA BAKERY | 7188864800 | FRANCIS LEWIS BOULEVARD |   11358

---MORE---
 id       | borough   | buildingnum | cuisinetype                                                      | name                                    | phone      | street                    | zipcode
----------+-----------+-------------+------------------------------------------------------------------+-----------------------------------------+------------+---------------------------+---------
 41186822 |    QUEENS |        8308 |                                                            Pizza |                            THOMAS PIZZA | 7184465388 |                 37 AVENUE |   11372
 50000844 |  BROOKLYN |          93 |                                                       Sandwiches |                                  SUBWAY | 7184376941 |             CHURCH AVENUE |   11218
 41487281 |    QUEENS |       12023 |                                                           Indian |             GOLDEN TERRACE BANQUET HALL | 7188505300 |           ATLANTIC AVENUE |   11418
 50011889 |    QUEENS |        5907 |                                                          Chinese |      NEW CHOI HEE II CHINESE RESTAURANT | 7184161010 |                 GRAND AVE |   11378
 41713485 |  BROOKLYN |         752 |                                                          Chinese |                           EAST MET WEST | 7182187777 |       METROPOLITAN AVENUE |   11211
 50000947 | MANHATTAN |        1099 |                                                           Donuts |                          DUNKIN' DONUTS | 2125889495 |                   1ST AVE |   10065
 50035494 |    QUEENS |        9715 |                                                          African |                 DOUNET HALAL RESTAURANT | 7182717199 |                  57TH AVE |   11368
 41637267 |    QUEENS |       21510 |                                                          Chinese |         PANDA GARDEN CHINESE RESTAURANT | 7182258899 |             NORTHERN BLVD |   11361
 41193088 | MANHATTAN |         227 |                                                          Mexican |                                MOJITO'S | 2128288635 |          EAST  116 STREET |   10029
 41191810 | MANHATTAN |      939312 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                       CARACAS AREPA BAR | 2125292314 |          EAST    7 STREET |   10009
 50045450 | MANHATTAN |         118 |                                                     Delicatessen |          MISS K'S ITALIAN EATERY & CAFE | 2126892250 |               MADISON AVE |   10016
 50016433 |  BROOKLYN |         311 |                                                       Sandwiches |                                BOOMWICH | 7186439229 |              ATLANTIC AVE |   11201
 41335405 |    QUEENS |       13530 |                                                         American |            RADISSON JFK- CAFE ONE FORTY | 7183222300 |                140 STREET |   11436
 50045438 |    QUEENS |       23316 |                                                          Chicken |                                CHICK IN | 7187763776 |              HILLSIDE AVE |   11427
 50002360 |     BRONX |         501 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |       LA ESQUINITA DEL SABOR RESTAURANT | 7183284222 |        HUNTS POINT AVENUE |   10474
 41235443 | MANHATTAN |         628 |                                                          Italian |                                   NIZZA | 2129561800 |                  9 AVENUE |   10036
 40393378 | MANHATTAN |        1271 |                                                         American |                        E.J LUNCHEONETTE | 2124720600 |              THIRD AVENUE |   10021
 41297769 | MANHATTAN |        3845 |                                                          Seafood |                    BROTHERS FISH MARKET | 2127811899 |                  BROADWAY |   10032
 41719497 |  BROOKLYN |        1642 |                                                       Hamburgers |                              MCDONALD'S | 7184849413 |             PITKIN AVENUE |   11212
 41628427 |  BROOKLYN |        1040 |                                                          Chicken |                                     KFC | 3474850933 |            BEDFORD AVENUE |   11205
 50038040 |    QUEENS |         NKA |                                                            Pizza |                                     PZA | 7186790452 |             JFK INTL ARPT |   11422
 41258209 |  BROOKLYN |        1222 |                                                          Chinese |             NEW HONG KONG RESTAURANT II | 7189408371 |            CORTELYOU ROAD |   11218
 50046048 | MANHATTAN |        3631 |                                                 CafÃ©/Coffee/Tea |                          UPTOWN BOURBON | 6469186627 |                  BROADWAY |   10031
 50050501 | MANHATTAN |        1396 |                                                           Indian |                 BAWARCHI INDIAN CUISINE | 6464098850 |               MADISON AVE |   10029
 41636692 | MANHATTAN |         153 |                                                            Pizza |                    F & F 99 CENTS PIZZA | 2122535399 |                  AVENUE C |   10009
 50055622 |    QUEENS |       14922 |                                                          Chinese |                                YAX XUAN | 6463621995 |                  41ST AVE |   11355
 41158485 | MANHATTAN |           5 |                                                           Donuts |                          DUNKIN' DONUTS | 2127320406 |                PARK PLACE |   10007
 41583286 |  BROOKLYN |         409 |                                                         American |                             SHAKE SHACK | 7183077599 |             FULTON STREET |   11201
 41706018 | MANHATTAN |         104 |                                                           Bakery |                           PAIN D'EPICES | 2124961450 |          WEST   70 STREET |   10023
 41362561 |    QUEENS |           0 |                                                         American |                 ILLY/VELOCITY BAR (EC2) | 7186566210 | JFK INTERNATIONAL AIRPORT |   11430
 40545573 |    QUEENS |        3105 |                                                         American |                       THE NEPTUNE DINER | 7182784853 |         ASTORIA BOULEVARD |   11102
 41624508 |  BROOKLYN |        6812 |                                                   Middle Eastern |                           NABLUS SWEETS | 7187481214 |                  5 AVENUE |   11220
 40763888 | MANHATTAN |        1720 |                                                          Chinese |                               CHEF HO'S | 2123489444 |                  2 AVENUE |   10128
 50042658 | MANHATTAN |        2089 |                                                          Seafood |           FISH & SHRIMP RESTAURANT SPOT | 2127955562 |             AMSTERDAM AVE |   10032
 50051924 | MANHATTAN |         177 |                                                 CafÃ©/Coffee/Tea |                             CAFE GRUMPY | 2122266810 |                   MOTT ST |   10012
 41547472 | MANHATTAN |         683 |                                                         American |                    MAOZ Falafel & Grill | 2122652315 |                  8 AVENUE |   10036
 40574346 | MANHATTAN |          75 |                                               Soups & Sandwiches |                      HALE & HEARTY SOUP | 2122552400 |                  9 AVENUE |   10011
 41662163 |  BROOKLYN |        1635 |                                                    Jewish/Kosher |                             WOLF & LAMB | 7186274676 |       CONEY ISLAND AVENUE |   11230
 41146469 |    QUEENS |        4318 |                                                            Pizza |                               ANI PIZZA | 7182788806 |                 25 AVENUE |   11103
 41665945 |  BROOKLYN |         140 |                                                 CafÃ©/Coffee/Tea |                         BARCEY'S COFFEE | 7184848183 |        ST NICHOLAS AVENUE |   11237
 40394066 | MANHATTAN |         148 |                                                           Indian |                           BOMBAY MASALA | 2123028150 |          WEST   49 STREET |   10019
 50017046 | MANHATTAN |         144 |                                                         American |                  NATUREWORKS RESTAURANT | 2129120020 |                 W 37TH ST |   10018
 50009814 |    QUEENS |        4711 |                                                             Thai |                  GAKYI ZOMPE RESTAURANT | 9178326919 |                  47TH AVE |   11377
 41056159 | MANHATTAN |      235237 |                                                          Italian |                             LA MASSERIA | 2125822111 |          WEST   48 STREET |   10036
 41583233 | MANHATTAN |          97 |                                   Juice, Smoothies, Fruit Salads |                        JUICE GENERATION | 2126750800 |          GREENWICH AVENUE |   10014
 41180852 |    QUEENS |        2906 |                                                             Thai |                           BANGKOK TASTY | 7185458203 |                 23 AVENUE |   11105
 40553581 |     BRONX |      337185 |                                                          Chicken |                           BOSTON MARKET | 7188240440 |       EAST TREMONT AVENUE |   10461
 41299914 |    QUEENS |        3904 |                                                           Korean |            CHUNG MOO ROLL RICE & DONGAS | 7183086582 |              UNION STREET |   11354
 50056770 | MANHATTAN |         519 |                                                            Other |                                   ESSEN | 2122901515 |                   8TH AVE |   10018
 41644027 | MANHATTAN |         229 |                                                           Indian |                   THE KATI ROLL COMPANY | 2128881700 |          EAST   53 STREET |   10022
 50006410 |  BROOKLYN |        1476 |                                                          Spanish |                       KALINA RESTAURANT | 7189191111 |                  BROADWAY |   11221
 50046939 |  BROOKLYN |        5119 |                                                            Pizza |                         ARMANDO'S PIZZA | 3474624150 |                  AVENUE U |   11234
 50053836 |    QUEENS |        2905 |                                                 CafÃ©/Coffee/Tea |                          COFFEE MART 36 | 3474817443 |                  36TH AVE |   11106
 50049679 |    QUEENS |       12710 |                                                 CafÃ©/Coffee/Tea |                                 XS CAFE | 7186297385 |               LIBERTY AVE |   11419
 50006296 | MANHATTAN |         934 |                                                         American |                                 REVIVER | 9174751711 |                   8TH AVE |   10019
 50004117 |    QUEENS |       13920 |                                                        Caribbean |                    G's RESTAURANT & BAR | 3478948577 |                  243RD ST |   11422
 41472216 | MANHATTAN |         342 |                                   Sandwiches/Salads/Mixed Buffet |                           PRET A MANGER | 2125647579 |                  7 AVENUE |   10001
 40727609 | MANHATTAN |         160 |                                                            Irish |                       THE FULL SHILLING | 2124223855 |              PEARL STREET |   10005
 41609204 | MANHATTAN |         241 |                                                         American |                              LA GAMELLE | 2123880052 |                    BOWERY |   10002
 41148666 | MANHATTAN |         140 |                                                     Delicatessen |                               CAFE DUKE | 2124450010 |          WEST   51 STREET |   10020
 50049072 |    QUEENS |        3402 |                                                         Japanese |                                GOWASABI | 7182047354 |                  30TH AVE |   11103
 50042027 | MANHATTAN |         209 |                                                 CafÃ©/Coffee/Tea |                                GONG CHA | 2127777286 |                 E 14TH ST |   10003
 40737930 | MANHATTAN |          55 |                                                 CafÃ©/Coffee/Tea |                               STARBUCKS | 2127507140 |          EAST   53 STREET |   10022
 50056400 | MANHATTAN |         151 |                                                            Other |                             AU BON PAIN | 6178975079 |                 W 34TH ST |   10001
 50002789 |  BROOKLYN |        1394 |                                                          Chinese |                     SING WAH RESTAURANT | 7187782216 |            SAINT JOHNS PL |   11213
 41393597 |    QUEENS |        6109 |                                                          Chinese |                       TEA SHOP & BAKERY | 7188866889 |            UTOPIA PARKWAY |   11365
 41683812 | MANHATTAN |          50 |                                                          Chinese |                      SUNRISE RESTAURANT | 2126258199 |           ELDRIDGE STREET |   10002
 50043941 | MANHATTAN |         321 |                                                         American |               CORK & KALE AT EVEN HOTEL | 2123560034 |                 W 35TH ST |   10001
 41183402 | MANHATTAN |          77 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                       RUBEN'S EMPANADAS | 2123616323 |              PEARL STREET |   10004
 50049610 |    QUEENS |        6403 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                    EMPANADAS MONUMENTAL | 3476124388 |             ROOSEVELT AVE |   11377
 41528816 | MANHATTAN |          27 |                                                         American | UNION SQUARE CATERING FACILITY BALLROOM | 2122437969 |         UNION SQUARE WEST |   10003
 41450360 |  BROOKLYN |      111416 |                                                          Mexican |           EL TEQUILERO BAR & RESTAURANT | 3472755557 |                  AVENUE U |   11223
 41156699 | MANHATTAN |         233 |                                                         American |                 WOOLWORTH TOWER KITCHEN | 2125712930 |                  BROADWAY |   10002
 41396651 |     BRONX |           1 |                                                         American |                               STAND 217 | 9172843260 |          EAST  161 STREET |   10451
 40391913 | MANHATTAN |         145 |                                                         Japanese |                         THE NIPPON CLUB | 2125812223 |          WEST   57 STREET |   10019
 50003699 |  BROOKLYN |         696 |                                                 CafÃ©/Coffee/Tea |                               KONDITORI | 3476898470 |            WASHINGTON AVE |   11238
 41224668 |    QUEENS |        2401 |                                                      Continental |               U.N. FEDERAL CREDIT UNION | 3474183702 |                   44 ROAD |   11101
 41636189 | MANHATTAN |          85 |                                                       Hamburgers |                              BAREBURGER | 2125108610 |                  2 AVENUE |   10003
 41659711 |  BROOKLYN |         135 |                                                 CafÃ©/Coffee/Tea |                        SWEETLEAF COFFEE | 9178326726 |               KENT AVENUE |   11249
 41404865 |  BROOKLYN |        1661 |                                                          Chinese |                      NEW ZHANG'S GARDEN | 7189533782 |            ST JOHNS PLACE |   11233
 50033808 | MANHATTAN |         204 |                                                          Italian |                                   BRUNO | 2125983080 |                 E 13TH ST |   10003
 50016241 |    QUEENS |        2525 |                                                          Chinese |            FATIMA HALAL KITCHEN ASTORIA | 7182780080 |                  BROADWAY |   11106
 41393496 |  BROOKLYN |        1541 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                                VAQUEROS | 7183811042 |             MYRTLE AVENUE |   11237
 41493340 |     BRONX |        5648 |                                                         Japanese |         TOKYO HOUSE JAPANESE RESTAURANT | 7186016877 |          RIVERDALE AVENUE |   10471
 41523650 | MANHATTAN |          37 |                                                         American |                     NEW YORK YACHT CLUB | 2123821000 |          WEST   44 STREET |   10036
 41492598 |    QUEENS |        5963 |                                                          Chinese |           SUPER BOWL CHINESE RESTAURANT | 7188941234 |                   55 ROAD |   11378
 41540906 | MANHATTAN |         400 |                                                          Italian |                                AI FIORI | 2126138660 |                  5 AVENUE |   10018
 40786910 |    QUEENS |       17150 |                                                          Chicken |                           BOSTON MARKET | 7184450425 |        NORTHERN BOULEVARD |   11358
 50032689 |  BROOKLYN |        1869 |                                                          Chinese |                      LIU'S SHANGHAI INC | 7182566868 |                  BATH AVE |   11214
 50051935 |    QUEENS |       18402 |                                                            Other |                              PAK HAANDI | 7188862940 |       HORACE HARDING EXPY |   11365
 41708362 | MANHATTAN |         102 |                                   Juice, Smoothies, Fruit Salads |                       MAGIC MIX JUICERY | 6464540680 |             FULTON STREET |   10038
 50051087 |    QUEENS |        7917 |                                                          Chinese |                         WALLY'S KITCHEN | 718366367_ |                MYRTLE AVE |   11385
 50048685 | MANHATTAN |        1270 |                                                          Chicken |                   KENNEDY FRIED CHICKEN | 9172946335 |        SAINT NICHOLAS AVE |   10033
 41042466 |    QUEENS |       10801 |                                                  Bagels/Pretzels |                         BOARDWALK BAGEL | 7186343200 |      ROCKAWAY BEACH DRIVE |   11694
 40395343 | MANHATTAN |         340 |                                                           French |                                   FELIX | 2124310021 |             WEST BROADWAY |   10013
 41327232 |     BRONX |         957 |                                                    Pizza/Italian |                     T-BROTHERS PIZZERIA | 3472843915 |              ALDUS STREET |   10459
 41411067 |    QUEENS |        3533 |                                                         American |                    STUDIO SQUARE GARDEN | 7183831001 |                 36 STREET |   11106
 50052373 |  BROOKLYN |        6417 |                                                            Other |            LA CEMITA MEXICAN GRILL CORP | 7183762364 |                  20TH AVE |   11204
 40896929 |  BROOKLYN |          52 |                                                     Delicatessen |                             COURT ORDER | 7189359300 |              COURT STREET |   11201
 41288582 |     BRONX |         653 |                                                          Mexican |                  XOCHIMILCO FAMILY REST | 7184025400 |            MELROSE AVENUE |   10455

---MORE---
 id       | borough       | buildingnum | cuisinetype                                                      | name                                            | phone      | street                    | zipcode
----------+---------------+-------------+------------------------------------------------------------------+-------------------------------------------------+------------+---------------------------+---------
 41046685 |     MANHATTAN |         990 |                                                           French |                              CREPES ON COLUMBUS | 2122220259 |           COLUMBUS AVENUE |   10025
 50044651 |        QUEENS |       17306 |                                                        Caribbean |                    BERBICE BAR  AND  RESTAURANT | 7182976100 |               JAMAICA AVE |   11432
 40640495 |     MANHATTAN |        1232 |                                                         American |                                3 GUYS RESTURANT | 2123693700 |            MADISON AVENUE |   10128
 50039408 |     MANHATTAN |          47 |                                                 CafÃ©/Coffee/Tea |                                      JES COFFEE | 6464623398 |                 MARKET ST |   10002
 41403323 |     MANHATTAN |         538 |                                                         American |                                       BLUE RUIN | 9173467043 |                  9 AVENUE |   10018
 41600160 |     MANHATTAN |    11011109 |                                                 CafÃ©/Coffee/Tea |                                       STARBUCKS | 2123823917 |    AVENUE OF THE AMERICAS |   10036
 40634433 |        QUEENS |       24809 |                                                           Donuts |                                  DUNKIN' DONUTS | 7182250513 |        NORTHERN BOULEVARD |   11362
 41555969 |        QUEENS |        4024 |                                                         American |                               CHUCK E. CHEESE'S | 7183210465 |   COLLEGE POINT BOULEVARD |   11354
 50045207 |     MANHATTAN |         719 |                                                            Asian |                                        THE SPOT | 2128181188 |                   2ND AVE |   10016
 50014293 |      BROOKLYN |        387A |                                                          Mexican |                           EL PASO MEXICAN GRILL | 3473053600 |              FLATBUSH AVE |   11238
 40934918 |      BROOKLYN |          63 |                                                          Italian |                                        SCOPELLO | 7188521100 |          LAFAYETTE AVENUE |   11217
 40372485 |      BROOKLYN |        2414 |                                                         American |      VETERANS OF FOREIGN WARS POST #107 CANTEEN | 7187696094 |          GERRITSEN AVENUE |   11229
 41222773 |     MANHATTAN |          55 |                                                           Donuts |                  DUNKIN' DONUTS, BASKIN ROBBINS | 2122454655 |          WEST   55 STREET |   10019
 41616574 |     MANHATTAN |          75 |                                                         Armenian |                                     THE TIPPLER | 2122060000 |                  9 AVENUE |   10011
 40731158 |     MANHATTAN |         237 |                                                         American |                                        FISH BAR | 6463190293 |          EAST    5 STREET |   10003
 50036218 |     MANHATTAN |        1700 |                                                       Sandwiches |                                       STARBUCKS | 2126159700 |                  BROADWAY |   10019
 50032788 |     MANHATTAN |         162 |                                                       Vegetarian |                                         WASSAIL | 6469186835 |                ORCHARD ST |   10002
 41708795 |        QUEENS |        7623 |                                                 CafÃ©/Coffee/Tea |                                    TEA CUP CAFE | 7184262222 |           WOODSIDE AVENUE |   11373
 41395219 |     MANHATTAN |         341 |                                                     Delicatessen |                   HEALTHY CHOICE DELI AND PIZZA | 2122799221 |                  7 AVENUE |   10001
 50044520 |     MANHATTAN |           4 |                                                         American |                                  GOLD BAR B BT6 | 2124656273 |                  PENN PLZ |   10121
 50005053 |      BROOKLYN |         235 |                                                           Indian |                                           RASOI | 7183991300 |                DEKALB AVE |   11205
 41571511 |         BRONX |        1956 |                                                          Chicken |                           KENNEDY FRIED CHICKEN | 7184665118 |             JEROME AVENUE |   10453
 50019043 |     MANHATTAN |         433 |                                                 CafÃ©/Coffee/Tea |                     NYU COLLEGE OF NURSING CAFE | 2129925770 |                   1ST AVE |   10010
 50045331 |     MANHATTAN |        1177 |                                                         American |                 RESTAURANT MARKETING ASSOCIATES | 2126427292 |              AVE AMERICAS |   10036
 50040423 |     MANHATTAN |         339 |                                                          Chinese |                                     HUNAN MANOR | 2126822883 |             LEXINGTON AVE |   10016
 50053326 |      BROOKLYN |         727 |                                                         Japanese |                                        MIRAKUYA | 7185763279 |              FLUSHING AVE |   11206
 41696825 |        QUEENS |       14527 |                                                        Caribbean |                        CHARLEY DELI AND KITCHEN | 7182761508 |                228 STREET |   11413
 41004797 |     MANHATTAN |          36 |                                                         American |                                      LINKS CLUB | 2128388181 |          EAST   62 STREET |   10065
 41722730 |      BROOKLYN |         226 |                                                           Indian |                                    AGRA HEIGHTS | 7184435700 |             WILSON AVENUE |   11237
 40700293 |      BROOKLYN |         109 |                                  Ice Cream, Gelato, Yogurt, Ices |                                     HAAGEN-DAZS | 7183988004 |                  7 AVENUE |   11215
 50035531 |        QUEENS |           1 |                                                           Donuts |                                  DUNKIN' DONUTS | 5167923957 | JFK INTERNATIONAL AIRPORT |   11430
 40388016 |         BRONX |        2140 |                                                       Hamburgers |                                         WENDY'S | 7184096174 |        WESTCHESTER AVENUE |   10462
 41563682 |     MANHATTAN |          79 |                                                          Chinese |                               H.K WONTON GARDEN | 2123491495 |           MULBERRY STREET |   10013
 40905384 |     MANHATTAN |         337 |                                                         American |                                            BITE | 2124310301 |          LAFAYETTE STREET |   10012
 40544107 |     MANHATTAN |         110 |                                                           Indian |                           PONGAL INDIAN CUISINE | 2126969458 |          LEXINGTON AVENUE |   10016
 50045376 |        QUEENS |        1927 |                                                            Pizza |                            ASTORIA FAMILY PIZZA | 7187219722 |              DITMARS BLVD |   11105
 41656934 |     MANHATTAN |         524 |                                                         American |     DINING HALL @ JOHN JAY  (MBJ FOOD SERVICES) | 2125821629 |          WEST   59 STREET |   10019
 41714102 |     MANHATTAN |        4055 |                                                         American |                               MARCHA COCINA BAR | 2129288272 |                  BROADWAY |   10032
 50040137 |      BROOKLYN |         581 |                                                          Seafood |                                      TYGERSHARK | 7185766233 |            VANDERBILT AVE |   11238
 41335375 |        QUEENS |       13212 |                                                    Pizza/Italian |                              COPPOLA'S PIZZERIA | 7187460016 |                 14 AVENUE |   11356
 40694203 |        QUEENS |       16302 |                                                           Donuts |                                  DUNKIN' DONUTS | 7188433100 |       CROSS BAY BOULEVARD |   11414
 50000985 |      BROOKLYN |         116 |                                                     Delicatessen |                  COURT STREET GROCERS HERO SHOP | 3475296803 |           SULLIVAN STREET |   11231
 41604541 |      BROOKLYN |           2 |                                                 CafÃ©/Coffee/Tea |                                      MUCHMORE'S | 7185763222 |          HAVEMEYER STREET |   11211
 41702637 |     MANHATTAN |        1762 |                                                         American |                     INTERNATIONAL WINGS FACTORY | 2123482627 |              FIRST AVENUE |   10128
 41644212 |     MANHATTAN |          29 |                                                    Pizza/Italian |                                          Rafele | 2122521999 |            7 AVENUE SOUTH |   10014
 41620030 |        QUEENS |        3202 |                                                         American |                                     BURGER CLUB | 7187777788 |                 30 AVENUE |   11102
 40759586 |     MANHATTAN |         236 |                                                          Italian |                                 CAFE BUON GUSTO | 2125356884 |          EAST   77 STREET |   10075
 50018479 |      BROOKLYN |         590 |                                                           Donuts |                                  DUNKIN' DONUTS | 3474459441 |                GATEWAY DR |   11239
 40638039 |        QUEENS |        7104 |                                                         American |                             LEGENDS BAR & GRILL | 7188999553 |                 35 AVENUE |   11372
 41528976 |      BROOKLYN |        1709 |                                                          Chinese |                                  FAMILY KITCHEN | 7188590283 |             FOSTER AVENUE |   11230
 50032973 |     MANHATTAN |           1 |                                                          Mexican |                          CHIPOTLE MEXICAN GRILL | 6468823252 |              NEW YORK PLZ |   10004
 50002316 |        QUEENS |       71-12 |                                                         American |               CROWN GRILL FRIED CHICKEN & PIZZA | 7188801881 |              KISSENA BLVD |   11367
 50000705 |      BROOKLYN |        1125 |                                                           Indian |                            ANARKALI INDIAN FOOD | 7182822200 |                CHURCH AVE |   11218
 50037680 |         BRONX |        3648 |                                                            Tapas |                              TILILA BAR & GRILL | 9292224968 |                BAILEY AVE |   10463
 50052161 |      BROOKLYN |        1206 |                                                          Chicken |                                             GFC | 7184737518 |                REMSEN AVE |   11236
 50002707 | STATEN ISLAND |           1 |                                                         American |                                LIBERTY CATERING | 6468058352 |          EDGEWATER STREET |   10305
 41169998 |      BROOKLYN |         312 |                                                        Caribbean |             TONY'S PIZZA, JERK CHICKEN AND FISH | 7187744440 |              UTICA AVENUE |   11213
 50004392 |      BROOKLYN |        4630 |                                                           Bakery |                            PETITE FLEURY BAKERY | 3475874557 |             FLATLANDS AVE |   11234
 41298061 |        QUEENS |       12711 |                                                         Peruvian |                         JUANITA NATIONAL COFFEE | 7188981091 |   WILLETS POINT BOULEVARD |   11368
 50002292 |        QUEENS |       41-26 |                                                           French |                                THE BARONESS BAR | 7187845065 |           CRESCENT STREET |   11101
 41265576 |      BROOKLYN |         259 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                                         PIQUANT | 7184844114 |           FLATBUSH AVENUE |   11217
 50047068 |     MANHATTAN |          49 |                                                       Vegetarian |                               MULBERRY AND VINE | 2122528468 |                 W 27TH ST |   10001
 40578433 |        QUEENS |       11816 |                                                          Italian |                                     VILLA RUSSO | 7188490990 |                101 AVENUE |   11419
 41391840 |         BRONX |           0 |                                                            Steak |                                       NYY STEAK | 6469778325 | 161 STREET & RIVER AVENUE |   10451
 41640282 |     MANHATTAN |         321 |                                                         Japanese |                                        GYU-KAKU | 6466929115 |          WEST   44 STREET |   10036
 40373118 | STATEN ISLAND |        3281 |                                                         American |                               GOLDEN DOVE DINER | 7189671900 |           RICHMOND AVENUE |   10312
 41529941 |        QUEENS |        8402 |                                                           Bakery |                          SUNSHINE BAKERY & CAFE | 7185072298 |          QUEENS BOULEVARD |   11373
 41012277 |      BROOKLYN |        1115 |                                                           Creole |                         CHEZ MACOULE RESTAURANT | 3473004481 |             ROGERS AVENUE |   11226
 50002558 |      BROOKLYN |        1377 |                                                        Caribbean |                         FOOTPRINTS CAFE EXPRESS | 7184620120 |              FLATBUSH AVE |   11210
 50033332 |      BROOKLYN |        7018 |                                                          Chinese |                                           PANDA | 7182388268 |                   3RD AVE |   11209
 50001709 |     MANHATTAN |         216 |                                                         Japanese |                         AKI 39 JAPANESE CUISINE | 2128678668 |            EAST 39 STREET |   10016
 50047782 |     MANHATTAN |        1672 |                                                         American |                                        THE WEIR | 6468959581 |                   3RD AVE |   10128
 41246004 |     MANHATTAN |         174 |                                                         American |                                    FLEX MUSSELS | 2127177772 |          EAST   82 STREET |   10028
 41718393 |        QUEENS |        3438 |                                                         American |                     ASTORIA COMPLEX FINE DINING | 7187297163 |                 38 STREET |   11101
 41394680 |        QUEENS |       19109 |                                                           Bakery |                                LA BAGUETTE SHOP | 7184682525 |            JAMAICA AVENUE |   11423
 50013007 |        QUEENS |        1578 |                                   Juice, Smoothies, Fruit Salads |                                  TBAAR & AOLAND | 7187608399 |                 GATES AVE |   11385
 50016070 | STATEN ISLAND |        1150 |                                                         American |                  THE STONE HOUSE AT CLOVE LAKES | 7184423600 |                  CLOVE RD |   10301
 40386976 |     MANHATTAN |         110 |                                                          Mexican |                        LUPE'S EAST L.A. KITCHEN | 2129661326 |    AVENUE OF THE AMERICAS |   10013
 41700243 |      BROOKLYN |         482 |                                                 CafÃ©/Coffee/Tea |                                  DUNKIN' DONUTS | 7185130701 |             KINGS HIGHWAY |   11223
 41060552 |      BROOKLYN |         473 |                                                           Indian |                        KINARA INDIAN RESTAURANT | 7184993777 |                  5 AVENUE |   11215
 50017545 |        QUEENS |        4146 |                                                            Asian |                        WEEKENDER BILLIARD & BAR | 3476565237 |                   54TH ST |   11377
 41185214 |      BROOKLYN |         568 |                                                          Mexican |                              TEPANGO RESTAURANT | 7186368878 |             MYRTLE AVENUE |   11205
 50013144 |     MANHATTAN |         655 |                                                            Other | JAKE'S CAFE EMPLOYEES CAFETERIA AT JAVED CENTER | 2122162400 |                 W 34TH ST |   10001
 50045402 |     MANHATTAN |         200 |                                                 CafÃ©/Coffee/Tea |                     IRVING FARM COFFEE ROASTERS | 6469187761 |                  BROADWAY |   10038
 41710756 |      BROOKLYN |      346348 |                                                          Italian |                                        FRANNY'S | 7182300221 |           FLATBUSH AVENUE |   11238
 41497410 |     MANHATTAN |         319 |                                                           Indian |                                   SALAAM BOMBAY | 2122269400 |          GREENWICH STREET |   10013
 41178032 |     MANHATTAN |         220 |                                                         American |                                      BIN NO 220 | 2123749463 |              FRONT STREET |   10038
 50043212 |         BRONX |         960 |                                                          Spanish |                              EXITO BAR & LOUNGE | 7183285682 |                E 165TH ST |   10459
 50046182 |         BRONX |        1805 |                                                            Greek |                            QUALITY GRILL & GYRO | 7187925534 |                EDISON AVE |   10461
 50045058 |     MANHATTAN |           4 |                                                         American |                               BAR (BAR MADISON) | 2124656302 |                  PENN PLZ |   10121
 41024211 |      BROOKLYN |         457 |                                                          Italian |                                    FRANKIES 457 | 7184030033 |              COURT STREET |   11231
 50014243 |      BROOKLYN |         544 |                                                 CafÃ©/Coffee/Tea |                                        re.union | 9176452276 |                 UNION AVE |   11211
 50008446 |        QUEENS |        6809 |                                                           Donuts |                                  DUNKIN' DONUTS | 7184408549 |               QUEENS BLVD |   11377
 40835821 |        QUEENS |        4557 |                                                           Indian |                             DEVASTHANAM CANTEEN | 7184608484 |              BOWNE STREET |   11355
 41702775 | STATEN ISLAND |        3575 |                                                         Armenian |                           HUSH GENTLEMEN'S CLUB | 7183703760 |         VICTORY BOULEVARD |   10314
 50015048 |        QUEENS |       41-21 |                                                         American |                                          VIVIRE | 3476171933 |            GREENPOINT AVE |   11104
 50010716 | STATEN ISLAND |        4125 |                                                         Egyptian |                          Cleopatra Queen Lounge | 7326488704 |                HYLAN BLVD |   10308
 40973500 |         BRONX |        2231 |                                  Ice Cream, Gelato, Yogurt, Ices |                                CARVEL ICE CREAM | 7183292253 |           GRAND CONCOURSE |   10453
 50040181 |     MANHATTAN |         734 |                                                         American |                                           AS IS | 6468581153 |                  10TH AVE |   10019
 41181265 |      BROOKLYN |        1009 |                                                        Caribbean |                                        JAM ROCK | 7187732757 |              RUTLAND ROAD |   11212

---MORE---
 id       | borough       | buildingnum | cuisinetype                                                      | name                            | phone      | street                | zipcode
----------+---------------+-------------+------------------------------------------------------------------+---------------------------------+------------+-----------------------+---------
 40960423 |     MANHATTAN |         321 |                                                          Mexican |             EL MAGUEY Y LA TUNA | 2124733919 |   EAST HOUSTON STREET |   10002
 50036444 |     MANHATTAN |        1610 |                                                            Pizza |                  ARTURO'S PIZZA | 2122882430 |              YORK AVE |   10028
 40791454 |        QUEENS |        6513 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |  LA CABANA JARABACOA RESTAURANT | 7188215880 |       FRESH POND ROAD |   11385
 41631068 |         BRONX |           8 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |             1ST MAMA RESTAURANT | 7182993208 |   WEST TREMONT AVENUE |   10453
 41686653 |      BROOKLYN |         983 |                                                         American |        983 BUSHWICK LIVING ROOM | 7183861133 |       FLUSHING AVENUE |   11206
 41336495 |     MANHATTAN |         237 |                                                         Japanese |                      MAMA SUSHI | 2125672450 |        DYCKMAN STREET |   10034
 50043254 |     MANHATTAN |           2 |                                                          Seafood |                   LOBSTER PRESS | 6467763700 |              PENN PLZ |   10121
 50045446 |      BROOKLYN |         752 |                                                         American |                   PROPELLERHEAD | 7188725023 |      CONEY ISLAND AVE |   11218
 40514373 |     MANHATTAN |         100 |                                                          Italian |            NICK AND TONI'S CAFE | 2124964000 |      WEST   67 STREET |   10023
 41578639 |      BROOKLYN |         347 |                                                         American |                   HOPE & ANCHOR | 7182370276 |      VAN BRUNT STREET |   11231
 41518879 |        QUEENS |       19203 |                                                            Asian |          RED HOUSE ASIAN FUSION | 7184685900 |        UNION TURNPIKE |   11366
 50017471 |     MANHATTAN |         198 |                                                         Japanese |                           HARBS | 6463366888 |               9TH AVE |   10011
 50047635 |      BROOKLYN |         199 |                                                         American |                     IKHOFI CAFE | 3473508386 |        MALCOLM X BLVD |   11221
 41501115 |     MANHATTAN |        2255 |                                                            Pizza |               MILANO'S PIZZERIA | 2129965141 |              2 AVENUE |   10029
 41565705 |     MANHATTAN |         228 |                                                         American |                   THE RUM HOUSE | 6464906924 |      WEST   47 STREET |   10036
 40686696 |     MANHATTAN |          20 |                                                         American |                      CHRISTIE'S | 2126362278 |     ROCKEFELLER PLAZA |   10020
 41331953 |     MANHATTAN |           1 |                                                         American |     RANDALLS ISLAND GOLF CENTER | 2124275689 |       RANDALLS ISLAND |   10035
 41386400 |        QUEENS |        6269 |                                                         American |                  KID'S FUNHOUSE | 7184185437 |       FRESH POND ROAD |   11385
 50048478 |        QUEENS |       11833 |                                                         American |                      PLAZA CAFE | 6466628654 |           QUEENS BLVD |   11375
 50044128 |         BRONX |         295 |                                                            Pizza |                  JOSEPH'S PIZZA | 7185150681 |         E GUN HILL RD |   10467
 40536280 |     MANHATTAN |         229 |                                                         American |                     TRINITY PUB | 2123274450 |      EAST   84 STREET |   10028
 40973604 |         BRONX |        4024 |                                                            Pizza |                 THE PIZZA PLACE | 7185159467 |     WHITE PLAINS ROAD |   10466
 50051187 |        QUEENS |        3272 |                                                            Asian |      LUNA ASIAN BISTRO & LOUNGE | 9178327911 |           STEINWAY ST |   11103
 50037104 |      BROOKLYN |         113 |                                                          English |                        THE VALE | 9174558999 |              N 7TH ST |   11249
 41060783 |     MANHATTAN |          11 |                                                     Delicatessen |   BEST OF THE BEST DELICATESSEN | 2126194266 |            PARK PLACE |   10007
 41344091 |     MANHATTAN |          62 |                                                 CafÃ©/Coffee/Tea |                   SWEET REVENGE | 2122422240 |        CARMINE STREET |   10014
 50014180 |     MANHATTAN |         221 |                                                         American |                    WHITE STREET | 9177016759 |            W BROADWAY |   10013
 50038790 |      BROOKLYN |        5221 |                                                          Chinese |              YOSSIS GLATT SUSHI | 7185766636 |    FORT HAMILTON PKWY |   11219
 40528073 | STATEN ISLAND |          23 |                                                         American |                     GRAND PLAZA | 7189674034 |         NELSON AVENUE |   10308
 41710530 |     MANHATTAN |          27 |                                                          Chinese |               HOMEMADE DUMPLING | 2125292700 |          ESSEX STREET |   10002
 50012613 |     MANHATTAN |         153 |                                                         American |             PARK HYATT NEW YORK | 6467741234 |             W 57TH ST |   10019
 41722182 |      BROOKLYN |          25 |                                                 CafÃ©/Coffee/Tea |                      BLANK CAFE | 3478896975 |              BROADWAY |   11249
 41414123 |         BRONX |        3738 |                                                          Italian |              SALVATORES OF SOHO | 7184326100 |      RIVERDALE AVENUE |   10463
 41583720 |     MANHATTAN |           0 |                                                       Vegetarian |                 MAOZ VEGETARIAN | 5166686801 | 106 STREET & 5 AVENUE |   10029
 41190258 |      BROOKLYN |         122 |                                                         Japanese |                        KI SUSHI | 7189350575 |          SMITH STREET |   11201
 40809829 |        QUEENS |        6951 |                                                           Bakery |                    SCALA BAKERY | 7184782232 |          GRAND AVENUE |   11378
 41079705 |         BRONX |        2413 |                                                          Chinese |                 NEW JADE GARDEN | 7188634693 |    WESTCHESTER AVENUE |   10461
 50053718 |     MANHATTAN |         353 |                                                            Other |                   DUNKIN DONUTS | 3477308420 |         AMSTERDAM AVE |   10024
 50032691 |        QUEENS |        2913 |                                                         Japanese |       KONDO JAPANESE RESTAURANT | 3476171236 |              BROADWAY |   11106
 50055362 |     MANHATTAN |         625 |                                                            Other |                   DUNKIN DONUTS | 2015282436 |               8TH AVE |   10018
 50039378 |      BROOKLYN |          66 |                                                       Sandwiches |                          SUBWAY | 8482280276 |              COURT ST |   11201
 41641108 |        QUEENS |       11410 |                                                            Pizza |                  LITTLE CAESARS | 3474549670 |          SUTPHIN BLVD |   11434
 50048361 |         BRONX |        1112 |                                                            Pizza |              ANTILLANA PIZZERIA | 6465716925 |       WESTCHESTER AVE |   10459
 50002583 |     MANHATTAN |         151 |                                                           French |                      THE SIMONE | 2127728861 |        EAST 82 STREET |   10028
 50011013 |     MANHATTAN |         215 |                                  Ice Cream, Gelato, Yogurt, Ices |  MORGENSTERN'S FINEST ICE CREAM | 2122096784 |                BOWERY |   10002
 50037514 |        QUEENS |         853 |                                                          Spanish | SAN CECILIO RESTAURANT & LOUNGE | 9292502834 |           WYCKOFF AVE |   11385
 41713487 |     MANHATTAN |         441 |                                                         American |                         SPREADS | 2127585555 |     PARK AVENUE SOUTH |   10016
 41478964 |     MANHATTAN |         429 |                                                       Hamburgers |                      MCDONALD'S | 2127367890 |              7 AVENUE |   10001
 41215749 |     MANHATTAN |         121 |                                                           Bakery |                    MAKE MY CAKE | 2129320833 |    ST NICHOLAS AVENUE |   10026
 40566621 | STATEN ISLAND |        2530 |                                                 CafÃ©/Coffee/Tea |                       STARBUCKS | 7189798608 |       HYLAN BOULEVARD |   10306
 40587698 |     MANHATTAN |         540 |                                                 CafÃ©/Coffee/Tea |                       STARBUCKS | 2124964163 |       COLUMBUS AVENUE |   10024
 41689915 |         BRONX |        3740 |                                                            Pizza |        TRIPLE T PIZZA & BURGERS | 9176425641 |           BOSTON ROAD |   10469
 50000306 |      BROOKLYN |        2027 |                                                          Chinese |                  SEAPORT BUFFET | 7189343388 |            EMMONS AVE |   11235
 50013184 |        QUEENS |       13335 |                                                          Chinese |                LIANG PI WANG#10 | 7188857332 |         ROOSEVELT AVE |   11354
 41402316 |     MANHATTAN |         105 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                           SAZON | 2124061900 |          READE STREET |   10013
 50050140 |        QUEENS |       20935 |                                                           Korean |              SAMBONG NAENG MYUN | 7182297200 |         NORTHERN BLVD |   11361
 50016346 |     MANHATTAN |         600 |                                                         American |                     SHAKE SHACK | 6466684881 |               3RD AVE |   10016
 41609166 |        QUEENS |        2105 |                                                          Chinese |               FLOWER DRUM HOUSE | 7189563677 |             31 STREET |   11105
 50010356 |        QUEENS |        4123 |                                                          Chicken |                PELICANA CHICKEN | 7184608282 |              162ND ST |   11358
 40393038 |      BROOKLYN |         369 |                                                         American |                  METROSTAR CAFE | 7188525894 |            JAY STREET |   11201
 40788886 |     MANHATTAN |         750 |                                                 CafÃ©/Coffee/Tea |                       STARBUCKS | 6462307208 |              6 AVENUE |   10010
 40373794 |        QUEENS |        3707 |                                                            Irish |                 READY PENNY INN | 7188997208 |             73 STREET |   11372
 40570910 |         BRONX |        2431 |                                                          Mexican |     DIAMANTE POBLANO RESTAURANT | 7183295240 |         JEROME AVENUE |   10468
 41693931 |      BROOKLYN |         272 |                                                         American |                        THE WELL | 3473383612 |       MESEROLE STREET |   11206
 50037817 |      BROOKLYN |         152 |                                                          Mexican |                FATTY DADDY TACO | 9292959361 |              SMITH ST |   11201
 50053384 |     MANHATTAN |         125 |                                               Soups & Sandwiches |                   PRET A MANGER | 2126082761 |           CHAMBERS ST |   10007
 50044147 |      BROOKLYN |         282 |                                                 Eastern European |           GUESTHOUSE RETSAURANT | 7188913111 |    BRIGHTON BEACH AVE |   11235
 41067699 |        QUEENS |        4601 |                                                            Asian |                 SATAY MALAYSIAN | 7188881868 |     KISSENA BOULEVARD |   11355
 50043779 |     MANHATTAN |         208 |                                                 CafÃ©/Coffee/Tea |                      CAFFE BENE | 2125107957 |              AVENUE A |   10009
 50017042 |     MANHATTAN |          16 |                                                         American |                  ISADORA'S CAFE | 2128885656 |             E 52ND ST |   10022
 41388432 |        QUEENS |        7207 |                                                        Caribbean |                   THE TAP HOUSE | 7189970500 |         AUSTIN STREET |   11375
 41644539 |      BROOKLYN |         345 |                                                         American |                        ST MAZIE | 7183844807 |          GRAND STREET |   11211
 41565346 |         BRONX |          85 |                                                       Sandwiches |                         BLIMPIE | 7182314230 |     EAST GUNHILL ROAD |   10467
 40389114 |     MANHATTAN |         819 |                                                            Pizza |                     SACCO PIZZA | 2125827765 |              9 AVENUE |   10019
 50045763 | STATEN ISLAND |           8 |                                                         American |   FERRIS WHEEL YOGURT SMOOTHIES | 7187203520 |     FERRY TERMINAL DR |   10301
 50046135 |        QUEENS |        2309 |                                                 CafÃ©/Coffee/Tea |                    INFINITEA NY | 6466620976 |          ASTORIA BLVD |   11102
 41698643 |        QUEENS |        4142 |                                                          Chinese |          NORTHERN DUMPLING KING | 6466965532 |           MAIN STREET |   11355
 41711607 | STATEN ISLAND |         192 |                                                         American |          SERENA'S CATERING HALL | 7189800001 |        EBBITTS STREET |   10306
 50037123 |     MANHATTAN |           4 |                                                            Asian |                 HIBACHI EXPRESS | 2125665079 |          CORTLANDT ST |   10007
 41630137 |        QUEENS |        7511 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |   EL NUEVO TRIANGULO RESTAURANT | 7182963693 |    ROCKAWAY BOULEVARD |   11421
 41695009 | STATEN ISLAND |          18 |                                                         American |                      BUNGALOW18 | 7186050018 |         NELSON AVENUE |   10308
 50042946 |      BROOKLYN |         995 |                                                         American |                    B & F BAKERY | 3472369131 |          FLUSHING AVE |   11206
 41382526 |        QUEENS |        1615 |                                                           Bakery |                          JOEL'S | 3478013389 |       PALMETTO STREET |   11385
 41299324 |      BROOKLYN |         390 |                                                         American |                   LITTLE PURITY | 7183691722 |              7 AVENUE |   11215
 50050693 |      BROOKLYN |         151 |                                                            Other |               BEAST AND BOTTLES | 7188553158 |          ATLANTIC AVE |   11201
 41557581 |     MANHATTAN |         132 |                                                        Caribbean |                     MISS LILY'S | 6465885375 |   WEST HOUSTON STREET |   10012
 50045787 |     MANHATTAN |        1040 |                                                         American |        STARBUCKS COFFEE # 26528 | 3479783853 |               6TH AVE |   10018
 40364681 |      BROOKLYN |        2602 |                                                         American |                      TOWNE CAFE | 7186469827 |      EAST   15 STREET |   11235
 50000120 |     MANHATTAN |         357 |                                                 Eastern European |             KORCHMA TARAS BULBA | 2125107510 |         WEST BROADWAY |   10013
 40528441 |     MANHATTAN |          34 |                                                         American |                           SWIFT | 2122603600 |      EAST    4 STREET |   10003
 41672278 |      BROOKLYN |        3719 |                                                          Chinese |                     GOLDEN STAR | 7182825757 |         CHURCH AVENUE |   11203
 41005946 | STATEN ISLAND |        3161 |                                                         American |            MIKE'S OAKWOOD DINER | 7186681570 |            AMBOY ROAD |   10306
 41165361 |     MANHATTAN |         106 |                                                            Steak |                       BLT STEAK | 2127527470 |        EAST 57 STREET |   10022
 50048625 |        QUEENS |       14406 |                                                           Bakery |                   Sweets Bakery | 7188868618 |         NORTHERN BLVD |   11354
 41253389 |      BROOKLYN |        5009 |                                                    Jewish/Kosher |                HUNGARIAN KOSHER | 7188510400 |             16 AVENUE |   11204
 41678706 |         BRONX |        1221 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |           TITOS EMPANADAS Y MAS | 9178193056 |         JEROME AVENUE |   10452
 41577651 |     MANHATTAN |         103 |                                                         American |                   MONUMENT LANE | 2122282138 |      GREENWICH AVENUE |   10014
 50043757 |         BRONX |        1506 |                                                          Chinese |         LIN'S GARDEN RESTAURANT | 7188226888 |         BRONXDALE AVE |   10462
 50003977 |      BROOKLYN |         472 |                                                 CafÃ©/Coffee/Tea |                  GORILLA COFFEE | 3479873766 |             BERGEN ST |   11217
 41705500 |         BRONX |        1852 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                 MI CASA SU CASA | 3472815750 |    WESTCHESTER AVENUE |   10472

---MORE---
 id       | borough       | buildingnum | cuisinetype                                                      | name                                        | phone      | street                   | zipcode
----------+---------------+-------------+------------------------------------------------------------------+---------------------------------------------+------------+--------------------------+---------
 40887930 |     MANHATTAN |         125 |                                                         American |                         SULLIVAN & CROMWELL | 2125583952 |             BROAD STREET |   10004
 41269187 |     MANHATTAN |        1239 |                                                     Delicatessen |                                 CAFE FRESCO | 2125359030 |                 1 AVENUE |   10065
 40698807 |     MANHATTAN |         621 |                                                          Italian |                              MAMA MIA 44 SW | 2123154582 |                 9 AVENUE |   10036
 41722331 |     MANHATTAN |          32 |                                                         American |                      CONVENE AT 32 OLD SLIP | 8887307307 |                 OLD SLIP |   10005
 41006018 |      BROOKLYN |         459 |                                                        Soul Food |                               THE FIVE SPOT | 7188520202 |            MYRTLE AVENUE |   11205
 40397159 |     MANHATTAN |         127 |                                                            Asian |                               KELLEY & PING | 2122281212 |            GREENE STREET |   10012
 50051411 |      BROOKLYN |        2065 |                                                            Other |                             ARMOND'S LOUNGE | 7185669538 |                FULTON ST |   11233
 50015967 |        QUEENS |        2501 |                                                            Pizza |                               L.A. Pizzeria | 7184332500 |              JACKSON AVE |   11101
 50034142 |      BROOKLYN |        1899 |                                                    Jewish/Kosher |                       JOSEPH'S DREAM BURGER | 7189983200 |         CONEY ISLAND AVE |   11230
 50053170 |        QUEENS |       13901 |                                                         American |              KEW MOTOR INN RESTAURANT & BAR | 9175607766 |       GRAND CENTRAL PKWY |   11435
 41482302 |     MANHATTAN |         490 |                                                       Hamburgers |                                  MCDONALD'S | 2129470771 |                 8 AVENUE |   10001
 41395384 |        QUEENS |         126 |                                                         American |                         WORLD'S FAIR MARKET | 7185958100 |         ROOSEVELT AVENUE |   11368
 40375839 |     MANHATTAN |         739 |                                                         American |                          COZY SOUP & BURGER | 2124775566 |                 BROADWAY |   10003
 41529929 |      BROOKLYN |        2302 |                                                           Donuts |                              DUNKIN' DONUTS | 9178863110 |             KNAPP STREET |   11229
 41466300 |      BROOKLYN |         294 |                                                         American |                               URBAN VINTAGE | 7187836045 |             GRAND AVENUE |   11238
 41623058 |     MANHATTAN |         200 |                                                           French |                                   FP BAKERY | 2125668300 |              WEST STREET |   10282
 50001368 |      BROOKLYN |        6623 |                                                          Chinese |                           TEA FLOWER BAKERY | 7188206088 |    FORT HAMILTON PARKWAY |   11219
 41385250 |         BRONX |        3549 |                                                           Indian |                     CUMIN INDIAN RESTAURANT | 7184322481 |           JOHNSON AVENUE |   10463
 50005627 |      BROOKLYN |         345 |                                                         American |                            BUSY CORNER DELI | 7188750330 |             FLUSHING AVE |   11205
 50049107 |     MANHATTAN |        1633 |                                                    Mediterranean |                                    MEXI BBQ | 2128378285 |                  2ND AVE |   10028
 50034945 |     MANHATTAN |          37 |                                                         Japanese |                             YAKINIKU FUTAGO | 2126200225 |                W 17TH ST |   10011
 41568894 |      BROOKLYN |         860 |                                                 CafÃ©/Coffee/Tea |                              UPRIGHT COFFEE | 9172798895 |         MANHATTAN AVENUE |   11222
 50016321 |      BROOKLYN |        4017 |                                                          Chinese |                            NEW BAMBOO HOUSE | 7183389700 |                 AVENUE U |   11234
 50005893 |        QUEENS |        8826 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                               LA ABUNDANCIA | 7188035201 |                 37TH AVE |   11372
 50055462 | STATEN ISLAND |        4200 |                                                            Other |                         PUGLIA OF HESTER ST | 9178073510 |               HYLAN BLVD |   10308
 40763382 |     MANHATTAN |      107109 |                                                           German |                               ZUM SCHNEIDER | 2125981098 |                 AVENUE C |   10009
 50011590 |     MANHATTAN |         345 |                                                         American |                                      UPLAND | 2126861006 |               PARK AVE S |   10010
 40400366 |     MANHATTAN |          69 |                                                           French |                               VIN ET FLEURS | 2129665417 |          THOMPSON STREET |   10012
 41310519 |     MANHATTAN |         311 |                                                             Thai |                                LANTERN THAI | 2127772770 |                 2 AVENUE |   10003
 50049290 |      BROOKLYN |        4815 |                                                    Jewish/Kosher |                         ORCHIDEA RESTAURANT | 7186867500 |                 12TH AVE |   11219
 41401462 | STATEN ISLAND |        1650 |                                                    Pizza/Italian |                           PACINI'S PIZZERIA | 7185683000 |          RICHMOND AVENUE |   10314
 50001311 |        QUEENS |       39-21 |                                                          Chinese |                                 BELL GARDEN | 7182791888 |                BELL BLVD |   11361
 41422482 |         BRONX |        1884 |                                                          Seafood |                    PARKCHESTER FISH & CHIPS | 7188282535 |            ARCHER STREET |   10462
 50012006 |     MANHATTAN |         229 |                                                          Chinese |                               GRAND SICHUAN | 2126205200 |                  9TH AVE |   10001
 50042774 |     MANHATTAN |         121 |                                                         American |                                 BLANK SLATE | 2126837800 |              MADISON AVE |   10016
 50052333 |     MANHATTAN |         600 |                                                            Pizza |                        AROMA PIZZA AND CAFE | 6466260593 |               W 188TH ST |   10040
 50044972 |     MANHATTAN |         229 |                                                         American |                               FLASH FACTORY | 2129299070 |                W 28TH ST |   10001
 50046094 |         BRONX |        1789 |                                                            Other |                       BLU RESTAURANT LOUNGE | 6463258212 |              WEBSTER AVE |   10457
 41468724 |         BRONX |         109 |                                                          Chinese |                       CHINA WANG RESTAURANT | 7183643831 |          WEST 225 STREET |   10463
 40393044 |     MANHATTAN |         201 |                                                          Italian |                     SCALINATELLA RESTAURANT | 2122078280 |         EAST   61 STREET |   10065
 41511984 |      BROOKLYN |         188 |                                                          Spanish |                                    CADAQUES | 7182187776 |             GRAND STREET |   11211
 41686208 |        QUEENS |       16612 |                                                          Chinese |                                   CHANG PAI | 7182918222 |          HILLSIDE AVENUE |   11432
 50033497 |     MANHATTAN |         270 |                                                         American |                   SARAH'S ARTISANAL KITCHEN | 2127791050 |              MADISON AVE |   10016
 41350747 |     MANHATTAN |         320 |                                                          Mexican |                      CHIPOTLE MEXICAN GRILL | 2127543098 |              PARK AVENUE |   10022
 50007909 |      BROOKLYN |         210 |                                                         American |                                 CLOVER CLUB | 7188557939 |                 SMITH ST |   11201
 41636512 |     MANHATTAN |        1504 |                                                         American |                                         ABV | 2127228959 |         LEXINGTON AVENUE |   10029
 41443598 |     MANHATTAN |          20 |                                                           French |                    CAFE BOULUD/BAR PLEIADES | 2127722600 |         EAST   76 STREET |   10021
 50053253 |      BROOKLYN |        3325 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                          GUSTOSO RESTAURANT | 7188726755 |                FULTON ST |   11208
 50038562 |     MANHATTAN |        1566 |                                                         American |                                 TREAT HOUSE | 9173883557 |                  2ND AVE |   10028
 41341959 |         BRONX |        3430 |                                                            Pizza |                               JERRY'S PIZZA | 7183257305 |         BOSTON POST ROAD |   10469
 40680038 |        QUEENS |        4218 |                                                            Greek |                                        CAVO | 7187211001 |                31 AVENUE |   11103
 41722933 |      BROOKLYN |        1011 |                                                          Chinese |                    NO. 1 CHINESE RESTAURANT | 7186221685 |           BEDFORD AVENUE |   11205
 50051705 |         BRONX |       3975A |                                                          Chinese |                 BIG WONG CHINESE RESTAURANT | 7185198906 |              LACONIA AVE |   10466
 50046928 |         BRONX |        1355 |                                                       Sandwiches |                                      SUBWAY | 3478730713 |            E GUN HILL RD |   10469
 40396889 |        QUEENS |        4007 |                                                           Bakery |                     LA ANTIOQUENA BAKERY II | 7182051314 |          NATIONAL STREET |   11368
 41721396 |      BROOKLYN |         896 |                                                         American |                          DIVINE BAR & GRILL | 7184555455 |                 BROADWAY |   11206
 41556136 |         BRONX |        1621 |                                                         American |                   DANNY'S ATHENS RESTAURANT | 7188609055 |       WESTCHESTER AVENUE |   10472
 50011507 |      BROOKLYN |         373 |                                                         American |                                   EMELINE'S | 3479555445 |                LEWIS AVE |   11233
 41202218 |        QUEENS |       12619 |                                                        Caribbean |                                     LORNA'S | 7186685226 |        MERRICK BOULEVARD |   11434
 41597918 |      BROOKLYN |        3013 |                                                 CafÃ©/Coffee/Tea |                         STEEPLECHASE COFFEE | 3477992640 |    FORT HAMILTON PARKWAY |   11218
 50011551 |     MANHATTAN |         928 |                                                          Italian |                        OBICA MOZZARELLA BAR | 2127772754 |                 BROADWAY |   10010
 50038923 |     MANHATTAN |         167 |                                                    Pizza/Italian |                                 PIZZA BEACH | 2129666032 |               ORCHARD ST |   10002
 50001398 |     MANHATTAN |          17 |                                                 CafÃ©/Coffee/Tea |                                GRACE STREET | 6466123821 |              W 32 STREET |   10001
 41715694 |     MANHATTAN |         308 |                                                         American |                                  DUANE PARK | 2127325555 |                   BOWERY |   10012
 41237648 |        QUEENS |           0 |                                                 CafÃ©/Coffee/Tea |                                TUSCANY CAFE | 7187511634 |              JFK AIRPORT |   11430
 41573716 |     MANHATTAN |         570 |                                                          Italian |                       FRANKIES 570 SPUNTINO | 2129240818 |            HUDSON STREET |   10014
 41647183 |        QUEENS |        9712 |                                                          Chinese |                XING XING CHINESE RESTAURANT | 7184748038 | ROCKAWAY BEACH BOULEVARD |   11693
 41623838 |         BRONX |    12791281 |                                                          Chinese |                                HAPPY DRAGON | 7185886700 |            WALTON AVENUE |   10452
 41185792 |     MANHATTAN |         121 |                                                          Chinese |                           MR. CHOW TRIBECCA | 2129659500 |            HUDSON STREET |   10013
 41009410 |     MANHATTAN |          52 |                                                         American |                                        M1-5 | 2129651701 |            WALKER STREET |   10013
 50006145 |         BRONX |        1511 |                                                         American |                        SKYLINE BAR & LOUNGE | 6463417716 |            WILKINSON AVE |   10461
 50001146 |     MANHATTAN |         203 |                                                          Spanish |                THE HEIGHTS BAR & RESTAURANT | 6469271011 |              AUDUBON AVE |   10033
 50002387 | STATEN ISLAND |         462 |                                                          Chinese |           ISLAND KITCHEN CHINESE RESTAURANT | 7183708500 |              NOME AVENUE |   10314
 50011236 |      BROOKLYN |         639 |                                                            Tapas |                            SORT OF WINE BAR | 3477213074 |               DRIGGS AVE |   11211
 50042336 |        QUEENS |       11823 |                                                        Caribbean | J & M KELLYS JAMAICAN & AMERICAN RESTAURANT | 7187495406 |        GUY R BREWER BLVD |   11434
 41337871 |     MANHATTAN |          57 |                                                          Mexican |                            L'ENCANTO D'LOLA | 2122226969 |             LENOX AVENUE |   10026
 50037301 |     MANHATTAN |         142 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |      TACO Y BURRITO [EL ANCLA PUERTO PLATA] | 2125671574 |                NAGLE AVE |   10040
 50013910 |      BROOKLYN |        2122 |                                                         American |                                       ERV'S | 7186628813 |               BEEKMAN PL |   11225
 41591358 |        QUEENS |       11000 |                                   Sandwiches/Salads/Mixed Buffet |                             MIDTOWN EXPRESS | 7182153308 |       ROCKAWAY BOULEVARD |   11420
 50032946 |     MANHATTAN |          18 |                                                 CafÃ©/Coffee/Tea |                           33 CAPTAIN'S CAFE | 2127797191 |                E 33RD ST |   10016
 41433082 |        QUEENS |        2548 |                                                   Middle Eastern |                EL-RAWSHEH CAFE & RESTAURANT | 7182676222 |          STEINWAY STREET |   11103
 41694380 |        QUEENS |       11016 |                                                        Caribbean |               MAHAICA HOT SPOT & RESTAURANT | 7183227288 |           LIBERTY AVENUE |   11419
 40624458 |        QUEENS |        3433 |                                                          Italian |                                 PRIMO AMORE | 7184616100 |  FRANCIS LEWIS BOULEVARD |   11358
 40991266 |     MANHATTAN |         307 |                                                          Italian |                    ITALIANISSIMO RISTORANTE | 2126288603 |         EAST   84 STREET |   10028
 50040061 |      BROOKLYN |          99 |                                                         American |                                   99 ROGERS | 7187084933 |               ROGERS AVE |   11216
 50051456 |      BROOKLYN |        4904 |                                                           Indian |                         PARADISE RESTAURANT | 7187577796 |       FORT HAMILTON PKWY |   11219
 41705761 |     MANHATTAN |         729 |                                   Sandwiches/Salads/Mixed Buffet |                                  FRESH & CO | 2124737374 |                 BROADWAY |   10003
 50035661 |     MANHATTAN |         231 |                                                            Tapas |                         PEQUE VINOS + TAPAS | 6466784095 |               W 145TH ST |   10039
 40661616 |     MANHATTAN |        1359 |                                                         American |                                  SESSION 73 | 2125174445 |                 1 AVENUE |   10021
 40755766 |        QUEENS |        4119 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                            EL POLLO PERUANO | 7184575130 |          NATIONAL STREET |   11368
 41102075 |      BROOKLYN |         184 |                                                    Jewish/Kosher |                                      MYMOON | 7185997007 |                N   10 ST |   11211
 40404017 |     MANHATTAN |         825 |                                                         American |                                CRAVATH CAFE | 2124744863 |                 8 AVENUE |   10019
 50017187 |        QUEENS |       13721 |                                                       Sandwiches |                                      SUBWAY | 7182620658 |              LIBERTY AVE |   11435
 41567414 |     MANHATTAN |         234 |                                                         American |                                AMC THEATRES | 2123982597 |         WEST   42 STREET |   10036
 50034216 |        QUEENS |         809 |                                                          Chinese |                          LUCKY STAR KITCHEN | 7187772200 |             ASTORIA BLVD |   11102
 41377321 |         BRONX |        1544 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                        DEILINE'S RESTAURANT | 7183284523 |         EAST  174 STREET |   10472
 40398475 |     MANHATTAN |         242 |                                                          Chinese |                              PHOENIX GARDEN | 2129836666 |         EAST   40 STREET |   10016
 50003708 |     MANHATTAN |           2 |                                                          Chinese |                                    NOODLE Q | 2122198223 |               E BROADWAY |   10038
 40828109 |        QUEENS |       21305 |                                                         American |                             THE PATIO GRILL | 7187766960 |                75 AVENUE |   11364
 50016941 |      BROOKLYN |         771 |                                                          Russian |                          MASHA AND THE BEAR | 7183845000 |                 GRAND ST |   11211

---MORE---
 id       | borough       | buildingnum | cuisinetype                                                      | name                                                | phone      | street                        | zipcode
----------+---------------+-------------+------------------------------------------------------------------+-----------------------------------------------------+------------+-------------------------------+---------
 40886613 |        QUEENS |        6327 |                                                    Pizza/Italian |                  D'ANGELO'S PIZZERIA AND RESTAURANT | 7184596074 |                    108 STREET |   11375
 41431210 |        QUEENS |       12108 |                                                         American |                         MARACUS CLUB AND RESTAURANT | 7188487171 |                JAMAICA AVENUE |   11418
 41618586 | STATEN ISLAND |         142 |                                                         American |                          RICHMOND COUNTY YACHT CLUB | 7183564120 |                MANSION AVENUE |   10308
 50001390 |        QUEENS |        4716 |                                                             Thai |                                   PRIK THAI KITCHEN | 7187771410 |                      30TH AVE |   11103
 41557377 |     MANHATTAN |         401 |                                                          English |                                  JONES WOOD FOUNDRY | 2122492700 |              EAST   76 STREET |   10021
 40734506 |      BROOKLYN |        1305 |                                                         American |                JOHN HUGHES KNIGHTS OF COLUMBUS CLUB | 7182598840 |                     86 STREET |   11228
 50051332 |     MANHATTAN |          30 |                                                          Italian |                                               BREAD | 9176757600 |                    KENMARE ST |   10012
 41471562 |        QUEENS |        2917 |                                                          Italian |                          ORNELLA TRATTORIA ITALIANA | 7187779477 |                     23 AVENUE |   11105
 50014658 |        QUEENS |       12705 |                                                         American |                               INSOMNIA BAR & LOUNGE | 3477844696 |                     111TH AVE |   11420
 41312710 |     MANHATTAN |         214 |                                                         Japanese |                                            CURRY YA | 2129952877 |              EAST   10 STREET |   10003
 41512966 |     MANHATTAN |         454 |                                                          Chinese |                                           CHINA WOK | 2122814188 |                  LENOX AVENUE |   10037
 40790329 |        QUEENS |        9607 |                                                         American |                             FOREST HILLS COFFE SHOP | 7182618705 |           METROPOLITAN AVENUE |   11375
 50013274 |        QUEENS |         NKA |                                                         American |         DUNKIN' DONUTS, BASKIN ROBBINS, HUDSON NEWS | 3473344174 |     JFK INTERNATIONAL AIRPORT |   11430
 40696959 |        QUEENS |       16417 |                                                        Caribbean |                                    JAMAICAN FLAVORS | 7185262228 |                JAMAICA AVENUE |   11432
 50046050 |     MANHATTAN |        1724 |                                                           Indian |                              MUGHLAI INDIAN CUISINE | 2127226262 |                       2ND AVE |   10128
 41575103 |        QUEENS |        4012 |                                                            Pizza |                                         PAPA JOHN'S | 7187847272 |             GREENPOINT AVENUE |   11104
 41178124 |     MANHATTAN |         300 |                                                         American |                                             CAFE 57 | 2126492729 |              WEST   57 STREET |   10019
 41721343 |     MANHATTAN |         442 |                                                         American |                                   COFFEE SHOP DINER | 2122605842 |              EAST   14 STREET |   10009
 50018050 |      BROOKLYN |        2574 |                                                    Jewish/Kosher |                                          EAT N' RUN | 7186760522 |              CONEY ISLAND AVE |   11223
 41463780 |         BRONX |        1328 |                                                          Chinese |                                      CHAN'S VILLAGE | 7184092333 |           METROPOLITAN AVENUE |   10462
 41705634 |         BRONX |         502 |                                                          Spanish |                      EXPRESS BROOK LUNCH RESTAURANT | 7185855880 |              EAST  138 STREET |   10454
 41701180 |     MANHATTAN |        1162 |                                                    Pizza/Italian |                                    LUNETTA PIZZERIA | 2127588100 |                  FIRST AVENUE |   10065
 50000768 |        QUEENS |         NKA |                                                         American | BUFFALO WILD WINGS, PEETS COFFEE & TEA, BENTO SUSHI | 7187514769 |     JFK INTERNATIONAL AIRPORT |   11430
 50047015 |     MANHATTAN |        1079 |                                                            Greek |                                    UNDER THE BRIDGE | 2125830695 |                       1ST AVE |   10022
 41715918 |        QUEENS |        7020 |                                                          Spanish |                      DELI PIZZA PIZZERIA & TAQUERIA | 7187797200 |                     35 AVENUE |   11372
 41552525 |        QUEENS |        3601 |                                                        Caribbean |                                 MELTING POT CUISINE | 7186062670 |              VERNON BOULEVARD |   11106
 50041649 |      BROOKLYN |         504 |                                                       Sandwiches |                                              SUBWAY | 7187711861 |                     UTICA AVE |   11203
 41224664 |     MANHATTAN |        1100 |                                                         American |                           HBO EXECUTIVE DINING ROOM | 2125121739 |            AVENUE OF AMERICAS |   10036
 50040957 |      BROOKLYN |        6122 |                                                 CafÃ©/Coffee/Tea |                                    PRINCE TEA HOUSE | 6466759095 |                       7TH AVE |   11220
 40758830 |     MANHATTAN |        1629 |                                                          Mexican |                                       JALAPENO DELI | 2128282803 |              LEXINGTON AVENUE |   10029
 50042454 | STATEN ISLAND |        4318 |                                                         American |                                         SMASHBURGER | 3475624362 |                      AMBOY RD |   10312
 41442084 |     MANHATTAN |         325 |                                                          Mexican |                                     EL PARADOR CAFE | 2126796812 |              EAST   34 STREET |   10016
 41413877 | STATEN ISLAND |         243 |                                                         American |           SOUTH SHORE LITTLE LEAGUE CONCESION STAND | 7188015465 |                 BEDELL AVENUE |   10307
 40392339 |     MANHATTAN |        2788 |                                                  Bagels/Pretzels |                                     ABSOLUTE BAGELS | 2129322105 |                      BROADWAY |   10025
 41058883 |     MANHATTAN |          59 |                                                            Asian |                                       UPSTAIRS  BAR | 6465590098 |                  CANAL STREET |   10002
 41658448 |         BRONX |        2264 |                                                          Spanish |                               LULO RESTAURANT BRONX | 9177924465 |               GRAND CONCOURSE |   10457
 50019181 |     MANHATTAN |         336 |                                                 CafÃ©/Coffee/Tea |                                     MADMAN ESPRESSO | 6467081111 |                     W 37TH ST |   10018
 41087832 |     MANHATTAN |        1129 |                                               Soups & Sandwiches |                                  HALE & HEARTY SOUP | 2122497100 |              LEXINGTON AVENUE |   10075
 50019166 |      BROOKLYN |         159 |                                                          Spanish |                                               MAITE | 7183663090 |                   CENTRAL AVE |   11221
 50044804 |     MANHATTAN |          29 |                                                 Chinese/Japanese |                                             CHEF 28 | 2126851525 |                     E 28TH ST |   10016
 41689119 |      BROOKLYN |         186 |                                                         American |                                      CITY TECH CAFE | 7185788748 |                    JAY STREET |   11201
 41249082 |     MANHATTAN |         277 |                                                         Japanese |                                              B FLAT | 2122192970 |                 CHURCH STREET |   10013
 50003492 |      BROOKLYN |        6213 |                                                          Chinese |                                       UNIQUE BAKERY | 7186809000 |            FORT HAMILTON PKWY |   11219
 50016029 |         BRONX |        1028 |                                                          Spanish |                1028 BAR & RESTAURANT EL SALVADORENO | 7186841701 |               CASTLE HILL AVE |   10472
 41702645 |      BROOKLYN |         719 |                                                 CafÃ©/Coffee/Tea |                                        TIN CUP CAFE | 6463829920 |                      4 AVENUE |   11232
 40711561 |     MANHATTAN |        2380 |                                                           Bakery |                                        MAKE MY CAKE | 2122342344 | ADAM CLAYTON POWELL BOULEVARD |   10030
 50044587 |     MANHATTAN |           4 |                                                            Other |                            BEER PUB (GARDEN PUB6TH) | 2124656302 |                      PENN PLZ |   10121
 41423142 |     MANHATTAN |         185 |                                                         American |                                 NEW YORK LAW SCHOOL | 2124312877 |                 WEST BROADWAY |   10013
 50049193 |      BROOKLYN |         614 |                                                            Asian |                                             BAOBURG | 7183490011 |                 MANHATTAN AVE |   11222
 40424955 |        QUEENS |        9520 |                                                           Bakery |                                    PANEORAMA BAKERY | 7188052525 |                JAMAICA AVENUE |   11421
 40958170 |     MANHATTAN |        2935 |                                                         American |                                          SOHO HOUSE | 2126279800 |                      9 AVENUE |   10014
 40868077 |     MANHATTAN |         458 |                                                         American |                                  BURGERS & CUPCAKES | 2126431200 |                      9 AVENUE |   10018
 50054136 |         BRONX |         441 |                                                 CafÃ©/Coffee/Tea |  FORDHAM U - SALT & SESAME AT FACULTY MEMORIAL HALL | 2152383269 |                  E FORDHAM RD |   10458
 41704649 |     MANHATTAN |         518 |                                                          Italian |                                            POMODORO | 2122397019 |                      9 AVENUE |   10018
 50002489 |     MANHATTAN |        2244 |                                                           Bakery |                                       BIRDBATH NOVA | 2122778268 |                      BROADWAY |   10024
 50000303 |        QUEENS |        8428 |                                                         American |                                      NEW TRADITIONS | 3475617455 |                      164TH ST |   11432
 41236123 |         BRONX |        3139 |                                                           Bakery |                                     LA SALLE BAKERY | 7188234218 |           EAST TREMONT AVENUE |   10461
 40892367 |        QUEENS |       15051 |                                                           Korean |                                        PARK'S SNACK | 7184615924 |            NORTHERN BOULEVARD |   11354
 40393688 |         BRONX |         101 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                           EL MOLINO ROJO RESTAURANT | 7185389642 |              EAST  161 STREET |   10451
 50003720 |     MANHATTAN |         217 |                                                            Pizza |                                  LITTLE ITALY PIZZA | 2124103311 |                     E 86TH ST |   10028
 41200846 |      BROOKLYN |         575 |                                                            Pizza |                                              LUCALI | 7188584086 |                  HENRY STREET |   11231
 40400641 |     MANHATTAN |         657 |                                                         American |                                      TOUCH OF DEE'S | 2126949530 |                  LENOX AVENUE |   10037
 41373160 |        QUEENS |        6826 |                                                          Chinese |                         NEW WAN'S GARDEN RESTAURANT | 7183811176 |                 FOREST AVENUE |   11385
 50040419 |        QUEENS |        3720 |                                                          Chinese |                                            VIVA KTV | 7183210000 |                     PRINCE ST |   11354
 40382679 |     MANHATTAN |         540 |                                                         American |                                       REGENCY HOTEL | 2123394050 |                   PARK AVENUE |   10065
 50011181 |      BROOKLYN |           2 |                                                    Jewish/Kosher |                                         CORNER CAFE | 7184352233 |                    DITMAS AVE |   11218
 50054044 |     MANHATTAN |          62 |                                                           Korean |                                               K-BAP | 7186404640 |                     W 56TH ST |   10019
 50035898 |        QUEENS |       14934 |                                                     Delicatessen |                           NEW CASTLE DELI & GROCERY | 7189955327 |             GUY R BREWER BLVD |   11434
 41701177 |     MANHATTAN |         144 |                                                             Thai |                                          GO GO THAI | 2129299998 |              WEST   19 STREET |   10011
 40601159 |     MANHATTAN |        2479 |                                                    Pizza/Italian |                                   PERFECTO PIZZERIA | 2127216130 |                      BROADWAY |   10025
 50044603 |     MANHATTAN |           4 |                                                            Pizza |                        CASSA NORMA PIZZA CONCESSION | 2124656302 |                      PENN PLZ |   10121
 41503140 |      BROOKLYN |        6714 |                                                           Bakery |                                          VIP COFFEE | 7188378388 |                   BAY PARKWAY |   11204
 40401834 |     MANHATTAN |         261 |                                                         American |                               COLUMBUS GOURMET FOOD | 2127217800 |         COLUMBUS AVE STORE #2 |   10023
 41087130 |     MANHATTAN |         569 |                                                         American |                                          FRESH & CO | 2122232670 |              LEXINGTON AVENUE |   10022
 40571128 |     MANHATTAN |        2867 |                                                          Tex-Mex |                             THE HEIGHTS BAR & GRILL | 2128667035 |                      BROADWAY |   10025
 50051896 |      BROOKLYN |         149 |                                                            Other |                                    REGULAR VISITORS | 6468638079 |                      SMITH ST |   11201
 41452207 |     MANHATTAN |          33 |                                                       Hamburgers |                                                MARK | 2126773132 |                ST MARKS PLACE |   10003
 40398549 |      BROOKLYN |        3482 |                                                         American |                                  PERRY'S RESTAURANT | 7189349800 |               NOSTRAND AVENUE |   11229
 40747050 |        QUEENS |        2107 |                                                            Pizza |                                       SAMARIA PIZZA | 7185455304 |                      BROADWAY |   11106
 50034906 |     MANHATTAN |         494 |                                                           Bakery |                                              Bakery | 2127141863 |                       8TH AVE |   10001
 50037372 |     MANHATTAN |        3772 |                                                          Spanish |                                EMPANADAS MONUMENTAL | 6465592502 |                      BROADWAY |   10032
 41687169 |        QUEENS |       13521 |                                                          Chinese |                                A WAI LOU RESTAURANT | 7186611660 |                       40 ROAD |   11354
 50044716 | STATEN ISLAND |         758 |                                                  Bagels/Pretzels |                                   HOT BAGELS & MORE | 7189671144 |                ARTHUR KILL RD |   10312
 50053618 |        QUEENS |       18821 |                                                          Tex-Mex |                    LUCKY TEX-MEXICAN & CHINESE FOOD | 7182171088 |                    UNION TPKE |   11366
 50045295 |      BROOKLYN |         417 |                                                        Caribbean |                                           TREEHOUSE | 9176922926 |            MARCUS GARVEY BLVD |   11216
 50038626 |     MANHATTAN |         101 |                                  Ice Cream, Gelato, Yogurt, Ices |                                             I-CE-NY | 9173883851 |                  MACDOUGAL ST |   10012
 50038904 |         BRONX |        1840 |                                                            Pizza |                                      LOUIS PIZZERIA | 7187985084 |                    NEREID AVE |   10466
 50011303 |     MANHATTAN |         685 |                                                          Seafood |                                      LUKE'S LOBSTER | 6466570066 |                       3RD AVE |   10017
 41335681 |      BROOKLYN |        5806 |                                                    Pizza/Italian |                                      JOHNNY'S PIZZA | 7184929735 |                      5 AVENUE |   11220
 50044006 |      BROOKLYN |        4518 |                                                          Chicken |                                       POLLO CAMPERO | 7184362835 |                       5TH AVE |   11220
 40386616 |      BROOKLYN |        7818 |                                                    Pizza/Italian |                                    ROCCO'S PIZZERIA | 7182387658 |                      5 AVENUE |   11209
 50002511 |     MANHATTAN |          40 |                                                         American |                                  RESTAURANT PATRICK | 2122829610 |                 W 45TH STREET |   10036
 41598985 |         BRONX |        3762 |                                                          Chinese |                             NEW CHAI HWA RESTAURANT | 7182313306 |             WHITE PLAINS ROAD |   10467
 50013978 |        QUEENS |        5302 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                         EL PALACIO DE LAS EMPANADAS | 7182711616 |                      108TH ST |   11368
 41312815 |     MANHATTAN |         649 |                                                         American |                                                MACE | 2126731190 |              EAST    9 STREET |   10009
 41690085 |     MANHATTAN |         109 |                                                     Delicatessen |                                             PERGOLA | 2127682211 |              WEST   39 STREET |   10018
 41242148 |     MANHATTAN |         123 |                                                            Irish |                                       GABBY O'HARAS | 2122788984 |              WEST   39 STREET |   10018
 41462146 |        QUEENS |       10809 |                                                          Mexican |                                           5 DE MAYO | 7182715290 |                     53 AVENUE |   11368
 41238508 |     MANHATTAN |          15 |                                                          Italian |                                             MORANDI | 2126277575 |                CHARLES STREET |   10014
 50048858 |        QUEENS |        3210 |                                                         American |                                       ACES NEW YORK | 7187863100 |                      37TH AVE |   11101

---MORE---
 id       | borough       | buildingnum | cuisinetype                                                      | name                                  | phone      | street              | zipcode
----------+---------------+-------------+------------------------------------------------------------------+---------------------------------------+------------+---------------------+---------
 41224985 |     MANHATTAN |          52 |                                                            Steak |                  BENJAMIN STEAK HOUSE | 2122979177 |    EAST   41 STREET |   10017
 40396622 |     MANHATTAN |        1260 |                                                          Italian |                          MEDITERRANEO | 2127347407 |            2 AVENUE |   10065
 50045175 |         BRONX |        2363 |                                                          Italian |                        TAPAS ITALIANO | 3478332588 |          ARTHUR AVE |   10458
 50043534 | STATEN ISLAND |         731 |                                                            Pizza |                       DELAFIELD PIZZA | 7186821013 |       DELAFIELD AVE |   10310
 41028662 |     MANHATTAN |         205 |                                                           Indian |              SWAGAT INDIAN RESTAURANT | 2129677373 |    WEST   29 STREET |   10001
 41637935 |      BROOKLYN |         369 |                                                            Asian |                                 TALDE | 3479160031 |            7 AVENUE |   11215
 50048906 |        QUEENS |        7320 |                                                            Other |                C BAO ASIAN BUNS& MORE | 3474588898 |           GRAND AVE |   11378
 50007424 |      BROOKLYN |        278B |                                                          Mexican |                              CALEXICO | 3472547644 |             5TH AVE |   11215
 50044208 |     MANHATTAN |         234 |                                                          Italian |                   CAFE ALTRO PARADISO | 6469520828 |           SPRING ST |   10013
 50053268 |     MANHATTAN |         150 |                                                         American |             RUBIN MUSEUM-GABRIEL VEGA | 2126205000 |           W 17TH ST |   10011
 41377427 |      BROOKLYN |         557 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                            EL ALMACEN | 7182187284 |       DRIGGS AVENUE |   11211
 50017675 |        QUEENS |        9244 |                                                            Pizza |           barista verace pizza & cafe | 9178326261 |         QUEENS BLVD |   11374
 41708738 |      BROOKLYN |          47 |                                                         American |                          THE MONTROSE | 3477630010 |            5 AVENUE |   11217
 50049579 |     MANHATTAN |       473-A |                                                            Pizza |                  99 CENTS FRESH PIZZA | 2126616221 |       LEXINGTON AVE |   10017
 41259672 |         BRONX |          63 |                                                         American |                CITY ISLAND YACHT CLUB | 7188852487 |        PILOT STREET |   10464
 40563526 |     MANHATTAN |          37 |                                                             Thai |                   REPUBLIC RESTAURANT | 2126277172 |   UNION SQUARE WEST |   10003
 41019069 |      BROOKLYN |         738 |                                                        Caribbean |        PEPPAS JERK CHICKEN RESTAURANT | 3474062515 |     FLATBUSH AVENUE |   11226
 40366381 |     MANHATTAN |        1118 |                                                         American |              DANGERFIELD'S NIGHT CLUB | 2125931650 |            1 AVENUE |   10065
 41722785 |     MANHATTAN |         538 |                                                          Chinese |             PROFIT CHINESE RESTAURANT | 2126850563 |            2 AVENUE |   10016
 41006035 |     MANHATTAN |         225 |                                                         American |                              OVERLOOK | 2126827266 |    EAST   44 STREET |   10017
 50043640 |     MANHATTAN |         913 |                                                          Chinese |                           JEF CHINESE | 2122230888 |             2ND AVE |   10017
 41643510 |     MANHATTAN |         280 |                                   Sandwiches/Salads/Mixed Buffet |               POTBELLY SANDWICH WORKS | 6462894206 |            BROADWAY |   10007
 50014728 |     MANHATTAN |         911 |                                                          Chinese |                         EMPIRE GARDEN | 2122227788 |        COLUMBUS AVE |   10025
 41314940 |     MANHATTAN |        2463 |                                                       Sandwiches |                     LE PAIN QUOTIDIEN | 2127698879 |            BROADWAY |   10025
 41595280 |     MANHATTAN |         233 |                                                         American |                     E & E Grill House | 2125059909 |    WEST   49 STREET |   10019
 41580756 |      BROOKLYN |         189 |                                                        Caribbean |                       ROTI ON THE RUN | 7182354414 |      NORWOOD AVENUE |   11208
 41692378 |      BROOKLYN |        1504 |                                                          Mexican |                           PACOS TACOS | 7182349600 |           86 STREET |   11228
 40576403 |     MANHATTAN |        1191 |                                                          Mexican |                                  MAYA | 2125851818 |            1 AVENUE |   10065
 50043403 |      BROOKLYN |        4709 |                                                    Jewish/Kosher |                            NU CAFE 47 | 7188714747 |     NEW UTRECHT AVE |   11219
 41421154 | STATEN ISLAND |         303 |                                                       Sandwiches |                                SUBWAY | 7183560662 |         PAGE AVENUE |   10307
 41706596 |     MANHATTAN |         575 |                                                         American |                            CAFE TODAY | 2123083206 |    LEXINGTON AVENUE |   10022
 50009089 |      BROOKLYN |          47 |                                                          Chinese |                 NEW DRAGON RESTAURANT | 7188340881 |         N OXFORD ST |   11205
 41249345 |     MANHATTAN |         425 |                                                 CafÃ©/Coffee/Tea |                             STARBUCKS | 2126449462 |      MADISON AVENUE |   10017
 41604289 |      BROOKLYN |         847 |                                                       Australian |                    KIWIANA RESTAURANT | 7182303682 |        UNION STREET |   11215
 40674684 |        QUEENS |       21603 |                                                       Hamburgers |                           BURGER KING | 7185283158 |   MERRICK BOULEVARD |   11413
 50056249 |        QUEENS |        2401 |                                                            Other |   UNITED NATIONS FEDERAL CREDIT UNION | 3474183759 |             44TH RD |   11101
 41627949 |     MANHATTAN |          59 |                                                         American |                       ALGONQUIN HOTEL | 2128406800 |    WEST   44 STREET |   10036
 50035792 |      BROOKLYN |         258 |                                                        Caribbean |                            FAITH PENN | 7184839393 |         BUFFALO AVE |   11213
 50041311 |      BROOKLYN |        8922 |                                                        Caribbean |                 SALLY'S FISH & THINGS | 7187637000 |       FLATLANDS AVE |   11236
 41137942 |         BRONX |         524 |                                                           Bakery |                        JANEYDI BAKERY | 6466064622 |       MORRIS AVENUE |   10451
 41445835 |        QUEENS |       14420 |                                                           Korean |                          SAM WON GAHK | 7184458500 |  NORTHERN BOULEVARD |   11354
 40961653 |     MANHATTAN |        2651 |                                                    Chinese/Cuban |               FLOR DE MAYO RESTAURANT | 2126635520 |            BROADWAY |   10025
 50005906 |     MANHATTAN |         270 |                                                 CafÃ©/Coffee/Tea |                             STARBUCKS | 2122702624 |            PARK AVE |   10017
 41371762 |         BRONX |         415 |                                                          Mexican |                  LA FIESTA RESTAURANT | 7185855730 |    EAST  138 STREET |   10454
 41624665 |     MANHATTAN |         325 |                                                 CafÃ©/Coffee/Tea |                 GASOLINE ALLEY COFFEE | 2129330113 |    LAFAYETTE STREET |   10012
 41173219 |        QUEENS |       16024 |                                                         American |         MY FAVORITE CHEOGAJIP CHICKEN | 7184450806 |  NORTHERN BOULEVARD |   11358
 40390241 |        QUEENS |        3938 |                                                          Italian |                   PAPAZZIO RESTAURANT | 7182291962 |      BELL BOULEVARD |   11361
 41711191 |      BROOKLYN |        1525 |                                                          Chinese |                        WONG'S KITCHEN | 7184214245 |     FLATBUSH AVENUE |   11210
 50056073 |     MANHATTAN |           1 |                                                            Other |                          CULINART INC | 2127581285 |              UN PLZ |   10017
 41087943 |     MANHATTAN |         692 |                                                         American |                             PERDITION | 2125825660 |           10 AVENUE |   10019
 50036591 |      BROOKLYN |          44 |                                   Juice, Smoothies, Fruit Salads |                                  HAWA | 6462047818 |       WILLOUGHBY ST |   11201
 50053654 |      BROOKLYN |        4902 |                                                         American |           MR MCKAY'S MORE THAN SALADS | 3473657038 |          CHURCH AVE |   11203
 41380672 |      BROOKLYN |           5 |                                                          Tex-Mex |                DON BURRITO RESTAURANT | 7184219525 |       NEWKIRK PLAZA |   11226
 41623109 |        QUEENS |        5902 |                                                 CafÃ©/Coffee/Tea |                            LUCID CAFE | 7184249838 |     WOODSIDE AVENUE |   11377
 41564856 |      BROOKLYN |         663 |                                                        Pakistani |       MASHALLAH SWEETS AND RESTAURANT | 7182870093 | CONEY ISLAND AVENUE |   11218
 40400997 |        QUEENS |        6908 |                                                          Spanish |                          SCORPION BAR | 7184248084 |    ROOSEVELT AVENUE |   11377
 41212475 |     MANHATTAN |         209 |                                                         American |                            MOE'S CAFE | 2125922167 |    EAST   23 STREET |   10010
 41583281 |     MANHATTAN |          47 |                                                           Bakery |                            BREAD TALK | 9178324784 |    CATHERINE STREET |   10038
 41702610 |        QUEENS |        2527 |                                                         Barbecue |                THE STRAND SMOKE HOUSE | 7184403231 |            BROADWAY |   11106
 41414060 |     MANHATTAN |        1643 |                                                          Mexican |          EL PASO RESTAURANTE MEXICANO | 2128319831 |    LEXINGTON AVENUE |   10029
 41648643 |     MANHATTAN |          31 |                                                          Chicken |              STICKY'S FINGER JOINT #1 | 2127777131 |    WEST    8 STREET |   10011
 41290437 |         BRONX |         605 |                                                          Mexican |                HUAXCUAXTLA RESTAURANT | 6464638779 |   COURTLANDT AVENUE |   10451
 41504943 |      BROOKLYN |         245 |                                                         American |                   THEE SEVEN SISTER'S | 7184430739 |        RALPH AVENUE |   11233
 50038434 |      BROOKLYN |        4413 |                                                          Spanish |                   CANDELAS RESTAURANT | 7184381994 |          4TH AVENUE |   11220
 41593431 |      BROOKLYN |         343 |                                                 CafÃ©/Coffee/Tea |                         SMITH CANTEEN | 9178559290 |        SMITH STREET |   11231
 41526944 |     MANHATTAN |         110 |                                                    Mediterranean |                              CHICKPEA | 2125665666 |      WILLIAM STREET |   10038
 50007767 |        QUEENS |        9513 |                                                         Japanese |                         SAMURAI JAPAN | 3474486046 |       ROOSEVELT AVE |   11372
 41652991 |        QUEENS |       14919 |                                                     Delicatessen |                    C & C ITALIAN DELI | 7186414585 |  CENTERVILLE STREET |   11417
 50044901 |        QUEENS |        6938 |                                                 CafÃ©/Coffee/Tea |                             LE MOMENT | 9176075522 |           GRAND AVE |   11378
 50036001 |         BRONX |         122 |                                                         American |                         WILLIAMS CAFE | 3472935078 |      WESTCHESTER SQ |   10461
 40919894 |      BROOKLYN |        1924 |                                                          Chinese |                    KENNY'S RESTAURANT | 7184698888 |     NOSTRAND AVENUE |   11226
 41108012 |        QUEENS |       20712 |                                                        Caribbean |               SILVER SPOON RESTAURANT | 7184683624 |       HOLLIS AVENUE |   11429
 41615961 |         BRONX |         724 |                                                          Chinese |                        PEKING KITCHEN | 7188297464 |        LYDIG AVENUE |   10462
 50043705 |      BROOKLYN |        1058 |                                                          Chicken |            Popeye's Louisiana Kitchen | 3474047042 |        FLUSHING AVE |   11237
 41118090 |     MANHATTAN |         145 |                                                          Italian |                                  REMI | 2125814242 |    WEST   53 STREET |   10019
 50035047 |        QUEENS |       10855 |                                                          Chinese |                          APPLE GARDEN | 7185238361 |   GUY R BREWER BLVD |   11433
 41687410 |      BROOKLYN |         142 |                                                         Japanese |                             ANI SUSHI | 7189231800 |     MONTAGUE STREET |   11201
 40402527 |     MANHATTAN |          51 |                                                         American |                        MADISON SQUARE | 2125766303 |         MADISON AVE |   10010
 50014030 |      BROOKLYN |          93 |                                                 CafÃ©/Coffee/Tea |                             MATCHABAR | 7185990015 |           WYTHE AVE |   11249
 50054875 |     MANHATTAN |         120 |                                                            Other |                   SQUISH MARSHMALLOWS | 4076209750 |      SAINT MARKS PL |   10009
 41147661 |        QUEENS |        7231 |                                                           Indian |               RAJA SWEETS & FAST FOOD | 7184243600 |           37 AVENUE |   11372
 50018984 |        QUEENS |       13542 |                                                          Chinese |                             7 EXPRESS | 9176626121 |       ROOSEVELT AVE |   11354
 40716188 |        QUEENS |       14419 |                                                            Pizza |                             PIZZA HUT | 7188862244 |  NORTHERN BOULEVARD |   11354
 41231024 |      BROOKLYN |        4918 |                                                          Chinese |            GREAT WALL CHINESE CUISINE | 7188539605 |            8 AVENUE |   11220
 50017748 |        QUEENS |       23114 |                                                        Caribbean |       Home Chef International Flavors | 7187495745 |        MERRICK BLVD |   11413
 41117947 |        QUEENS |       21873 |                                                        Caribbean | GOLDEN KRUST CARIBBEAN BAKERY & GRILL | 7182171541 |    HEMPSTEAD AVENUE |   11429
 41191856 |     MANHATTAN |         266 |                                                         American |                      THE MEAN FIDDLER | 2123542950 |    WEST   47 STREET |   10036
 40698788 |     MANHATTAN |         644 |                                   Juice, Smoothies, Fruit Salads |                      JUICE GENERATION | 2125415600 |        NINTH AVENUE |   10036
 40815605 |     MANHATTAN |          24 |                                                           Salads |                                CHOP'T | 6463365523 |    EAST   17 STREET |   10003
 50016195 |         BRONX |        2359 |                                                          Chinese |                 GREAT WALL RESTAURANT | 7183671277 |     GRAND CONCOURSE |   10468
 50015243 |        QUEENS |        9726 |                                                         American |           DUE MONDI CIVIC ASSOCIATION | 6313170118 |             99TH ST |   11416
 41337205 |     MANHATTAN |          37 |                                                       Sandwiches |                                SUBWAY | 2126912929 |            7 AVENUE |   10011
 50039690 |      BROOKLYN |         612 |                                                          Seafood |                     FISH FISH MO FISH | 7184844090 |      VANDERBILT AVE |   11238
 50042132 |         BRONX |        3607 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |              CASA RESTAURANT & LOUNGE | 3472627353 |       E TREMONT AVE |   10465
 41247333 |        QUEENS |        4205 |                                                          Spanish |         DELICIAS MANABITAS RESTAURANT | 7183492302 |           35 AVENUE |   11101
 50052482 |      BROOKLYN |          88 |                                                         American |                           ESPRESSO ME | 9175195538 |        ATLANTIC AVE |   11201
 40809862 |      BROOKLYN |          15 |                                                       Hamburgers |                            MCDONALD'S | 7183427253 |    SHEFFIELD AVENUE |   11207
 40392285 |      BROOKLYN |         537 |                                                          Spanish |    CHARLIE'S CORNER RESTAURANT & DELI | 7188759705 |         PARK AVENUE |   11205
 41446761 |     MANHATTAN |         283 |                                                         American |                             LOVE CAFE | 2123696916 |     PLEASANT AVENUE |   10029
 50047518 |     MANHATTAN |         756 |                                  Ice Cream, Gelato, Yogurt, Ices |                              YOSWEETS | 6466918712 |          W 181ST ST |   10033

---MORE---
 id       | borough       | buildingnum | cuisinetype                                                      | name                                                         | phone      | street                        | zipcode
----------+---------------+-------------+------------------------------------------------------------------+--------------------------------------------------------------+------------+-------------------------------+---------
 41721977 |        QUEENS |       13619 |                                                 CafÃ©/Coffee/Tea |                                                    SHINY TEA | 7188881718 |                     38 AVENUE |   11354
 41698391 |     MANHATTAN |         110 |                                                           French |                                                      COCOTTE | 2129659100 |               THOMPSON STREET |   10012
 41633118 |      BROOKLYN |        6908 |                                                         Armenian |                                                   I & R DELI | 7182369102 |                     15 AVENUE |   11228
 41323089 |     MANHATTAN |        7577 |                                                 CafÃ©/Coffee/Tea |                                               ROASTING PLANT | 2127757755 |              GREENWICH AVENUE |   10014
 41177205 |     MANHATTAN |         411 |                                                         American |                                                   TONIC EAST | 2126837090 |                      3 AVENUE |   10016
 41355897 |     MANHATTAN |        1497 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                                   POLLO DORADO FRIED CHICKEN | 2127952569 |            ST NICHOLAS AVENUE |   10033
 50003976 |     MANHATTAN |         795 |                                  Ice Cream, Gelato, Yogurt, Ices |                                                   YOGURTLAND | 2122228629 |               COLUMBUS AVENUE |   10025
 50016982 |     MANHATTAN |         127 |                                                           French |                                                Bourgeois Pig | 2125981809 |                  MACDOUGAL ST |   10012
 41476227 |     MANHATTAN |          88 |                                                           Indian |                                               TANDOOR PALACE | 2123497643 |                 FULTON STREET |   10038
 50053480 |      BROOKLYN |         547 |                                                    Jewish/Kosher |                                            KYOTO SUSHI GRILL | 3472208220 |                     KINGS HWY |   11223
 41707090 |     MANHATTAN |         381 |                                                         American |                                                   SARABETH'S | 2123350093 |             PARK AVENUE SOUTH |   10016
 50016926 |     MANHATTAN |          20 |                                                           French |                                            DELICE & SARRASIN | 2122437200 |                CHRISTOPHER ST |   10014
 50054623 |         BRONX |        1511 |                                                            Other |                                         SKYLINE BAR & LOUNGE | 6463417716 |                 WILKINSON AVE |   10461
 41005098 |     MANHATTAN |          18 |                                                         American |                                                MOTHER'S RUIN | 8458539124 |                 SPRING STREET |   10012
 41333623 |     MANHATTAN |         938 |                                                         American |                                             AMSTERDAM TAVERN | 2122808070 |              AMSTERDAM AVENUE |   10025
 41291275 |      BROOKLYN |        1405 |                                                          Chinese |                                                   L & U CAFE | 7186270986 |                      AVENUE U |   11229
 40602866 |     MANHATTAN |         444 |                                                 CafÃ©/Coffee/Tea |                                                    STARBUCKS | 2127692296 |               COLUMBUS AVENUE |   10024
 40587376 |     MANHATTAN |          45 |                                                         American |                                                  METRO GRILL | 2122793535 |              WEST   35 STREET |   10001
 40787908 |      BROOKLYN |        9259 |                                                         American |                                               KELLY'S TAVERN | 9175194046 |                      4 AVENUE |   11209
 41413153 |        QUEENS |        9213 |                                                          Mexican |                                                    MOLCAJETE | 7188991200 |              ROOSEVELT AVENUE |   11372
 41575665 |      BROOKLYN |        1087 |                                                 CafÃ©/Coffee/Tea |                                            KAVE ESPRESSO BAR | 7183608685 |               FLUSHING AVENUE |   11237
 40928150 |     MANHATTAN |         147 |                                                          Italian |                                             TONY'S DI NAPOLI | 2122210100 |              WEST 43RD STREET |   10036
 50005416 |      BROOKLYN |        7103 |                                                          Tex-Mex |                                               TORTILLAS KING | 7183314979 |                      18TH AVE |   11204
 40364715 |     MANHATTAN |          56 |                                                         American |                                                OLD HOMESTEAD | 2122429040 |                      9 AVENUE |   10011
 41722525 |     MANHATTAN |         641 |                                                           Korean |                                               HELL'S CHICKEN | 2127571120 |                     10 AVENUE |   10036
 41308270 |     MANHATTAN |          75 |                                                         American |                                             FRIEDMAN'S LUNCH | 2129297100 |                      9 AVENUE |   10011
 50048600 |     MANHATTAN |         100 |                                                            Other |                    THE OLIVE GARDEN ITALIAN RESTAURANT #4481 | 4072454711 |                    W 125TH ST |   10027
 41638086 |         BRONX |           2 |                                                           Donuts |                               DUNKIN' DONUTS, BASKIN ROBBINS | 7187334347 |         EAST KINGSBRIDGE ROAD |   10468
 50048761 |     MANHATTAN |        1077 |                                                 CafÃ©/Coffee/Tea |                                             STARBUCKS COFFEE | 6468663442 |                       3RD AVE |   10065
 40648876 |     MANHATTAN |         360 |                                                         American |                                              WESTSIDE TAVERN | 2123663738 |              WEST   23 STREET |   10011
 41254301 | STATEN ISLAND |        6272 |                                  Ice Cream, Gelato, Yogurt, Ices |                                  RALPH'S FAMOUS ITALIAN ICES | 7186058133 |                    AMBOY ROAD |   10309
 41308275 |        QUEENS |       25917 |                                                           Indian |                                              FLAVOR OF INDIA | 7183435888 |               HILLSIDE AVENUE |   11004
 41405628 |      BROOKLYN |         715 |                                                        Brazilian |                                                         BECO | 7185991645 |                LORIMER STREET |   11211
 50034992 |     MANHATTAN |         550 |                                                          Spanish |                                         EMPANADAS MONUMENTAL | 6469645773 |                    W 181ST ST |   10033
 50000431 |        QUEENS |        6135 |                                                         American |                                       AUNTIE ANNE'S PRETZELS | 7186997500 |   JUNCTION BLVD, KIOSK #01K02 |   11374
 50041497 | STATEN ISLAND |          98 |                                                            Asian |                                        BLVD CAFE & JUICE BAR | 7186821712 |                  VICTORY BLVD |   10301
 41381813 |        QUEENS |        7242 |                                                         Japanese |                                                   SUSHI TIME | 7182610111 |                 AUSTIN STREET |   11375
 50010254 |        QUEENS |        2248 |                                                       Hamburgers |                                                   MCDONALD'S | 5162560200 |                       31ST ST |   11105
 41673635 |      BROOKLYN |        1322 |                                                         American |                                                TASTY CHICKEN | 7189191772 |                      BROADWAY |   11221
 41646934 |        QUEENS |        8777 |                                                          Mexican |                                                BELLA'S PLACE | 7187395373 |                  SUTPHIN BLVD |   11435
 50043402 |        QUEENS |       11701 |                                                         American |                                          ROYAL FRIED CHICKEN | 7182760926 |             GUY R BREWER BLVD |   11434
 50004838 |     MANHATTAN |        3750 |                                                         American |                                                      TOMMY'S | 2123681837 |                      BROADWAY |   10032
 40661232 |     MANHATTAN |         139 |                                                            Pizza |                                   BELMORA PIZZA & RESTAURANT | 2129352080 |              EAST   57 STREET |   10022
 41501822 |     MANHATTAN |         108 |                                                         American |                                                   BLUE HAVEN | 2125053400 |           WEST HOUSTON STREET |   10012
 41030615 |     MANHATTAN |         210 |                                                          Italian |                                                     SERAFINA | 2123151700 |              WEST   55 STREET |   10019
 41651838 |     MANHATTAN |         300 |                                                         American |                                               BEER AUTHORITY | 2125108415 |              WEST   40 STREET |   10018
 50053118 |     MANHATTAN |         357 |                                                 CafÃ©/Coffee/Tea |                                                      SQUEEZE | 9178621195 |                     W 49TH ST |   10019
 50007363 |      BROOKLYN |          64 |                                                         American |                                                    BABA COOL | 3476892344 |                 LAFAYETTE AVE |   11217
 41366039 |      BROOKLYN |        3367 |                                                          Chicken |                                           NYC Famous CHICKEN | 7182358232 |                 FULTON STREET |   11208
 41593751 | STATEN ISLAND |        1976 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |               RINCONCITO PAISA-COLOMBIAN BAKERY & RESTAURANT | 7184420880 |                 FOREST AVENUE |   10303
 41711831 |     MANHATTAN |        3931 |                                                           Bakery |                                          CARROT TOP PASTRIES | 2129274800 |                      BROADWAY |   10032
 50008073 |     MANHATTAN |         114 |                                                          Italian |                                              tutto il giorno | 2122748100 |                   FRANKLIN ST |   10013
 50044531 |     MANHATTAN |          91 |                                                            Pizza |                                FAMOUS & FRESH 99 CENTS PIZZA | 3472133313 |                      AVENUE A |   10009
 50042004 |     MANHATTAN |        2530 |                                                          Seafood |                                A TASTE OF SEAFOOD RESTAURANT | 3475706679 |       FREDERICK DOUGLASS BLVD |   10030
 40543027 |      BROOKLYN |        7409 |                                                          Italian |                                                     IL POSTO | 7182414317 |                      AVENUE U |   11234
 41700974 |     MANHATTAN |         551 |                                                        Caribbean | MARLIN BAR AT TOMMY BAHAMA AND TOMMY BAHAMA RESTAURANT AND B | 2125370960 |                      5 AVENUE |   10176
 50017207 |        QUEENS |       15807 |                                                 CafÃ©/Coffee/Tea |                                                     COCOHODO | 9178085306 |                 NORTHERN BLVD |   11358
 50010785 |     MANHATTAN |         153 |                                                           French |                                             LA TARTE FLAMBEE | 9172612070 |                     E 33RD ST |   10016
 41387200 |      BROOKLYN |         504 |                                                    Mediterranean |                                          CROWN FRIED CHICKEN | 7187787721 |               CLARKSON AVENUE |   11203
 40369716 |      BROOKLYN |         151 |                                                          Italian |                                      FERDINANDO'S RESTAURANT | 7188551545 |                  UNION STREET |   11231
 41717500 |     MANHATTAN |         150 |                                                            Pizza |                                                  JOE'S PIZZA | 2123889474 |              EAST   14 STREET |   10003
 50043386 |      BROOKLYN |         557 |                                                        Caribbean |                                                   LION'S DEN | 7184847211 |                   CLASSON AVE |   11238
 41110219 |        QUEENS |        2910 |                                                         American |                                             MBJ FOOD SERVICE | 7184825952 |               THOMPSON AVENUE |   11101
 50050734 |     MANHATTAN |        2100 |                                                          Chicken |                                         KENEDY FRIED CHICKEN | 6466785593 |                       2ND AVE |   10029
 50003152 |      BROOKLYN |         275 |                                                         American |                                                    GRINDHAUS | 7189092881 |              VAN BRUNT STREET |   11231
 41650542 |        QUEENS |       12707 |                                                            Pizza |                                               LITTLE CAESARS | 7182765505 |             MERRICK BOULEVARD |   11434
 40619544 |     MANHATTAN |         119 |                                                         American |                                                    CAFETERIA | 2124141717 |                      7 AVENUE |   10011
 50005871 |     MANHATTAN |        2288 |                                                            Pizza |                                            CUSTOM FUEL PIZZA | 6465245636 |       FREDERICK DOUGLASS BLVD |   10027
 41313080 |      BROOKLYN |          34 |                                                         American |                                 ROCKY SULLIVAN'S OF RED HOOK | 7182468050 |                   VAN DYKE ST |   11231
 40987257 |     MANHATTAN |        1374 |                                                          Italian |                                          DELIZIA  RISTORANTE | 2125178888 |                      1 AVENUE |   10021
 41337492 |        QUEENS |        6265 |                                                            Pizza |                                                 ROSA'S PIZZA | 7184977672 |               FRESH POND ROAD |   11385
 41395498 |        QUEENS |         126 |                                                         American |                                 STANDS 303 & 301 PEPSI PORCH | 7185958100 |              ROOSEVELT AVENUE |   11368
 41216685 |      BROOKLYN |          90 |                                                         American |                                         SOUTH 4TH BAR & CAFE | 7182187478 |             SOUTH    4 STREET |   11249
 50000401 |      BROOKLYN |         237 |                                                          Chinese |                                               PEKING EXPRESS | 7183490968 |                    NASSAU AVE |   11222
 50040672 |        QUEENS |        8623 |                                                          Mexican |                                                CASA COLOMBIA | 7187796459 |                 ROOSEVELT AVE |   11372
 40524910 |         BRONX |        2020 |                                                         American |                                               PARK BILLIARDS | 7188293051 |             WHITE PLAINS ROAD |   10462
 50018544 |      BROOKLYN |        752A |                                                          Mexican |                                              TAQUERIA MILEAR | 7184848005 |                  NOSTRAND AVE |   11216
 41670551 |         BRONX |         628 |                                                          Chinese |                                                      KIM HUA | 7185859095 |             COURTLANDT AVENUE |   10451
 50017148 |         BRONX |         625 |                                                            Pizza |                                              NIKE'S PIZZERIA | 3472972132 |                    E 189TH ST |   10458
 50000421 |        QUEENS |        5805 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                                          PAPARAZZI TRATTORIA | 7182045200 |                     31 AVENUE |   11377
 41276130 |        QUEENS |        8216 |                                                          Mexican |                                                   EL TEQUILA | 9174506313 |                 BAXTER AVENUE |   11373
 40386570 |     MANHATTAN |         281 |                                                         American |                                                    CUBBYHOLE | 2122439041 |              WEST   12 STREET |   10014
 50039687 |        QUEENS |        8750 |          Bottled beverages, including water, sodas, juices, etc. |                                         M2 BILLARDS & LOUNGE | 7188508818 |                 LEFFERTS BLVD |   11418
 41410205 |     MANHATTAN |         377 |                                                          Italian |                                                LOCANDA VERDE | 2129253797 |              GREENWICH STREET |   10013
 50034249 |     MANHATTAN |         197 |                                                          Italian |                                                   MARGHERITA | 2122268391 |                      GRAND ST |   10013
 41682591 |        QUEENS |       13342 |                                                         American |                                                    KISSA BAR | 3473686755 |                     37 AVENUE |   11354
 50046513 |        QUEENS |        4738 |                                                         Japanese |                                                 SUSHI DAIZEN | 7187291297 |                   VERNON BLVD |   11101
 41395517 |        QUEENS |         126 |                                                         American |                                                PRESS KITCHEN | 7185958100 |              ROOSEVELT AVENUE |   11368
 41538907 |      BROOKLYN |         293 |                                                          Chinese |                                                HUNAN COTTAGE | 7189987505 |                      AVENUE X |   11223
 50016822 |     MANHATTAN |        2027 |                                                       Hamburgers |                                            JIMBO'S HAMBURGER | 2128313999 |                 LEXINGTON AVE |   10035
 41453548 |         BRONX |          21 |                                                            Pizza |                                       JEROME'S PIZZA & PASTA | 7189333455 | EAST BEDFORD PARK BOULEVARD E |   10468
 41293063 |      BROOKLYN |        1427 |                                                           Donuts |                                               DUNKIN' DONUTS | 7183329414 |           SHEEPSHEAD BAY ROAD |   11235
 40797452 |     MANHATTAN |          87 |                                                         Japanese |                                               SUSHI SAMBA #7 | 2126917885 |                7 AVENUE SOUTH |   10014
 41602357 |     MANHATTAN |         267 |                                                         Japanese |                                    JUST MADE SUSHI (DD MARU) | 6467240508 |              WEST   17 STREET |   10011
 41272820 |     MANHATTAN |        1661 |                                                       Sandwiches |                                                       SUBWAY | 2129873839 |                      1 AVENUE |   10028
 50000585 |        QUEENS |        3904 |                                                           Donuts |                                               DUNKIN' DONUTS | 7189377077 |                 NORTHERN BLVD |   11101
 41463483 | STATEN ISLAND |         655 |                                                           Donuts |                                               DUNKIN' DONUTS | 7189678806 |              ROSSVILLE AVENUE |   10309
 50045975 |      BROOKLYN |         457 |                                                          Italian |                                        MAMA BELLA RESTAURANT | 7183816262 |                  BUSHWICK AVE |   11206
 50054837 |        QUEENS |        2517 |                                                          Chicken |                                                  SULTAN CAFE | 6469194532 |                      30TH AVE |   11102
 40399581 |        QUEENS |        6230 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                                                      PIO PIO | 7184580606 |           WOODHAVEN BOULEVARD |   11374

---MORE---
 id       | borough       | buildingnum | cuisinetype                                                      | name                                                    | phone      | street               | zipcode
----------+---------------+-------------+------------------------------------------------------------------+---------------------------------------------------------+------------+----------------------+---------
 40512087 |        QUEENS |         715 |                                                          Chicken |                              BIG NEW YORK FRIED CHICKEN | 7183372312 |      BEACH 20 STREET |   11691
 50013993 |         BRONX |         787 |                                                          Chicken |                        NEW MAMA'S FRIED CHICKEN & PIZZA | 7183537104 |        SOUTHERN BLVD |   10455
 50019080 |        QUEENS |        6626 |                                   Sandwiches/Salads/Mixed Buffet |                                            HEALTHY BITE | 7183662622 |     METROPOLITAN AVE |   11379
 40562839 |     MANHATTAN |           1 |                                                           French |                                            JEAN GEORGES | 2122993900 |    CENTRAL PARK WEST |   10023
 50040996 |        QUEENS |        4009 |                                                         American |                                         SOL BAR & GRILL | 6464200502 |            BELL BLVD |   11361
 40530266 |        QUEENS |        3811 |                                                           Bakery |                                         THE BAGEL HOUSE | 7187261869 |         DITMARS BLVD |   11105
 41435053 |      BROOKLYN |         4-6 |                                                         American |                                              BERRY PARK | 7183892829 |         BERRY STREET |   11249
 50015802 |        QUEENS |       18401 |                                                          Spanish |                         MICHELLE'S DELI AND COFFEE SHOP | 3473250925 |          JAMAICA AVE |   11423
 50012416 |      BROOKLYN |         524 |                                                       Vegetarian |                                            VEGGIES CAFE | 3473651669 |         NOSTRAND AVE |   11216
 50037659 |      BROOKLYN |         758 |                                                         American |                                     XSTASY BAR & LOUNGE | 7184992348 |              5TH AVE |   11232
 41124964 |     MANHATTAN |          15 |                                                            Steak |                                     NEBRASKA STEAKHOUSE | 2129520620 |         STONE STREET |   10004
 41647695 |        QUEENS |        1834 |                                                           Donuts |                                          DUNKIN' DONUTS | 7185390016 |      COLLEGE PT BLVD |   11356
 41396654 |         BRONX |           1 |                                                         American |                       KETAL ONE LOUNGE INSEAT PANTRY IB | 9172733435 |     EAST  161 STREET |   10451
 41096132 |      BROOKLYN |        5520 |                                                          Mexican |                                                TULCINGO | 7184392896 |             5 AVENUE |   11220
 40726517 |     MANHATTAN |         378 |                                                            Steak |                                     HILLSTONE MANHATTAN | 2126891090 |    PARK AVENUE SOUTH |   10010
 50001516 |     MANHATTAN |        1731 |                                                          Italian |                                    IL SALUMAIO WINE BAR | 6468526876 |              2ND AVE |   10128
 50018473 |        QUEENS |        9133 |                                                    Jewish/Kosher |                                                PRESTIGE | 3477208191 |              63RD DR |   11374
 41163307 |     MANHATTAN |        3662 |                                                          Mexican |                                      TAQUERIA SAN PEDRO | 2124912644 |             BROADWAY |   10031
 50000946 |         BRONX |        4002 |                                                        Caribbean |                                   FRONT PAGE RESTAURANT | 9292223030 |        BRONXWOOD AVE |   10466
 50018838 |     MANHATTAN |         386 |                                                         American |                       ROLL AND GO $1 PIZZA/BLACK BURGER | 9172925286 |             CANAL ST |   10013
 50056333 |     MANHATTAN |         538 |                                                         American | FAIRFIELD INN & SUITES MANHATTAN  NEW YORK CENTRAL PARK | 2127578550 |            W 58TH ST |   10019
 40402788 |     MANHATTAN |         524 |                                                         American |                                  CBS EMPLOYEE CAFETERIA | 2129752560 |           W. 57TH ST |   10019
 50037450 |      BROOKLYN |         426 |                                                         American |                                     WINDSOR ROAST HOUSE | 9292958179 |              7TH AVE |   11215
 41580082 |     MANHATTAN |           1 |                                                          Italian |                             THE LEOPARD AT DES ARTISTES | 2127878767 |     WEST   67 STREET |   10023
 50054750 |      BROOKLYN |          37 |                                                            Other |                                           OVI'S EXPRESS | 3474353434 |            HILLEL PL |   11210
 41716978 |        QUEENS |        5221 |                                                         Japanese |                                              52ND SUSHI | 7185079204 |     ROOSEVELT AVENUE |   11377
 41696756 |     MANHATTAN |         611 |                                                         American |                                            FIFTH DINING | 2129402952 |             5 AVENUE |   10022
 50012320 |     MANHATTAN |         195 |                                                         American |                                          HARPER COLLINS | 2122076962 |             BROADWAY |   10007
 50045069 |     MANHATTAN |           4 |          Bottled beverages, including water, sodas, juices, etc. |                              BAR (GARDEN BAR 6TH FLOOR) | 2124656273 |           PENN PLAZA |   10121
 41367684 |      BROOKLYN |         338 |                                                         American |                                                CLOVER'S | 7186252121 |      ATLANTIC AVENUE |   11201
 41642422 |     MANHATTAN |       491/2 |                                                 CafÃ©/Coffee/Tea |                                               STARBUCKS | 2127771752 |             1 AVENUE |   10003
 50049378 |      BROOKLYN |         504 |                                   Juice, Smoothies, Fruit Salads |                                 KOOL JUICE & COFFEE BAR | 3474575061 |              39TH ST |   11232
 41640893 |      BROOKLYN |        1328 |                                                         Japanese |                                             OSAKA SUSHI | 7187585888 |  SHEEPSHEAD BAY ROAD |   11235
 41486386 |     MANHATTAN |         356 |                                                         American |                                           HUDSON COMMON | 2125546000 |     WEST   58 STREET |   10019
 41217779 |     MANHATTAN |           6 |                                                 CafÃ©/Coffee/Tea |                                       LITTLE ATLAS CAFE | 2122535535 |     WEST    4 STREET |   10012
 41541504 |      BROOKLYN |          35 |                                                    Mediterranean |                                            1,001 NIGHTS | 7186461001 |       NEPTUNE AVENUE |   11235
 40972071 |        QUEENS |        2215 |                                                         American |                                     SOHO CAFE AND GRILL | 7187288883 |            31 STREET |   11105
 50000500 |     MANHATTAN |         625 |                                                 CafÃ©/Coffee/Tea |                                               STARBUCKS | 2122739613 |              8TH AVE |   10018
 50050671 |         BRONX |         279 |                                                         American |                                               MCDONALDS | 7182928812 |           E 149TH ST |   10451
 41694248 |     MANHATTAN |        1693 |                                                          Mexican |                             LA NUEVA CARICIA RESTAURANT | 2124913983 |     AMSTERDAM AVENUE |   10031
 41721390 |     MANHATTAN |         735 |                                                         American |                                                 TUTTLES | 7188875879 |             2 AVENUE |   10016
 50033039 |     MANHATTAN |           1 |                                                 CafÃ©/Coffee/Tea |                                               STARBUCKS | 2127858409 |         NEW YORK PLZ |   10004
 50046118 |     MANHATTAN |         226 |                                                 CafÃ©/Coffee/Tea |                                         VIVI BUBBLE TEA | 2127778988 |            E 14TH ST |   10003
 40826386 |     MANHATTAN |         303 |                                                          Mexican |                             SOMBRERO MEXICAN RESTAURANT | 2125864853 |     WEST   48 STREET |   10036
 40892913 |      BROOKLYN |        9502 |                                                            Pizza |                                            JOJO'S PIZZA | 7184853087 |        CHURCH AVENUE |   11212
 40559606 |     MANHATTAN |          89 |                                    Vietnamese/Cambodian/Malaysia |                                                THAI SON | 2127322822 |        BAXTER STREET |   10013
 41575871 |      BROOKLYN |        3401 |                                                           Creole |                                 KAL BAKERY & RESTAURANT | 7184628786 |        CHURCH AVENUE |   11203
 50007853 |      BROOKLYN |         513 |                                                           Donuts |                                          DUNKIN' DONUTS | 9175964976 |           MYRTLE AVE |   11205
 41095403 |        QUEENS |       14716 |                                                          Spanish |                          PUNTO ROJO BAKERY & RESTAURANT | 7186571660 |      HILLSIDE AVENUE |   11435
 50014362 |        QUEENS |        8620 |                                                         Peruvian |                                                URUBAMBA | 7186722224 |             37TH AVE |   11372
 41505982 |        QUEENS |       10801 |                                                          Chinese |                         TROPICAL JADE GARDEN RESTAURANT | 7186414168 |       LIBERTY AVENUE |   11419
 50006813 |      BROOKLYN |         307 |                                                         American |                                          BAR SAN MIGUEL | 7188222490 |             SMITH ST |   11231
 41467162 |        QUEENS |        5401 |                                                         American |                          DUNKIN' DONUTS, BASKIN ROBBINS | 7182718061 |         108th STREET |   11368
 50012867 |         BRONX |        4744 |                                                        Caribbean |                                       CHILLZ RESTAURANT | 3473469868 |      WHITE PLAINS RD |   10470
 41541583 |     MANHATTAN |         450 |                                                         American |                                          SAVORY & SWEET | 2125944444 |     WEST   33 STREET |   10001
 41580533 |     MANHATTAN |        2106 |                                                          Mexican |                             LA NUEVA JUQUILA RESTAURANT | 6468700460 |     AMSTERDAM AVENUE |   10032
 50050186 |     MANHATTAN |       1974A |                                                          Chinese |                                               DELICIOUS | 2123690788 |              2ND AVE |   10029
 40736005 |      BROOKLYN |         709 |                                                         American |                                      PETE'S CANDY STORE | 7183023770 |       LORIMER STREET |   11211
 50054649 |     MANHATTAN |         869 |                                                            Other |                                       PAPA JOHN'S PIZZA | 5166972297 |        AMSTERDAM AVE |   10025
 50007733 |         BRONX |         299 |                                                          Chinese |                                                 LOK HIN | 7184024171 |            BROOK AVE |   10454
 50005886 |        QUEENS |       16801 |                                                           Bakery |                                          APNAR PHARMACY | 3475616520 |         HILLSIDE AVE |   11432
 41311372 |     MANHATTAN |         705 |                                                         American |      SUBWAY/ARTHUR TREACHER'S/NATHAN'S/CHURCH'S CHICKEN | 2123159600 |             8 AVENUE |   10036
 41238106 |      BROOKLYN |        8315 |                                                         American |                              BEST WESTERN GREGORY HOTEL | 7182383737 |             4 AVENUE |   11209
 50044553 |        QUEENS |        4111 |                                                          Spanish |                                    THE ALCOVE RESTARANT | 3478134159 |              49TH ST |   11104
 41276122 |      BROOKLYN |        1427 |                                                            Pizza |                                              KING PIZZA | 7187832728 |        FULTON STREET |   11216
 50051877 |         BRONX |        1027 |                                                          Chicken |                                 TEXAS CHICKEN & BURGERS | 3472716300 |      WESTCHESTER AVE |   10459
 41308105 |         BRONX |          80 |                                                            Pizza |                                          EMILIO'S PIZZA | 7185633665 | WEST KINGSRIDGE ROAD |   10468
 41559193 |     MANHATTAN |         165 |                                                       Sandwiches |                                                  SUBWAY | 2124067582 |        CHURCH STREET |   10007
 41164840 |     MANHATTAN |         101 |                                                            Pizza |                                       LA TRAVIATA PIZZA | 2127211101 |     WEST   68 STREET |   10023
 50054598 |      BROOKLYN |          19 |                                   Juice, Smoothies, Fruit Salads |                                                 JUPIOCA | 6466512522 |            HILLEL PL |   11210
 50053047 |        QUEENS |         465 |                                                         American |                                           THE FOOTLIGHT | 6172818379 |           SENECA AVE |   11385
 41519373 |        QUEENS |        3203 |                                                         Armenian |                                                 BUNGALO | 7182047010 |             BROADWAY |   11106
 41679966 |     MANHATTAN |        3920 |                                   Sandwiches/Salads/Mixed Buffet |                                                  SUBWAY | 2127409180 |             BROADWAY |   10032
 40569838 |         BRONX |         145 |                                                         American |                                  GLEN ROY BAR AND GRILL | 7189939804 |     EAST  149 STREET |   10451
 50000375 |      BROOKLYN |          64 |                                                        Caribbean |                                          BATTERY HARRIS | 7183848900 |             FROST ST |   11211
 41354251 |     MANHATTAN |          54 |                                                         American |                                             HAMPTON INN | 2122266288 |         WATTS STREET |   10013
 41360464 |        QUEENS |        1111 |                                                         American |                                               SNACK BAR | 7189396300 |           131 STREET |   11356
 50048905 |         BRONX |         884 |                                                         American |                                        BRONX DRAFTHOUSE | 9292659759 |           GERARD AVE |   10452
 50050467 |        QUEENS |       15924 |                                                        Caribbean |                                          SYBIL'S BAKERY | 7182972359 |         HILLSIDE AVE |   11432
 50001580 | STATEN ISLAND |         862 |                                                          Italian |                                         CIRO PIZZA CAFE | 7186050620 |      HUGUENOT AVENUE |   10312
 41374923 |        QUEENS |        2330 |                                                         American |                                  FRESH DIRECT CAFETERIA | 7187293464 |           BORDEN AVE |   11101
 50047599 |     MANHATTAN |          15 |                                                          Chinese |                                          LIANG FAN DIAN | 2129411273 |          DIVISION ST |   10002
 50034432 |        QUEENS |        3907 |                                                          Chinese |                                         KUNG FU HIBACHI | 7183531575 |            PRINCE ST |   11354
 50047078 |     MANHATTAN |        1588 |                                                 Chinese/Japanese |                                               ABA SUSHI | 2125355798 |             YORK AVE |   10028
 50006582 |     MANHATTAN |         511 |                                                         American |                                                 E'S BAR | 2128770961 |        AMSTERDAM AVE |   10024
 41667090 |     MANHATTAN |        2661 |                                   Juice, Smoothies, Fruit Salads |                                    COOL FRESH JUICE BAR | 6465065554 |             BROADWAY |   10025
 41363530 |        QUEENS |        3914 |                                                          Mexican |                                                CAFE 104 | 7186731610 |           104 STREET |   11368
 41372589 |     MANHATTAN |         200 |                                                            Steak |                                         PALM RESTAURANT | 6463956393 |      CHAMBERS STREET |   10007
 40748671 |        QUEENS |       12216 |                                                         American |                         FLUSHING MEADOWS PITCH AND PUTT | 7182718182 |     ROOSEVELT AVENUE |   11368
 41475197 | STATEN ISLAND |         255 |                                                          Chinese |                                                  HIP WO | 7186675456 |     JEFFERSON AVENUE |   10306
 41545050 |         BRONX |        1082 |                                                          Italian |                                              PATRICIA'S | 7184099069 |   MORRIS PARK AVENUE |   10461
 41638185 |        QUEENS |       23314 |                                                          Chinese |                                        SZECHUAN KITCHEN | 7184793710 |         HILLSIDE AVE |   11427
 50045381 |         BRONX |        3114 |                                                          Italian |                             VIKTORIA ITALIAN RESTAURANT | 7184013500 |              3RD AVE |   10451
 50048644 |     MANHATTAN |         327 |                                                 CafÃ©/Coffee/Tea |                                         GREGORYS COFFEE | 2129798600 |           PARK AVE S |   10010
 41420811 |     MANHATTAN |         150 |                                                 CafÃ©/Coffee/Tea |                                     BARNES & NOBLE CAFE | 2123692180 |     EAST   86 STREET |   10028
 41583431 |     MANHATTAN |         355 |                                                          Mexican |                                            BODEGA NEGRA | 2122292336 |     WEST   16 STREET |   10011
 41301857 |         BRONX |        4640 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                                         FIESTA CAFE BAR | 7187332211 |             3 AVENUE |   10458
 41692397 |     MANHATTAN |         163 |                                                          Italian |                                           LA BELLA VITA | 2127758484 |      MULBERRY STREET |   10013
 50014366 |     MANHATTAN |          57 |                                                         American |                              THE BAR/FOUR SEASONS HOTEL | 2123506603 |            E 57TH ST |   10022
 50045596 |         BRONX |        5690 |                                                          Chinese |                                               NEW CHINA | 7188841111 |          MOSHOLU AVE |   10471

---MORE---
 id       | borough       | buildingnum | cuisinetype                                                      | name                                    | phone      | street                    | zipcode
----------+---------------+-------------+------------------------------------------------------------------+-----------------------------------------+------------+---------------------------+---------
 50032832 |         BRONX |        1602 |                                                          Chicken |               POPEYES LOUISIANA KITCHEN | 7186305535 |             BRUCKNER BLVD |   10473
 41699780 |         BRONX |        1715 |                                                          Chinese |                NEW FIVE STAR RESTAURANT | 7183783138 |          EAST  174 STREET |   10472
 40587720 |     MANHATTAN |           1 |                                                 CafÃ©/Coffee/Tea |                               STARBUCKS | 2127603001 |                PENN PLAZA |   10119
 40813992 |        QUEENS |       17801 |                                                          Italian |                      ACQUISTA TRATTORIA | 7189691411 |            UNION TURNPIKE |   11366
 50001005 |      BROOKLYN |        1049 |                                                          Italian |                           LUIGI'S PIZZA | 7183321155 |        BRIGHTON BEACH AVE |   11235
 40931888 |        QUEENS |        8610 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                  EL PEQUENO COFFEE SHOP | 7182057128 |          ROOSEVELT AVENUE |   11372
 41155141 |         BRONX |        4374 |                                                           Bakery |                            PAULS BAKERY | 7183245608 |         WHITE PLAINS ROAD |   10466
 50016877 |        QUEENS |        8543 |                                                          Chinese |                           ASIAN KITCHEN | 7185650906 |                 GRAND AVE |   11373
 41387224 |     MANHATTAN |         165 |                                                          African |                      B AND B RESTAURANT | 6464298174 |          WEST   26 STREET |   10001
 41704189 |     MANHATTAN |        1477 |                                                    Pizza/Italian |                                 SALVO'S | 6465901925 |               YORK AVENUE |   10075
 41477077 |         BRONX |        1915 |                                                          Chinese |                           MUSIC KITCHEN | 7183785388 |        SOUTHERN BOULEVARD |   10460
 41486961 |      BROOKLYN |         229 |                                    Vietnamese/Cambodian/Malaysia |                      PINK LOTUS GOURMET | 7183992899 |                  5 AVENUE |   11215
 50056569 |        QUEENS |       23006 |                                                            Other | BREEZES ISLAND GRILL RESTAUANT & LOUNGE | 9176858673 |             S CONDUIT AVE |   11413
 50039041 |         BRONX |        2174 |                                                          Chicken |               POPEYES LOUISIANA KITCHEN | 3478513001 |           WHITE PLAINS RD |   10462
 50007076 |        QUEENS |       13844 |                                                          Chinese |                           CHUI'S GARDEN | 7182973330 |                   84TH DR |   11435
 41706711 | STATEN ISLAND |          19 |                                                     Delicatessen |                 NOT GUILTY DELICATESSEN | 7184485143 |                  HYATT ST |   10301
 41273068 |     MANHATTAN |          18 |                                                           Salads |                               FREEFOODS | 2123027195 |          WEST   45 STREET |   10036
 50047616 |     MANHATTAN |         704 |                                                       Vegetarian |                                  POCION | 9198093657 |                W 177TH ST |   10033
 50048512 |      BROOKLYN |        3033 |                                                            Pizza |                         EXCLUSIVE PIZZA | 3475871899 |                  AVENUE V |   11229
 50037331 |        QUEENS |        3906 |                                   Juice, Smoothies, Fruit Salads |                               MR. DRINK | 6465159688 |                  108TH ST |   11368
 41148907 |        QUEENS |           0 |                                                      Continental |                     EMIRATES VIP LOUNGE | 7187513662 | JFK INTERNATIONAL AIRPORT |   11430
 41244379 |        QUEENS |        9118 |                                                         Peruvian |                     LA UNION RESTAURANT | 7185922786 |             CORONA AVENUE |   11373
 41310391 |        QUEENS |        3247 |                                                             Thai |                  RED BASIL THAI KITCHEN | 7182783333 |           STEINWAY STREET |   11103
 50033415 |         BRONX |         839 |                                                       Sandwiches |                                  SUBWAY | 7187085330 |              PROSPECT AVE |   10459
 41452373 |      BROOKLYN |         415 |                                                        Soul Food |                    PEACHES MARKET TABLE | 7184839111 |           TOMPKINS AVENUE |   11216
 41717983 |        QUEENS |        8902 |                                                       Sandwiches |                                  SUBWAY | 7185267822 |                165 STREET |   11432
 40944683 |     MANHATTAN |          64 |                                                         American |                               GIGI CAFE | 2126861900 |          EAST   34 STREET |   10016
 50017744 |     MANHATTAN |        2070 |                                                         American |                              NEW HARLEM | 6462615334 |                   7TH AVE |   10027
 41672484 |     MANHATTAN |         121 |                                                 CafÃ©/Coffee/Tea |             KURO KUMA ESPRESSO & COFFEE | 3475773177 |            LASALLE STREET |   10027
 50044420 |     MANHATTAN |          21 |                                                          Chicken |                    WONDER FRIED CHICKEN | 3479359891 |                 LENOX AVE |   10026
 41647129 |        QUEENS |        3756 |                                                          Mexican |              STEPHANIE'S MEXICAN BAKERY | 7184240371 |                  108TH ST |   11368
 41394714 |      BROOKLYN |        1460 |                                                          Chinese |                           NEW FOOD KING | 7182573610 |          ROCKAWAY PARKWAY |   11236
 41399316 |         BRONX |        1749 |                                                          Chinese |              NEW KING DRAGON RESTAURANT | 7183288899 |               RANDALL AVE |   10473
 41228301 |     MANHATTAN |          94 |                                                           Bakery |                          TRIBECA TREATS | 2125710500 |              READE STREET |   10013
 50033595 |     MANHATTAN |         529 |                                                         American |                               BLACK TAP | 9176393089 |                 BROOME ST |   10013
 41468985 |     MANHATTAN |        2661 |                                                           Donuts |                          DUNKIN' DONUTS | 2122802221 |                  BROADWAY |   10025
 40813690 |     MANHATTAN |        2740 |                                                           Bakery |                      SILVER MOON BAKERY | 2128664717 |                  BROADWAY |   10025
 41555612 |      BROOKLYN |         395 |                                                    Jewish/Kosher |                          KINGSTON PIZZA | 7187737154 |           KINGSTON AVENUE |   11225
 40995117 |         BRONX |        4708 |                                                        Caribbean |   GOLDEN KRUST CARIBBEAN BAKERY & GRILL | 7183250900 |         WHITE PLAINS ROAD |   10470
 50012009 |         BRONX |        1504 |                                                          Chicken |                  Paradise Fried Chicken | 7186843829 |           WESTCHESTER AVE |   10472
 41020593 |      BROOKLYN |         246 |                                                           French |                              MAISON MAY | 7187892778 |             DEKALB AVENUE |   11205
 41492701 |     MANHATTAN |          36 |                                                       Hamburgers |      FIVE GUYS FAMOUS BURGERS AND FRIES | 2129971270 |          WEST   48 STREET |   10036
 40425143 |        QUEENS |       21503 |                                                  Bagels/Pretzels |                            BAGEL SHOPPE | 7184236692 |                 73 AVENUE |   11364
 50033805 |     MANHATTAN |         500 |                                                    Mediterranean |                            RUSTIC TABLE | 2122440744 |                 W 42ND ST |   10036
 41368926 |      BROOKLYN |          72 |                                                         American |                      VINEGAR HILL HOUSE | 7185221018 |             HUDSON AVENUE |   11201
 41659069 |        QUEENS |        1266 |                                                            Pizza |                          FREDDY'S PIZZA | 7187674502 |                  150TH ST |   11357
 41532018 |      BROOKLYN |         778 |                                                        Caribbean |                      DANNY'S TASTY TIPS | 7184842181 |                LENOX ROAD |   11203
 40786907 |        QUEENS |        8302 |                                                         American |                           BOSTON MARKET | 7186474700 |           ATLANTIC AVENUE |   11416
 41439863 |      BROOKLYN |         378 |                                                       Sandwiches |                                  SALTIE | 7183874777 |       METROPOLITAN AVENUE |   11211
 41242004 |        QUEENS |        6104 |                                                         American |                       THE CUCKOO'S NEST | 7184265684 |           WOODSIDE AVENUE |   11377
 41705491 |      BROOKLYN |         446 | Latin (Cuban, Dominican, Puerto Rican, South & Central American) |                SABOR TORIBIO RESTAURANT | 3474421160 |             WILSON AVENUE |   11221
 50052721 |     MANHATTAN |          12 |                                                         Japanese |                              SUSHIRRITO | 6464298351 |                 W 23RD ST |   10010
 50046281 |      BROOKLYN |        2182 |                                                          Chinese |                            CHINA DRAGON | 7188569015 |              CLARENDON RD |   11226
 50013003 |      BROOKLYN |         180 |                                                         American |                              KILO BRAVO | 3479874379 |                 N 10TH ST |   11211
 40423976 |        QUEENS |       16576 |                                                           Bakery |                            O.B'S BAKERY | 7189784247 |         BAISLEY BOULEVARD |   11434
 50038565 |      BROOKLYN |         190 |                                                     Delicatessen |                      DISH FOOD & EVENTS | 3474550077 |                 N 14TH ST |   11249
 50000892 |        QUEENS |        4-40 |                                                         American |                    ANABLE BASIN SAILING | 6462071333 |                  44 DRIVE |   11101
 41714334 |     MANHATTAN |         224 |                                                         American |                        GRAFFITTI ME&YOU | 2126772045 |          EAST   10 STREET |   10003
 41546741 |      BROOKLYN |         112 |                                                         American |                                 JUNIPER | 7187828777 |              BERRY STREET |   11211
 50012179 |     MANHATTAN |        2327 |                                                          Spanish |                      TAQUERIA EL BARRIO | 6466493052 |                   1ST AVE |   10035
 50053533 |      BROOKLYN |        3715 |                                                    Jewish/Kosher |                               VIP GRILL | 7188473000 |                  13TH AVE |   11218
 41539151 |      BROOKLYN |        2317 |                                                    Jewish/Kosher |                          DUNKIN' DONUTS | 7184440244 |              RALPH AVENUE |   11234
 41011887 |     MANHATTAN |           3 |                                                         American |                         THE CITY BAKERY | 2123661414 |          WEST   18 STREET |   10011
 41365324 |     MANHATTAN |          72 |                                                           Donuts |                          DUNKIN' DONUTS | 2125331310 |          WEST    3 STREET |   10012
 50000393 |        QUEENS |         NKA |                                                         American |                             SHAKE SHACK | 7037237264 | JFK INTERNATIONAL AIRPORT |   11430
 50005957 |        QUEENS |        4001 |                                                           Korean |                         Black Hole Cafe | 7183591100 |                  149TH PL |   11354
 50007613 |      BROOKLYN |         446 |                                                            Pizza |                         PIZZA SUPERSTAR | 3477630440 |                   DEAN ST |   11217
 40814430 |      BROOKLYN |        2313 |                                                            Pizza |                          BAD BOYS PIZZA | 7182664848 |                 86 STREET |   11214
 41345086 |      BROOKLYN |         948 |                                                           Bakery |                       BAKERY RZESZOWSKA | 7183838142 |          MANHATTAN AVENUE |   11222
 50001716 |      BROOKLYN |        1205 |                                                         American |                             GYRO CORNER | 3476007112 |             BOWERY STREET |   11224
 50045468 |     MANHATTAN |         524 |                                                          Spanish |                       BAKARE RESTAURANT | 6469524148 |                W 207TH ST |   10034
 41650546 |        QUEENS |       16709 |                                                      Bangladeshi |                              KING KABAB | 7185264968 |           HILLSIDE AVENUE |   11432
 50016343 |      BROOKLYN |         832 |                                                 CafÃ©/Coffee/Tea |                              BURLY CAFE | 7183880013 |                DEKALB AVE |   11221
 40997119 |     MANHATTAN |         388 |                                                         American |             CITIGROUP CONFERENCE DINING | 2128163202 |          GREENWICH STREET |   10013
 41708320 |      BROOKLYN |        1416 |                                                  Bagels/Pretzels |                      CATSKILL BAGEL CO. | 7182825049 |            CORTELYOU ROAD |   11226
 41721414 | STATEN ISLAND |        2655 |                                                         Japanese |                             SUSHI BENTO | 7184770176 |           RICHMOND AVENUE |   10314
 41670240 |      BROOKLYN |         800 |                                                          Tex-Mex |                               LA GRINGA | 7183880055 |              GRAND STREET |   11211
 50052441 |        QUEENS |       11629 |                                                 CafÃ©/Coffee/Tea |              ATEAZ ORGANIC COFFEE & TEA | 3474945391 |          METROPOLITAN AVE |   11418
 50010372 |     MANHATTAN |         101 |                                                          Chicken |                     FIELDS GOOD CHICKEN | 6468956831 |                 MAIDEN LN |   10038
 50016001 |        QUEENS |        2710 |                                                         American |                   LUCKY PIZZERIA & CAFE | 7187849897 |              QUEENS PLZ S |   11101
 40665065 |     MANHATTAN |          60 |                                                           French |                                  DANIEL | 2122880088 |          EAST   65 STREET |   10065
 40875290 |         BRONX |         459 |                                                          Seafood |                           SEAFOOD  CITY | 7188853600 |        CITY ISLAND AVENUE |   10464
 41678140 |         BRONX |        5625 |                                                            Pizza |                          LITTLE CAESARS | 9174491220 |                  BROADWAY |   10463
 41489197 |      BROOKLYN |         603 |                                                         American |                          BRANDED SALOON | 7184848704 |         VANDERBILT AVENUE |   11238
 41065828 |      BROOKLYN |         754 |                                                      Continental |                         THE BAGEL STORE | 7187825856 |       METROPOLITAN AVENUE |   11211
 40366938 |         BRONX |        1191 |                                                 CafÃ©/Coffee/Tea |                      LULU'S COFFEE SHOP | 7188223568 |        CASTLE HILL AVENUE |   10462
 50015958 |     MANHATTAN |        1407 |                                                          Chinese |                NEW NYC YOAN MING GARDEN | 2124269545 |               MADISON AVE |   10029
 41578481 |        QUEENS |        4018 |                                                         American |                  TOP HOT BAGELS & GRILL | 7182299090 |            BELL BOULEVARD |   11361
 41718733 | STATEN ISLAND |          30 |                                                         American |                          CUTEST COOKIES | 7185302291 |             GIFFORDS LANE |   10308
 41337043 |      BROOKLYN |        2744 |                                  Ice Cream, Gelato, Yogurt, Ices |                        CARVEL ICE CREAM | 7189348173 |       CONEY ISLAND AVENUE |   11235
 50053247 |      BROOKLYN |        1021 |                                                            Other |                                   FLORA | 3472806841 |                   8TH AVE |   11215
 50045684 |      BROOKLYN |        1491 |                                                 CafÃ©/Coffee/Tea |                    JAHBREW COFFEE & TEA | 7184215242 |              FLATBUSH AVE |   11210
 41467391 |      BROOKLYN |        4618 |                                                         Peruvian |                        LA BRASA PERUANA | 7187654088 |                  5 AVENUE |   11220
 41386399 |     MANHATTAN |          85 |                                    Vietnamese/Cambodian/Malaysia |                                 AN CHOI | 2122263700 |            ORCHARD STREET |   10002
 41142210 |     MANHATTAN |         250 |                                                    Mediterranean |                               BARBOUNIA | 2129950242 |         PARK AVENUE SOUTH |   10003
 40690019 |     MANHATTAN |         793 |                                                         American |                          MODERN GOURMET | 2126770047 |                  BROADWAY |   10003
 41466984 |     MANHATTAN |        2709 |                                                            Pizza |                          BROADWAY PIZZA | 2128649298 |                  BROADWAY |   10025
 50004817 |        QUEENS |  TERMINAL 5 |                                                 CafÃ©/Coffee/Tea |                               STARBUCKS | 7186790536 | JFK INTERNATIONAL AIRPORT |   11430
 41713240 |        QUEENS |       13620 |                                  Ice Cream, Gelato, Yogurt, Ices |                          FRESH MOJOILLA | 9173851966 |          ROOSEVELT AVENUE |   11354
 50008169 |        QUEENS |        7501 |                                                         American |                                 ROOM 55 | 7188970055 |                   88TH ST |   11385

---MORE---
~~~

2. Liste des noms de restaurants 

~~~cql
cqlsh:resto_ny> SELECT name FROM Restaurant;

 name
--------------------------------------------------
                                    BOSTON MARKET
                                 LENIHAN'S SALOON
                                    BANGKOK HOUSE
                                TJ'S TASTY CORNER
                                NATHAN'S HOT DOGS
                                      YUMMY YUMMY
                                   KING'S KITCHEN
                                            CESCA
                EL GUANACO RESTAURANT & PUPUSERIA
                                        THE BROOK
                               LEO'S DELI & GRILL
                        KAEDE JAPANESE RESTAURANT
                                      JOHNS PIZZA
                           RICE & BEANS LECHONERA
                                   INDIAN EXPRESS
                         DOUBLETREE GREENHOUSE 36
                                         VIDAELVA
                        TK VILLAGE BAKERY COMPANY
                                              BKB
                                           SPRING
                                   DUNKIN' DONUTS
                                     PLANET WINGS
                    NEW CHINA RESTAURANT WANG INC
                                 JIN SUSHI & THAI
                           JADE ASIAN EXPRESS INC
                                TIELLA RESTAURANT
                                           SUBWAY
                                          MATISSE
                                     FRESH FRUTII
                                    PISA PIZZERIA
                                PATISSERIE CLAUDE
                                             GROM
                                        WESTVILLE
                                 FARMERS PIZZERIA
     ORGANIC FOOD, NATURAL JUICES AND COFFEE SHOP
                                          CAFE 11
 COMMUNITY DINING HALL AT MCKEON HALL FORDAM UNIV
                              CROWN FRIED CHICKEN
                                  BROOKLYN CAFE 1
                            MINT JUICERY AND YOGO
                                   LA ROSA BAKERY
                         FAMOUS FAMIGLIA PIZZERIA
                               FRANCESCO PIZZERIA
                                 NO. 1 YUMMY TACO
                             CRESCENT COFFEE SHOP
                      LA ROYALE BEER BURGER HOUSE
                                    FAY DA BAKERY
                                HILLTOP PERK DELI
                               CONNECTICUT MUFFIN
                        KENNEDY CHICKEN AND PIZZA
                              GREENSTREETS SALADS
                               BLUE BOTTLE COFFEE
                                        THE TOPAZ
                                     R & J LOUNGE
                               SPRINKLES CUPCAKES
                                   LA GUARIDA BAR
                               MAMA ROZ SOUL FOOD
                                  STARBUCK COFFEE
                                 HONG KONG BAKERY
                           DAEJI DAEJI KOREAN BBQ
                                LUISA CHIMICHURRY
                                   SCALINI FEDELI
      GREEN APPLE FOOD COURT /LATIN MEXICAN GRILL
                                           SUBWAY
                 AUNT BELLA'S REST OF LITTLE NECK
                                          ALMANAC
                       BROOKLYN BRIDGE GARDEN BAR
                                   HUMMUS KITCHEN
                                 LA NUEVA CANASTA
                                    DRAGON PALACE
                                  LITTLE MUENSTER
                        KELLY COMMONS MARKETPLACE
                           PICANTERIA EL BOTECITO
                                      THE CANTINE
                        BEDFORD CAFE & RESTAURANT
                                    RUDY'S BAKERY
                                            JUKAI
                           SIX BLOCKS BAKERY CAFE
                                FLUSHING BANGGANE
                                       JUST SALAD
                                      NATUREWORKS
                                           SUBWAY
                                     TOUT VA BIEN
                                       FAME DINER
                        RESTAURANT ASSOCIATES LLC
                                     NAAN & GRILL
                                   YAKITORI TOTTO
                          NEW JING HUI RESTAURANT
                                 TERREMOTO COFFEE
                                    THE GUMBO BRO
                      CIBO EXPRESS GOURMET MARKET
                                       LAZY POINT
                         SECRETS GENTLEMAN'S CLUB
           BURGER KING, POPEYES LOUISIANA KITCHEN
                                BETWEEN THE BREAD
                                 Sicilia Pizzeria
                                DAVEY'S ICE CREAM
                                   THE LITTLE OWL
                                      GARDEN CAFE
                               BEST ITALIAN PIZZA

---MORE---
~~~


3. Nom et quartier (borough) du restaurant dont l’id est 41569764 

~~~cql
cqlsh:resto_ny> SELECT name, borough FROM Restaurant WHERE id = 41569764;

 name    | borough
---------+----------
 BACCHUS | BROOKLYN

(1 rows)
~~~

4. Dates et grades des inspections de ce restaurant 

~~~cql
cqlsh:resto_ny> SELECT inspectiondate, grade FROM Inspection WHERE idrestaurant = 41569764;

 inspectiondate | grade
----------------+-------
     2013-06-27 |  null
     2013-07-08 |     A
     2013-12-26 |  null
     2014-02-05 |     A
     2014-07-17 |  null
     2014-08-06 |     A
     2015-01-08 |     A
     2016-02-25 |     A

(8 rows)
~~~



5. Noms des restaurants de cuisine Française (French) 

~~~cql

cqlsh:resto_ny> SELECT name FROM Restaurant WHERE cuisinetype = 'French';

 name
--------------------------------
                        MATISSE
                        ALMANAC
                   TOUT VA BIEN
                          FELIX
             CREPES ON COLUMBUS
               THE BARONESS BAR
                     THE SIMONE
                      FP BAKERY
                  VIN ET FLEURS
       CAFE BOULUD/BAR PLEIADES
                        COCOTTE
                  Bourgeois Pig
              DELICE & SARRASIN
               LA TARTE FLAMBEE
                   JEAN GEORGES
                     MAISON MAY
                         DANIEL
                    SAJU BISTRO
              LE PAIN QUOTIDIEN
                     CAFE CLUNY
                         BIN 71
                 CREPES CELSTES
                 JOYCE BAKESHOP
         THE FOX AND THE CREPES
                      CAFE LOUP
                   ROUGE TOMATE
                    LE PERIGORD
                 NOGLU NEW YORK
               BLISS 46  BISTRO
                       PASCALOU
                        BUVETTE
              LE PAIN QUOTIDIEN
 UNION CLUB OF CITY OF NEW YORK
                CAFE LUXEMBOURG
                       TISSERIE
              LE PAIN QUOTIDIEN
                      BAGATELLE
                 PARIS BAGUETTE
              LE PAIN QUOTIDIEN
                  CAFE D'ALSACE
                       KING BEE
                   LA BERGAMOTE
         TOCQUEVILLE RESTAURANT
               BISTRO CHAT NOIR
                 MADISON BISTRO
               57TH BELLE HOUSE
        LA MIRABELLE RESTAURANT
         LE TRAIN BLEU & B CAFE
              HUDSON CLEARWATER
                          CHERI
                       VAUCLUSE
               PARDON MY FRENCH
                 L' ANTAGONISTE
                 MADAME SOU SOU
                     THE BOUNTY
                 DUET BRASSERIE
                  MAISON KAYSER
           DIRTY PIERRES BISTRO
  L'AILE OU LA CUISSE (L'A.O.C)
                     ABC COCINA
           FRENCH CAFE GOURMAND
                 BISTRO VENDOME
                    LE COQ RICO
              THE LITTLE PRINCE
                      LE COUCOU
                  TURKS & FROGS
                     MAISON MAY
                     Le Village
               DOMAINE WINE BAR
                         B CAFE
             LUCIEN RESTAURAUNT
       SEL ET POIVRE RESTAURANT
                 PETITE ABEILLE
                         RAMONA
                         BOULEY
                QUATORZE BISTRO
          BONJOUR CREPES & WINE
                         CAMAJE
               CHICKEN PROVENCE
                      LAFAYETTE
                  VIVE LA CREPE
                          ORSAY
                  CHEZ NAPOLEAN
                 CHEZ JOSEPHINE
          LA BONNE SOUPE BISTRO
           BALTHAZAR RESTAURANT
                   LA MANGEOIRE
               LA BOITE EN BOIS
                     PETIT OVEN
            CHOKOLAT PATISSERIE
                    VAN LEEUWEN
            CANNELLE PATISSERIE
                      BISTRO SK
                     MONTMARTRE
                  VIN SUR VINGT
              HEADLESS HORSEMAN
            PETROSSIAN BOUTIQUE
            BREUKELEN BRASSERIE
                  GOLDEN CREPES
                     LE BARATIN

---MORE---
~~~

6. Noms des restaurants situés dans BROOKLYN (attribut borough; si vous 

~~~
cqlsh:resto_ny> SELECT name FROM Restaurant WHERE borough = 'BROOKLYN';
InvalidRequest: Error from server: code=2200 [Invalid query] message="Cannot execute this query as it might involve data filtering and thus may have unpredictable performance. If you want to execute this query despite the performance unpredictability, use ALLOW FILTERING"
cqlsh:resto_ny> SELECT name FROM Restaurant WHERE borough = 'BROOKLYN' ALLOW FILTERING;

 name
--------------------------------------------
                          TJ'S TASTY CORNER
                             KING'S KITCHEN
                         LEO'S DELI & GRILL
                           JIN SUSHI & THAI
                        CROWN FRIED CHICKEN
                            BROOKLYN CAFE 1
                       CRESCENT COFFEE SHOP
                LA ROYALE BEER BURGER HOUSE
                         CONNECTICUT MUFFIN
                        GREENSTREETS SALADS
                                  THE TOPAZ
                             LA GUARIDA BAR
                         MAMA ROZ SOUL FOOD
                           HONG KONG BAKERY
                 BROOKLYN BRIDGE GARDEN BAR
                                THE CANTINE
                              THE GUMBO BRO
                          DAVEY'S ICE CREAM
                        CROWN FRIED CHICKEN
                                THAI TONY'S
                               CHINA DRAGON
                           KNAPP BAGEL CAFE
                     SCHNITZI SCHNITZEL BAR
                            INDIGO MURPHY'S
                    EDDIE JR'S SPORT LOUNGE
                       EL GRAN MAR DE PLATA
                               MALAY BAKERY
                EL NUEVO BARZOLA RESTAURANT
                         PURITAN RESTAURANT
                          EL CHARRO POBLANO
                        HOLIDAY INN EXPRESS
                                     SUBWAY
                          BREUCKELEN COLONY
                                SILENT BARN
                                     BATATA
                               WHITE CASTLE
                          BUBBLE TEA- B.B.Q
                         RED SUN RESTAURANT
                                    OUTPOST
                           ROCCO'S PIZZERIA
                   SAPPORO JAPANESE CUISINE
                              CAMILA'S CAFE
                                 ZOMBIE HUT
                                     SUBWAY
                              EAST MET WEST
                                   BOOMWICH
                                 MCDONALD'S
                                        KFC
                NEW HONG KONG RESTAURANT II
                                SHAKE SHACK
                              NABLUS SWEETS
                                WOLF & LAMB
                            BARCEY'S COFFEE
                          KALINA RESTAURANT
                            ARMANDO'S PIZZA
                        SING WAH RESTAURANT
              EL TEQUILERO BAR & RESTAURANT
                                  KONDITORI
                           SWEETLEAF COFFEE
                         NEW ZHANG'S GARDEN
                                   VAQUEROS
                         LIU'S SHANGHAI INC
               LA CEMITA MEXICAN GRILL CORP
                                COURT ORDER
                      EL PASO MEXICAN GRILL
                                   SCOPELLO
 VETERANS OF FOREIGN WARS POST #107 CANTEEN
                                      RASOI
                                   MIRAKUYA
                               AGRA HEIGHTS
                                HAAGEN-DAZS
                                 TYGERSHARK
             COURT STREET GROCERS HERO SHOP
                                 MUCHMORE'S
                             DUNKIN' DONUTS
                             FAMILY KITCHEN
                       ANARKALI INDIAN FOOD
                                        GFC
        TONY'S PIZZA, JERK CHICKEN AND FISH
                       PETITE FLEURY BAKERY
                                    PIQUANT
                    CHEZ MACOULE RESTAURANT
                    FOOTPRINTS CAFE EXPRESS
                                      PANDA
                             DUNKIN' DONUTS
                   KINARA INDIAN RESTAURANT
                         TEPANGO RESTAURANT
                                   FRANNY'S
                               FRANKIES 457
                                   re.union
                                   JAM ROCK
                   983 BUSHWICK LIVING ROOM
                              PROPELLERHEAD
                              HOPE & ANCHOR
                                IKHOFI CAFE
                                   THE VALE
                         YOSSIS GLATT SUSHI
                                 BLANK CAFE
                                   KI SUSHI
                                     SUBWAY

---MORE---
~~~

recevez une erreur en retour notez-la bien) 
7. Grades et scores donnés pour une inspection pour le restaurant n° 
41569764 avec un score d’au moins 10 

~~~cql
cqlsh:resto_ny> SELECT grade, score FROM Inspection WHERE idrestaurant = 41569764 AND score >= 10 ALLOW FILTERING;

 grade | score
-------+-------
  null |    19
     A |    10

(2 rows)
~~~

8. Grades (non nuls) des inspections dont le score est supérieur à 30 

~~~cql
cqlsh:resto_ny> SELECT grade FROM Inspection WHERE score > 30 ALLOW FILTERING;

 grade
----------------
           null
           null
           null
              C
           null
           null
           null
           null
           null
              C
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
              C
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
 Not Yet Graded
           null
           null
           null
           null
           null
           null
              C
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
           null
              C
           null
           null
           null
           null
           null
           null
           null
              C
           null
           null
           null
           null
           null
           null
              C
           null
           null
           null
           null
           null
           null
           null

---MORE---
~~~

9. Nombre de lignes retournées par la requête précédente

~~~cql
cqlsh:resto_ny> SELECT count(*) FROM Inspection WHERE score > 30 ALLOW FILTERING;

 count
-------
  8719

(1 rows)

Warnings :
Aggregation query used without partition key

Read 1689 live rows and 1150 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE score > 30 LIMIT 100 ALLOW FILTERING; token -9007353358249311705 (see tombstone_warn_threshold)

Read 1790 live rows and 1338 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41042466) AND score > 30 LIMIT 100 ALLOW FILTERING; token -8779302347467588585 (see tombstone_warn_threshold)

Read 1572 live rows and 1117 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41618586) AND score > 30 LIMIT 100 ALLOW FILTERING; token -8570249430841796217 (see tombstone_warn_threshold)

Read 1740 live rows and 1243 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50010785) AND score > 30 LIMIT 100 ALLOW FILTERING; token -8357054614897503535 (see tombstone_warn_threshold)

Read 1773 live rows and 1201 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50006541) AND score > 30 LIMIT 100 ALLOW FILTERING; token -8146289422852206912 (see tombstone_warn_threshold)

Read 1864 live rows and 1280 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41379907) AND score > 30 LIMIT 100 ALLOW FILTERING; token -7913342006528879813 (see tombstone_warn_threshold)

Read 1776 live rows and 1302 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41504787) AND score > 30 LIMIT 100 ALLOW FILTERING; token -7713577408996234801 (see tombstone_warn_threshold)

Read 1651 live rows and 1092 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41265263) AND score > 30 LIMIT 100 ALLOW FILTERING; token -7534275769525801832 (see tombstone_warn_threshold)

Read 1661 live rows and 1150 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41375578) AND score > 30 LIMIT 100 ALLOW FILTERING; token -7304595789247319606 (see tombstone_warn_threshold)

Read 1574 live rows and 1117 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41566307) AND score > 30 LIMIT 100 ALLOW FILTERING; token -7115091828804769062 (see tombstone_warn_threshold)

Read 1949 live rows and 1422 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50052103) AND score > 30 LIMIT 100 ALLOW FILTERING; token -6866505495112796548 (see tombstone_warn_threshold)

Read 1681 live rows and 1203 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41575026) AND score > 30 LIMIT 100 ALLOW FILTERING; token -6634452369478155006 (see tombstone_warn_threshold)

Read 1510 live rows and 1098 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50017486) AND score > 30 LIMIT 100 ALLOW FILTERING; token -6464933451410090841 (see tombstone_warn_threshold)

Read 1620 live rows and 1103 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41665513) AND score > 30 LIMIT 100 ALLOW FILTERING; token -6127485111545552630 (see tombstone_warn_threshold)

Read 1793 live rows and 1279 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(40843676) AND score > 30 LIMIT 100 ALLOW FILTERING; token -5893915364363539191 (see tombstone_warn_threshold)

Read 1628 live rows and 1123 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(40370916) AND score > 30 LIMIT 100 ALLOW FILTERING; token -5694824159729411977 (see tombstone_warn_threshold)

Read 1872 live rows and 1296 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41397825) AND score > 30 LIMIT 100 ALLOW FILTERING; token -5479996246927607476 (see tombstone_warn_threshold)

Read 1640 live rows and 1137 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41538912) AND score > 30 LIMIT 100 ALLOW FILTERING; token -5280977446153204646 (see tombstone_warn_threshold)

Read 1563 live rows and 1144 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50007331) AND score > 30 LIMIT 100 ALLOW FILTERING; token -5092750635020692161 (see tombstone_warn_threshold)

Read 1801 live rows and 1255 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50018785) AND score > 30 LIMIT 100 ALLOW FILTERING; token -4872687992640069863 (see tombstone_warn_threshold)

Read 1776 live rows and 1210 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50015836) AND score > 30 LIMIT 100 ALLOW FILTERING; token -4617211552622256728 (see tombstone_warn_threshold)

Read 1897 live rows and 1222 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50046492) AND score > 30 LIMIT 100 ALLOW FILTERING; token -4373921532699338710 (see tombstone_warn_threshold)

Read 1776 live rows and 1237 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(40640782) AND score > 30 LIMIT 100 ALLOW FILTERING; token -4150730217037095227 (see tombstone_warn_threshold)

Read 1798 live rows and 1250 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(40369012) AND score > 30 LIMIT 100 ALLOW FILTERING; token -3726721228994349070 (see tombstone_warn_threshold)

Read 1582 live rows and 1036 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41705925) AND score > 30 LIMIT 100 ALLOW FILTERING; token -3513908753517723459 (see tombstone_warn_threshold)

Read 1732 live rows and 1204 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41638762) AND score > 30 LIMIT 100 ALLOW FILTERING; token -3317035677203271789 (see tombstone_warn_threshold)

Read 1513 live rows and 1119 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50015375) AND score > 30 LIMIT 100 ALLOW FILTERING; token -2964180915990724337 (see tombstone_warn_threshold)

Read 1996 live rows and 1401 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41554321) AND score > 30 LIMIT 100 ALLOW FILTERING; token -2717607981135307024 (see tombstone_warn_threshold)

Read 1400 live rows and 1048 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41362527) AND score > 30 LIMIT 100 ALLOW FILTERING; token -2548059391886746247 (see tombstone_warn_threshold)

Read 1696 live rows and 1119 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41542069) AND score > 30 LIMIT 100 ALLOW FILTERING; token -2351431711976954510 (see tombstone_warn_threshold)

Read 1589 live rows and 1108 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41486124) AND score > 30 LIMIT 100 ALLOW FILTERING; token -2162440790138402181 (see tombstone_warn_threshold)

Read 1610 live rows and 1132 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41591015) AND score > 30 LIMIT 100 ALLOW FILTERING; token -1961747042959673451 (see tombstone_warn_threshold)

Read 1693 live rows and 1159 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41486640) AND score > 30 LIMIT 100 ALLOW FILTERING; token -1768090197589195970 (see tombstone_warn_threshold)

Read 1637 live rows and 1189 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41288951) AND score > 30 LIMIT 100 ALLOW FILTERING; token -1555162510243357123 (see tombstone_warn_threshold)

Read 1621 live rows and 1088 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(40885478) AND score > 30 LIMIT 100 ALLOW FILTERING; token -1166991303921467809 (see tombstone_warn_threshold)

Read 1975 live rows and 1333 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50032935) AND score > 30 LIMIT 100 ALLOW FILTERING; token -911946280569131326 (see tombstone_warn_threshold)

Read 1792 live rows and 1212 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50046856) AND score > 30 LIMIT 100 ALLOW FILTERING; token -681773364238547722 (see tombstone_warn_threshold)

Read 1640 live rows and 1148 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41711390) AND score > 30 LIMIT 100 ALLOW FILTERING; token -494666208665640182 (see tombstone_warn_threshold)

Read 1805 live rows and 1286 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41610168) AND score > 30 LIMIT 100 ALLOW FILTERING; token -282086752828954032 (see tombstone_warn_threshold)

Read 1579 live rows and 1053 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41468766) AND score > 30 LIMIT 100 ALLOW FILTERING; token -111945864541719894 (see tombstone_warn_threshold)

Read 1851 live rows and 1318 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41663270) AND score > 30 LIMIT 100 ALLOW FILTERING; token 113942572389434584 (see tombstone_warn_threshold)

Read 1764 live rows and 1179 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50000040) AND score > 30 LIMIT 100 ALLOW FILTERING; token 349456738606421437 (see tombstone_warn_threshold)

Read 2127 live rows and 1522 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41713226) AND score > 30 LIMIT 100 ALLOW FILTERING; token 606181837206207803 (see tombstone_warn_threshold)

Read 1702 live rows and 1192 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50005021) AND score > 30 LIMIT 100 ALLOW FILTERING; token 831370207279157350 (see tombstone_warn_threshold)

Read 2043 live rows and 1392 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41161594) AND score > 30 LIMIT 100 ALLOW FILTERING; token 1271581516836408183 (see tombstone_warn_threshold)

Read 1949 live rows and 1362 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50033347) AND score > 30 LIMIT 100 ALLOW FILTERING; token 1521086755988229966 (see tombstone_warn_threshold)

Read 1830 live rows and 1244 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41429788) AND score > 30 LIMIT 100 ALLOW FILTERING; token 1747700962908138585 (see tombstone_warn_threshold)

Read 1950 live rows and 1447 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41272934) AND score > 30 LIMIT 100 ALLOW FILTERING; token 1982235013339350728 (see tombstone_warn_threshold)

Read 1494 live rows and 1012 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(40515597) AND score > 30 LIMIT 100 ALLOW FILTERING; token 2166802501367451519 (see tombstone_warn_threshold)

Read 1610 live rows and 1171 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41706171) AND score > 30 LIMIT 100 ALLOW FILTERING; token 2344513683962121702 (see tombstone_warn_threshold)

Read 2099 live rows and 1323 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41307464) AND score > 30 LIMIT 100 ALLOW FILTERING; token 2588869731997442869 (see tombstone_warn_threshold)

Read 1604 live rows and 1090 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41678386) AND score > 30 LIMIT 100 ALLOW FILTERING; token 2785425370862187834 (see tombstone_warn_threshold)

Read 1945 live rows and 1358 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41039166) AND score > 30 LIMIT 100 ALLOW FILTERING; token 3033560178011088273 (see tombstone_warn_threshold)

Read 2118 live rows and 1424 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50001241) AND score > 30 LIMIT 100 ALLOW FILTERING; token 3486455089999790098 (see tombstone_warn_threshold)

Read 1600 live rows and 1083 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50012298) AND score > 30 LIMIT 100 ALLOW FILTERING; token 3673113755077871347 (see tombstone_warn_threshold)

Read 2078 live rows and 1397 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(40901879) AND score > 30 LIMIT 100 ALLOW FILTERING; token 3912639289074324433 (see tombstone_warn_threshold)

Read 1845 live rows and 1235 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(40881793) AND score > 30 LIMIT 100 ALLOW FILTERING; token 4141544321314479402 (see tombstone_warn_threshold)

Read 1952 live rows and 1384 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50009899) AND score > 30 LIMIT 100 ALLOW FILTERING; token 4345688240560556414 (see tombstone_warn_threshold)

Read 1765 live rows and 1222 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41371241) AND score > 30 LIMIT 100 ALLOW FILTERING; token 4551909371544146497 (see tombstone_warn_threshold)

Read 1831 live rows and 1229 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50002769) AND score > 30 LIMIT 100 ALLOW FILTERING; token 4808993634506244138 (see tombstone_warn_threshold)

Read 1836 live rows and 1210 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(40482596) AND score > 30 LIMIT 100 ALLOW FILTERING; token 5028928183658436235 (see tombstone_warn_threshold)

Read 1653 live rows and 1157 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41644054) AND score > 30 LIMIT 100 ALLOW FILTERING; token 5232765740679908870 (see tombstone_warn_threshold)

Read 1408 live rows and 1003 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50051817) AND score > 30 LIMIT 100 ALLOW FILTERING; token 5408925024567010407 (see tombstone_warn_threshold)

Read 2011 live rows and 1334 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(40994007) AND score > 30 LIMIT 100 ALLOW FILTERING; token 5665447776690750611 (see tombstone_warn_threshold)

Read 2020 live rows and 1379 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41477087) AND score > 30 LIMIT 100 ALLOW FILTERING; token 5919616057530526763 (see tombstone_warn_threshold)

Read 1588 live rows and 1070 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41386840) AND score > 30 LIMIT 100 ALLOW FILTERING; token 6133521321411331861 (see tombstone_warn_threshold)

Read 1934 live rows and 1352 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41658884) AND score > 30 LIMIT 100 ALLOW FILTERING; token 6377852904261852741 (see tombstone_warn_threshold)

Read 1653 live rows and 1162 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41361879) AND score > 30 LIMIT 100 ALLOW FILTERING; token 6601709291780066390 (see tombstone_warn_threshold)

Read 1750 live rows and 1203 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(40367179) AND score > 30 LIMIT 100 ALLOW FILTERING; token 6824536270795214638 (see tombstone_warn_threshold)

Read 1797 live rows and 1275 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50052662) AND score > 30 LIMIT 100 ALLOW FILTERING; token 7052082056934426505 (see tombstone_warn_threshold)

Read 1944 live rows and 1310 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(40550666) AND score > 30 LIMIT 100 ALLOW FILTERING; token 7284451164253696264 (see tombstone_warn_threshold)

Read 1693 live rows and 1158 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41355479) AND score > 30 LIMIT 100 ALLOW FILTERING; token 7490511262101960692 (see tombstone_warn_threshold)

Read 1610 live rows and 1100 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50009405) AND score > 30 LIMIT 100 ALLOW FILTERING; token 7660392138167608480 (see tombstone_warn_threshold)

Read 1652 live rows and 1146 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41530561) AND score > 30 LIMIT 100 ALLOW FILTERING; token 7862483121681862764 (see tombstone_warn_threshold)

Read 1586 live rows and 1078 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41452662) AND score > 30 LIMIT 100 ALLOW FILTERING; token 8069246296749600067 (see tombstone_warn_threshold)

Read 1612 live rows and 1136 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41671229) AND score > 30 LIMIT 100 ALLOW FILTERING; token 8252769243943217318 (see tombstone_warn_threshold)

Read 1408 live rows and 1045 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(40535391) AND score > 30 LIMIT 100 ALLOW FILTERING; token 8414316263583471364 (see tombstone_warn_threshold)

Read 1598 live rows and 1082 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50032749) AND score > 30 LIMIT 100 ALLOW FILTERING; token 8612277122588906566 (see tombstone_warn_threshold)

Read 1672 live rows and 1178 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(41502796) AND score > 30 LIMIT 100 ALLOW FILTERING; token 8815721123075806524 (see tombstone_warn_threshold)

Read 1729 live rows and 1212 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50045729) AND score > 30 LIMIT 100 ALLOW FILTERING; token 9017160522054926136 (see tombstone_warn_threshold)

Read 1537 live rows and 1070 tombstone cells for query SELECT score FROM resto_ny.inspection WHERE token(idrestaurant) >= token(50035385) AND score > 30 LIMIT 100 ALLOW FILTERING; token 9191673543425791625 (see tombstone_warn_threshold)
~~~
