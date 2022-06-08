StockNemo, having one of the fastest engine PERFT that utilizes both multithreading and transposition tables, serves as an excellent high-depth PERFT calculator. Thus, for all of the PERFT enthusiasts who love the algorithm and find it fun to generate numbers, StockNemo aims to provide calculated PERFT values (with divide output) for all positions on the chess programming wiki. Except, it also provides values and relevant divide output for some depths that are not on the chess programming wiki.

For readability and ease of use purposes, the divide output from StockNemo has been edited and formatted in alphabetical order. The data, including the values and time, as well as the transposition table hits, are all accurate and kept as-is.

### Start Position

| Depth |             Nodes |
|:-----:|------------------:|
|   1   |                20 |
|   2   |               400 |
|   3   |             8,902 |
|   4   |           197,281 |
|   5   |         4,865,609 |
|   6   |       119,060,324 |
|   7   |     3,195,901,860 |
|   8   |    84,998,978,956 |
|   9   | 2,439,530,234,167 |

FEN: `rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq -`

<details>
<summary>Depth 1</summary>

```cs
perft 1
Running PERFT @ depth 1:
a2a3: 1
a2a4: 1
b1a3: 1
b1c3: 1
b2b3: 1
b2b4: 1
c2c3: 1
c2c4: 1
d2d3: 1
d2d4: 1
e2e3: 1
e2e4: 1
f2f3: 1
f2f4: 1
g1f3: 1
g1h3: 1
g2g3: 1
g2g4: 1
h2h3: 1
h2h4: 1
Searched 20 nodes (0 ms). TT: 0 hits.
```

</details>

<details>
<summary>Depth 2</summary>

```cs
perft 2
Running PERFT @ depth 2:
a2a3: 20
a2a4: 20
b1a3: 20
b1c3: 20
b2b3: 20
b2b4: 20
c2c3: 20
c2c4: 20
d2d3: 20
d2d4: 20
e2e3: 20
e2e4: 20
f2f3: 20
f2f4: 20
g1f3: 20
g1h3: 20
g2g3: 20
g2g4: 20
h2h3: 20
h2h4: 20
Searched 400 nodes (0 ms). TT: 0 hits.
```

</details>

<details>
<summary>Depth 3</summary>

```cs
perft 3
Running PERFT @ depth 3:
a2a3: 380
a2a4: 420
b1a3: 400
b1c3: 440
b2b3: 420
b2b4: 421
c2c3: 420
c2c4: 441
d2d3: 539
d2d4: 560
e2e3: 599
e2e4: 600
f2f3: 380
f2f4: 401
g1f3: 440
g1h3: 400
g2g3: 420
g2g4: 421
h2h3: 380
h2h4: 420
Searched 8,902 nodes (1 ms). TT: 0 hits.
```

</details>

<details>
<summary>Depth 4</summary>

```cs
perft 4
Running PERFT @ depth 4:
a2a3: 8457
a2a4: 9329
b1a3: 8885
b1c3: 9755
b2b3: 9345
b2b4: 9332
c2c3: 9272
c2c4: 9744
d2d3: 11959
d2d4: 12435
e2e3: 13134
e2e4: 13160
f2f3: 8457
f2f4: 8929
g1f3: 9748
g1h3: 8881
g2g3: 9345
g2g4: 9328
h2h3: 8457
h2h4: 9329
Searched 197,281 nodes (16 ms). TT: 1300 hits.
```

</details>

<details>
<summary>Depth 5</summary>

```cs
perft 5
Running PERFT @ depth 5:
a2a3: 181046
a2a4: 217832
b1a3: 198572
b1c3: 234656
b2b3: 215255
b2b4: 216145
c2c3: 222861
c2c4: 240082
d2d3: 328511
d2d4: 361790
e2e3: 402988
e2e4: 405385
f2f3: 178889
f2f4: 198473
g1f3: 233491
g1h3: 198502
g2g3: 217210
g2g4: 214048
h2h3: 181044
h2h4: 218829
Searched 4,865,609 nodes (33 ms). TT: 69828 hits.
```

</details>

<details>
<summary>Depth 6</summary>

```cs
perft 6
Running PERFT @ depth 6:
a2a3: 4463267
a2a4: 5363555
b1a3: 4856835
b1c3: 5708064
b2b3: 5310358
b2b4: 5293555
c2c3: 5417640
c2c4: 5866666
d2d3: 8073082
d2d4: 8879566
e2e3: 9726018
e2e4: 9771632
f2f3: 4404141
f2f4: 4890429
g1f3: 5723523
g1h3: 4877234
g2g3: 5346260
g2g4: 5239875
h2h3: 4463070
h2h4: 5385554
Searched 119,060,324 nodes (240 ms). TT: 1368602 hits.
```

</details>

<details>
<summary>Depth 7</summary>

```cs
perft 7
Running PERFT @ depth 7:
a2a3: 106743106
a2a4: 137077337
b1a3: 120142144
b1c3: 148527161
b2b3: 133233975
b2b4: 134087476
c2c3: 144074944
c2c4: 157756443
d2d3: 227598692
d2d4: 269605599
e2e3: 306138410
e2e4: 309478263
f2f3: 102021008
f2f4: 119614841
g1f3: 147678554
g1h3: 120669525
g2g3: 135987651
g2g4: 130293018
h2h3: 106678423
h2h4: 138495290
Searched 3,195,901,860 nodes (1614 ms). TT: 17938227 hits.
```

</details>

<details>
<summary>Depth 8</summary>

```cs
perft 8
Running PERFT @ depth 8:
a2a3: 2863411653
a2a4: 3676309619
b1a3: 3193522577
b1c3: 3926684340
b2b3: 3579299617
b2b4: 3569067629
c2c3: 3806229124
c2c4: 4199667616
d2d3: 6093248619
d2d4: 7184581950
e2e3: 8039390919
e2e4: 8102108221
f2f3: 2728615868
f2f4: 3199039406
g1f3: 3937354096
g1h3: 3221278282
g2g3: 3641432923
g2g4: 3466204702
h2h3: 2860408680
h2h4: 3711123115
Searched 84,998,978,956 nodes (20642 ms). TT: 215608877 hits.
```

</details>

<details>
<summary>Depth 9</summary>

```cs
perft 9
Running PERFT @ depth 9:
a2a3: 74950758099
a2a4: 101265301849
b1a3: 85849641909
b1c3: 109418317145
b2b3: 96577095997
b2b4: 97442160946
c2c3: 108697368719
c2c4: 120549219832
d2d3: 176976245463
d2d4: 227220482342
e2e3: 259522947791
e2e4: 263561543780
f2f3: 68094899093
f2f4: 84792070664
g1f3: 108393009416
g1h3: 86659653631
g2g3: 99646370024
g2g4: 92281289941
h2h3: 74778417365
h2h4: 102853440161
Searched 2,439,530,234,167 nodes (238777 ms). TT: 615532811 hits.
```

</details>

### Position 2 (Kiwipete)

| Depth |              Nodes |
|:-----:|-------------------:|
|   1   |                 48 |
|   2   |              2,039 |
|   3   |             97,862 |
|   4   |          4,085,603 |
|   5   |        193,690,690 |
|   6   |      8,031,647,685 |
|   7   |    374,190,009,323 |
|   8   | 15,493,942,570,579 |

FEN: `r3k2r/p1ppqpb1/bn2pnp1/3PN3/1p2P3/2N2Q1p/PPPBBPPP/R3K2R w KQkq -`

<details>
<summary>Depth 1</summary>

```cs
perft 1
Running PERFT @ depth 1:
a1b1: 1
a1c1: 1
a1d1: 1
a2a3: 1
a2a4: 1
b2b3: 1
c3a4: 1
c3b1: 1
c3b5: 1
c3d1: 1
d2c1: 1
d2e3: 1
d2f4: 1
d2g5: 1
d2h6: 1
d5d6: 1
d5e6: 1
e1c1: 1
e1d1: 1
e1f1: 1
e1g1: 1
e2a6: 1
e2b5: 1
e2c4: 1
e2d1: 1
e2d3: 1
e2f1: 1
e5c4: 1
e5c6: 1
e5d3: 1
e5d7: 1
e5f7: 1
e5g4: 1
e5g6: 1
f3d3: 1
f3e3: 1
f3f4: 1
f3f5: 1
f3f6: 1
f3g3: 1
f3g4: 1
f3h3: 1
f3h5: 1
g2g3: 1
g2g4: 1
g2h3: 1
h1f1: 1
h1g1: 1
Searched 48 nodes (0 ms). TT: 0 hits.
```

</details>

<details>
<summary>Depth 2</summary>

```cs
perft 2
Running PERFT @ depth 2:
a1b1: 43
a1c1: 43
a1d1: 43
a2a3: 44
a2a4: 44
b2b3: 42
c3a4: 42
c3b1: 42
c3b5: 39
c3d1: 42
d2c1: 43
d2e3: 43
d2f4: 43
d2g5: 42
d2h6: 41
d5d6: 41
d5e6: 46
e1c1: 43
e1d1: 43
e1f1: 43
e1g1: 43
e2a6: 36
e2b5: 39
e2c4: 41
e2d1: 44
e2d3: 42
e2f1: 44
e5c4: 42
e5c6: 41
e5d3: 43
e5d7: 45
e5f7: 44
e5g4: 44
e5g6: 42
f3d3: 42
f3e3: 43
f3f4: 43
f3f5: 45
f3f6: 39
f3g3: 43
f3g4: 43
f3h3: 43
f3h5: 43
g2g3: 42
g2g4: 42
g2h3: 43
h1f1: 43
h1g1: 43
Searched 2,039 nodes (0 ms). TT: 0 hits.
```

</details>

<details>
<summary>Depth 3</summary>

```cs
perft 3
Running PERFT @ depth 3:
a1b1: 1969
a1c1: 1968
a1d1: 1885
a2a3: 2186
a2a4: 2149
b2b3: 1964
c3a4: 2203
c3b1: 2038
c3b5: 2138
c3d1: 2040
d2c1: 1963
d2e3: 2136
d2f4: 2000
d2g5: 2134
d2h6: 2019
d5d6: 1991
d5e6: 2241
e1c1: 1887
e1d1: 1894
e1f1: 1855
e1g1: 2059
e2a6: 1907
e2b5: 2057
e2c4: 2082
e2d1: 1733
e2d3: 2050
e2f1: 2060
e5c4: 1880
e5c6: 2027
e5d3: 1803
e5d7: 2124
e5f7: 2080
e5g4: 1878
e5g6: 1997
f3d3: 2005
f3e3: 2174
f3f4: 2132
f3f5: 2396
f3f6: 2111
f3g3: 2214
f3g4: 2169
f3h3: 2360
f3h5: 2267
g2g3: 1882
g2g4: 1843
g2h3: 1970
h1f1: 1929
h1g1: 2013
Searched 97,862 nodes (4 ms). TT: 1 hits.
```

</details>

<details>
<summary>Depth 4</summary>

```cs
perft 4
Running PERFT @ depth 4:
a1b1: 83348
a1c1: 83263
a1d1: 79695
a2a3: 94405
a2a4: 90978
b2b3: 81066
c3a4: 91447
c3b1: 84773
c3b5: 81498
c3d1: 84782
d2c1: 83037
d2e3: 90274
d2f4: 84869
d2g5: 87951
d2h6: 82323
d5d6: 79551
d5e6: 97464
e1c1: 79803
e1d1: 79989
e1f1: 77887
e1g1: 86975
e2a6: 69334
e2b5: 79739
e2c4: 84835
e2d1: 74963
e2d3: 85119
e2f1: 88728
e5c4: 77752
e5c6: 83885
e5d3: 77431
e5d7: 93913
e5f7: 88799
e5g4: 79912
e5g6: 83866
f3d3: 83727
f3e3: 92505
f3f4: 90488
f3f5: 104992
f3f6: 77838
f3g3: 94461
f3g4: 92037
f3h3: 98524
f3h5: 95034
g2g3: 77468
g2g4: 75677
g2h3: 82759
h1f1: 81563
h1g1: 84876
Searched 4,085,603 nodes (87 ms). TT: 38612 hits.
```

</details>

<details>
<summary>Depth 5</summary>

```cs
perft 5
Running PERFT @ depth 5:
a1b1: 3827454
a1c1: 3814203
a1d1: 3568344
a2a3: 4627439
a2a4: 4387586
b2b3: 3768824
c3a4: 4628497
c3b1: 3996171
c3b5: 4317482
c3d1: 3995761
d2c1: 3793390
d2e3: 4407041
d2f4: 3941257
d2g5: 4370915
d2h6: 3967365
d5d6: 3835265
d5e6: 4727437
e1c1: 3551583
e1d1: 3559113
e1f1: 3377351
e1g1: 4119629
e2a6: 3553501
e2b5: 4032348
e2c4: 4182989
e2d1: 3074219
e2d3: 4066966
e2f1: 4095479
e5c4: 3494887
e5c6: 4083458
e5d3: 3288812
e5d7: 4404043
e5f7: 4164923
e5g4: 3415992
e5g6: 3949417
f3d3: 3949570
f3e3: 4477772
f3f4: 4327936
f3f5: 5271134
f3f6: 3975992
f3g3: 4669768
f3g4: 4514010
f3h3: 5067173
f3h5: 4743335
g2g3: 3472039
g2g4: 3338154
g2h3: 3819456
h1f1: 3685756
h1g1: 3989454
Searched 193,690,690 nodes (460 ms). TT: 1117720 hits.
```

</details>

<details>
<summary>Depth 6</summary>

```cs
perft 6
Running PERFT @ depth 6:
a1b1: 160413321
a1c1: 159720218
a1d1: 149265033
a2a3: 197413067
a2a4: 183872225
b2b3: 153953689
c3a4: 191260040
c3b1: 165673862
c3b5: 166970874
c3d1: 165415976
d2c1: 158801466
d2e3: 184114087
d2f4: 165805784
d2g5: 177883051
d2h6: 161319567
d5d6: 151133066
d5e6: 203255191
e1c1: 148701308
e1d1: 148612404
e1f1: 139601450
e1g1: 172063416
e2a6: 130642863
e2b5: 158033152
e2c4: 170094798
e2d1: 131348645
e2d3: 167737155
e2f1: 174218453
e5c4: 145182844
e5c6: 169836097
e5d3: 140737072
e5d7: 193856446
e5f7: 176070755
e5g4: 144264874
e5g6: 165477768
f3d3: 164583144
f3e3: 189120807
f3f4: 181938761
f3f5: 226135507
f3f6: 146338070
f3g3: 198078522
f3g4: 189789456
f3h3: 210100865
f3h5: 197839051
g2g3: 141076301
g2g4: 135208177
g2h3: 158328615
h1f1: 154273720
h1g1: 166086672
Searched 8,031,647,685 nodes (3505 ms). TT: 36012000 hits.
```

</details>

<details>
<summary>Depth 7</summary>

```cs
perft 7
Running PERFT @ depth 7:
a1b1: 7312345541
a1c1: 7249929466
a1d1: 6710600976
a2a3: 9491604100
a2a4: 8711431200
b2b3: 7059227732
c3a4: 9346560191
c3b1: 7574150349
c3b5: 8536331785
c3d1: 7560735010
d2c1: 7188695081
d2e3: 8831533611
d2f4: 7644341581
d2g5: 8614847947
d2h6: 7594325672
d5d6: 7180089264
d5e6: 9741806126
e1c1: 6631088095
e1d1: 6605992768
e1f1: 6050797903
e1g1: 8038310789
e2a6: 6480008058
e2b5: 7708742487
e2c4: 8143385765
e2d1: 5464336094
e2d3: 7843129110
e2f1: 7893751276
e5c4: 6485370632
e5c6: 8102096729
e5d3: 6010078078
e5d7: 8964657917
e5f7: 8146033781
e5g4: 6143255313
e5g6: 7679730505
f3d3: 7637864872
f3e3: 8885152041
f3f4: 8487829062
f3f5: 10870589675
f3f6: 7136487960
f3g3: 9484342196
f3g4: 9047498461
f3h3: 10314822739
f3h5: 9445639220
g2g3: 6261927843
g2g4: 5928350487
g2h3: 7265571564
h1f1: 6941145758
h1g1: 7743466513
Searched 374,190,009,323 nodes (55457 ms). TT: 351018544 hits.
```

</details>

<details>
<summary>Depth 8</summary>

```cs
perft 8
Running PERFT @ depth 8:
a1b1: 305422593898
a1c1: 302507787618
a1d1: 279687992148
a2a3: 402654539208
a2a4: 363636296310
b2b3: 287466810779
c3a4: 386563976946
c3b1: 314690841056
c3b5: 335285941949
c3d1: 313541068876
d2c1: 299879253613
d2e3: 367090097388
d2f4: 320459893362
d2g5: 349225546560
d2h6: 309131993912
d5d6: 281928842688
d5e6: 416725610335
e1c1: 276864979467
e1d1: 274750750671
e1f1: 248309615542
e1g1: 334274439913
e2a6: 241387169794
e2b5: 305642643451
e2c4: 331999693213
e2d1: 232299226352
e2d3: 323148292092
e2f1: 334227853538
e5c4: 270362360766
e5c6: 338226564127
e5d3: 256501982428
e5d7: 392791624030
e5f7: 342156179972
e5g4: 258333929928
e5g6: 321396955984
f3d3: 318831247355
f3e3: 374069062074
f3f4: 355165136076
f3f5: 460271544278
f3f6: 264835229672
f3g3: 401204958035
f3g4: 378965373853
f3h3: 426819148819
f3h5: 393307623317
g2g3: 252982671742
g2g4: 238841590165
g2h3: 299731647143
h1f1: 289675094160
h1g1: 320668895976
Searched 15,493,942,570,579 nodes (1570089 ms). TT: 836105107 hits.
```

</details>

### Position 3 (En-Passant Pin)

| Depth |              Nodes |
|:-----:|-------------------:|
|   1   |                 14 |
|   2   |                191 |
|   3   |              2,812 |
|   4   |             43,238 |
|   5   |            674,624 |
|   6   |         11,030,083 |
|   7   |        178,633,661 |
|   8   |      3,009,794,393 |
|   9   |     50,086,749,815 |
|   10  |    860,322,602,309 |
|   11  | 14,621,463,320,608 |

FEN: `8/2p5/3p4/KP5r/1R3p1k/8/4P1P1/8 w - -`

<details>
<summary>Depth 1</summary>

```cs
perft 1
Running PERFT @ depth 1:
a5a4: 1
a5a6: 1
b4a4: 1
b4b1: 1
b4b2: 1
b4b3: 1
b4c4: 1
b4d4: 1
b4e4: 1
b4f4: 1
e2e3: 1
e2e4: 1
g2g3: 1
g2g4: 1
Searched 14 nodes (0 ms). TT: 0 hits.
```

</details>

<details>
<summary>Depth 2</summary>

```cs
perft 2
Running PERFT @ depth 2:
a5a4: 15
a5a6: 15
b4a4: 15
b4b1: 16
b4b2: 16
b4b3: 15
b4c4: 15
b4d4: 15
b4e4: 15
b4f4: 2
e2e3: 15
e2e4: 16
g2g3: 4
g2g4: 17
Searched 191 nodes (0 ms). TT: 0 hits.
```

</details>

<details>
<summary>Depth 3</summary>

```cs
perft 3
Running PERFT @ depth 3:
a5a4: 224
a5a6: 240
b4a4: 202
b4b1: 265
b4b2: 205
b4b3: 248
b4c4: 254
b4d4: 243
b4e4: 228
b4f4: 41
e2e3: 205
e2e4: 177
g2g3: 54
g2g4: 226
Searched 2,812 nodes (0 ms). TT: 0 hits.
```

</details>

<details>
<summary>Depth 4</summary>

```cs
perft 4
Running PERFT @ depth 4:
a5a4: 3394
a5a6: 3653
b4a4: 3019
b4b1: 4199
b4b2: 3328
b4b3: 3658
b4c4: 3797
b4d4: 3622
b4e4: 3391
b4f4: 606
e2e3: 3107
e2e4: 2748
g2g3: 1014
g2g4: 3702
Searched 43,238 nodes (3 ms). TT: 798 hits.
```

</details>

<details>
<summary>Depth 5</summary>

```cs
perft 5
Running PERFT @ depth 5:
a5a4: 52943
a5a6: 59028
b4a4: 45591
b4b1: 69665
b4b2: 48498
b4b3: 59719
b4c4: 63781
b4d4: 59574
b4e4: 54192
b4f4: 10776
e2e3: 45326
e2e4: 36889
g2g3: 14747
g2g4: 53895
Searched 674,624 nodes (14 ms). TT: 14116 hits.
```

</details>

<details>
<summary>Depth 6</summary>

```cs
perft 6
Running PERFT @ depth 6:
a5a4: 868162
a5a6: 968724
b4a4: 745667
b4b1: 1160678
b4b2: 818501
b4b3: 941129
b4c4: 1027199
b4d4: 957108
b4e4: 860971
b4f4: 174919
e2e3: 745505
e2e4: 597519
g2g3: 271220
g2g4: 892781
Searched 11,030,083 nodes (59 ms). TT: 154821 hits.
```

</details>

<details>
<summary>Depth 7</summary>

```cs
perft 7
Running PERFT @ depth 7:
a5a4: 14139786
a5a6: 16022983
b4a4: 11996400
b4b1: 19481757
b4b2: 12755330
b4b3: 15482610
b4c4: 17400108
b4d4: 15996777
b4e4: 14187097
b4f4: 3069955
e2e3: 11427551
e2e4: 8853383
g2g3: 4190119
g2g4: 13629805
Searched 178,633,661 nodes (366 ms). TT: 1521496 hits.
```

</details>

<details>
<summary>Depth 8</summary>

```cs
perft 8
Running PERFT @ depth 8:
a5a4: 239427816
a5a6: 270960314
b4a4: 203399342
b4b1: 334490114
b4b2: 220200673
b4b3: 255227951
b4c4: 289779152
b4d4: 266036026
b4e4: 232884804
b4f4: 50536497
e2e3: 193737630
e2e4: 147565227
g2g3: 76036362
g2g4: 229512485
Searched 3,009,794,393 nodes (1213 ms). TT: 9650389 hits.
```

</details>

<details>
<summary>Depth 9</summary>

```cs
perft 9
Running PERFT @ depth 9:
a5a4: 4031452737
a5a6: 4580161609
b4a4: 3399463489
b4b1: 5688812201
b4b2: 3576462883
b4b3: 4258569600
b4c4: 4966212754
b4d4: 4521736449
b4e4: 3920504030
b4f4: 885894814
e2e3: 3087382842
e2e4: 2321736882
g2g3: 1220138764
g2g4: 3628220761
Searched 50,086,749,815 nodes (5680 ms). TT: 62969383 hits.
```

</details>

<details>
<summary>Depth 10</summary>

```cs
perft 10
Running PERFT @ depth 10:
a5a4: 69500254715
a5a6: 78703269883
b4a4: 58844057449
b4b1: 99664021346
b4b2: 62742842587
b4b3: 72444943767
b4c4: 84426671210
b4d4: 76806392133
b4e4: 65752177844
b4f4: 14697335274
e2e3: 53139628960
e2e4: 39545420719
g2g3: 22000709906
g2g4: 62054876516
Searched 860,322,602,309 nodes (25428 ms). TT: 293280980 hits.
```

</details>

<details>
<summary>Depth 11</summary>

```cs
perft 11
Running PERFT @ depth 11:
a5a4: 1201827680136
a5a6: 1355148667403
b4a4: 1008655489960
b4b1: 1716821663449
b4b2: 1049413031138
b4b3: 1228179918223
b4c4: 1463151281937
b4d4: 1324944943434
b4e4: 1126470725027
b4f4: 258287648492
e2e3: 872169979347
e2e4: 646956902699
g2g3: 362361958827
g2g4: 1007073430536
Searched 14,621,463,320,608 nodes (141512 ms). TT: 1256293197 hits.
```

</details>

### Position 4

| Depth |             Nodes |
|:-----:|------------------:|
|   1   |                 6 |
|   2   |               264 |
|   3   |             9,467 |
|   4   |           422,333 |
|   5   |        15,833,292 |
|   6   |       706,019,907 |
|   7   |    27,208,684,255 |
|   8   | 1,209,138,245,406 |

FEN: `r2q1rk1/pP1p2pp/Q4n2/bbp1p3/Np6/1B3NBn/pPPP1PPP/R3K2R b KQ -`

<details>
<summary>Depth 1</summary>

```cs
perft 1
Running PERFT @ depth 1:
b5c4: 1
c5c4: 1
d7d5: 1
f6d5: 1
f8f7: 1
g8h8: 1
Searched 6 nodes (0 ms). TT: 0 hits.
```

</details>

<details>
<summary>Depth 2</summary>

```cs
perft 2
Running PERFT @ depth 2:
b5c4: 42
c5c4: 43
d7d5: 43
f6d5: 45
f8f7: 45
g8h8: 46
Searched 264 nodes (0 ms). TT: 0 hits.
```

</details>

<details>
<summary>Depth 3</summary>

```cs
perft 3
Running PERFT @ depth 3:
b5c4: 1352
c5c4: 1409
d7d5: 1643
f6d5: 1687
f8f7: 1623
g8h8: 1753
Searched 9,467 nodes (0 ms). TT: 0 hits.
```

</details>

<details>
<summary>Depth 4</summary>

```cs
perft 4
Running PERFT @ depth 4:
b5c4: 58167
c5c4: 60769
d7d5: 72051
f6d5: 75736
f8f7: 73972
g8h8: 81638
Searched 422,333 nodes (14 ms). TT: 416 hits.
```

</details>

<details>
<summary>Depth 5</summary>

```cs
perft 5
Running PERFT @ depth 5:
b5c4: 2027632
c5c4: 2145218
d7d5: 2816009
f6d5: 2928923
f8f7: 2703427
g8h8: 3212083
Searched 15,833,292 nodes (83 ms). TT: 149305 hits.
```

</details>

<details>
<summary>Depth 6</summary>

```cs
perft 6
Running PERFT @ depth 6:
b5c4: 87982929
c5c4: 92059728
d7d5: 123996994
f6d5: 129574468
f8f7: 123075411
g8h8: 149330377
Searched 706,019,907 nodes (669 ms). TT: 4070658 hits.
```

</details>

<details>
<summary>Depth 7</summary>

```cs
perft 7
Running PERFT @ depth 7:
b5c4: 3227198627
c5c4: 3409678915
d7d5: 4928152261
f6d5: 5092158684
f8f7: 4558880777
g8h8: 5992614991
Searched 27,208,684,255 nodes (11715 ms). TT: 115996518 hits.
```

</details>

<details>
<summary>Depth 8</summary>

```cs
perft 8
Running PERFT @ depth 8:
b5c4: 140573521576
c5c4: 145716046761
d7d5: 216870912204
f6d5: 222476567739
f8f7: 206512269784
g8h8: 276988927342
Searched 1,209,138,245,406 nodes (183418 ms). TT: 459353504 hits.
```

</details>

### Position 5

| Depth |             Nodes |
|:-----:|------------------:|
|   1   |                44 |
|   2   |             1,486 |
|   3   |            62,379 |
|   4   |         2,103,487 |
|   5   |        89,941,194 |
|   6   |     3,048,196,529 |
|   7   |   131,724,006,015 |
|   8   | 4,509,344,959,758 |

FEN: `rnbq1k1r/pp1Pbppp/2p5/8/2B5/8/PPP1NnPP/RNBQK2R w KQ -`

<details>
<summary>Depth 1</summary>

```cs
perft 1
Running PERFT @ depth 1:
a2a3: 1
a2a4: 1
b1a3: 1
b1c3: 1
b1d2: 1
b2b3: 1
b2b4: 1
c1d2: 1
c1e3: 1
c1f4: 1
c1g5: 1
c1h6: 1
c2c3: 1
c4a6: 1
c4b3: 1
c4b5: 1
c4d3: 1
c4d5: 1
c4e6: 1
c4f7: 1
d1d2: 1
d1d3: 1
d1d4: 1
d1d5: 1
d1d6: 1
d7c8: 4
e1d2: 1
e1f1: 1
e1f2: 1
e1g1: 1
e2c3: 1
e2d4: 1
e2f4: 1
e2g1: 1
e2g3: 1
g2g3: 1
g2g4: 1
h1f1: 1
h1g1: 1
h2h3: 1
h2h4: 1
Searched 44 nodes (0 ms). TT: 0 hits.
```

</details>

<details>
<summary>Depth 2</summary>

```cs
perft 2
Running PERFT @ depth 2:
a2a3: 34
a2a4: 34
b1a3: 34
b1c3: 34
b1d2: 34
b2b3: 34
b2b4: 33
c1d2: 34
c1e3: 34
c1f4: 34
c1g5: 32
c1h6: 31
c2c3: 34
c4a6: 33
c4b3: 34
c4b5: 34
c4d3: 34
c4d5: 35
c4e6: 35
c4f7: 32
d1d2: 34
d1d3: 34
d1d4: 34
d1d5: 35
d1d6: 28
d7c8: 144
e1d2: 34
e1f1: 34
e1f2: 28
e1g1: 34
e2c3: 34
e2d4: 34
e2f4: 34
e2g1: 34
e2g3: 34
g2g3: 34
g2g4: 34
h1f1: 34
h1g1: 34
h2h3: 34
h2h4: 34
Searched 1,486 nodes (0 ms). TT: 0 hits.
```

</details>

<details>
<summary>Depth 3</summary>

```cs
perft 3
Running PERFT @ depth 3:
a2a3: 1373
a2a4: 1433
b1a3: 1303
b1c3: 1467
b1d2: 1174
b2b3: 1368
b2b4: 1398
c1d2: 1368
c1e3: 1587
c1f4: 1552
c1g5: 1422
c1h6: 1312
c2c3: 1440
c4a6: 1256
c4b3: 1275
c4b5: 1332
c4d3: 1269
c4d5: 1375
c4e6: 1438
c4f7: 1328
d1d2: 1436
d1d3: 1685
d1d4: 1751
d1d5: 1688
d1d6: 1500
d7c8: 6030
e1d2: 978
e1f1: 1445
e1f2: 1269
e1g1: 1376
e2c3: 1595
e2d4: 1554
e2f4: 1555
e2g1: 1431
e2g3: 1523
g2g3: 1308
g2g4: 1337
h1f1: 1364
h1g1: 1311
h2h3: 1371
h2h4: 1402
Searched 62,379 nodes (3 ms). TT: 3 hits.
```

</details>

<details>
<summary>Depth 4</summary>

```cs
perft 4
Running PERFT @ depth 4:
a2a3: 46833
a2a4: 48882
b1a3: 44378
b1c3: 50303
b1d2: 40560
b2b3: 46497
b2b4: 46696
c1d2: 46881
c1e3: 53637
c1f4: 52350
c1g5: 45601
c1h6: 40913
c2c3: 49406
c4a6: 41884
c4b3: 43453
c4b5: 45559
c4d3: 43565
c4d5: 48002
c4e6: 49872
c4f7: 43289
d1d2: 48843
d1d3: 57153
d1d4: 57744
d1d5: 56899
d1d6: 43766
d7c8: 209365
e1d2: 33423
e1f1: 49775
e1f2: 36783
e1g1: 47054
e2c3: 54792
e2d4: 52109
e2f4: 51127
e2g1: 48844
e2g3: 51892
g2g3: 44509
g2g4: 45506
h1f1: 46101
h1g1: 44668
h2h3: 46762
h2h4: 47811
Searched 2,103,487 nodes (55 ms). TT: 21831 hits.
```

</details>

<details>
<summary>Depth 5</summary>

```cs
perft 5
Running PERFT @ depth 5:
a2a3: 1936679
a2a4: 2101105
b1a3: 1777712
b1c3: 2191455
b1d2: 1450852
b2b3: 1904400
b2b4: 1990854
c1d2: 1894062
c1e3: 2484771
c1f4: 2380374
c1g5: 2042591
c1h6: 1748274
c2c3: 2090166
c4a6: 1644109
c4b3: 1686064
c4b5: 1832566
c4d3: 1672391
c4d5: 1934045
c4e6: 2079471
c4f7: 1817665
d1d2: 2109913
d1d3: 2792521
d1d4: 2920749
d1d5: 2742654
d1d6: 2229266
d7c8: 8968837
e1d2: 1043007
e1f1: 2154511
e1f2: 1667505
e1g1: 1979843
e2c3: 2465011
e2d4: 2353001
e2f4: 2274063
e2g1: 2032466
e2g3: 2302529
g2g3: 1779903
g2g4: 1830854
h1f1: 1911413
h1g1: 1781002
h2h3: 1926608
h2h4: 2015932
Searched 89,941,194 nodes (278 ms). TT: 530973 hits.
```

</details>

<details>
<summary>Depth 6</summary>

```cs
perft 6
Running PERFT @ depth 6:
a2a3: 66258966
a2a4: 71914360
b1a3: 60664783
b1c3: 75352101
b1d2: 50688604
b2b3: 64821899
b2b4: 67119354
c1d2: 65361358
c1e3: 84024522
c1f4: 80268054
c1g5: 66746825
c1h6: 55923690
c2c3: 71942141
c4a6: 55323419
c4b3: 57552744
c4b5: 62999225
c4d3: 58003455
c4d5: 67542827
c4e6: 71609350
c4f7: 60079688
d1d2: 71672470
d1d3: 94712494
d1d4: 96299154
d1d5: 91942077
d1d6: 68099785
d7c8: 312502034
e1d2: 35855286
e1f1: 74728606
e1f2: 49646021
e1g1: 67718118
e2c3: 84978700
e2d4: 79502550
e2f4: 75359154
e2g1: 69591683
e2g3: 78543975
g2g3: 60560684
g2g4: 62327022
h1f1: 64370179
h1g1: 60782801
h2h3: 65872178
h2h4: 68934193
Searched 3,048,196,529 nodes (2007 ms). TT: 20806814 hits.
```

</details>

<details>
<summary>Depth 7</summary>

```cs
perft 7
Running PERFT @ depth 7:
a2a3: 2783995386
a2a4: 3128285008
b1a3: 2499783992
b1c3: 3318919202
b1d2: 1870614560
b2b3: 2689958964
b2b4: 2877531376
c1d2: 2650399478
c1e3: 3860041824
c1f4: 3629959903
c1g5: 2979535698
c1h6: 2394605809
c2c3: 3044647124
c4a6: 2219106319
c4b3: 2297321237
c4b5: 2583331761
c4d3: 2269241588
c4d5: 2769809149
c4e6: 3026656757
c4f7: 2546017267
d1d2: 3135658612
d1d3: 4540070274
d1d4: 4752907798
d1d5: 4390570440
d1d6: 3329473392
d7c8: 13534553333
e1d2: 1189986128
e1f1: 3258158084
e1f2: 2240249372
e1g1: 2935690062
e2c3: 3771221759
e2d4: 3569438813
e2f4: 3316504837
e2g1: 2898228778
e2g3: 3473965812
g2g3: 2481187739
g2g4: 2552319015
h1f1: 2730087527
h1g1: 2482866652
h2h3: 2754670152
h2h4: 2946435034
Searched 131,724,006,015 nodes (24309 ms). TT: 201812990 hits.
```

</details>

<details>
<summary>Depth 8</summary>

```cs
perft 8
Running PERFT @ depth 8:
a2a3: 96110249290
a2a4: 108052411846
b1a3: 86073529931
b1c3: 114909232530
b1d2: 66134519614
b2b3: 92367931073
b2b4: 98319507312
c1d2: 92444664155
c1e3: 131756906293
c1f4: 123498935721
c1g5: 99367625457
c1h6: 78667356728
c2c3: 105538226241
c4a6: 75779062247
c4b3: 79097797354
c4b5: 89819907416
c4d3: 79755104468
c4d5: 97325134401
c4e6: 104344181267
c4f7: 85489354642
d1d2: 107285520156
d1d3: 155197475324
d1d4: 158325592488
d1d5: 148052452358
d1d6: 105828703880
d7c8: 474262703701
e1d2: 41219818801
e1f1: 114075665310
e1f2: 68405395070
e1g1: 100991708911
e2c3: 130908551651
e2d4: 122028187677
e2f4: 111395520941
e2g1: 100172008023
e2g3: 119329090369
g2g3: 84998656487
g2g4: 87518834782
h1f1: 92430918826
h1g1: 85464996348
h2h3: 94984706740
h2h4: 101616813929
Searched 4,509,344,959,758 nodes (502528 ms). TT: 857834640 hits.
```

</details>

### Position 6 (Steven Edwards)

| Depth |              Nodes |
|:-----:|-------------------:|
|   1   |                 46 |
|   2   |              2,079 |
|   3   |             89,890 |
|   4   |          3,894,594 |
|   5   |        164,075,551 |
|   6   |      6,923,051,137 |
|   7   |    287,188,994,746 |
|   8   | 11,923,589,843,526 |

FEN: `r4rk1/1pp1qppp/p1np1n2/2b1p1B1/2B1P1b1/P1NP1N2/1PP1QPPP/R4RK1 w - -`

<details>
<summary>Depth 1</summary>

```cs
perft 1
Running PERFT @ depth 1:
a1a2: 1
a1b1: 1
a1c1: 1
a1d1: 1
a1e1: 1
a3a4: 1
b2b3: 1
b2b4: 1
c3a2: 1
c3a4: 1
c3b1: 1
c3b5: 1
c3d1: 1
c3d5: 1
c4a2: 1
c4a6: 1
c4b3: 1
c4b5: 1
c4d5: 1
c4e6: 1
c4f7: 1
d3d4: 1
e2d1: 1
e2d2: 1
e2e1: 1
e2e3: 1
f1b1: 1
f1c1: 1
f1d1: 1
f1e1: 1
f3d2: 1
f3d4: 1
f3e1: 1
f3e5: 1
f3h4: 1
g1h1: 1
g2g3: 1
g5c1: 1
g5d2: 1
g5e3: 1
g5f4: 1
g5f6: 1
g5h4: 1
g5h6: 1
h2h3: 1
h2h4: 1
Searched 46 nodes (0 ms). TT: 0 hits.
```

</details>

<details>
<summary>Depth 2</summary>

```cs
perft 2
Running PERFT @ depth 2:
a1a2: 46
a1b1: 46
a1c1: 46
a1d1: 46
a1e1: 46
a3a4: 46
b2b3: 46
b2b4: 45
c3a2: 46
c3a4: 46
c3b1: 46
c3b5: 46
c3d1: 46
c3d5: 45
c4a2: 46
c4a6: 47
c4b3: 46
c4b5: 46
c4d5: 45
c4e6: 45
c4f7: 4
d3d4: 45
e2d1: 46
e2d2: 46
e2e1: 46
e2e3: 45
f1b1: 46
f1c1: 46
f1d1: 46
f1e1: 46
f3d2: 47
f3d4: 46
f3e1: 47
f3e5: 50
f3h4: 47
g1h1: 46
g2g3: 46
g5c1: 47
g5d2: 47
g5e3: 46
g5f4: 48
g5f6: 44
g5h4: 47
g5h6: 46
h2h3: 46
h2h4: 46
Searched 2,079 nodes (0 ms). TT: 0 hits.
```

</details>

<details>
<summary>Depth 3</summary>

```cs
perft 3
Running PERFT @ depth 3:
a1a2: 1854
a1b1: 1943
a1c1: 1899
a1d1: 1853
a1e1: 1764
a3a4: 2076
b2b3: 1943
b2b4: 2027
c3a2: 1897
c3a4: 1944
c3b1: 1719
c3b5: 1986
c3d1: 1674
c3d5: 2030
c4a2: 1944
c4a6: 1943
c4b3: 1947
c4b5: 1915
c4d5: 1951
c4e6: 2093
c4f7: 165
d3d4: 2202
e2d1: 1897
e2d2: 2079
e2e1: 1944
e2e3: 2121
f1b1: 1944
f1c1: 1990
f1d1: 2034
f1e1: 2035
f3d2: 2002
f3d4: 2293
f3e1: 1769
f3e5: 2403
f3h4: 2045
g1h1: 2211
g2g3: 2075
g5c1: 1841
g5d2: 2026
g5e3: 2114
g5f4: 2205
g5f6: 1933
g5h4: 1898
g5h6: 2065
h2h3: 2163
h2h4: 2034
Searched 89,890 nodes (4 ms). TT: 0 hits.
```

</details>

<details>
<summary>Depth 4</summary>

```cs
perft 4
Running PERFT @ depth 4:
a1a2: 80000
a1b1: 83917
a1c1: 81943
a1d1: 79961
a1e1: 76017
a3a4: 89719
b2b3: 83959
b2b4: 85907
c3a2: 81990
c3a4: 83785
c3b1: 74196
c3b5: 86102
c3d1: 72167
c3d5: 84310
c4a2: 83990
c4a6: 87691
c4b3: 84078
c4b5: 84686
c4d5: 82111
c4e6: 88890
c4f7: 8203
d3d4: 93464
e2d1: 82176
e2d2: 89961
e2e1: 84117
e2e3: 90128
f1b1: 83966
f1c1: 85946
f1d1: 87918
f1e1: 87928
f3d2: 87558
f3d4: 98744
f3e1: 77246
f3e5: 111761
f3h4: 89355
g1h1: 95870
g2g3: 89798
g5c1: 81175
g5d2: 89433
g5e3: 91743
g5f4: 99547
g5f6: 79097
g5h4: 83607
g5h6: 89238
h2h3: 93404
h2h4: 87792
Searched 3,894,594 nodes (75 ms). TT: 37051 hits.
```

</details>

<details>
<summary>Depth 5</summary>

```cs
perft 5
Running PERFT @ depth 5:
a1a2: 3183971
a1b1: 3453891
a1c1: 3303169
a1d1: 3169502
a1e1: 2889902
a3a4: 3878463
b2b3: 3419939
b2b4: 3711088
c3a2: 3313599
c3a4: 3477406
c3b1: 2773444
c3b5: 3665630
c3d1: 2638406
c3d5: 3699930
c4a2: 3449599
c4a6: 3526986
c4b3: 3453971
c4b5: 3445927
c4d5: 3466775
c4e6: 3933073
c4f7: 322511
d3d4: 4380579
e2d1: 3324203
e2d2: 3941010
e2e1: 3476443
e2e3: 4096975
f1b1: 3488438
f1c1: 3629003
f1d1: 3788187
f1e1: 3778886
f3d2: 3640148
f3d4: 4645393
f3e1: 2861872
f3e5: 5187884
f3h4: 3800952
g1h1: 4392620
g2g3: 3878092
g5c1: 3146201
g5d2: 3717908
g5e3: 4005372
g5f4: 4338859
g5f6: 3337594
g5h4: 3278233
g5h6: 3822473
h2h3: 4197369
h2h4: 3743675
Searched 164,075,551 nodes (329 ms). TT: 1050999 hits.
```

</details>

<details>
<summary>Depth 6</summary>

```cs
perft 6
Running PERFT @ depth 6:
a1a2: 133922153
a1b1: 145385666
a1c1: 138896335
a1d1: 133298101
a1e1: 121398772
a3a4: 163249972
b2b3: 144074317
b2b4: 153651939
c3a2: 139790508
c3a4: 145901696
c3b1: 116929754
c3b5: 155091031
c3d1: 111037907
c3d5: 150408509
c4a2: 145263213
c4a6: 154993570
c4b3: 145229052
c4b5: 148366194
c4d5: 141887829
c4e6: 163121291
c4f7: 15419754
d3d4: 181902399
e2d1: 140617699
e2d2: 166188430
e2e1: 146804426
e2e3: 170109488
f1b1: 146897544
f1c1: 152755851
f1d1: 159584922
f1e1: 159122939
f3d2: 153852099
f3d4: 193771826
f3e1: 120878737
f3e5: 232071766
f3h4: 160120978
g1h1: 185814143
g2g3: 163654893
g5c1: 135129087
g5d2: 159717941
g5e3: 169667794
g5f4: 190475207
g5f6: 131843920
g5h4: 140387576
g5h6: 160697720
h2h3: 176357821
h2h4: 157308368
Searched 6,923,051,137 nodes (1560 ms). TT: 31143669 hits.
```

</details>

<details>
<summary>Depth 7</summary>

```cs
perft 7
Running PERFT @ depth 7:
a1a2: 5309832356
a1b1: 5895626119
a1c1: 5525581350
a1d1: 5242438248
a1e1: 4625716098
a3a4: 6873012764
b2b3: 5760072070
b2b4: 6465790858
c3a2: 5587654974
c3a4: 5998234779
c3b1: 4387082096
c3b5: 6547600505
c3d1: 4092774766
c3d5: 6480066568
c4a2: 5881770670
c4a6: 6163588113
c4b3: 5884582455
c4b5: 5976008235
c4d5: 5901809286
c4e6: 6982991689
c4f7: 598539040
d3d4: 8277987600
e2d1: 5618694431
e2d2: 7128466266
e2e1: 5970007575
e2e3: 7543654228
f1b1: 6039026957
f1c1: 6343690553
f1d1: 6746519307
f1e1: 6712962829
f3d2: 6312632039
f3d4: 8741959189
f3e1: 4457363756
f3e5: 10501120102
f3h4: 6728003858
g1h1: 8232532039
g2g3: 6880648842
g5c1: 5231610960
g5d2: 6511843281
g5e3: 7163525995
g5f4: 8022316067
g5f6: 5440131141
g5h4: 5455144560
g5h6: 6694407235
h2h3: 7684330647
h2h4: 6569642250
Searched 287,188,994,746 nodes (29612 ms). TT: 328416410 hits.
```

</details>

<details>
<summary>Depth 8</summary>

```cs
perft 8
Running PERFT @ depth 8:
a1a2: 219910819221
a1b1: 244344394201
a1c1: 228756732529
a1d1: 217033021864
a1e1: 191324612040
a3a4: 284751983301
b2b3: 239012043652
b2b4: 264214109378
c3a2: 232369871568
c3a4: 247622346749
c3b1: 182334597137
c3b5: 272954987107
c3d1: 169676078575
c3d5: 260276085890
c4a2: 243830203635
c4a6: 266411463049
c4b3: 243445458227
c4b5: 252853963972
c4d5: 237745387268
c4e6: 285586639501
c4f7: 27840285856
d3d4: 339913662701
e2d1: 234167617426
e2d2: 295868930380
e2e1: 248416588794
e2e3: 308842023528
f1b1: 250455068576
f1c1: 262975984879
f1d1: 279866539575
f1e1: 278391795980
f3d2: 261022988465
f3d4: 357452428358
f3e1: 184236993194
f3e5: 457843968833
f3h4: 276769253596
g1h1: 343138348836
g2g3: 286044117401
g5c1: 220870148919
g5d2: 274926958289
g5e3: 298954728547
g5f4: 345712263540
g5f6: 210091588312
g5h4: 229275262647
g5h6: 276696805010
h2h3: 317670775089
h2h4: 271689917931
Searched 11,923,589,843,526 nodes (849401 ms). TT: 952018173 hits.
```

</details>