# Makefile
# See https://docs.cocotb.org/en/stable/quickstart.html for more info

# defaults
SIM ?= icarus
FST ?= -fst # Use more efficient FST format
TOPLEVEL_LANG ?= verilog
SRC_DIR = $(PWD)/../src
MACROS_DIR     := macros
PROJECT_SOURCES = project.v
SUBPROJECT_ROOT = $(abspath $(PWD)/../deps/c061618g2)
SUBSUBPROJECT_ROOT = $(SUBPROJECT_ROOT)/deps/tt
VERILOG_INCLUDE_DIRS += $(SUBPROJECT_ROOT)
VERILOG_INCLUDE_DIRS += $(SUBSUBPROJECT_ROOT)

# PDK family: ihp-sg13cmos5l -> cell prefix sg13cmos5l
PDK ?= ihp-sg13cmos5l
PDK_CELL_PREFIX = $(patsubst ihp-%,%,$(PDK))
PDK_LIBS_REF = $(PDK_ROOT)/$(PDK)/libs.ref

RAW_PDK_CELLS = $(PDK_LIBS_REF)/$(PDK_CELL_PREFIX)_stdcell/verilog/$(PDK_CELL_PREFIX)_stdcell.v
CLEAN_LOCAL_CELLS = $(CURDIR)/stdcell_functional.v

# Build the cleaned stdcell lib only if the PDK actually exists on this runner
ifneq ($(wildcard $(RAW_PDK_CELLS)),)
    $(shell sed '/ifnone/d' $(RAW_PDK_CELLS) > $(CLEAN_LOCAL_CELLS))
endif

# =========================================================================
# PRECISE SYSTEMVERILOG EXTENSION SCAN FIX
# This explicitly forces Icarus to search for and parse '.v' files 
# when scanning your test directories, ensuring 'tb.v' is discovered!
# =========================================================================
COMPILE_ARGS += -Y .v

# =========================================================================
# COMMON SOURCE LIST — both simulators get the same RTL sources.
# =========================================================================
ifneq ($(GATES),yes)
    SIM_BUILD = sim_build/rtl

    VERILOG_SOURCES += $(addprefix $(SRC_DIR)/,$(PROJECT_SOURCES))
    VERILOG_SOURCES += $(wildcard $(PWD)/../$(MACROS_DIR)/nl/*.v)

    # Only add the cell lib if it was actually produced above
    ifneq ($(wildcard $(CLEAN_LOCAL_CELLS)),)
        VERILOG_SOURCES += $(CLEAN_LOCAL_CELLS)
    endif
else
    SIM_BUILD = sim_build/gl
    COMPILE_ARGS += -DGL_TEST -DFUNCTIONAL -DSIM
    VERILOG_SOURCES += $(PWD)/gate_level_netlist.v
    VERILOG_SOURCES += $(wildcard $(PWD)/../$(MACROS_DIR)/nl/*.v)
    # Newer PDK versions ship the UDP (user-defined primitive) models in a separate file
    VERILOG_SOURCES += $(wildcard $(PDK_LIBS_REF)/$(PDK_CELL_PREFIX)_stdcell/verilog/$(PDK_CELL_PREFIX)_udp.v)
    VERILOG_SOURCES += $(RAW_PDK_CELLS)
endif

COMPILE_ARGS += -DCOCOTB_SIM

# =========================================================================
# SIMULATOR-SPECIFIC FLAGS ONLY
# =========================================================================
ifeq ($(SIM),verilator)
    COMPILE_ARGS += --timing --trace-fst --coverage
    COMPILE_ARGS += -Wno-fatal -Wno-UNOPTFLAT -Wno-BLKANDNBLK -Wno-MODDUP
else ifeq ($(SIM),icarus)
    COMPILE_ARGS += -DFUNCTIONAL -gno-specify -Ttyp
    #COMPILE_ARGS += -Y .v
endif

# Allow sharing configuration between design and testbench via `include`:
COMPILE_ARGS += -I.. -I$(SRC_DIR)

# Include the testbench sources:
VERILOG_SOURCES += $(PWD)/tb.v
TOPLEVEL = tb
COCOTB_TOPLEVEL = tb

# List test modules to run, separated by commas and without the .py suffix:
MODULE = test
COCOTB_TEST_MODULES = test

# include cocotb's make rules to take care of the simulator setup
include $(shell cocotb-config --makefiles)/Makefile.sim