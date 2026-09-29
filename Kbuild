# -*- makefile -*-

SHANNON_DRIVER_NAME ?= shannon
SHANNON_EMU_NAME ?= shannon_nand_emu
EXTRA_CFLAGS += -DSHANNON_RELEASE

# MODULE_VERSION() is derived from dkms.conf's PACKAGE_VERSION at compile time so
# that it cannot drift from the version the package is built and shipped under.
# Makefile.dkms rewrites that field to COMMIT_REV when it stages the source into
# $(DKMS_DEST), so a dkms build and a plain `make KERNELVER=... modules` in this
# tree both report the same string.
#
# ccflags-y, not EXTRA_CFLAGS: the Makefile passes EXTRA_CFLAGS on the kernel
# build's command line, and a command-line variable overrides assignments here,
# so appending to EXTRA_CFLAGS in this file would be silently dropped.
#
# The fallback is deliberately not a hardcoded number -- a visibly wrong string
# is better than a stale plausible one, which is the drift this removes.
#
# This file is reached two ways (see the Makefile header): included directly by
# scripts/Makefile.build on newer kernels, or included from the Makefile on
# older ones. $(src) is set in both, but fall back to the directory the Makefile
# exports, then to the cwd, rather than assume.
SHANNON_SRC_DIR := $(if $(src),$(src),$(if $(SHANNON_DRIVER_DIR),$(SHANNON_DRIVER_DIR),.))
SHANNON_VERSION := $(shell sed -n 's/^PACKAGE_VERSION=//p' $(SHANNON_SRC_DIR)/dkms.conf 2>/dev/null)
ifeq ($(SHANNON_VERSION),)
$(warning shannon: cannot read PACKAGE_VERSION from $(SHANNON_SRC_DIR)/dkms.conf; MODULE_VERSION will be "unknown")
SHANNON_VERSION := unknown
endif
ccflags-y += -DSHANNON_MODULE_VERSION=\"$(SHANNON_VERSION)\"

$(SHANNON_DRIVER_NAME)-y := shannon_main.o
$(SHANNON_DRIVER_NAME)-y += shannon_ftl.o
$(SHANNON_DRIVER_NAME)-y += shannon_prefetch.o
$(SHANNON_DRIVER_NAME)-y += shannon_boot.o
$(SHANNON_DRIVER_NAME)-y += shannon_epilog.o
$(SHANNON_DRIVER_NAME)-y += shannon_err_handler.o
$(SHANNON_DRIVER_NAME)-y += shannon_ns.o
$(SHANNON_DRIVER_NAME)-y += shannon_ioctl.o
$(SHANNON_DRIVER_NAME)-y += shannon_scsi_cmd.o
$(SHANNON_DRIVER_NAME)-y += shannon_kcore.o
$(SHANNON_DRIVER_NAME)-y += shannon_time.o
$(SHANNON_DRIVER_NAME)-y += shannon_workqueue.o
$(SHANNON_DRIVER_NAME)-y += shannon_waitqueue.o
$(SHANNON_DRIVER_NAME)-y += shannon_file.o
$(SHANNON_DRIVER_NAME)-y += shannon_pci.o
$(SHANNON_DRIVER_NAME)-y += shannon_scatter.o
$(SHANNON_DRIVER_NAME)-y += shannon_device.o
$(SHANNON_DRIVER_NAME)-y += shannon_block.o
$(SHANNON_DRIVER_NAME)-y += shannon_sched.o
$(SHANNON_DRIVER_NAME)-y += shannon_module_init.o
$(SHANNON_DRIVER_NAME)-y += shannon_sysfs.o
$(SHANNON_DRIVER_NAME)-y += shannon_scsi.o


ifneq ($(CONFIG_SHANNON_EMU),)
$(SHANNON_EMU_NAME)-y := shannon_emu.o
$(SHANNON_EMU_NAME)-y += shannon_cdev.o
obj-$(CONFIG_SHANNON_EMU) += $(SHANNON_EMU_NAME).o
else
$(SHANNON_DRIVER_NAME)-y += shannon_cdev.o
$(SHANNON_DRIVER_NAME)-y += shannon_dma.o
endif

obj-$(CONFIG_BLK_DEV_SHANNON) += $(SHANNON_DRIVER_NAME).o

INSTALL_MOD_DIR ?= extra/shannon
