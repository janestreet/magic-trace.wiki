This page is a short tour of the magic-trace codebase. Its target audience is someone who wants to contribute to magic-trace, but has never looked at the code before.

magic-trace invokes `perf` in [`intel_pt` mode](https://perf.wiki.kernel.org/index.php/Perf_tools_support_for_Intel®_Processor_Trace) and turns its output into [Fuchsia traces](https://fuchsia.dev/fuchsia-src/reference/tracing/trace-format) that can be read by [Perfetto](https://perfetto.dev). In some sense, it's a glorified text filter that leaves the heavy lifting to `perf`. There's some complexity in turning `perf`'s linear history of control flow into usable stack traces, but that's about it.

Anyhow, before you start poking around the code you definitely want to make sure you have your [editor](https://ocaml.org/learn/tutorials/up_and_running.html#Editor-support-for-OCaml) set up. It should, at the very least, support "show me the type of the thing under my cursor". Reading OCaml code without that is very hard; many types are inferred automatically by the compiler instead of explicitly annotated.

The entry point to magic-trace is in `src/trace.ml`.

The code that shells out to perf and interprets perf output is in `src/perf_tool_backend.ml`. The reason why it's called a "backend" is because we hope to one day integrate with perf directly instead of shelling out to it. There is the start of that work available in `direct_backend/`, but it's incomplete and we don't even build that folder by default. So for now, we have exactly one backend, and it's the "perf_tool_backend". The code responsible for turning the textual output of `perf script` into the structured events we pass around internally lives in `src/perf_decode.ml`. The definition of the internal representation of events lives in `src/event.ml`.

The code that turns these events into a trace is in `src/trace_writer.ml`. It also happens to be where the logic that turns control flow into call stacks lives.
There is a new implementation of this stage that lives in `src/new_trace_writer.ml` and `src/trace_segment.ml`. It is still experimental at this time.

`demo/` contains small self-contained example programs that you can test magic-trace with. Some of those examples don't generate reasonable traces yet, they're aspirational. `./demo/demo.c` should always look good.

`lib/` contains `lib/magic_trace` which is an OCaml library that OCaml applications can use for "start" and "stop" trace markers.
