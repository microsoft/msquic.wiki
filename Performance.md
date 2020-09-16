You can find our performance dashboard [here](https://msit.powerbi.com/view?r=eyJrIjoiNWQzZDZhNGQtNjc5YS00Nzc2LWE4ZDktY2UyM2NjOTQ0NmYxIiwidCI6IjcyZjk4OGJmLTg2ZjEtNDFhZi05MWFiLTJkN2NkMDExZGI0NyIsImMiOjV9).

## Hardware Specs

| Part         | Count | Model                                                               | Comment               |
|--------------|:-----:|---------------------------------------------------------------------|-----------------------|
| CPU          | 2     | Intel Xeon Gold 6230                                                | 20 cores / 40 threads |
| Boot Storage | 1     | Intel S4610 480GB SSD SATA 5Gbps                                    |                       |
| Data Storage | 1     | Intel P460 1.6TB U.2 NVMe                                           |                       |
| RAM          | 12    | 32GB RDIMM, DDR4 2933MT/s, Dual Rank                                | 384GB                 |
| NIC          | 1     | Intel i350 (1Gbps)                                                  | KDNet, RDP            |
| NIC          | 1     | Mellanox ConnectX-4 Lx EN MCX4 131A-GCAT<br>PCIe 3.0 x8, 50 Gigabit | QUIC                  |

The table above includes the specs for the machines that are used to generate our performance numbers.

## Scenarios

We implement the QUIC performance protocol outlined [here](https://github.com/nibanks/quic-perf/blob/master/draft-banks-quic-performance.md).

### Throughput

### Request Per Second (RPS)

### Handshakes Per Second (HPS)

## To Do List

* Make PowerBi dashboard more presentable, with proper scaling.