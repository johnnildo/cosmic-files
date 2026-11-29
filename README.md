# cosmic-files

> **Unofficial fork.** This branch carries my personal changes on top of COSMIC 1.12.0 (epoch-1.12.0): thumbnails refresh when a file is replaced under the same name, and cached thumbnails of deleted files are cleaned up.
> It is not affiliated with or endorsed by System76; the real project is https://github.com/pop-os/cosmic-files.
> Same licence as upstream (GPL-3.0, see the licence file); the commits on this branch show what changed and when.
> Built with heavy help from an AI coding assistant (Claude), under my direction and review.

File manager for the COSMIC desktop environment

## Build the project from source

```sh
# Clone the project using `git`
git clone https://github.com/pop-os/cosmic-files
# Change to the directory that was created by `git`
cd cosmic-files
# Build an optimized version using `cargo`, this may take a while
cargo build --release
# Run the optimized version using `cargo`
cargo run --release
```

## Community and Contributing

The COSMIC desktop environment is maintained by System76 for use in Pop!_OS. A list of all COSMIC projects can be found in the
[cosmic-epoch](https://github.com/pop-os/cosmic-epoch) project's README. If you would like to discuss COSMIC and Pop!_OS, please
consider joining the [Pop!_OS Chat](https://chat.pop-os.org/). More information and links can be found on the
[Pop!_OS Website](https://pop.system76.com).

## License

This project is licensed under [GPLv3](LICENSE)
