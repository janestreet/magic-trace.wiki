magic-trace is written in [OxCaml](https://oxcaml.org/). It uses [opam](https://opam.ocaml.org/doc/Install.html) as its package manager, and [dune](https://dune.build/) as its build system.

1. [Install opam](https://opam.ocaml.org/doc/Install.html)

```sh
bash -c "sh <(curl -fsSL https://raw.githubusercontent.com/ocaml/opam/master/shell/install.sh)"
opam init --bare
```

2. Select the 5.2.0 OxCaml compiler

```sh
opam switch create magic-trace 5.2.0+ox --repos "ox=git+https://github.com/oxcaml/opam-repository.git#231c88c2e564fdca40e15e750aacad5fb0887435,default"
eval $(opam env --switch=magic-trace)
```

3. Clone the magic-trace repo
```sh
git clone https://github.com/janestreet/magic-trace.git
cd magic-trace
```

4. Install dependencies
```sh
opam install ocamlformat
opam install ./magic-trace.opam --deps-only
```

5. Build, test, and autoformat it

```sh
dune build @default @runtest @fmt --auto-promote
```

6. Run it

```sh
_build/default/bin/magic_trace_bin.exe -help
```