## Participate in Benchmark
I hope to measure performance of `typescript-json` as many devices as possible.

If you can help me this `typescript-json` project by benchmark measurement, please `fork`, `clone` and run below commands. After running the benchmark program, a new directory would be created under [benchmark/results](https://github.com/samchon/typescript-json/tree/master/benchmark/results) following your CPU name. Check the newly generated markdown file and send PR with your new commit.

When you're running benchmark on notebook, please process the benchmark program on the charging state. Also, all the benchmarked CPUs are listed up into here: [samchon/typescript-json/benchmark/results](https://github.com/samchon/typescript-json/tree/master/benchmark/results). It's not forbidden to sending duplicated CPU benchmark PR, such duplicated CPU benchmark would be accepted only when the new benchmark performance is better than previous.

  1. Fork
  2. Clone
  3. `npm install`
  4. `npm run benchmark`
  5. Send PR

```bash
git clone https://github.com/user-github-account/typescript-json
cd typescript-json
npm install
npm run benchmark
```

For reference, the benchmark takes about 30 minutes.




## Validate Functions
![Is Function Benchmark](https://github.com/samchon/typescript-json/raw/master/benchmark/results/11th%20Gen%20Intel(R)%20Core(TM)%20i5-1135G7%20%40%202.40GHz/images/is.svg)

> Measured on [Intel i5-1135g7, Surface Pro 8](https://github.com/samchon/typescript-json/tree/master/benchmark/results/11th%20Gen%20Intel(R)%20Core(TM)%20i5-1135G7%20%40%202.40GHz#is)

## Optimization Time
![Optimizer Benchmark](https://github.com/samchon/typescript-json/raw/master/benchmark/results/11th%20Gen%20Intel(R)%20Core(TM)%20i5-1135G7%20%40%202.40GHz/images/optimizer.svg)

> Measured on [Intel i5-1135g7, Surface Pro 8](https://github.com/samchon/typescript-json/tree/master/benchmark/results/11th%20Gen%20Intel(R)%20Core(TM)%20i5-1135G7%20%40%202.40GHz#optimizer)

## Stringify Functions
![Stringify Benchmark](https://github.com/samchon/typescript-json/raw/master/benchmark/results/AMD%20Ryzen%207%205800H%20with%20Radeon%20Graphics/images/stringify.svg)

> Measured on [AMD Ryzen 7 5800H](https://github.com/samchon/typescript-json/tree/master/benchmark/results/AMD%20Ryzen%207%205800H%20with%20Radeon%20Graphics#stringify)

### `express` vs. `fastify`
![express vs fastify](https://github.com/samchon/typescript-json/raw/master/benchmark/results/AMD%20Ryzen%207%205800H%20with%20Radeon%20Graphics/images/stringify_po_server_pc.svg)

> Measured on [AMD Ryzen 7 5800H](https://github.com/samchon/typescript-json/tree/master/benchmark/results/AMD%20Ryzen%207%205800H%20with%20Radeon%20Graphics#stringify-server)