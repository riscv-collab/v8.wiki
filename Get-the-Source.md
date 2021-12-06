The V8 project uses Google's [`depot_tools`](https://commondatastorage.googleapis.com/chrome-infra-docs/flat/depot_tools/docs/html/depot_tools_tutorial.html#_setting_up) to manage the source code. Since RISC-V backend now is maintained all over the upstream, the code can be obtained just follow the guide from [here](https://v8.dev/docs/source-code). In short, the steps are:


- [Installing `depot_tools`](#installing--depot-tools-)
- [Checkout V8 Source from Google](#checkout-v8-source-from-google)
- [Retrieve the matching dependencies](#retrieve-the-matching-dependencies)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


## Installing `depot_tools`

Clone the `depot_tools` repository to your system:

```bash
git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
export PATH=$PATH:/path/to/depot_tools
```

You may also want to add `export PATH=$PATH:/path/to/depot_tools` into your shell configuration file (ex. `~/.bashrc`) to ensure that this directory is always in your path.

Now, check that `depot_tools` is correctly installed:

```bash
gclient
```
If this shows the usage information, then your installation is successful.

## Checkout V8 Source from Google

Assuming `V8_ROOT` is defined to some root directory for your v8 work:
```bash
mkdir $V8_ROOT
cd $V8_ROOT
fetch v8
```
You can now browse the original v8 code under _$V8_ROOT/v8_.


## Retrieve the matching dependencies

The `gclient` tool will retrieve the dependencies that match to this particular branch.

```
cd $V8_ROOT/v8
gclient sync --with_branch_heads --with_tags
```

_Next, continue to [Simulator Build](Simulator-Build) or [Cross-compiled Build](Cross-compiled-Build)_
