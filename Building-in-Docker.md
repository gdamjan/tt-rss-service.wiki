You can build this project in docker/podman, using a [nixos/nix](https://hub.docker.com/r/nixos/nix) container. This is a simple approach if you can't (or don't want to) install the Nix tooling and store on your own machine.

Here I mount my `~/src/tt-rss-service/` into the container:

```sh
$ podman run -ti --rm \
    --net host \
    --volume ~/src/tt-rss-service:/work \
    nixos/nix:latest

$ nix-build /work/default.nix
…
$ cp /result /work/tt-rss_dev.raw
```

The `nix-build` command results with a symlink, called `/result`, to the built squashfs image file. You can copy it to /work to get it outside of the container.

To use your own copy of [nixpkgs](https://github.com/NixOS/nixpkgs/), you can clone the repo in `~/src/nixpkgs`, then add `--volume ~/src/nixpkgs:/nixpkgs` to the podman/docker command, and last `export NIX_PATH=nixpkgs=/nixpkgs` to tell nix where to look for nixpkgs.


> **NOTE:** I personally prefer [podman](https://developers.redhat.com/blog/2020/09/25/rootless-containers-with-podman-the-basics/32822526/) to docker, but also I've found that docker has issues when building nix projects. I presume the number of files/directories overwhelms the storage layer of docker.