This command will run the tests and generate a coverage report

```bash
docker run --security-opt seccomp=unconfined -v "$PWD:/volume" xd009642/tarpaulin cargo tarpaulin --out Html
```