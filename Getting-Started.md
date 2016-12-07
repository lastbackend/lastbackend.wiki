## Building

```bash
$ git clone git@github.com:lastbackend/lastbackend.git
$ cd lastbackend/cmd/daemon
$ make deps && make build && make install
```

## Starting

### Daemon
```bash
$ lastbackend daemon --debug --config <path>/config.yml
```

### CLI
```bash
$ lb -H http://localhost:3000 signup
```

### Other commands

The LB CLI exposes next  [commands](https://github.com/lastbackend/lastbackend/wiki/CLI).