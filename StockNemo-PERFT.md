StockNemo, having one of the fastest engine PERFT that utilizes both multithreading and transposition tables, serves as an excellent high-depth PERFT calculator. Thus, for all of the PERFT enthusiasts who love the algorithm and find it fun to generate numbers, StockNemo aims to provide calculated PERFT values (with divide output) for all positions on the chess programming wiki. Except, it also provides values and relevant divide output for some depths that are not on the chess programming wiki.

For readability and ease of use purposes, the divide output from StockNemo has been edited and formatted in alphabetical order. The data, including the values and time, as well as the transposition table hits, are all accurate and kept as-is.

### Start Position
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
