# Reproducing the caseA super_deep test

This branch keeps the original repository layout and only changes the files
needed for the `super_deep.sh` AIGER-read fix. It is intended to be applied on
top of an existing clone without changing your local build workflow.

## What changed

- `super_deep` now launches the `pdr` and `bmc3` child ABC engines with ABC's
  own `&read "<aig>"` command, instead of passing a pyaig/bridge-converted
  network into these engines.
- The bridge parser tolerates ordinary ABC stdout that appears before bridge
  messages, for example AIGER conversion notices.
- PDR bridge progress now reports all relevant POs instead of always using
  `prop_no=0`.
- The event loop uses `select.poll()` instead of Linux-only `select.epoll()`,
  which makes the Python bridge usable on non-Linux systems too.
- The CMake install helper avoids the obsolete `pip --system` flag and uses
  `git submodule status` for version reporting.

## Environment

Use Python 2.7 from conda, including the Python development headers/library.
The exact conda environment name can differ across machines; the important
part is that CMake sees the same Python executable and library.

Example:

```sh
conda create -n super-prove-py27-x64 python=2.7 pip
conda activate super-prove-py27-x64
python --version
python -c 'import sysconfig; print(sysconfig.get_config_var("LIBDIR")); print(sysconfig.get_config_var("LDLIBRARY"))'
```

On Linux, you may also need common build tools:

```sh
sudo apt-get update
sudo apt-get install -y build-essential cmake bison flex zlib1g-dev libreadline-dev
```

If your machine cannot use `apt`, install the equivalent packages with your
company's package manager.

## Configure and build

Prefer an out-of-tree build directory. Set `PYTHON_EXECUTABLE` explicitly.
If CMake cannot find the Python 2.7 library, also set `PYTHON_LIBRARY` and
`PYTHON_INCLUDE_DIR`.

```sh
cd super-prove-fixed
PY27_PREFIX="$(python -c 'import sys; print(sys.prefix)')"

cmake -S . -B build-conda-py27-x64 \
  -DCMAKE_BUILD_TYPE=Release \
  -DPYTHON_EXECUTABLE="$PY27_PREFIX/bin/python"

cmake --build build-conda-py27-x64 --target pyabc.exe
cmake --build build-conda-py27-x64 --target package
```

If Python discovery fails, retry with explicit paths. Adjust the library name
if your conda environment uses a different file:

```sh
cmake -S . -B build-conda-py27-x64 \
  -DCMAKE_BUILD_TYPE=Release \
  -DPYTHON_EXECUTABLE="$PY27_PREFIX/bin/python" \
  -DPYTHON_INCLUDE_DIR="$PY27_PREFIX/include/python2.7" \
  -DPYTHON_LIBRARY="$PY27_PREFIX/lib/libpython2.7.so"
```

On macOS, the library may be `libpython2.7.dylib` instead of `.so`.

## Locate the packaged super_deep.sh

The package directory name is platform-dependent. Do not hard-code `Darwin` or
`Linux`; locate it after packaging:

```sh
SUPER_DEEP_BIN="$(find build-conda-py27-x64/_CPack_Packages -path '*/super_prove/bin/super_deep.sh' -type f | head -n 1)"
echo "$SUPER_DEEP_BIN"
```

## Run caseA

The regression case is committed at:

```text
test/multi_0_1_2.aig
```

Run the complete `super_deep` flow with debug logging:

```sh
mkdir -p codex_test_logs
SUPER_DEEP_DEBUG_LOG="$PWD/codex_test_logs/caseA_super_deep_full_multipo_pdr_15min.debug.log" \
  "$SUPER_DEEP_BIN" "$PWD/test/multi_0_1_2.aig" \
  > "$PWD/codex_test_logs/caseA_super_deep_full_multipo_pdr_15min.stdout.log" \
  2> "$PWD/codex_test_logs/caseA_super_deep_full_multipo_pdr_15min.stderr.log"
```

For this case, the expected key debug lines include PDR progress for all three
POs and a `bmc3` SAT/failed result at `po2`, frame 20:

```text
bug_free_depth engine=pdr prop_no=0 depth=4
bug_free_depth engine=pdr prop_no=1 depth=4
bug_free_depth engine=pdr prop_no=2 depth=4
property_result engine=bmc3 result=failed depth=20 prop_no=2
```

The runtime is sensitive to CPU and memory contention because `super_deep`
starts multiple engines and later starts simplified-engine variants. During
local validation, a 10 minute cap could stop near frame 20; a 15 minute cap was
enough for the full flow to report the expected result.

## Optional direct ABC checks

You can compare against ABC's direct read path:

```sh
ABC_BIN="$(dirname "$SUPER_DEEP_BIN")/abc.exe"
"$ABC_BIN" -c "&read \"$PWD/test/multi_0_1_2.aig\"; &st; &put; bmc3 -a"
"$ABC_BIN" -c "&read \"$PWD/test/multi_0_1_2.aig\"; &st; &put; pdr -T 60 -v"
```

