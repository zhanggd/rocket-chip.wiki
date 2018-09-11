Basic Configurations of Rocket Chip Generator

$ git clone https://github.com/ucb-bar/rocket-chip.git

$ cd rocket-chip

$ git submodule update --init

$ cd rocket-chip/riscv-tools

$ git submodule update --init –recursive

$ cd riscv-tools/

$ export RISCV=$PWD

$ export MAKEFLAGS="$MAKEFLAGS -j2" # Assuming you have 2 cores on your host system

$ ./build.sh

$ ./build-rv32ima.sh (if you are using RV32).

# 1) Using the high-performance cycle-accurate Verilator
$ cd emulator    // to just build the C simulator

$ make 

//  the build the C simulator will generate C++ code for the cycle-accurate emulator, compile the emulator, compile all RISC-V assembly tests and benchmarks, and run both tests and benchmarks on the emulator (Assuming you have N cores on your host system):

$ make -jN run

// to run assembly tests and benchmarks separately

$ make -jN run-asm-tests

$ make -jN run-bmark-tests

// to build a C simulator that is capable of VCD waveform generation:

$ make debug

// to run the assembly tests on the C simulator and generate waveforms:

$ make -jN run-debug

$ make -jN run-asm-tests-debug

$ make -jN run-bmark-tests-debug

Or call out individual assembly tests or benchmarks:

$ make output/rv64ui-p-add.out

$ make output/rv64ui-p-add.vcd

# 2) Mapping a Rocket core to an FPGA
$ cd vsim

$ make verilog CONFIG=DefaultFPGAConfig // to build the VCS simulator

//If you have access to VCS, you will be able to run assembly tests and benchmarks in simulation with the following commands

$ make -jN run CONFIG=DefaultFPGAConfig

# 3) Pushing a Rocket core through the VLSI tools

// to generate FPGA- or VLSI-synthesizable Verilog

$ make verilog

// Similarly, if you have access to VCS, you can run assembly tests and benchmarks with the following commands (again assuming you have N cores on your host machine):

$ cd $ROCKETCHIP/vsim

$ make -jN run

# 4) Parameterize my Rocket chip
On the one hand, we can use the classes in /src/main/scala/subsystem/Configs.scala directly, and add your new class in /src/main/scala/system/Configs.scala. 

For example, you can add the following class, which createes 8 small cores using the default base configuration for FPGA.

class MyConfig extends Config(new WithNSmallCores(8) ++ new BaseFPGAConfig)

Then, when doing make, add the switch CONFIG=MyConfig, like:

$ make verilog CONFIG=MyConfig

Then you will create 8 cores. But it is still unclear about how they are organized.

On the other hand, you can create your own Configuration(s) and compose them with Config's ++ operator. Maybe modifying /src/main/scala/subsystem/Configs.scala is necessary, which needs more digging.

# 5) Configure Your Own Git

Refer to https://help.github.com/articles/fork-a-repo/ and https://help.github.com/articles/syncing-a-fork/. But at first, apply your own Git account.

If you want to fork the project on your own business, do the following steps. Otherwise, just create an account, the owner (me) will pull you in.

First, fork the project of Rocket chip generator.

Then, clone the project under your own account to your machine.

Type git remote -v and press Enter. You'll see the current configured remote repository for your fork.

$git remote -v

origin  https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)

origin  https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)

Type git remote add upstream, and then paste the URL you copied in Step 2 and press Enter. It will look like this:

$git remote add upstream https://github.com/freechipsproject/rocket-chip.git

To verify the new upstream repository you've specified for your fork, type git remote -v again. You should see the URL for your fork as origin, and the URL for the original repository as upstream.

$git remote -v

origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)

origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)

upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (fetch)

upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (push)

Fetch the branches and their respective commits from the upstream repository. Commits to master will be stored in a local branch, upstream/master.

$git fetch upstream

$git checkout master

Switched to branch 'master'. Merge the changes from upstream/master into your local master branch. This brings your fork's master branch into sync with the upstream repository, without losing your local changes.

$git merge upstream/master