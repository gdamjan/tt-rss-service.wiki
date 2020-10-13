You can build this project in docker/podman, using the [nixos/nix](https://hub.docker.com/r/nixos/nix) image. This is a simple approach if you can't (or don't want to) install the Nix tooling and store on your own machine.

I have both this repo cloned in `~/src/tt-rss-service/` and a [fork](https://github.com/gdamjan/nixpkgs/tree/my-20.09) of nixpkgs in `~/src/nixpkgs/`. The fork, branch `my-20.09`, is based on the `release-20.09` and has a fix for building [uwsgi with php](https://github.com/NixOS/nixpkgs/pull/97536) support.

```sh
$ podman run -ti --rm \
    --net host \
    --volume ~/src/tt-rss-service:/work \
    --volume ~/src/nixpkgs:/nixpkgs \
    nixos/nix:latest

$ NIX_PATH=nixpkgs=/nixpkgs nix-build /work/default.nix
…
$ cp /result /work/tt-rss_dev.raw
```
The `nix-build` command results with a symlink, called `/result`, to the built squashfs image file. You can copy it to /work to get it outside of the container.

> **NOTE:** I personally prefer [podman](https://developers.redhat.com/blog/2020/09/25/rootless-containers-with-podman-the-basics/32822526/) to docker, but also I've found that docker has issues when building nix projects. I presume the number of files/directories overwhelms the storage layer of docker.