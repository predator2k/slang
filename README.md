slang - SystemVerilog Language Services
=======================================
![](https://github.com/MikePopoloski/slang/workflows/CI%20Build/badge.svg)
[![codecov](https://codecov.io/gh/MikePopoloski/slang/branch/master/graph/badge.svg)](https://codecov.io/gh/MikePopoloski/slang)
[![PyPI](https://img.shields.io/pypi/v/pyslang.svg)](https://pypi.org/project/pyslang/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/MikePopoloski/slang/blob/master/LICENSE)

## sv-tests failures

Upstream [sv-tests](https://github.com/chipsalliance/sv-tests) (`ba02493`) run with upstream slang `master` (`f55361189`) has these failures:
* The `Slang` runner fails 12 of 5107 tests.
* The `Slang_parse` runner (`--parse-only`) fails 324 of 5043 tests.

The sv-tests dashboard pins an older slang (`c772bfe`), which also fails `regress-sv_br1003a_iv` through `regress-sv_br1003d_iv`. slang `master` passes those four.

This branch (`sv-tests-conformance`) together with [predator2k/sv-tests](https://github.com/predator2k/sv-tests/tree/slang-conformance) (branch `slang-conformance`, which pins this branch as its slang submodule) passes every test that the two runners run: `Slang` 5107/5107 and `Slang_parse` 4748/4748. Neither upstream slang nor upstream sv-tests contains these changes.

### `Slang` runner failures

| Tests | Cause | Fixed in |
| --- | --- | --- |
| `cva6_cv32a6_imac_sv32`, `cva6_cv64a6_imafdc_sv39`, `cva6_cv64a6_imafdc_sv39_hpdcache`, `cva6_cv64a6_imafdch_sv39` | The generator uses CVA6 configuration names that the pinned CVA6 has dropped, elaborates `cva6` with its empty default configuration, and skips the HPDcache patch that CVA6 applies. Every tool fails these tests. | sv-tests generator |
| `RgGen` | The wrapper connects ports that rggen-sample renamed from `*_unmasked` to `*_masked`. | sv-tests generator |
| `veer-el2` (`veer-el2_sim`) | The generator leaves `design/lib` off the include path and compiles the testbench that is only for triple modular redundancy builds. | sv-tests generator |
| `regress-vlg_br_gh1497a_iv`, `regress-vlg_br_gh1497b_iv` | `(posedge clk => q)` has no data source, which IEEE 1800-2017 forbids (A.7.4) and 1800-2023 allows (A.7.2). slang rejected it under both editions. | slang accepts it under `--std=1800-2023`, and the sv-tests runner checks every test as 1800-2023 |
| `regress-vlg_fscanf_u_warn_iv`, `regress-vlg_fscanf_z_warn_iv` | slang reported excess `$fscanf` arguments as an error, but 21.3.4.3 says they are ignored. | slang, which now reports them with the `-Wscanf-too-many-args` warning |
| `uvm_c_stimulus_bl_example`, `uvm_tb_build_ss_tb` | The examples override the protected `sample` methods of `uvm_reg` and `uvm_reg_block` with public ones, which 8.20 forbids, so slang is correct. | sv-tests patch that declares the overrides `protected` |

### `Slang_parse` runner failures

All 324 failures are tests expected to fail that `--parse-only` accepted:
* 295 ivtest tests have semantic errors, such as redefinitions, type mismatches, and unresolved names, which no parser can find. The sv-tests fork checks them by elaboration only, and the `Slang` runner rejects all of them.
* 3 tests fail for causes listed above: `regress-vlg_br_gh1497a_iv`, `regress-vlg_br_gh1497b_iv`, and `veer-el2` (`veer-el2_synth`).
* 26 tests have syntax errors that slang reported only during elaboration. slang now reports them while parsing.

| Rule (IEEE 1800 Annex A) | Tests |
| --- | --- |
| A packed dimension is a range, an integer atom type takes no packed dimension, an enum base takes one packed dimension, and an enum range is literal (A.2.2.1, A.2.5) | `regress-sv_br_gh1140c_iv`, `regress-sv_br_ml20181012a_iv`, `regress-sv_br_ml20181012b_iv`, `regress-sv_br_ml20181012c_iv`, `regress-sv_enum_base_fail_range3_iv`, `regress-sv_enum_dims_invalid_iv`, `regress-sv_packed_dims_invalid_class_iv`, `regress-sv_packed_dims_invalid_module_iv`, `regress-sv_pr3366217d_iv`, `errors_syntax_err01`, `errors_syntax_err02`, `errors_syntax_err03`, `errors_syntax_err04`, `errors_syntax_err10` |
| Gate terminals and port connections (A.3.1, A.4.1.1) | `regress-vlg_pr1763333_iv`, `regress-vlg_pr2051975_iv`, `regress-vlg_pr2395378a_iv`, `regress-vlg_pr2395378b_iv`, `regress-vlg_pr2395378c_iv` |
| Port declarations and port initializers (A.1.2, A.1.3) | `regress-sv_sv_var_module_inout2_iv`, `regress-vlg_module_port_range_mismatch_iv`, `regress-vlg_module_inout_port_list_def_iv`, `errors_syntax_err05` |
| An assignment inside an expression needs parentheses (A.8.3) | `assign_in_expr_inv` |
| Only a function call can be void cast (A.6.9) | `regress-sv_sv_void_cast_fail3_iv` |
| A parameter outside a parameter port list needs a value (A.2.4) | `regress-sv_parameter_no_default_fail2_iv` |

### Tests that are not passed, and why

The two runners skip some tests rather than pass them, sv-tests is changed where its test code doesn't follow IEEE 1800, and upstream sv-tests still has all of the failures above. The tests are checked against IEEE 1800 even where that means changing a test, and every change records its reason.

The `Slang` runner skips 6 tests. Both groups come from upstream sv-tests metadata:

| Tests | Reason |
| --- | --- |
| `property_disable_iff_fail_test`, `property_local_var_fail_test`, `sequence_local_var_fail_test`, `tagged_union_member_access_inv` | These are typed `simulation` only. Their failure happens at run time, as a failing assertion or a read of the wrong tagged union member, and slang is a compiler front end without a simulator. |
| `veer-el2` (`veer-el2_synth`), `veer-eh1` (`veer-eh1-synth`) | Their `compatible-runners` list leaves out `slang`. The `Slang` runner elaborates the same cores through `veer-el2_sim` and `veer-eh1-sim`. |

The `Slang_parse` runner skips 365 tests. Only the first group comes from the sv-tests fork; the others come from upstream metadata:

| Tests | Reason |
| --- | --- |
| 295 ivtest tests expected to fail | Their errors are semantic, so `--parse-only` can only find them by doing name resolution and elaboration, which is what that mode exists to skip. The fork checks them by elaboration only, and the `Slang` runner rejects all 295. |
| 54 tests expected to fail and typed `simulation elaboration`, such as `abstract_class_inst`, `local_from_outside`, and `enum_type_checking_inv` | Their errors are semantic. Upstream sv-tests already leaves `parsing` out of their type. |
| 5 tests expected to fail and typed `elaboration`, such as `class_member_test_5` and `if_else_production_statements_0_fail` | Their errors are semantic. Upstream sv-tests already leaves `parsing` out of their type. |
| `property_disable_iff_fail_test`, `property_local_var_fail_test`, `sequence_local_var_fail_test`, `tagged_union_member_access_inv` | These are typed `simulation` only, as above. |
| `delay_control_sim`, `delay_control_two_blocks_sim`, `event_control_simulation`, `event_control_simulation_minimal` | These are expected to pass, and upstream types them without `parsing`. The `Slang` runner passes them. |
| `ibex` (`ibex-sim`), `veer-eh1` (`veer-eh1-sim`), `veer-el2` (`veer-el2_sim`) | Their `compatible-runners` list leaves out `slang-parse`. The `Slang` runner passes them. |

The sv-tests fork changes these tests and the runner, for these reasons:

| Change | Tests | Reason |
| --- | --- | --- |
| Run slang with `--std=1800-2023` | All | 1800-2023 is the current edition of the LRM. `regress-vlg_br_gh1497a_iv` and `regress-vlg_br_gh1497b_iv` need it, because their specify paths without a data source are illegal in 1800-2017 (A.7.4) and legal in 1800-2023 (A.7.2). |
| Move `` `include "timescale.v" `` in front of the module (`conf/generators/patches/uvm-examples/0001`) | `uvm_c_stimulus_bl_example`, `uvm_register_mem_example`, `uvm_register_spi_bl_tb`, `uvm_tb_build_bl_tb` | Seven testbench tops specify `` `timescale `` inside a module, which 1800-2023 22.7 forbids. |
| Declare the register model `sample` overrides `protected` (`conf/generators/patches/uvm-examples/0002`) | `uvm_c_stimulus_bl_example`, `uvm_tb_build_ss_tb` | The overrides are public while `uvm_reg::sample` and `uvm_reg_block::sample` are protected, and 8.20 requires identical qualifiers on a virtual method override. |
| Zero the fx68k register file with declaration initializers instead of an `initial` block (`conf/generators/patches/fx68k/0001`) | `fx68k` | `regs68L` and `regs68H` are assigned in an `always_ff` procedure, and 9.2.2.4 with 9.2.2.2 forbids any other process from assigning them. |
| Remove every option that relaxed slang's checks | All | The runner passed `-Wno-error` for `index-oob`, `range-oob`, `range-width-oob`, `range-select-reversed`, and `virtual-visibility-mismatch`, plus `-Wno-duplicate-definition`, `--ignore-unknown-modules`, `--allow-self-determined-stream-concat`, `--allow-use-before-declare`, `--allow-dup-initial-drivers`, and `--parse-only` for `bp_lce`, `bp_uce`, and `bp_multicore`. Out-of-bounds selects are legal (7.4.6, 11.5.1), and slang now reports them as warnings by default. No test uses a reversed part-select, which 11.5.1 forbids. The two patches above fix the other code the LRM forbids, and ariane, ibex, and black-parrot elaborate without their options. |
| Check expected ivtest failures by parsing only when their error is a syntax error | 295 ivtest tests | ivtest's `CE` and `RE` markers don't say whether an error is in the syntax. The errors in these tests are semantic, so only elaboration can find them. |
| Fix the cva6, RgGen, and veer-el2 generators | `cva6_*` (4 tests), `RgGen`, `veer-el2` | The generators are out of date with their pinned sources, and every tool fails these tests. |

Upstream sv-tests run with upstream slang still has all 12 `Slang` failures and all 324 `Slang_parse` failures listed above. No pull requests were opened. Reaching 100% upstream would need the slang maintainers to merge this branch, the sv-tests maintainers to merge the fork's changes, and sv-tests to update its slang submodule.

slang is a software library that provides various components for lexing, parsing, type checking, and elaborating SystemVerilog code. It comes with an executable tool that can compile and statically analyze any SystemVerilog project, but it is also intended to be usable as a front end for synthesis tools, simulators, linters, code editors, and refactoring tools.

slang is the fastest and most compliant SystemVerilog frontend (according to the open source [chipsalliance test suite](https://github.com/chipsalliance/sv-tests)).

Full documentation is available on the website: https://sv-lang.com

### Features
-   Fully parse, elaborate, and analyze all SystemVerilog features.
-   Be robust about compilation, no matter how broken the source text. This makes the compiler usable in editor highlighting and completion scenarios, where the code is likely to be broken because the user is still writing it.
-   The parse tree should round trip back to the original source, making it easy to write refactoring and code generation tools.
-   Provide great error messages, ala clang.
-   Be fast and robust in the face of production-scale projects.

### Use Cases
Some examples of things you can use slang for:
-   Very fast syntax checking and linting tool
-   Dumping the AST of your project to JSON
-   Source code introspection via included Python bindings
-   SystemVerilog code generation and refactoring
-   As the engine for an editor language server
-   As a fast and robust preprocessor that sits in front of downstream tools
-   As a frontend for a synthesis or simulation tool, by including slang as a library

### Getting Started

Pre-built binaries for Linux, macOS, and Windows are available on the [releases page](https://github.com/MikePopoloski/slang/releases).

Instructions on building slang from source are [here](https://sv-lang.com/building.html). The tl;dr is:
```
git clone https://github.com/MikePopoloski/slang.git
cd slang
cmake -B build
cmake --build build -j
```

The slang binary can be run on your code right out of the box; check out the [user manual](https://sv-lang.com/user-manual.html) for more information about how it works.

If you're looking to use slang as a library, please read through the [developer guide](https://sv-lang.com/developer-guide.html).

The project also includes Python bindings for the library, which can be installed via PyPI:
```
pip install pyslang
```
See the `pyslang` directory in this repository for tests and examples that show how to use the Python API.

### Try It Out

Experiment with parsing, type checking, and error detection live [on the web](https://sv-lang.com/explore/) (inspired by Matt Godbolt's excellent [Compiler Explorer](https://godbolt.org/)).

### Contact & Support

If you encounter a bug, have questions, or want to contribute, please get in touch by opening a GitHub issue or discussion thread.

Contributions are welcome, whether they be in the form of bug reports, comments, suggestions, documentation improvements, or full fledged new features via pull requests.

### License

slang is licensed under the MIT license:

>   Copyright (c) 2015-2026 Michael Popoloski
>
>   Permission is hereby granted, free of charge, to any person obtaining a copy
>   of this software and associated documentation files (the "Software"), to deal
>   in the Software without restriction, including without limitation the rights
>   to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
>   copies of the Software, and to permit persons to whom the Software is
>   furnished to do so, subject to the following conditions:
>
>   The above copyright notice and this permission notice shall be included in
>   all copies or substantial portions of the Software.
>
>   THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
>   IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
>   FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
>   AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
>   LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
>   OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
>   THE SOFTWARE.
