# Execution Log Parser

This tool is used to inspect and parse the Bazel execution logs. Currently
supported formats are `binary`, `json`, and `compact`.

To generate the execution log, run e.g.:

        bazel build \
            --execution_log_compact_file=/tmp/exec.log :hello_world

Then build the parser and run it:

        bazel build src/tools/execlog:parser
        bazel-bin/src/tools/execlog/parser --log_path=/tmp/exec.log

This will simply print the log contents to stdout in text form.

To output results to a file, use `--output_path`:

        bazel-bin/src/tools/execlog/parser --log_path=/tmp/exec.log \
            --output_path=/tmp/exec.log.txt

To limit the output to a certain runner, use `--restrict_to_runner` option.
For example,

        bazel-bin/src/tools/execlog/parser --log_path=/tmp/exec.log \
            --restrict_to_runner="linux-sandbox"

Will limit the output to those actions that were ran in the linux sandbox.


Note that because Bazel is nondeterministic, different runs of the same build
may produce logs where actions are in a different order. To achieve a more
meaningful textual diff, use the parser to convert both files at the same time:

        bazel-bin/src/tools/execlog/parser --log_path=/tmp/exec1.log \
                                           --log_path=/tmp/exec2.log \
                                           --output_path=/tmp/exec1.log.txt \
                                           --output_path=/tmp/exec2.log.txt

This will convert `/tmp/exec1.log` to text as-is, but will reorder `/tmp/exec2.log`
to match the order of actions found in `/tmp/exec1.log`. Actions are matched if
their first output is the same. Actions that are not found in `/tmp/exec1.log`
are put at the end of `/tmp/exec2.log.txt`.

Note that this reordering makes it easier to see differences using text-based
diffing tools, but may break the logical sequence of actions in
`/tmp/exec2.log.txt`.

# Execution Log Differ

This tool compares two execution logs of the same build and reports why spawns
in the second log differ from their counterparts in the first, for example to
find out why the second build didn't get the cache hits that were expected. Only
the `compact` format is supported.

A single difference, such as a changed environment variable or source file,
usually shows up in many spawns: the spawns it affects produce different outputs,
which are in turn inputs to other spawns. Instead of listing every difference,
the differ only reports those that aren't explained by another spawn, along with
the number of spawns each of them affects:

        bazel build src/tools/execlog:differ
        bazel-bin/src/tools/execlog/differ --log_path=/tmp/exec1.log \
                                           --log_path=/tmp/exec2.log

This prints a report of the following form:

        Spawns: 1250 before, 1250 after
        Matched: 1004 identical, 246 different
        Unmatched: 0 only before, 0 only after

        Causes, by the number of matched spawns that differ because of them:

        1. environment: PATH: "/usr/bin:/bin" -> "/usr/local/bin:/usr/bin:/bin"
           231 spawns taking 12m41s, first: CppCompile bazel-out/k8-fastbuild/bin/base/_objs/log/log.o [//base:log]

        2. nondeterministic spawn: Genrule bazel-out/k8-fastbuild/bin/tools/stamp.h [//tools:stamp]
           15 spawns taking 48.120s, first: Genrule bazel-out/k8-fastbuild/bin/tools/stamp.h [//tools:stamp]

The time is the total time the affected spawns took in the second build. A spawn
is counted for every cause that affects it.

The following kinds of causes are reported:

*   `arguments`, `environment`, `platform`, `timeout`: the command line,
    environment variables, execution platform properties or timeout of a spawn
    differ.
*   `inputs`: paths were added to or removed from the inputs of a spawn.
*   `file`: the contents of a file differ and no spawn in the log produces the
    file. This is either a source file, the output of an action that doesn't
    run a spawn (such as a file write), or the output of an action that hit the
    persistent action cache and thus isn't part of the log. Run `bazel clean`
    before both builds to avoid the latter.
*   `nondeterministic spawn`: a spawn with the same command line and inputs
    produced different outputs.
*   `unmatched spawns`: the contents of a file differ and the spawn producing it
    only exists in one of the logs.
*   `unknown`: the action digest of a spawn differs, but nothing that the differ
    compares does.

Spawns are matched if they have the same mnemonic and first output. Logs of
builds that use different output directories, for example because they ran on
different platforms, therefore have no spawns in common.

Use `--max_causes` to change how many causes are printed (the default is 20) and
`--output_path` to write the report to a file.

# Execution Log Converter

This tool is used to convert between Bazel execution log formats.
Currently supported formats are `binary`, `json`, and `compact`.

For example, to convert from the binary format to the JSON format:

        bazel build src/tools/execlog:converter
        bazel-bin/src/tools/execlog/converter \
            --input binary:/tmp/binary.log --output json:/tmp/json.log

By default, the output will be in the same order as the input. To sort in a
deterministic order, use `--sort`.

For large log files, you might need to increase the JVM heap size. To do so,
pass a corresponding `--jvm_flag`, for example `--jvm_flag=-Xmx4g` for 4GB of heap.

