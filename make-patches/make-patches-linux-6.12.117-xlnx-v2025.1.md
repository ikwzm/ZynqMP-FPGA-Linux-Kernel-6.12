Make ./paches/linux-6.12.116-xlnx-v2025.1/
------------------------------------------------------------------------------------

### Get linux-6.12.116

```console
shell$ git clone --depth 1 -b v6.12.116 git://git.kernel.org/pub/scm/linux/kernel/git/stable/linux-stable.git linux-6.12.116
```

### Get linux-6.12.116-xlnx-v2025.1

```console
shell$ git clone --depth 1 -b v6.12.116 git://git.kernel.org/pub/scm/linux/kernel/git/stable/linux-stable.git linux-6.12.116-xlnx-v2025.1
shell$ cd linux-6.12.116-xlnx-v2025.1
shell$ git checkout -b linux-6.12.116-xlnx-v2025.1
shell$ sh ../patches/linux-6.12.116-xlnx-v2025.1/origin_patch.sh
shell$ cd ..
```

### Get linux-6.12.117

```console
shell$ git clone --depth 1 -b v6.12.117 git://git.kernel.org/pub/scm/linux/kernel/git/stable/linux-stable.git linux-6.12.117
```

### Make diff-linux-6.12.116-xlnx-v2025.1.txt

```console
shell$ ruby ./make-patches/source-tree-diff-list.rb -t linux-6.12.116-xlnx-v2025.1 -A linux-6.12.116 -B linux-6.12.116-xlnx-v2025.1 -o ./make-patches/diff-linux-6.12.116-xlnx-v2025.1.txt linux-6.12.116 linux-6.12.116-xlnx-v2025.1 -v
## source-tree-diff-list.rb 0.1.1
## NAME: linux-6.12.116-xlnx-v2025.1
## A   : {name: linux-6.12.116, path: linux-6.12.116}
## B   : {name: linux-6.12.116-xlnx-v2025.1, path: linux-6.12.116-xlnx-v2025.1}
## OUT : ./make-patches/diff-linux-6.12.116-xlnx-v2025.1.txt
```

### Make diff-linux-6.12.116-6.12.117.txt

```console
shell$ ruby ./make-patches/source-tree-diff-list.rb -t linux-6.12.116-6.12.117 -A linux-6.12.116 -B linux-6.12.117 -o ./make-patches/diff-linux-6.12.116-6.12.117.txt linux-6.12.116 linux-6.12.117 -v
## source-tree-diff-list.rb 0.1.1
## NAME: linux-6.12.116-6.12.117
## A   : {name: linux-6.12.116, path: linux-6.12.116}
## B   : {name: linux-6.12.117, path: linux-6.12.117}
## OUT : ./make-patches/diff-linux-6.12.116-6.12.117.txt
```

### Compare diff-linux-6.12.116-6.12.117.txt and diff-linux-6.12.116-xlnx-v2025.1.txt

```console
shell$ ruby make-patches/compare-diff-list.rb make-patches/diff-linux-6.12.116-6.12.117.txt make-patches/diff-linux-6.12.116-xlnx-v2025.1.txt
contents: 
 - U: drivers/fpga/fpga-mgr.c
 - U: drivers/gpu/drm/panel/panel-simple.c
 - U: drivers/media/common/v4l2-tpg/v4l2-tpg-core.c
 - U: drivers/media/v4l2-core/v4l2-common.c
 - U: drivers/mtd/spi-nor/core.c
 - U: drivers/mtd/spi-nor/sfdp.c
 - U: drivers/spi/spi-cadence-quadspi.c
 - U: drivers/spi/spi-zynq-qspi.c
 - U: drivers/ufs/core/ufshcd.c
 - U: drivers/virtio/virtio_ring.c
 - U: net/ipv4/af_inet.c
 ```

### Make linux-6.12.117-xlnx-v2025.1

#### Make patches/linux-6.12.117-xlnx-v2025.1

```console
shell$ mkdir patches/linux-6.12.117-xlnx-v2025.1
```

#### Make patches/linux-6.12.117-xlnx-v2025.1/xxx_update.sh

```patches/linux-6.12.117-xlnx-v2025.1/xxx_update.sh
PATCH_DIR=$(cd $(dirname $0); pwd)
BASE_PATCH_DIR="$PATCH_DIR/../linux-6.12.116-xlnx-v2025.1"
dry_run=0
verbose=1
update=1
try=0

run_command()
{
    if [ $dry_run -ne 0 ] || [ $verbose -ne 0 ]; then
	echo "$1"
    fi
    if [ $dry_run -eq 0 ]; then
	eval "$1"
    fi
}

run_patch()
{
    if [ $dry_run -ne 0 ] || [ $verbose -ne 0 ]; then
        echo "## patch ${PATCH_DIR}/${1}"
    fi
    if [ -e "${PATCH_DIR}/${1}" ]; then
        run_command "patch -p1 < ${PATCH_DIR}/${1}"
        run_command "git add --all"
        run_command "git commit -m '[patch] ${1}'"
    elif [ $dry_run -ne 0 ] || [ $verbose -ne 0 ]; then
	echo "## not found ${PATCH_DIR}/${1}"
    fi
}

update_patch()
{
    if [ -e "${PATCH_DIR}/${1}" ]; then
        if [ $dry_run -ne 0 ] || [ $verbose -ne 0 ]; then
            echo "## patch already exiists ${PATCH_DIR}/${1}"
        fi
    elif [ -e "${BASE_PATCH_DIR}/${1}" ]; then
        if [ $dry_run -ne 0 ] || [ $verbose -ne 0 ]; then
            echo "## make patch ${PATCH_DIR}/${1}"
        fi
        run_command "patch -p1 < ${BASE_PATCH_DIR}/${1}"
        run_command "git add --all"
        run_command "git commit -m '[patch] ${1}'"
        run_command "git diff HEAD^ > ${PATCH_DIR}/${1}"
    else
        if [ $dry_run -ne 0 ] || [ $verbose -ne 0 ]; then
            echo "## not found ${BASE_PATCH_DIR}/${1}"
	fi
    fi
}

try_patch()
{
    if [ $dry_run -ne 0 ] || [ $verbose -ne 0 ]; then
	echo "## try patch ${BASE_PATCH_DIR}/${1}"
    fi
    run_command "patch -p1 < ${BASE_PATCH_DIR}/${1}"
}

update_patch 002_include.patch
update_patch 010_arch-arm-mach-zynq.patch
update_patch 011_arch-arm-configs.patch
update_patch 012_arch-arm-boot-dts.patch
update_patch 020_arch-arm64.patch
update_patch 021_arch-arm64-configs.patch
update_patch 022_arch-arm64-boot-dts.patch
update_patch 030_arch-microblaze.patch
update_patch 100_kernel-irq.patch
update_patch 101_net-ipv4.patch
update_patch 102_crypto.patch
update_patch 202_drivers-clk.patch
update_patch 203_drivers-clocksource.patch
update_patch 204_drivers-crypto.patch
update_patch 205_drivers-dma.patch
update_patch 206_drivers-edac.patch
update_patch 207_drivers-firmware.patch
update_patch 208_drivers-fpga.patch
update_patch 210_drivers-gpu-drm.patch
update_patch 211_drivers-hwmon.patch
update_patch 212_drivers-i2c.patch
update_patch 213_drivers-i3c.patch
update_patch 214_drivers-iio.patch
update_patch 216_drivers-irqchip.patch
update_patch 217_drivers-mailbox.patch
update_patch 218_drivers-media-common.patch
update_patch 219_drivers-media-i2c.patch
update_patch 220_drivers-media-mc.patch
update_patch 221_drivers-media-platform.patch
update_patch 222_drivers-media-test-drivers.patch
update_patch 224_drivers-media-v4l2.patch
update_patch 225_drivers-mfd.patch
update_patch 226_drivers-misc.patch
update_patch 228_drivers-mtd.patch
update_patch 230_drivers-net-ethernet.patch
update_patch 231_drivers-net-phy.patch
update_patch 234_drivers-nvmem.patch
update_patch 235_drivers-of.patch
update_patch 236_drivers-pci.patch
update_patch 237_drivers-phy.patch
update_patch 238_drivers-pinctrl.patch
update_patch 240_drivers-ptp.patch
update_patch 241_drivers-pwm.patch
update_patch 242_drivers-remoteproc.patch
update_patch 243_drivers-reset.patch
update_patch 246_drivers-soc-xilinx.patch
update_patch 247_drivers-spi.patch
update_patch 248_drivers-staging.patch
update_patch 249_drivers-thermal.patch
update_patch 250_drivers-tty.patch
update_patch 251_drivers-ufs.patch
update_patch 252_drivers-uio.patch
update_patch 260_drivers-usb-core.patch
update_patch 261_drivers-usb-chipidea.patch
update_patch 262_drivers-usb-dwc3.patch
update_patch 263_drivers-usb-gadget.patch
update_patch 264_drivers-usb-host.patch
update_patch 266_drivers-usb-phy.patch
update_patch 271_drivers-video.patch
update_patch 272_drivers-virtio.patch
update_patch 273_drivers-w1.patch
update_patch 275_drivers-xen.patch
update_patch 301_sound-soc-xilinx.patch
update_patch 999_other-document.patch
```

#### Make linux-6.12.117-xlnx-v2025.1

```console
shell$ git clone --depth 1 -b v6.12.117 git://git.kernel.org/pub/scm/linux/kernel/git/stable/linux-stable.git linux-6.12.117-xlnx-v2025.1
shell$ cd linux-6.12.117-xlnx-v2025.1
shell$ git checkout -b linux-6.12.117-xlnx-v2025.1-1
```

#### Run patches/linux-6.12.117-xlnx-v2025.1/xxx_update.sh

```console
shell$ sh ../patches/linux-6.12.117-xlnx-v2025.1/xxx_update.sh
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/002_include.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/002_include.patch
patching file include/linux/regmap.h
git add --all
git commit -m '[patch] 002_include.patch'
[linux-6.12.117-xlnx-v2025.1-1 f96623d53] [patch] 002_include.patch
 1 file changed, 16 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/002_include.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/010_arch-arm-mach-zynq.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/010_arch-arm-mach-zynq.patch
patching file arch/arm/mach-zynq/Makefile
patching file arch/arm/mach-zynq/common.c
patching file arch/arm/mach-zynq/common.h
patching file arch/arm/mach-zynq/efuse.c
patching file arch/arm/mach-zynq/platsmp.c
git add --all
git commit -m '[patch] 010_arch-arm-mach-zynq.patch'
[linux-6.12.117-xlnx-v2025.1-1 d88396487] [patch] 010_arch-arm-mach-zynq.patch
 5 files changed, 86 insertions(+), 2 deletions(-)
 create mode 100644 arch/arm/mach-zynq/efuse.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/010_arch-arm-mach-zynq.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/011_arch-arm-configs.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/011_arch-arm-configs.patch
patching file arch/arm/configs/xilinx_zynq_defconfig
git add --all
git commit -m '[patch] 011_arch-arm-configs.patch'
[linux-6.12.117-xlnx-v2025.1-1 3e35b319d] [patch] 011_arch-arm-configs.patch
 1 file changed, 222 insertions(+)
 create mode 100644 arch/arm/configs/xilinx_zynq_defconfig
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/011_arch-arm-configs.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/012_arch-arm-boot-dts.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/012_arch-arm-boot-dts.patch
patching file arch/arm/boot/dts/xilinx/zynq-7000.dtsi
patching file arch/arm/boot/dts/xilinx/zynq-cc108.dts
patching file arch/arm/boot/dts/xilinx/zynq-ebaz4205.dts
patching file arch/arm/boot/dts/xilinx/zynq-parallella.dts
patching file arch/arm/boot/dts/xilinx/zynq-zc702.dts
patching file arch/arm/boot/dts/xilinx/zynq-zc706.dts
patching file arch/arm/boot/dts/xilinx/zynq-zc770-xm010.dts
patching file arch/arm/boot/dts/xilinx/zynq-zc770-xm011.dts
patching file arch/arm/boot/dts/xilinx/zynq-zc770-xm012.dts
patching file arch/arm/boot/dts/xilinx/zynq-zc770-xm013.dts
patching file arch/arm/boot/dts/xilinx/zynq-zed.dts
patching file arch/arm/boot/dts/xilinx/zynq-zybo-z7.dts
patching file arch/arm/boot/dts/xilinx/zynq-zybo.dts
git add --all
git commit -m '[patch] 012_arch-arm-boot-dts.patch'
[linux-6.12.117-xlnx-v2025.1-1 8d844ced2] [patch] 012_arch-arm-boot-dts.patch
 13 files changed, 421 insertions(+), 69 deletions(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/012_arch-arm-boot-dts.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/020_arch-arm64.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/020_arch-arm64.patch
patching file Documentation/devicetree/bindings/arm/zynq/zynq-efuse.txt
patching file arch/arm64/kernel/irq.c
git add --all
git commit -m '[patch] 020_arch-arm64.patch'
[linux-6.12.117-xlnx-v2025.1-1 9f018266e] [patch] 020_arch-arm64.patch
 2 files changed, 19 insertions(+)
 create mode 100644 Documentation/devicetree/bindings/arm/zynq/zynq-efuse.txt
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/020_arch-arm64.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/021_arch-arm64-configs.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/021_arch-arm64-configs.patch
patching file arch/arm64/configs/defconfig
patching file arch/arm64/configs/xilinx_defconfig
git add --all
git commit -m '[patch] 021_arch-arm64-configs.patch'
[linux-6.12.117-xlnx-v2025.1-1 2edf92960] [patch] 021_arch-arm64-configs.patch
 2 files changed, 670 insertions(+)
 create mode 100644 arch/arm64/configs/xilinx_defconfig
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/021_arch-arm64-configs.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/022_arch-arm64-boot-dts.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/022_arch-arm64-boot-dts.patch
patching file arch/arm64/boot/dts/xilinx/Makefile
patching file arch/arm64/boot/dts/xilinx/versal-clk.dtsi
patching file arch/arm64/boot/dts/xilinx/versal-emb-plus-ve2302-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-net-clk-ccf.dtsi
patching file arch/arm64/boot/dts/xilinx/versal-net-clk.dtsi
patching file arch/arm64/boot/dts/xilinx/versal-net-vn-p-b2197-00-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-net-vn-x-b2197-01-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-net.dtsi
patching file arch/arm64/boot/dts/xilinx/versal-v350-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vc-p-a2197-00-revA-x-prc-01-revA-ospi.dts
patching file arch/arm64/boot/dts/xilinx/versal-vc-p-a2197-00-revA-x-prc-01-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vc-p-a2197-00-revA-x-prc-02-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vc-p-a2197-00-revA-x-prc-03-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vc-p-a2197-00-revA-x-prc-04-revA-ospi.dts
patching file arch/arm64/boot/dts/xilinx/versal-vc-p-a2197-00-revA-x-prc-04-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vc-p-a2197-00-revA-x-prc-05-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vc-p-a2197-00-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vck190-rev1.1-x-ebm-01-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vck190-rev1.1-x-ebm-02-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vck190-rev1.1-x-ebm-03-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vck190-rev1.1.dts
patching file arch/arm64/boot/dts/xilinx/versal-vck190-revA-x-ebm-01-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vck190-revA-x-ebm-02-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vck190-revA-x-ebm-03-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vck190-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vck5000-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vek280-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vek280-revB.dts
patching file arch/arm64/boot/dts/xilinx/versal-vhk158-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vmk180-rev1.1-x-ebm-01-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vmk180-rev1.1-x-ebm-02-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vmk180-rev1.1-x-ebm-03-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vmk180-rev1.1.dts
patching file arch/arm64/boot/dts/xilinx/versal-vmk180-revA-x-ebm-01-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vmk180-revA-x-ebm-02-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vmk180-revA-x-ebm-03-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vmk180-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vp-x-a2785-00-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vpk120-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-vpk120-revB.dts
patching file arch/arm64/boot/dts/xilinx/versal-vpk180-revA.dts
patching file arch/arm64/boot/dts/xilinx/versal-x-ebm-01-revA.dtsi
patching file arch/arm64/boot/dts/xilinx/versal-x-ebm-01-revA.dtso
patching file arch/arm64/boot/dts/xilinx/versal-x-ebm-02-revA.dtsi
patching file arch/arm64/boot/dts/xilinx/versal-x-ebm-02-revA.dtso
patching file arch/arm64/boot/dts/xilinx/versal-x-ebm-03-revA.dtsi
patching file arch/arm64/boot/dts/xilinx/versal-x-ebm-03-revA.dtso
patching file arch/arm64/boot/dts/xilinx/versal.dtsi
patching file arch/arm64/boot/dts/xilinx/x-prc-07-i3c-revA.dtso
patching file arch/arm64/boot/dts/xilinx/x-prc-07-revA.dtso
patching file arch/arm64/boot/dts/xilinx/x-prc-08-revA.dtso
patching file arch/arm64/boot/dts/xilinx/x-prc-09-i3c-revA.dtso
patching file arch/arm64/boot/dts/xilinx/x-prc-09-revA.dtso
patching file arch/arm64/boot/dts/xilinx/zynqmp-a2197-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-clk-ccf.dtsi
patching file arch/arm64/boot/dts/xilinx/zynqmp-dlc21-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-e-a2197-00-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-e-a2197-00-revB.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-g-a2197-00-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-m-a2197-01-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-m-a2197-02-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-m-a2197-03-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-p-a2197-00-revA-x-prc-01-revA.dtso
patching file arch/arm64/boot/dts/xilinx/zynqmp-p-a2197-00-revA-x-prc-02-revA.dtso
patching file arch/arm64/boot/dts/xilinx/zynqmp-p-a2197-00-revA-x-prc-03-revA.dtso
patching file arch/arm64/boot/dts/xilinx/zynqmp-p-a2197-00-revA-x-prc-04-revA.dtso
patching file arch/arm64/boot/dts/xilinx/zynqmp-p-a2197-00-revA-x-prc-05-revA.dtso
patching file arch/arm64/boot/dts/xilinx/zynqmp-p-a2197-00-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-sc-revB.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-sc-revC.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-sc-vek280-revA.dtso
patching file arch/arm64/boot/dts/xilinx/zynqmp-sc-vek280-revB.dtso
patching file arch/arm64/boot/dts/xilinx/zynqmp-sc-vhk158-revA.dtso
patching file arch/arm64/boot/dts/xilinx/zynqmp-sc-vm-p-m1369-00-revA.dtso
patching file arch/arm64/boot/dts/xilinx/zynqmp-sc-vn-p-b2197-00-revA.dtso
patching file arch/arm64/boot/dts/xilinx/zynqmp-sc-vpk120-revB.dtso
patching file arch/arm64/boot/dts/xilinx/zynqmp-sc-vpk180-revA.dtso
patching file arch/arm64/boot/dts/xilinx/zynqmp-sc-vpk180-revB.dtso
patching file arch/arm64/boot/dts/xilinx/zynqmp-sck-kd-g-revA.dtso
patching file arch/arm64/boot/dts/xilinx/zynqmp-sck-kr-g-revA.dtso
patching file arch/arm64/boot/dts/xilinx/zynqmp-sck-kr-g-revB.dtso
patching file arch/arm64/boot/dts/xilinx/zynqmp-sck-kv-g-revA.dtso
patching file arch/arm64/boot/dts/xilinx/zynqmp-sck-kv-g-revB.dtso
patching file arch/arm64/boot/dts/xilinx/zynqmp-sm-k24-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-sm-k26-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-smk-k24-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-vp-x-a2785-00-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-vpk120-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-zc1232-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-zc1254-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-zc1751-xm015-dc1.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-zc1751-xm016-dc2.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-zc1751-xm017-dc3.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-zc1751-xm018-dc4.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-zcu100-revC.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-zcu102-rev1.0.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-zcu102-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-zcu104-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-zcu104-revC.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-zcu106-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-zcu111-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-zcu1275-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-zcu1275-revB.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-zcu1285-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-zcu208-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-zcu216-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-zcu670-revA.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp-zcu670-revB.dts
patching file arch/arm64/boot/dts/xilinx/zynqmp.dtsi
patching file include/dt-bindings/clock/xlnx-versal-net-clk.h
patching file include/dt-bindings/power/xlnx-versal-net-power.h
patching file include/dt-bindings/power/xlnx-versal-power.h
patching file include/dt-bindings/power/xlnx-versal-regnode.h
patching file include/dt-bindings/reset/xlnx-versal-net-resets.h
git add --all
git commit -m '[patch] 022_arch-arm64-boot-dts.patch'
[linux-6.12.117-xlnx-v2025.1-1 32682af78] [patch] 022_arch-arm64-boot-dts.patch
 114 files changed, 19966 insertions(+), 148 deletions(-)
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-clk.dtsi
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-emb-plus-ve2302-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-net-clk-ccf.dtsi
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-net-clk.dtsi
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-net-vn-p-b2197-00-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-net-vn-x-b2197-01-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-net.dtsi
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-v350-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vc-p-a2197-00-revA-x-prc-01-revA-ospi.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vc-p-a2197-00-revA-x-prc-01-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vc-p-a2197-00-revA-x-prc-02-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vc-p-a2197-00-revA-x-prc-03-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vc-p-a2197-00-revA-x-prc-04-revA-ospi.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vc-p-a2197-00-revA-x-prc-04-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vc-p-a2197-00-revA-x-prc-05-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vc-p-a2197-00-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vck190-rev1.1-x-ebm-01-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vck190-rev1.1-x-ebm-02-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vck190-rev1.1-x-ebm-03-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vck190-rev1.1.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vck190-revA-x-ebm-01-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vck190-revA-x-ebm-02-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vck190-revA-x-ebm-03-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vck190-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vck5000-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vek280-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vek280-revB.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vhk158-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vmk180-rev1.1-x-ebm-01-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vmk180-rev1.1-x-ebm-02-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vmk180-rev1.1-x-ebm-03-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vmk180-rev1.1.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vmk180-revA-x-ebm-01-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vmk180-revA-x-ebm-02-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vmk180-revA-x-ebm-03-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vmk180-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vp-x-a2785-00-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vpk120-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vpk120-revB.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-vpk180-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-x-ebm-01-revA.dtsi
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-x-ebm-01-revA.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-x-ebm-02-revA.dtsi
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-x-ebm-02-revA.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-x-ebm-03-revA.dtsi
 create mode 100644 arch/arm64/boot/dts/xilinx/versal-x-ebm-03-revA.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/versal.dtsi
 create mode 100644 arch/arm64/boot/dts/xilinx/x-prc-07-i3c-revA.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/x-prc-07-revA.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/x-prc-08-revA.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/x-prc-09-i3c-revA.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/x-prc-09-revA.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-a2197-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-dlc21-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-e-a2197-00-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-e-a2197-00-revB.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-g-a2197-00-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-m-a2197-01-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-m-a2197-02-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-m-a2197-03-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-p-a2197-00-revA-x-prc-01-revA.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-p-a2197-00-revA-x-prc-02-revA.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-p-a2197-00-revA-x-prc-03-revA.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-p-a2197-00-revA-x-prc-04-revA.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-p-a2197-00-revA-x-prc-05-revA.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-p-a2197-00-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-sc-revB.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-sc-revC.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-sc-vek280-revA.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-sc-vek280-revB.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-sc-vhk158-revA.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-sc-vm-p-m1369-00-revA.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-sc-vn-p-b2197-00-revA.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-sc-vpk120-revB.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-sc-vpk180-revA.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-sc-vpk180-revB.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-sck-kd-g-revA.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-sck-kr-g-revA.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-sck-kr-g-revB.dtso
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-sm-k24-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-smk-k24-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-vp-x-a2785-00-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-vpk120-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-zcu1275-revB.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-zcu1285-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-zcu208-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-zcu216-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-zcu670-revA.dts
 create mode 100644 arch/arm64/boot/dts/xilinx/zynqmp-zcu670-revB.dts
 create mode 100644 include/dt-bindings/clock/xlnx-versal-net-clk.h
 create mode 100644 include/dt-bindings/power/xlnx-versal-net-power.h
 create mode 100644 include/dt-bindings/power/xlnx-versal-power.h
 create mode 100644 include/dt-bindings/power/xlnx-versal-regnode.h
 create mode 100644 include/dt-bindings/reset/xlnx-versal-net-resets.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/022_arch-arm64-boot-dts.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/030_arch-microblaze.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/030_arch-microblaze.patch
patching file arch/microblaze/configs/mmu_defconfig
patching file arch/microblaze/include/asm/sections.h
patching file arch/microblaze/kernel/head.S
patching file arch/microblaze/kernel/setup.c
patching file arch/microblaze/kernel/vmlinux.lds.S
patching file arch/microblaze/mm/init.c
git add --all
git commit -m '[patch] 030_arch-microblaze.patch'
[linux-6.12.117-xlnx-v2025.1-1 04abe39c7] [patch] 030_arch-microblaze.patch
 6 files changed, 22 insertions(+), 11 deletions(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/030_arch-microblaze.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/100_kernel-irq.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/100_kernel-irq.patch
patching file kernel/irq/handle.c
git add --all
git commit -m '[patch] 100_kernel-irq.patch'
[linux-6.12.117-xlnx-v2025.1-1 3eaef931b] [patch] 100_kernel-irq.patch
 1 file changed, 4 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/100_kernel-irq.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/101_net-ipv4.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/101_net-ipv4.patch
patching file net/ipv4/af_inet.c
Hunk #2 succeeded at 1969 (offset 3 lines).
git add --all
git commit -m '[patch] 101_net-ipv4.patch'
[linux-6.12.117-xlnx-v2025.1-1 f09a8d0c0] [patch] 101_net-ipv4.patch
 2 files changed, 2086 insertions(+)
 create mode 100644 net/ipv4/af_inet.c.orig
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/101_net-ipv4.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/102_crypto.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/102_crypto.patch
patching file crypto/ecdsa.c
git add --all
git commit -m '[patch] 102_crypto.patch'
[linux-6.12.117-xlnx-v2025.1-1 23f4bec81] [patch] 102_crypto.patch
 1 file changed, 4 insertions(+), 8 deletions(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/102_crypto.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/202_drivers-clk.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/202_drivers-clk.patch
patching file Documentation/devicetree/bindings/clock/idt,idt8t49n24x.txt
patching file Documentation/devicetree/bindings/clock/renesas,proxo.yaml
patching file Documentation/devicetree/bindings/clock/silabs,si5324.txt
patching file Documentation/devicetree/bindings/clock/xlnx,fclk.yaml
patching file Documentation/devicetree/bindings/clock/xlnx,vcu.yaml
patching file Documentation/devicetree/bindings/clock/xlnx,versal-clk.yaml
patching file Documentation/devicetree/bindings/soc/xilinx/xlnx,vcu.txt
patching file drivers/clk/Kconfig
patching file drivers/clk/Makefile
patching file drivers/clk/clk-proxo.c
patching file drivers/clk/clk-si5324.c
patching file drivers/clk/clk-si5324.h
patching file drivers/clk/idt/Makefile
patching file drivers/clk/idt/clk-idt8t49n24x-core.c
patching file drivers/clk/idt/clk-idt8t49n24x-core.h
patching file drivers/clk/idt/clk-idt8t49n24x-debugfs.c
patching file drivers/clk/idt/clk-idt8t49n24x-debugfs.h
patching file drivers/clk/idt/clk-idt8t49n24x.c
patching file drivers/clk/si5324.h
patching file drivers/clk/si5324drv.c
patching file drivers/clk/si5324drv.h
patching file drivers/clk/xilinx/clk-xlnx-clock-wizard.c
patching file drivers/clk/xilinx/xlnx_vcu.c
patching file drivers/clk/zynqmp/clkc.c
git add --all
git commit -m '[patch] 202_drivers-clk.patch'
[linux-6.12.117-xlnx-v2025.1-1 ba54726f0] [patch] 202_drivers-clk.patch
 24 files changed, 5304 insertions(+), 261 deletions(-)
 create mode 100644 Documentation/devicetree/bindings/clock/idt,idt8t49n24x.txt
 create mode 100644 Documentation/devicetree/bindings/clock/renesas,proxo.yaml
 create mode 100644 Documentation/devicetree/bindings/clock/silabs,si5324.txt
 create mode 100644 Documentation/devicetree/bindings/clock/xlnx,fclk.yaml
 create mode 100644 Documentation/devicetree/bindings/clock/xlnx,vcu.yaml
 delete mode 100644 Documentation/devicetree/bindings/soc/xilinx/xlnx,vcu.txt
 create mode 100644 drivers/clk/clk-proxo.c
 create mode 100644 drivers/clk/clk-si5324.c
 create mode 100644 drivers/clk/clk-si5324.h
 create mode 100644 drivers/clk/idt/Makefile
 create mode 100644 drivers/clk/idt/clk-idt8t49n24x-core.c
 create mode 100644 drivers/clk/idt/clk-idt8t49n24x-core.h
 create mode 100644 drivers/clk/idt/clk-idt8t49n24x-debugfs.c
 create mode 100644 drivers/clk/idt/clk-idt8t49n24x-debugfs.h
 create mode 100644 drivers/clk/idt/clk-idt8t49n24x.c
 create mode 100644 drivers/clk/si5324.h
 create mode 100644 drivers/clk/si5324drv.c
 create mode 100644 drivers/clk/si5324drv.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/202_drivers-clk.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/203_drivers-clocksource.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/203_drivers-clocksource.patch
patching file drivers/clocksource/timer-cadence-ttc.c
git add --all
git commit -m '[patch] 203_drivers-clocksource.patch'
[linux-6.12.117-xlnx-v2025.1-1 082f7ef01] [patch] 203_drivers-clocksource.patch
 1 file changed, 7 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/203_drivers-clocksource.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/204_drivers-crypto.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/204_drivers-crypto.patch
patching file Documentation/devicetree/bindings/crypto/xlnx,zynqmp-aes.yaml
patching file drivers/crypto/Kconfig
patching file drivers/crypto/xilinx/Makefile
patching file drivers/crypto/xilinx/xilinx-ecdsa.c
patching file drivers/crypto/xilinx/xilinx-rsa.c
patching file drivers/crypto/xilinx/xilinx_ecdsasig.asn1
patching file drivers/crypto/xilinx/zynqmp-aes-gcm.c
patching file drivers/crypto/xilinx/zynqmp-rsa.c
patching file drivers/crypto/xilinx/zynqmp-sha.c
patching file include/crypto/ecdsa.h
git add --all
git commit -m '[patch] 204_drivers-crypto.patch'
[linux-6.12.117-xlnx-v2025.1-1 46739b89c] [patch] 204_drivers-crypto.patch
 10 files changed, 2385 insertions(+), 258 deletions(-)
 create mode 100644 drivers/crypto/xilinx/xilinx-ecdsa.c
 create mode 100644 drivers/crypto/xilinx/xilinx-rsa.c
 create mode 100644 drivers/crypto/xilinx/xilinx_ecdsasig.asn1
 create mode 100644 drivers/crypto/xilinx/zynqmp-rsa.c
 create mode 100644 include/crypto/ecdsa.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/204_drivers-crypto.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/205_drivers-dma.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/205_drivers-dma.patch
patching file Documentation/devicetree/bindings/dma/xilinx/amd,mmi-dcdma-1.0.yaml
patching file Documentation/devicetree/bindings/dma/xilinx/xlnx,axi-dma-test.yaml
patching file Documentation/devicetree/bindings/dma/xilinx/xlnx,axi-frmbuf.yaml
patching file Documentation/devicetree/bindings/dma/xilinx/xlnx,axi-vdma-test.yaml
patching file drivers/dma/Kconfig
patching file drivers/dma/xilinx/Makefile
patching file drivers/dma/xilinx/axidmatest.c
patching file drivers/dma/xilinx/mmi_dcdma.c
patching file drivers/dma/xilinx/vdmatest.c
patching file drivers/dma/xilinx/xilinx_frmbuf.c
patching file drivers/dma/xilinx/zynqmp_dma.c
patching file include/linux/dma/xilinx_frmbuf.h
git add --all
git commit -m '[patch] 205_drivers-dma.patch'
[linux-6.12.117-xlnx-v2025.1-1 f2eafa9fb] [patch] 205_drivers-dma.patch
 12 files changed, 5268 insertions(+)
 create mode 100644 Documentation/devicetree/bindings/dma/xilinx/amd,mmi-dcdma-1.0.yaml
 create mode 100644 Documentation/devicetree/bindings/dma/xilinx/xlnx,axi-dma-test.yaml
 create mode 100644 Documentation/devicetree/bindings/dma/xilinx/xlnx,axi-frmbuf.yaml
 create mode 100644 Documentation/devicetree/bindings/dma/xilinx/xlnx,axi-vdma-test.yaml
 create mode 100644 drivers/dma/xilinx/axidmatest.c
 create mode 100644 drivers/dma/xilinx/mmi_dcdma.c
 create mode 100644 drivers/dma/xilinx/vdmatest.c
 create mode 100644 drivers/dma/xilinx/xilinx_frmbuf.c
 create mode 100644 include/linux/dma/xilinx_frmbuf.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/205_drivers-dma.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/206_drivers-edac.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/206_drivers-edac.patch
patching file Documentation/ABI/testing/sysfs-driver-xilsem-edac
patching file Documentation/devicetree/bindings/edac/xlnx,versal-xilsem-edac.yaml
patching file drivers/edac/Kconfig
patching file drivers/edac/Makefile
patching file drivers/edac/versal_edac.c
patching file drivers/edac/xilinx_xilsem_edac.c
git add --all
git commit -m '[patch] 206_drivers-edac.patch'
[linux-6.12.117-xlnx-v2025.1-1 4031294dd] [patch] 206_drivers-edac.patch
 6 files changed, 1671 insertions(+), 11 deletions(-)
 create mode 100644 Documentation/ABI/testing/sysfs-driver-xilsem-edac
 create mode 100644 Documentation/devicetree/bindings/edac/xlnx,versal-xilsem-edac.yaml
 create mode 100644 drivers/edac/xilinx_xilsem_edac.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/206_drivers-edac.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/207_drivers-firmware.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/207_drivers-firmware.patch
patching file Documentation/ABI/stable/sysfs-driver-firmware-zynqmp
patching file Documentation/devicetree/bindings/firmware/xilinx/xlnx,zynqmp-firmware.yaml
patching file drivers/firmware/xilinx/Kconfig
patching file drivers/firmware/xilinx/Makefile
patching file drivers/firmware/xilinx/zynqmp-core.c
patching file drivers/firmware/xilinx/zynqmp-crypto.c
patching file drivers/firmware/xilinx/zynqmp-debug.c
patching file drivers/firmware/xilinx/zynqmp-fpga.c
patching file drivers/firmware/xilinx/zynqmp-nvm.c
patching file drivers/firmware/xilinx/zynqmp-pdi.c
patching file drivers/firmware/xilinx/zynqmp-pm.c (renamed from drivers/firmware/xilinx/zynqmp.c)
patching file drivers/firmware/xilinx/zynqmp-secure.c
patching file drivers/firmware/xilinx/zynqmp-sem.c
patching file include/linux/firmware/amd-versal2-error-events.h
patching file include/linux/firmware/xlnx-versal-error-events.h
patching file include/linux/firmware/xlnx-versal-net-error-events.h
patching file include/linux/firmware/xlnx-zynqmp-fpga.h
patching file include/linux/firmware/xlnx-zynqmp-nvm.h
patching file include/linux/firmware/xlnx-zynqmp-pdi.h
patching file include/linux/firmware/xlnx-zynqmp-secure.h
patching file include/linux/firmware/xlnx-zynqmp-sem.h
patching file include/linux/firmware/xlnx-zynqmp.h
git add --all
git commit -m '[patch] 207_drivers-firmware.patch'
[linux-6.12.117-xlnx-v2025.1-1 15f7cacea] [patch] 207_drivers-firmware.patch
 22 files changed, 6774 insertions(+), 741 deletions(-)
 create mode 100644 drivers/firmware/xilinx/zynqmp-core.c
 create mode 100644 drivers/firmware/xilinx/zynqmp-crypto.c
 create mode 100644 drivers/firmware/xilinx/zynqmp-fpga.c
 create mode 100644 drivers/firmware/xilinx/zynqmp-nvm.c
 create mode 100644 drivers/firmware/xilinx/zynqmp-pdi.c
 rename drivers/firmware/xilinx/{zynqmp.c => zynqmp-pm.c} (68%)
 create mode 100644 drivers/firmware/xilinx/zynqmp-secure.c
 create mode 100644 drivers/firmware/xilinx/zynqmp-sem.c
 create mode 100644 include/linux/firmware/amd-versal2-error-events.h
 create mode 100644 include/linux/firmware/xlnx-versal-error-events.h
 create mode 100644 include/linux/firmware/xlnx-versal-net-error-events.h
 create mode 100644 include/linux/firmware/xlnx-zynqmp-fpga.h
 create mode 100644 include/linux/firmware/xlnx-zynqmp-nvm.h
 create mode 100644 include/linux/firmware/xlnx-zynqmp-pdi.h
 create mode 100644 include/linux/firmware/xlnx-zynqmp-secure.h
 create mode 100644 include/linux/firmware/xlnx-zynqmp-sem.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/207_drivers-firmware.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/208_drivers-fpga.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/208_drivers-fpga.patch
patching file Documentation/ABI/testing/sysfs-class-fpga-bridge
patching file Documentation/devicetree/bindings/fpga/fpga-region.yaml
patching file Documentation/devicetree/bindings/fpga/xlnx,afi-fpga.txt
patching file Documentation/devicetree/bindings/fpga/xlnx,zynq-afi-fpga.yaml
patching file drivers/fpga/Kconfig
patching file drivers/fpga/Makefile
patching file drivers/fpga/fpga-bridge.c
patching file drivers/fpga/fpga-mgr.c
patching file drivers/fpga/of-fpga-region.c
patching file drivers/fpga/versal-fpga.c
patching file drivers/fpga/xilinx-afi.c
patching file drivers/fpga/zynq-afi.c
patching file drivers/fpga/zynqmp-fpga.c
patching file include/linux/fpga/fpga-mgr.h
git add --all
git commit -m '[patch] 208_drivers-fpga.patch'
[linux-6.12.117-xlnx-v2025.1-1 1917c0417] [patch] 208_drivers-fpga.patch
 14 files changed, 982 insertions(+), 6 deletions(-)
 create mode 100644 Documentation/devicetree/bindings/fpga/xlnx,afi-fpga.txt
 create mode 100644 Documentation/devicetree/bindings/fpga/xlnx,zynq-afi-fpga.yaml
 create mode 100644 drivers/fpga/xilinx-afi.c
 create mode 100644 drivers/fpga/zynq-afi.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/208_drivers-fpga.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/210_drivers-gpu-drm.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/210_drivers-gpu-drm.patch
patching file Documentation/devicetree/bindings/display/xlnx/amd,mmi-dc.yaml
patching file Documentation/devicetree/bindings/display/xlnx/bridge.txt
patching file Documentation/devicetree/bindings/display/xlnx/xlnx,dp-tx.yaml
patching file Documentation/devicetree/bindings/display/xlnx/xlnx,dsi.txt
patching file Documentation/devicetree/bindings/display/xlnx/xlnx,mixer.txt
patching file Documentation/devicetree/bindings/display/xlnx/xlnx,pl-disp.txt
patching file Documentation/devicetree/bindings/display/xlnx/xlnx,sdi-tx.yaml
patching file Documentation/devicetree/bindings/display/xlnx/xlnx,v-hdmi-txss1.yaml
patching file Documentation/devicetree/bindings/display/xlnx/xlnx,vpss-csc.yaml
patching file Documentation/devicetree/bindings/display/xlnx/xlnx,vpss-scaler.yaml
patching file Documentation/devicetree/bindings/display/xlnx/xlnx,vtc.txt
patching file Documentation/devicetree/bindings/display/xlnx/xlnx,zynqmp-dpsub.yaml
patching file Documentation/gpu/drivers.rst
patching file Documentation/gpu/zynqmp.rst
patching file drivers/gpu/drm/display/drm_hdmi_helper.c
patching file drivers/gpu/drm/drm_atomic_state_helper.c
patching file drivers/gpu/drm/drm_atomic_uapi.c
patching file drivers/gpu/drm/drm_connector.c
patching file drivers/gpu/drm/drm_edid.c
patching file drivers/gpu/drm/drm_fb_dma_helper.c
patching file drivers/gpu/drm/drm_fourcc.c
patching file drivers/gpu/drm/drm_framebuffer.c
patching file drivers/gpu/drm/panel/panel-simple.c
Hunk #1 succeeded at 5194 (offset 3 lines).
Hunk #2 succeeded at 5399 (offset 3 lines).
patching file drivers/gpu/drm/xlnx/Kconfig
patching file drivers/gpu/drm/xlnx/Makefile
patching file drivers/gpu/drm/xlnx/hdcp/Makefile
patching file drivers/gpu/drm/xlnx/hdcp/xhdcp1x_tx.c
patching file drivers/gpu/drm/xlnx/hdcp/xhdcp1x_tx.h
patching file drivers/gpu/drm/xlnx/hdcp/xhdcp2x_tx.c
patching file drivers/gpu/drm/xlnx/hdcp/xhdcp2x_tx.h
patching file drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp1x_keymngt.c
patching file drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp1x_tx.c
patching file drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp1x_tx.h
patching file drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp2x_crypt.c
patching file drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp2x_tx.c
patching file drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp2x_tx.h
patching file drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp_sha1.c
patching file drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp_sha1.h
patching file drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp_tx.c
patching file drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp_tx.h
patching file drivers/gpu/drm/xlnx/mmi_dc.c
patching file drivers/gpu/drm/xlnx/mmi_dc.h
patching file drivers/gpu/drm/xlnx/mmi_dc_kms.c
patching file drivers/gpu/drm/xlnx/mmi_dc_plane.c
patching file drivers/gpu/drm/xlnx/xlnx_bridge.c
patching file drivers/gpu/drm/xlnx/xlnx_bridge.h
patching file drivers/gpu/drm/xlnx/xlnx_crtc.c
patching file drivers/gpu/drm/xlnx/xlnx_crtc.h
patching file drivers/gpu/drm/xlnx/xlnx_csc.c
patching file drivers/gpu/drm/xlnx/xlnx_dptx.c
patching file drivers/gpu/drm/xlnx/xlnx_drv.c
patching file drivers/gpu/drm/xlnx/xlnx_drv.h
patching file drivers/gpu/drm/xlnx/xlnx_dsi.c
patching file drivers/gpu/drm/xlnx/xlnx_fb.c
patching file drivers/gpu/drm/xlnx/xlnx_fb.h
patching file drivers/gpu/drm/xlnx/xlnx_gem.c
patching file drivers/gpu/drm/xlnx/xlnx_gem.h
patching file drivers/gpu/drm/xlnx/xlnx_hdmi.c
patching file drivers/gpu/drm/xlnx/xlnx_mixer.c
patching file drivers/gpu/drm/xlnx/xlnx_pl_disp.c
patching file drivers/gpu/drm/xlnx/xlnx_scaler.c
patching file drivers/gpu/drm/xlnx/xlnx_sdi.c
patching file drivers/gpu/drm/xlnx/xlnx_sdi_modes.h
patching file drivers/gpu/drm/xlnx/xlnx_sdi_timing.c
patching file drivers/gpu/drm/xlnx/xlnx_sdi_timing.h
patching file drivers/gpu/drm/xlnx/xlnx_vtc.c
patching file drivers/gpu/drm/xlnx/zynqmp_disp.c
patching file drivers/gpu/drm/xlnx/zynqmp_disp.h
patching file drivers/gpu/drm/xlnx/zynqmp_disp_regs.h
patching file drivers/gpu/drm/xlnx/zynqmp_dp.c
patching file drivers/gpu/drm/xlnx/zynqmp_dp.h
patching file drivers/gpu/drm/xlnx/zynqmp_dp_audio.c
patching file drivers/gpu/drm/xlnx/zynqmp_dpsub.c
patching file drivers/gpu/drm/xlnx/zynqmp_dpsub.h
patching file drivers/gpu/drm/xlnx/zynqmp_kms.c
patching file include/drm/display/drm_dp.h
patching file include/drm/display/drm_hdmi_helper.h
patching file include/drm/drm_connector.h
patching file include/drm/drm_edid.h
patching file include/drm/drm_fourcc.h
patching file include/drm/drm_mode_config.h
patching file include/dt-bindings/drm/mipi-dsi.h
patching file include/uapi/drm/drm_fourcc.h
patching file include/uapi/drm/drm_mode.h
git add --all
git commit -m '[patch] 210_drivers-gpu-drm.patch'
[linux-6.12.117-xlnx-v2025.1-1 74690b795] [patch] 210_drivers-gpu-drm.patch
 85 files changed, 38115 insertions(+), 168 deletions(-)
 create mode 100644 Documentation/devicetree/bindings/display/xlnx/amd,mmi-dc.yaml
 create mode 100644 Documentation/devicetree/bindings/display/xlnx/bridge.txt
 create mode 100644 Documentation/devicetree/bindings/display/xlnx/xlnx,dp-tx.yaml
 create mode 100644 Documentation/devicetree/bindings/display/xlnx/xlnx,dsi.txt
 create mode 100644 Documentation/devicetree/bindings/display/xlnx/xlnx,mixer.txt
 create mode 100644 Documentation/devicetree/bindings/display/xlnx/xlnx,pl-disp.txt
 create mode 100644 Documentation/devicetree/bindings/display/xlnx/xlnx,sdi-tx.yaml
 create mode 100644 Documentation/devicetree/bindings/display/xlnx/xlnx,v-hdmi-txss1.yaml
 create mode 100644 Documentation/devicetree/bindings/display/xlnx/xlnx,vpss-csc.yaml
 create mode 100644 Documentation/devicetree/bindings/display/xlnx/xlnx,vpss-scaler.yaml
 create mode 100644 Documentation/devicetree/bindings/display/xlnx/xlnx,vtc.txt
 create mode 100644 Documentation/gpu/zynqmp.rst
 create mode 100644 drivers/gpu/drm/panel/panel-simple.c.orig
 create mode 100644 drivers/gpu/drm/xlnx/hdcp/Makefile
 create mode 100644 drivers/gpu/drm/xlnx/hdcp/xhdcp1x_tx.c
 create mode 100644 drivers/gpu/drm/xlnx/hdcp/xhdcp1x_tx.h
 create mode 100644 drivers/gpu/drm/xlnx/hdcp/xhdcp2x_tx.c
 create mode 100644 drivers/gpu/drm/xlnx/hdcp/xhdcp2x_tx.h
 create mode 100644 drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp1x_keymngt.c
 create mode 100644 drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp1x_tx.c
 create mode 100644 drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp1x_tx.h
 create mode 100644 drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp2x_crypt.c
 create mode 100644 drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp2x_tx.c
 create mode 100644 drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp2x_tx.h
 create mode 100644 drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp_sha1.c
 create mode 100644 drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp_sha1.h
 create mode 100644 drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp_tx.c
 create mode 100644 drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp_tx.h
 create mode 100644 drivers/gpu/drm/xlnx/mmi_dc.c
 create mode 100644 drivers/gpu/drm/xlnx/mmi_dc.h
 create mode 100644 drivers/gpu/drm/xlnx/mmi_dc_kms.c
 create mode 100644 drivers/gpu/drm/xlnx/mmi_dc_plane.c
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_bridge.c
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_bridge.h
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_crtc.c
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_crtc.h
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_csc.c
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_dptx.c
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_drv.c
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_drv.h
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_dsi.c
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_fb.c
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_fb.h
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_gem.c
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_gem.h
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_hdmi.c
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_mixer.c
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_pl_disp.c
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_scaler.c
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_sdi.c
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_sdi_modes.h
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_sdi_timing.c
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_sdi_timing.h
 create mode 100644 drivers/gpu/drm/xlnx/xlnx_vtc.c
 create mode 100644 drivers/gpu/drm/xlnx/zynqmp_dp_audio.c
 create mode 100644 include/dt-bindings/drm/mipi-dsi.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/210_drivers-gpu-drm.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/211_drivers-hwmon.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/211_drivers-hwmon.patch
patching file Documentation/devicetree/bindings/hwmon/pmbus/ti,ucd90320.yaml
git add --all
git commit -m '[patch] 211_drivers-hwmon.patch'
[linux-6.12.117-xlnx-v2025.1-1 23dea2433] [patch] 211_drivers-hwmon.patch
 1 file changed, 9 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/211_drivers-hwmon.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/212_drivers-i2c.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/212_drivers-i2c.patch
patching file drivers/i2c/busses/i2c-cadence.c
patching file drivers/i2c/busses/i2c-xiic.c
patching file drivers/i2c/i2c-atr.c
patching file include/linux/i2c-atr.h
git add --all
git commit -m '[patch] 212_drivers-i2c.patch'
[linux-6.12.117-xlnx-v2025.1-1 4a473a081] [patch] 212_drivers-i2c.patch
 4 files changed, 967 insertions(+), 334 deletions(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/212_drivers-i2c.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/213_drivers-i3c.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/213_drivers-i3c.patch
patching file Documentation/devicetree/bindings/i3c/snps,dw-i3c-master.yaml
git add --all
git commit -m '[patch] 213_drivers-i3c.patch'
[linux-6.12.117-xlnx-v2025.1-1 3b2446d53] [patch] 213_drivers-i3c.patch
 1 file changed, 3 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/213_drivers-i3c.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/214_drivers-iio.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/214_drivers-iio.patch
patching file Documentation/devicetree/bindings/iio/adc/xlnx,versal-sysmon.yaml
patching file drivers/iio/adc/Kconfig
patching file drivers/iio/adc/Makefile
patching file drivers/iio/adc/ina260-adc.c
patching file drivers/iio/adc/versal-sysmon-core.c
patching file drivers/iio/adc/versal-sysmon-i2c.c
patching file drivers/iio/adc/versal-sysmon.c
patching file drivers/iio/adc/versal-sysmon.h
patching file drivers/iio/adc/xilinx-ams.c
patching file drivers/iio/adc/xilinx-xadc-core.c
patching file include/linux/iio/adc/versal-sysmon-events.h
git add --all
git commit -m '[patch] 214_drivers-iio.patch'
[linux-6.12.117-xlnx-v2025.1-1 b6e3e5c32] [patch] 214_drivers-iio.patch
 11 files changed, 3051 insertions(+), 38 deletions(-)
 create mode 100644 Documentation/devicetree/bindings/iio/adc/xlnx,versal-sysmon.yaml
 create mode 100644 drivers/iio/adc/ina260-adc.c
 create mode 100644 drivers/iio/adc/versal-sysmon-core.c
 create mode 100644 drivers/iio/adc/versal-sysmon-i2c.c
 create mode 100644 drivers/iio/adc/versal-sysmon.c
 create mode 100644 drivers/iio/adc/versal-sysmon.h
 create mode 100644 include/linux/iio/adc/versal-sysmon-events.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/214_drivers-iio.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/216_drivers-irqchip.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/216_drivers-irqchip.patch
patching file Documentation/devicetree/bindings/interrupt-controller/xilinx,intc.txt
patching file drivers/irqchip/Kconfig
patching file drivers/irqchip/irq-xilinx-intc.c
patching file drivers/irqchip/irqchip.c
patching file include/linux/irq.h
patching file include/linux/irqchip.h
patching file include/linux/of_irq.h
git add --all
git commit -m '[patch] 216_drivers-irqchip.patch'
[linux-6.12.117-xlnx-v2025.1-1 371297617] [patch] 216_drivers-irqchip.patch
 7 files changed, 286 insertions(+), 10 deletions(-)
 create mode 100644 Documentation/devicetree/bindings/interrupt-controller/xilinx,intc.txt
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/216_drivers-irqchip.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/217_drivers-mailbox.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/217_drivers-mailbox.patch
patching file Documentation/devicetree/bindings/mailbox/xlnx,zynqmp-ipi-mailbox.yaml
patching file drivers/mailbox/zynqmp-ipi-mailbox.c
git add --all
git commit -m '[patch] 217_drivers-mailbox.patch'
[linux-6.12.117-xlnx-v2025.1-1 6bf8d88c3] [patch] 217_drivers-mailbox.patch
 2 files changed, 6 insertions(+), 2 deletions(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/217_drivers-mailbox.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/218_drivers-media-common.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/218_drivers-media-common.patch
patching file drivers/media/common/v4l2-tpg/v4l2-tpg-core.c
git add --all
git commit -m '[patch] 218_drivers-media-common.patch'
[linux-6.12.117-xlnx-v2025.1-1 575f2effb] [patch] 218_drivers-media-common.patch
 1 file changed, 10 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/218_drivers-media-common.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/219_drivers-media-i2c.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/219_drivers-media-i2c.patch
patching file Documentation/devicetree/bindings/media/i2c/onnn,ap1302.yaml
patching file drivers/media/i2c/Kconfig
patching file drivers/media/i2c/Makefile
patching file drivers/media/i2c/ap1302.c
patching file drivers/media/i2c/ds90ub913.c
patching file drivers/media/i2c/ds90ub953.c
patching file drivers/media/i2c/ds90ub960.c
git add --all
git commit -m '[patch] 219_drivers-media-i2c.patch'
[linux-6.12.117-xlnx-v2025.1-1 10c3f7713] [patch] 219_drivers-media-i2c.patch
 7 files changed, 3246 insertions(+), 24 deletions(-)
 create mode 100644 Documentation/devicetree/bindings/media/i2c/onnn,ap1302.yaml
 create mode 100644 drivers/media/i2c/ap1302.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/219_drivers-media-i2c.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/220_drivers-media-mc.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/220_drivers-media-mc.patch
patching file drivers/media/mc/mc-entity.c
git add --all
git commit -m '[patch] 220_drivers-media-mc.patch'
[linux-6.12.117-xlnx-v2025.1-1 74ed60dd5] [patch] 220_drivers-media-mc.patch
 1 file changed, 29 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/220_drivers-media-mc.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/221_drivers-media-platform.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/221_drivers-media-platform.patch
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,axis-broadcaster.yaml
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,axis-subsetconv.yaml
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,csi2rxss.yaml
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,isppipeline.yaml
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,mem2mem.yaml
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,sdirxss.yaml
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,v-axi4s-switch.yaml
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,v-demosaic.yaml
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,v-dprxss.yaml
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,v-gamma-lut.yaml
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,v-hdmi-rxss1.yaml
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,v-hls.yaml
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,v-multi-scaler.yaml
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,v-scd.txt
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,v-tc.txt
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,v-tc.yaml
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,v-tpg.txt
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,v-tpg.yaml
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,v-vpss-csc.yaml
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,v-vpss-scaler.yaml
patching file Documentation/devicetree/bindings/media/xilinx/xlnx,video.txt
patching file drivers/media/platform/xilinx/Kconfig
patching file drivers/media/platform/xilinx/Makefile
patching file drivers/media/platform/xilinx/xilinx-axis-broadcaster.c
patching file drivers/media/platform/xilinx/xilinx-axis-subsetconv.c
patching file drivers/media/platform/xilinx/xilinx-axis-switch.c
patching file drivers/media/platform/xilinx/xilinx-csi2rxss.c
patching file drivers/media/platform/xilinx/xilinx-demosaic.c
patching file drivers/media/platform/xilinx/xilinx-dma.c
patching file drivers/media/platform/xilinx/xilinx-dma.h
patching file drivers/media/platform/xilinx/xilinx-dprxss.c
patching file drivers/media/platform/xilinx/xilinx-gamma-coeff.h
patching file drivers/media/platform/xilinx/xilinx-gamma-correction.h
patching file drivers/media/platform/xilinx/xilinx-gamma.c
patching file drivers/media/platform/xilinx/xilinx-hdcp1x-rx.c
patching file drivers/media/platform/xilinx/xilinx-hdcp1x-rx.h
patching file drivers/media/platform/xilinx/xilinx-hdcp2x-rx-crypt.c
patching file drivers/media/platform/xilinx/xilinx-hdcp2x-rx.c
patching file drivers/media/platform/xilinx/xilinx-hdcp2x-rx.h
patching file drivers/media/platform/xilinx/xilinx-hdmirx-hw.h
patching file drivers/media/platform/xilinx/xilinx-hdmirxss.c
patching file drivers/media/platform/xilinx/xilinx-hls-common.h
patching file drivers/media/platform/xilinx/xilinx-hls.c
patching file drivers/media/platform/xilinx/xilinx-isp-params.h
patching file drivers/media/platform/xilinx/xilinx-isppipeline.c
patching file drivers/media/platform/xilinx/xilinx-m2m.c
patching file drivers/media/platform/xilinx/xilinx-multi-scaler-coeff.h
patching file drivers/media/platform/xilinx/xilinx-multi-scaler.c
patching file drivers/media/platform/xilinx/xilinx-scenechange-channel.c
patching file drivers/media/platform/xilinx/xilinx-scenechange-dma.c
patching file drivers/media/platform/xilinx/xilinx-scenechange.c
patching file drivers/media/platform/xilinx/xilinx-scenechange.h
patching file drivers/media/platform/xilinx/xilinx-sdirxss.c
patching file drivers/media/platform/xilinx/xilinx-tpg.c
patching file drivers/media/platform/xilinx/xilinx-vip.c
patching file drivers/media/platform/xilinx/xilinx-vip.h
patching file drivers/media/platform/xilinx/xilinx-vipp.c
patching file drivers/media/platform/xilinx/xilinx-vipp.h
patching file drivers/media/platform/xilinx/xilinx-vpss-csc.c
patching file drivers/media/platform/xilinx/xilinx-vpss-scaler.c
patching file drivers/media/platform/xilinx/xilinx-vtc.c
patching file drivers/media/platform/xilinx/xilinx-vtc.h
patching file include/dt-bindings/media/xilinx-vip.h
git add --all
git commit -m '[patch] 221_drivers-media-platform.patch'
[linux-6.12.117-xlnx-v2025.1-1 741a90bf4] [patch] 221_drivers-media-platform.patch
 63 files changed, 41638 insertions(+), 411 deletions(-)
 create mode 100644 Documentation/devicetree/bindings/media/xilinx/xlnx,axis-broadcaster.yaml
 create mode 100644 Documentation/devicetree/bindings/media/xilinx/xlnx,axis-subsetconv.yaml
 create mode 100644 Documentation/devicetree/bindings/media/xilinx/xlnx,isppipeline.yaml
 create mode 100644 Documentation/devicetree/bindings/media/xilinx/xlnx,mem2mem.yaml
 create mode 100644 Documentation/devicetree/bindings/media/xilinx/xlnx,sdirxss.yaml
 create mode 100644 Documentation/devicetree/bindings/media/xilinx/xlnx,v-axi4s-switch.yaml
 create mode 100644 Documentation/devicetree/bindings/media/xilinx/xlnx,v-demosaic.yaml
 create mode 100644 Documentation/devicetree/bindings/media/xilinx/xlnx,v-dprxss.yaml
 create mode 100644 Documentation/devicetree/bindings/media/xilinx/xlnx,v-gamma-lut.yaml
 create mode 100644 Documentation/devicetree/bindings/media/xilinx/xlnx,v-hdmi-rxss1.yaml
 create mode 100644 Documentation/devicetree/bindings/media/xilinx/xlnx,v-hls.yaml
 create mode 100644 Documentation/devicetree/bindings/media/xilinx/xlnx,v-multi-scaler.yaml
 create mode 100644 Documentation/devicetree/bindings/media/xilinx/xlnx,v-scd.txt
 delete mode 100644 Documentation/devicetree/bindings/media/xilinx/xlnx,v-tc.txt
 create mode 100644 Documentation/devicetree/bindings/media/xilinx/xlnx,v-tc.yaml
 delete mode 100644 Documentation/devicetree/bindings/media/xilinx/xlnx,v-tpg.txt
 create mode 100644 Documentation/devicetree/bindings/media/xilinx/xlnx,v-tpg.yaml
 create mode 100644 Documentation/devicetree/bindings/media/xilinx/xlnx,v-vpss-csc.yaml
 create mode 100644 Documentation/devicetree/bindings/media/xilinx/xlnx,v-vpss-scaler.yaml
 create mode 100644 drivers/media/platform/xilinx/xilinx-axis-broadcaster.c
 create mode 100644 drivers/media/platform/xilinx/xilinx-axis-subsetconv.c
 create mode 100644 drivers/media/platform/xilinx/xilinx-axis-switch.c
 create mode 100644 drivers/media/platform/xilinx/xilinx-demosaic.c
 create mode 100644 drivers/media/platform/xilinx/xilinx-dprxss.c
 create mode 100644 drivers/media/platform/xilinx/xilinx-gamma-coeff.h
 create mode 100644 drivers/media/platform/xilinx/xilinx-gamma-correction.h
 create mode 100644 drivers/media/platform/xilinx/xilinx-gamma.c
 create mode 100644 drivers/media/platform/xilinx/xilinx-hdcp1x-rx.c
 create mode 100644 drivers/media/platform/xilinx/xilinx-hdcp1x-rx.h
 create mode 100644 drivers/media/platform/xilinx/xilinx-hdcp2x-rx-crypt.c
 create mode 100644 drivers/media/platform/xilinx/xilinx-hdcp2x-rx.c
 create mode 100644 drivers/media/platform/xilinx/xilinx-hdcp2x-rx.h
 create mode 100644 drivers/media/platform/xilinx/xilinx-hdmirx-hw.h
 create mode 100644 drivers/media/platform/xilinx/xilinx-hdmirxss.c
 create mode 100644 drivers/media/platform/xilinx/xilinx-hls-common.h
 create mode 100644 drivers/media/platform/xilinx/xilinx-hls.c
 create mode 100644 drivers/media/platform/xilinx/xilinx-isp-params.h
 create mode 100644 drivers/media/platform/xilinx/xilinx-isppipeline.c
 create mode 100644 drivers/media/platform/xilinx/xilinx-m2m.c
 create mode 100644 drivers/media/platform/xilinx/xilinx-multi-scaler-coeff.h
 create mode 100644 drivers/media/platform/xilinx/xilinx-multi-scaler.c
 create mode 100644 drivers/media/platform/xilinx/xilinx-scenechange-channel.c
 create mode 100644 drivers/media/platform/xilinx/xilinx-scenechange-dma.c
 create mode 100644 drivers/media/platform/xilinx/xilinx-scenechange.c
 create mode 100644 drivers/media/platform/xilinx/xilinx-scenechange.h
 create mode 100644 drivers/media/platform/xilinx/xilinx-sdirxss.c
 create mode 100644 drivers/media/platform/xilinx/xilinx-vpss-csc.c
 create mode 100644 drivers/media/platform/xilinx/xilinx-vpss-scaler.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/221_drivers-media-platform.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/222_drivers-media-test-drivers.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/222_drivers-media-test-drivers.patch
patching file drivers/media/test-drivers/vivid/vivid-vid-common.c
git add --all
git commit -m '[patch] 222_drivers-media-test-drivers.patch'
[linux-6.12.117-xlnx-v2025.1-1 bbba6aa1d] [patch] 222_drivers-media-test-drivers.patch
 1 file changed, 8 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/222_drivers-media-test-drivers.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/224_drivers-media-v4l2.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/224_drivers-media-v4l2.patch
patching file Documentation/userspace-api/media/v4l/biblio.rst
patching file Documentation/userspace-api/media/v4l/colorspaces-defs.rst
patching file Documentation/userspace-api/media/v4l/colorspaces-details.rst
patching file Documentation/userspace-api/media/v4l/pixfmt-yuv-planar.rst
patching file Documentation/userspace-api/media/v4l/subdev-formats.rst
patching file Documentation/userspace-api/media/v4l/vidioc-queryctrl.rst
patching file Documentation/userspace-api/media/videodev2.h.rst.exceptions
patching file drivers/media/v4l2-core/v4l2-common.c
patching file drivers/media/v4l2-core/v4l2-ioctl.c
patching file include/media/hdr-ctrls.h
patching file include/media/media-entity.h
patching file include/uapi/linux/media-bus-format.h
patching file include/uapi/linux/v4l2-mediabus.h
patching file include/uapi/linux/videodev2.h
patching file include/uapi/linux/xilinx-dprxss.h
patching file include/uapi/linux/xilinx-hdmirxss.h
patching file include/uapi/linux/xilinx-hls.h
patching file include/uapi/linux/xilinx-sdirxss.h
patching file include/uapi/linux/xilinx-v4l2-controls.h
patching file include/uapi/linux/xilinx-v4l2-events.h
patching file usr/include/Makefile
git add --all
git commit -m '[patch] 224_drivers-media-v4l2.patch'
[linux-6.12.117-xlnx-v2025.1-1 7097c181d] [patch] 224_drivers-media-v4l2.patch
 21 files changed, 1592 insertions(+), 125 deletions(-)
 create mode 100644 include/media/hdr-ctrls.h
 create mode 100644 include/uapi/linux/xilinx-dprxss.h
 create mode 100644 include/uapi/linux/xilinx-hdmirxss.h
 create mode 100644 include/uapi/linux/xilinx-hls.h
 create mode 100644 include/uapi/linux/xilinx-sdirxss.h
 create mode 100644 include/uapi/linux/xilinx-v4l2-events.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/224_drivers-media-v4l2.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/225_drivers-mfd.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/225_drivers-mfd.patch
patching file Documentation/devicetree/bindings/mfd/syscon.yaml
patching file drivers/mfd/rsmu_core.c
patching file drivers/mfd/rsmu_i2c.c
patching file include/linux/mfd/idt82p33_reg.h
patching file include/linux/mfd/idt8a340_reg.h
patching file include/linux/mfd/rsmu.h
patching file include/linux/mfd/syscon/xlnx-vcu.h
git add --all
git commit -m '[patch] 225_drivers-mfd.patch'
[linux-6.12.117-xlnx-v2025.1-1 7e751eb5a] [patch] 225_drivers-mfd.patch
 7 files changed, 470 insertions(+), 291 deletions(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/225_drivers-mfd.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/226_drivers-misc.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/226_drivers-misc.patch
patching file Documentation/devicetree/bindings/misc/xlnx,dpu.yaml
patching file Documentation/devicetree/bindings/soc/xilinx/xlnx,ai-engine.yaml
patching file drivers/misc/Kconfig
patching file drivers/misc/Makefile
patching file drivers/misc/rsmu_cdev.c
patching file drivers/misc/rsmu_cdev.h
patching file drivers/misc/rsmu_cm.c
patching file drivers/misc/rsmu_sabre.c
patching file drivers/misc/xilinx-ai-engine/Makefile
patching file drivers/misc/xilinx-ai-engine/ai-engine-aie.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-aie2ps.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-aieml.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-aperture.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-clock.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-dev-v1_0.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-dev.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-dma.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-internal.h
patching file drivers/misc/xilinx-ai-engine/ai-engine-interrupt.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-mem.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-overlay.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-part.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-pm.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-res.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-reset.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-rscmgr.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-status-dump.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-sysfs-clock.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-sysfs-core.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-sysfs-dma.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-sysfs-error.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-sysfs-event.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-sysfs-info.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-sysfs-lock.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-sysfs-status.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-sysfs-ucstatus.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-sysfs.c
patching file drivers/misc/xilinx-ai-engine/ai-engine-trace.h
patching file drivers/misc/xilinx_puf.c
patching file drivers/misc/xlnx_dpu.c
patching file drivers/misc/xlnx_dpu.h
patching file include/linux/xlnx-ai-engine.h
patching file include/uapi/linux/rsmu.h
patching file include/uapi/linux/xlnx-ai-engine.h
patching file include/uapi/misc/xilinx_puf.h
git add --all
git commit -m '[patch] 226_drivers-misc.patch'
[linux-6.12.117-xlnx-v2025.1-1 6660b1d60] [patch] 226_drivers-misc.patch
 45 files changed, 30490 insertions(+)
 create mode 100644 Documentation/devicetree/bindings/misc/xlnx,dpu.yaml
 create mode 100644 Documentation/devicetree/bindings/soc/xilinx/xlnx,ai-engine.yaml
 create mode 100644 drivers/misc/rsmu_cdev.c
 create mode 100644 drivers/misc/rsmu_cdev.h
 create mode 100644 drivers/misc/rsmu_cm.c
 create mode 100644 drivers/misc/rsmu_sabre.c
 create mode 100644 drivers/misc/xilinx-ai-engine/Makefile
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-aie.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-aie2ps.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-aieml.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-aperture.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-clock.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-dev-v1_0.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-dev.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-dma.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-internal.h
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-interrupt.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-mem.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-overlay.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-part.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-pm.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-res.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-reset.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-rscmgr.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-status-dump.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-sysfs-clock.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-sysfs-core.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-sysfs-dma.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-sysfs-error.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-sysfs-event.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-sysfs-info.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-sysfs-lock.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-sysfs-status.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-sysfs-ucstatus.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-sysfs.c
 create mode 100644 drivers/misc/xilinx-ai-engine/ai-engine-trace.h
 create mode 100644 drivers/misc/xilinx_puf.c
 create mode 100644 drivers/misc/xlnx_dpu.c
 create mode 100644 drivers/misc/xlnx_dpu.h
 create mode 100644 include/linux/xlnx-ai-engine.h
 create mode 100644 include/uapi/linux/rsmu.h
 create mode 100644 include/uapi/linux/xlnx-ai-engine.h
 create mode 100644 include/uapi/misc/xilinx_puf.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/226_drivers-misc.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/228_drivers-mtd.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/228_drivers-mtd.patch
patching file Documentation/devicetree/bindings/mtd/arasan,nand-controller.yaml
patching file drivers/mtd/spi-nor/atmel.c
patching file drivers/mtd/spi-nor/core.c
Hunk #15 succeeded at 1468 (offset 3 lines).
Hunk #16 succeeded at 1480 (offset 3 lines).
Hunk #17 succeeded at 1499 (offset 3 lines).
Hunk #18 succeeded at 1550 (offset 6 lines).
Hunk #19 succeeded at 1562 (offset 6 lines).
Hunk #20 succeeded at 1582 (offset 6 lines).
Hunk #21 succeeded at 1636 (offset 9 lines).
Hunk #22 succeeded at 1795 (offset 9 lines).
Hunk #23 succeeded at 1871 (offset 9 lines).
Hunk #24 succeeded at 1911 (offset 9 lines).
Hunk #25 succeeded at 1929 (offset 9 lines).
Hunk #26 succeeded at 1954 (offset 9 lines).
Hunk #27 succeeded at 1989 (offset 9 lines).
Hunk #28 succeeded at 2064 (offset 9 lines).
Hunk #29 succeeded at 2250 (offset 9 lines).
Hunk #30 succeeded at 2375 (offset 9 lines).
Hunk #31 succeeded at 2527 (offset 9 lines).
Hunk #32 succeeded at 2578 (offset 9 lines).
Hunk #33 succeeded at 2588 (offset 9 lines).
Hunk #34 succeeded at 2644 (offset 9 lines).
Hunk #35 succeeded at 2795 (offset 9 lines).
Hunk #36 succeeded at 2933 (offset 9 lines).
Hunk #37 succeeded at 2997 (offset 9 lines).
Hunk #38 succeeded at 3097 (offset 9 lines).
Hunk #39 succeeded at 3107 (offset 9 lines).
Hunk #40 succeeded at 3128 (offset 9 lines).
Hunk #41 succeeded at 3139 (offset 9 lines).
Hunk #42 succeeded at 3204 (offset 9 lines).
Hunk #43 succeeded at 3223 (offset 9 lines).
Hunk #44 succeeded at 3249 (offset 9 lines).
Hunk #45 succeeded at 3291 (offset 9 lines).
Hunk #46 succeeded at 3371 (offset 9 lines).
Hunk #47 succeeded at 3455 (offset 9 lines).
Hunk #48 succeeded at 3525 (offset 9 lines).
Hunk #49 succeeded at 3547 (offset 9 lines).
Hunk #50 succeeded at 3595 (offset 9 lines).
Hunk #51 succeeded at 3617 (offset 9 lines).
Hunk #52 succeeded at 3630 (offset 9 lines).
Hunk #53 succeeded at 3698 (offset 9 lines).
Hunk #54 succeeded at 3739 (offset 9 lines).
Hunk #55 succeeded at 3821 (offset 9 lines).
Hunk #56 succeeded at 3848 (offset 9 lines).
Hunk #57 succeeded at 3862 (offset 9 lines).
Hunk #58 succeeded at 3875 (offset 9 lines).
Hunk #59 succeeded at 3907 (offset 9 lines).
Hunk #60 succeeded at 3958 (offset 9 lines).
Hunk #61 succeeded at 3990 (offset 9 lines).
Hunk #62 succeeded at 4030 (offset 9 lines).
Hunk #63 succeeded at 4127 (offset 9 lines).
Hunk #64 succeeded at 4171 (offset 9 lines).
Hunk #65 succeeded at 4288 (offset 9 lines).
Hunk #66 succeeded at 4319 (offset 9 lines).
Hunk #67 succeeded at 4340 (offset 9 lines).
Hunk #68 succeeded at 4373 (offset 9 lines).
Hunk #69 succeeded at 4411 (offset 9 lines).
Hunk #70 succeeded at 4471 (offset 9 lines).
Hunk #71 succeeded at 4503 (offset 9 lines).
Hunk #72 succeeded at 4533 (offset 9 lines).
Hunk #73 succeeded at 4553 (offset 9 lines).
Hunk #74 succeeded at 4583 (offset 9 lines).
Hunk #75 succeeded at 4626 (offset 9 lines).
patching file drivers/mtd/spi-nor/core.h
patching file drivers/mtd/spi-nor/debugfs.c
patching file drivers/mtd/spi-nor/everspin.c
patching file drivers/mtd/spi-nor/gigadevice.c
patching file drivers/mtd/spi-nor/issi.c
patching file drivers/mtd/spi-nor/macronix.c
patching file drivers/mtd/spi-nor/micron-st.c
patching file drivers/mtd/spi-nor/otp.c
patching file drivers/mtd/spi-nor/sfdp.c
Hunk #8 succeeded at 1188 (offset 1 line).
Hunk #9 succeeded at 1214 (offset 4 lines).
Hunk #10 succeeded at 1250 (offset 4 lines).
Hunk #11 succeeded at 1259 (offset 4 lines).
Hunk #12 succeeded at 1281 (offset 5 lines).
Hunk #13 succeeded at 1335 (offset 8 lines).
Hunk #14 succeeded at 1584 (offset 8 lines).
patching file drivers/mtd/spi-nor/spansion.c
patching file drivers/mtd/spi-nor/sst.c
patching file drivers/mtd/spi-nor/swp.c
patching file drivers/mtd/spi-nor/winbond.c
patching file include/linux/mtd/spi-nor.h
git add --all
git commit -m '[patch] 228_drivers-mtd.patch'
[linux-6.12.117-xlnx-v2025.1-1 2f1af5af0] [patch] 228_drivers-mtd.patch
 19 files changed, 7843 insertions(+), 365 deletions(-)
 create mode 100644 drivers/mtd/spi-nor/core.c.orig
 create mode 100644 drivers/mtd/spi-nor/sfdp.c.orig
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/228_drivers-mtd.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/230_drivers-net-ethernet.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/230_drivers-net-ethernet.patch
patching file Documentation/devicetree/bindings/net/cdns,macb.yaml
patching file Documentation/devicetree/bindings/net/xlnx,axi-ethernet.yaml
patching file Documentation/devicetree/bindings/net/xlnx,emaclite.yaml
patching file drivers/net/ethernet/cadence/macb.h
patching file drivers/net/ethernet/cadence/macb_main.c
patching file drivers/net/ethernet/xilinx/Kconfig
patching file drivers/net/ethernet/xilinx/Makefile
patching file drivers/net/ethernet/xilinx/xilinx_axienet.h
patching file drivers/net/ethernet/xilinx/xilinx_axienet_dma.c
patching file drivers/net/ethernet/xilinx/xilinx_axienet_eoe.c
patching file drivers/net/ethernet/xilinx/xilinx_axienet_eoe.h
patching file drivers/net/ethernet/xilinx/xilinx_axienet_main.c
patching file drivers/net/ethernet/xilinx/xilinx_axienet_mcdma.c
patching file drivers/net/ethernet/xilinx/xilinx_emaclite.c
git add --all
git commit -m '[patch] 230_drivers-net-ethernet.patch'
[linux-6.12.117-xlnx-v2025.1-1 063b32dda] [patch] 230_drivers-net-ethernet.patch
 14 files changed, 7153 insertions(+), 865 deletions(-)
 create mode 100644 drivers/net/ethernet/xilinx/xilinx_axienet_dma.c
 create mode 100644 drivers/net/ethernet/xilinx/xilinx_axienet_eoe.c
 create mode 100644 drivers/net/ethernet/xilinx/xilinx_axienet_eoe.h
 create mode 100644 drivers/net/ethernet/xilinx/xilinx_axienet_mcdma.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/230_drivers-net-ethernet.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/231_drivers-net-phy.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/231_drivers-net-phy.patch
patching file Documentation/devicetree/bindings/net/xilinx-phy.txt
patching file drivers/net/phy/Kconfig
patching file drivers/net/phy/Makefile
patching file drivers/net/phy/phy-core.c
patching file drivers/net/phy/phylink.c
patching file drivers/net/phy/xilinx_phy.c
patching file include/linux/phy.h
patching file include/linux/xilinx_phy.h
git add --all
git commit -m '[patch] 231_drivers-net-phy.patch'
[linux-6.12.117-xlnx-v2025.1-1 15d704350] [patch] 231_drivers-net-phy.patch
 8 files changed, 246 insertions(+)
 create mode 100644 Documentation/devicetree/bindings/net/xilinx-phy.txt
 create mode 100644 drivers/net/phy/xilinx_phy.c
 create mode 100644 include/linux/xilinx_phy.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/231_drivers-net-phy.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/234_drivers-nvmem.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/234_drivers-nvmem.patch
patching file Documentation/devicetree/bindings/nvmem/xlnx,versal-sec-cfg.yaml
patching file drivers/nvmem/Kconfig
patching file drivers/nvmem/Makefile
patching file drivers/nvmem/xlnx_secure_config.c
git add --all
git commit -m '[patch] 234_drivers-nvmem.patch'
[linux-6.12.117-xlnx-v2025.1-1 cff2e45ca] [patch] 234_drivers-nvmem.patch
 4 files changed, 1300 insertions(+)
 create mode 100644 Documentation/devicetree/bindings/nvmem/xlnx,versal-sec-cfg.yaml
 create mode 100644 drivers/nvmem/xlnx_secure_config.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/234_drivers-nvmem.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/235_drivers-of.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/235_drivers-of.patch
patching file Documentation/devicetree/configfs-overlays.txt
patching file drivers/of/Kconfig
patching file drivers/of/Makefile
patching file drivers/of/configfs.c
patching file drivers/of/overlay.c
git add --all
git commit -m '[patch] 235_drivers-of.patch'
[linux-6.12.117-xlnx-v2025.1-1 04f198371] [patch] 235_drivers-of.patch
 5 files changed, 341 insertions(+)
 create mode 100644 Documentation/devicetree/configfs-overlays.txt
 create mode 100644 drivers/of/configfs.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/235_drivers-of.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/236_drivers-pci.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/236_drivers-pci.patch
patching file Documentation/devicetree/bindings/pci/amd,versal2-mdb-host.yaml
patching file Documentation/devicetree/bindings/pci/snps,dw-pcie.yaml
patching file Documentation/devicetree/bindings/pci/xilinx-versal-cpm.yaml
patching file Documentation/devicetree/bindings/pci/xlnx,nwl-pcie.yaml
patching file drivers/pci/controller/dwc/Kconfig
patching file drivers/pci/controller/dwc/Makefile
patching file drivers/pci/controller/dwc/pcie-amd-mdb.c
patching file drivers/pci/controller/pcie-xilinx-cpm.c
patching file drivers/pci/controller/pcie-xilinx-nwl.c
git add --all
git commit -m '[patch] 236_drivers-pci.patch'
[linux-6.12.117-xlnx-v2025.1-1 9baec4b3a] [patch] 236_drivers-pci.patch
 9 files changed, 827 insertions(+), 127 deletions(-)
 create mode 100644 Documentation/devicetree/bindings/pci/amd,versal2-mdb-host.yaml
 create mode 100644 drivers/pci/controller/dwc/pcie-amd-mdb.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/236_drivers-pci.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/237_drivers-phy.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/237_drivers-phy.patch
patching file Documentation/devicetree/bindings/phy/xlnx,gt-quad-base.yaml
patching file Documentation/devicetree/bindings/phy/xlnx,v-hmdi-phy1.yaml
patching file drivers/phy/xilinx/Kconfig
patching file drivers/phy/xilinx/Makefile
patching file drivers/phy/xilinx/xhdmiphy.c
patching file drivers/phy/xilinx/xhdmiphy.h
patching file drivers/phy/xilinx/xhdmiphy_core.c
patching file drivers/phy/xilinx/xhdmiphy_gt_helper.c
patching file drivers/phy/xilinx/xhdmiphy_mmcm.c
patching file drivers/phy/xilinx/xhdmiphy_modules.c
patching file drivers/phy/xilinx/xilinx_dpgtquadphy.c
patching file include/linux/phy/phy-hdmi.h
patching file include/linux/phy/phy.h
git add --all
git commit -m '[patch] 237_drivers-phy.patch'
[linux-6.12.117-xlnx-v2025.1-1 2105b4629] [patch] 237_drivers-phy.patch
 13 files changed, 9377 insertions(+)
 create mode 100644 Documentation/devicetree/bindings/phy/xlnx,gt-quad-base.yaml
 create mode 100644 Documentation/devicetree/bindings/phy/xlnx,v-hmdi-phy1.yaml
 create mode 100644 drivers/phy/xilinx/xhdmiphy.c
 create mode 100644 drivers/phy/xilinx/xhdmiphy.h
 create mode 100644 drivers/phy/xilinx/xhdmiphy_core.c
 create mode 100644 drivers/phy/xilinx/xhdmiphy_gt_helper.c
 create mode 100644 drivers/phy/xilinx/xhdmiphy_mmcm.c
 create mode 100644 drivers/phy/xilinx/xhdmiphy_modules.c
 create mode 100644 drivers/phy/xilinx/xilinx_dpgtquadphy.c
 create mode 100644 include/linux/phy/phy-hdmi.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/237_drivers-phy.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/238_drivers-pinctrl.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/238_drivers-pinctrl.patch
patching file Documentation/devicetree/bindings/pinctrl/xlnx,versal-pinctrl.yaml
patching file drivers/pinctrl/pinctrl-zynqmp.c
git add --all
git commit -m '[patch] 238_drivers-pinctrl.patch'
[linux-6.12.117-xlnx-v2025.1-1 3cb8f6121] [patch] 238_drivers-pinctrl.patch
 2 files changed, 413 insertions(+), 5 deletions(-)
 create mode 100644 Documentation/devicetree/bindings/pinctrl/xlnx,versal-pinctrl.yaml
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/238_drivers-pinctrl.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/240_drivers-ptp.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/240_drivers-ptp.patch
patching file Documentation/devicetree/bindings/ptp/ptp-xilinx.yaml
patching file drivers/ptp/Kconfig
patching file drivers/ptp/Makefile
patching file drivers/ptp/ptp_clockmatrix.c
patching file drivers/ptp/ptp_clockmatrix.h
patching file drivers/ptp/ptp_idt82p33.h
patching file drivers/ptp/ptp_xilinx.c
patching file include/linux/ptp/ptp_xilinx.h
git add --all
git commit -m '[patch] 240_drivers-ptp.patch'
[linux-6.12.117-xlnx-v2025.1-1 327c6a74f] [patch] 240_drivers-ptp.patch
 8 files changed, 715 insertions(+), 122 deletions(-)
 create mode 100644 Documentation/devicetree/bindings/ptp/ptp-xilinx.yaml
 create mode 100644 drivers/ptp/ptp_xilinx.c
 create mode 100644 include/linux/ptp/ptp_xilinx.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/240_drivers-ptp.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/241_drivers-pwm.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/241_drivers-pwm.patch
patching file drivers/pwm/Kconfig
patching file drivers/pwm/Makefile
patching file drivers/pwm/pwm-cadence.c
git add --all
git commit -m '[patch] 241_drivers-pwm.patch'
[linux-6.12.117-xlnx-v2025.1-1 5c01bf1ba] [patch] 241_drivers-pwm.patch
 3 files changed, 375 insertions(+)
 create mode 100644 drivers/pwm/pwm-cadence.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/241_drivers-pwm.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/242_drivers-remoteproc.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/242_drivers-remoteproc.patch
patching file drivers/remoteproc/xlnx_r5_remoteproc.c
git add --all
git commit -m '[patch] 242_drivers-remoteproc.patch'
[linux-6.12.117-xlnx-v2025.1-1 1ade1b58d] [patch] 242_drivers-remoteproc.patch
 1 file changed, 30 insertions(+), 4 deletions(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/242_drivers-remoteproc.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/243_drivers-reset.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/243_drivers-reset.patch
patching file Documentation/devicetree/bindings/power/reset/xlnx,zynqmp-power.yaml
git add --all
git commit -m '[patch] 243_drivers-reset.patch'
[linux-6.12.117-xlnx-v2025.1-1 7e152780f] [patch] 243_drivers-reset.patch
 1 file changed, 1 deletion(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/243_drivers-reset.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/246_drivers-soc-xilinx.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/246_drivers-soc-xilinx.patch
patching file Documentation/devicetree/bindings/soc/xilinx/xilinx.yaml
patching file Documentation/devicetree/bindings/soc/xilinx/xlnx,ai_engine.txt
patching file drivers/soc/xilinx/xlnx_event_manager.c
patching file drivers/soc/xilinx/zynqmp_power.c
git add --all
git commit -m '[patch] 246_drivers-soc-xilinx.patch'
[linux-6.12.117-xlnx-v2025.1-1 b34cc6d87] [patch] 246_drivers-soc-xilinx.patch
 4 files changed, 88 insertions(+), 7 deletions(-)
 create mode 100644 Documentation/devicetree/bindings/soc/xilinx/xlnx,ai_engine.txt
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/246_drivers-soc-xilinx.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/247_drivers-spi.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/247_drivers-spi.patch
patching file Documentation/devicetree/bindings/spi/cdns,qspi-nor.yaml
patching file Documentation/devicetree/bindings/spi/spi-controller.yaml
patching file Documentation/devicetree/bindings/spi/spi-peripheral-props.yaml
patching file Documentation/devicetree/bindings/spi/spi-zynqmp-qspi.yaml
patching file Documentation/devicetree/bindings/trivial-devices.yaml
patching file drivers/spi/spi-cadence-quadspi.c
Hunk #24 succeeded at 1444 (offset -1 lines).
Hunk #25 succeeded at 1497 (offset -1 lines).
Hunk #26 succeeded at 1844 (offset -1 lines).
Hunk #27 succeeded at 1866 (offset -1 lines).
Hunk #28 succeeded at 2051 (offset -1 lines).
Hunk #29 succeeded at 2139 (offset -1 lines).
Hunk #30 succeeded at 2296 (offset -1 lines).
Hunk #31 succeeded at 2379 (offset -1 lines).
Hunk #32 succeeded at 2403 (offset -1 lines).
Hunk #33 succeeded at 2418 (offset -1 lines).
Hunk #34 succeeded at 2485 (offset -1 lines).
Hunk #35 succeeded at 2539 (offset -1 lines).
Hunk #36 succeeded at 2590 (offset -1 lines).
Hunk #37 succeeded at 2658 (offset -1 lines).
patching file drivers/spi/spi-mem.c
patching file drivers/spi/spi-xilinx.c
patching file drivers/spi/spi-zynq-qspi.c
Hunk #6 FAILED at 268.
Hunk #7 succeeded at 283 (offset -1 lines).
Hunk #8 succeeded at 311 (offset -1 lines).
Hunk #9 succeeded at 323 (offset -1 lines).
Hunk #10 succeeded at 339 (offset -1 lines).
Hunk #11 succeeded at 387 (offset -1 lines).
Hunk #12 succeeded at 415 (offset -1 lines).
Hunk #13 succeeded at 440 (offset -1 lines).
Hunk #14 FAILED at 597.
Hunk #16 FAILED at 625.
Hunk #17 succeeded at 665 (offset 1 line).
Hunk #18 succeeded at 687 (offset 1 line).
Hunk #19 succeeded at 723 (offset 1 line).
Hunk #20 succeeded at 740 (offset 1 line).
Hunk #21 succeeded at 779 (offset 1 line).
Hunk #22 succeeded at 825 (offset 1 line).
3 out of 22 hunks FAILED -- saving rejects to file drivers/spi/spi-zynq-qspi.c.rej
patching file drivers/spi/spi-zynqmp-gqspi.c
patching file drivers/spi/spi.c
patching file include/linux/spi/spi-mem.h
patching file include/linux/spi/spi.h
git add --all
git commit -m '[patch] 247_drivers-spi.patch'
[linux-6.12.117-xlnx-v2025.1-1 78b8c6996] [patch] 247_drivers-spi.patch
 16 files changed, 4472 insertions(+), 384 deletions(-)
 create mode 100644 drivers/spi/spi-cadence-quadspi.c.orig
 create mode 100644 drivers/spi/spi-zynq-qspi.c.orig
 create mode 100644 drivers/spi/spi-zynq-qspi.c.rej
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/247_drivers-spi.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/248_drivers-staging.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/248_drivers-staging.patch
patching file Documentation/devicetree/bindings/staging/display/amd,mmi-dptx.yaml
patching file Documentation/devicetree/bindings/staging/net/xilinx-tsn-ethernet.txt
patching file Documentation/devicetree/bindings/staging/net/xilinx_tsn.txt
patching file Documentation/devicetree/bindings/staging/net/xilinx_tsn_ep.txt
patching file Documentation/devicetree/bindings/staging/net/xilinx_tsn_ep_ex.txt
patching file Documentation/devicetree/bindings/staging/net/xilinx_tsn_switch.txt
patching file drivers/staging/Kconfig
patching file drivers/staging/Makefile
patching file drivers/staging/fclk/Kconfig
patching file drivers/staging/fclk/Makefile
patching file drivers/staging/fclk/TODO
patching file drivers/staging/fclk/xilinx_fclk.c
patching file drivers/staging/uartlite-rs485/Kconfig
patching file drivers/staging/uartlite-rs485/Makefile
patching file drivers/staging/uartlite-rs485/uartlite-rs485.c
patching file drivers/staging/xilinx-tsn/Kconfig
patching file drivers/staging/xilinx-tsn/Makefile
patching file drivers/staging/xilinx-tsn/xilinx_axienet_main_tsn.c
patching file drivers/staging/xilinx-tsn/xilinx_axienet_mcdma_tsn.c
patching file drivers/staging/xilinx-tsn/xilinx_axienet_mdio_tsn.c
patching file drivers/staging/xilinx-tsn/xilinx_axienet_tsn.h
patching file drivers/staging/xilinx-tsn/xilinx_tsn_cb.c
patching file drivers/staging/xilinx-tsn/xilinx_tsn_ep.c
patching file drivers/staging/xilinx-tsn/xilinx_tsn_ep_ex.c
patching file drivers/staging/xilinx-tsn/xilinx_tsn_ip.c
patching file drivers/staging/xilinx-tsn/xilinx_tsn_preemption.c
patching file drivers/staging/xilinx-tsn/xilinx_tsn_preemption.h
patching file drivers/staging/xilinx-tsn/xilinx_tsn_ptp.h
patching file drivers/staging/xilinx-tsn/xilinx_tsn_ptp_clock.c
patching file drivers/staging/xilinx-tsn/xilinx_tsn_ptp_xmit.c
patching file drivers/staging/xilinx-tsn/xilinx_tsn_qci.c
patching file drivers/staging/xilinx-tsn/xilinx_tsn_shaper.c
patching file drivers/staging/xilinx-tsn/xilinx_tsn_shaper.h
patching file drivers/staging/xilinx-tsn/xilinx_tsn_switch.c
patching file drivers/staging/xilinx-tsn/xilinx_tsn_switch.h
patching file drivers/staging/xilinx-tsn/xilinx_tsn_switchdev.c
patching file drivers/staging/xilinx-tsn/xilinx_tsn_tadma.c
patching file drivers/staging/xilinx-tsn/xilinx_tsn_tadma.h
patching file drivers/staging/xilinx-tsn/xilinx_tsn_timer.h
patching file drivers/staging/xilinx_hdcp/Kconfig
patching file drivers/staging/xilinx_hdcp/MAINTAINERS
patching file drivers/staging/xilinx_hdcp/Makefile
patching file drivers/staging/xilinx_hdcp/xlnx_hdcp2x_cipher.c
patching file drivers/staging/xilinx_hdcp/xlnx_hdcp2x_mmult.c
patching file drivers/staging/xilinx_hdcp/xlnx_hdcp_bigdigits.c
patching file drivers/staging/xilinx_hdcp/xlnx_hdcp_rng.c
patching file drivers/staging/xilinx_hdcp/xlnx_timer.c
patching file drivers/staging/xlnx-mmi-dptx/Kconfig
patching file drivers/staging/xlnx-mmi-dptx/Makefile
patching file drivers/staging/xlnx-mmi-dptx/TODO
patching file drivers/staging/xlnx-mmi-dptx/mmi_dp.c
patching file drivers/staging/xlnx-mmi-dptx/mmi_dp.h
patching file drivers/staging/xlnx-mmi-dptx/mmi_dp_config.c
patching file drivers/staging/xlnx-mmi-dptx/mmi_dp_config.h
patching file drivers/staging/xlnx-mmi-dptx/mmi_dp_intr.c
patching file drivers/staging/xlnx-mmi-dptx/mmi_dp_link.c
patching file drivers/staging/xlnx-mmi-dptx/mmi_dp_reg.h
patching file drivers/staging/xlnx_hdcp1x/Kconfig
patching file drivers/staging/xlnx_hdcp1x/MAINTAINERS
patching file drivers/staging/xlnx_hdcp1x/Makefile
patching file drivers/staging/xlnx_hdcp1x/xilinx-hdcp1x-cipher.c
patching file drivers/staging/xlnxsync/Kconfig
patching file drivers/staging/xlnxsync/MAINTAINERS
patching file drivers/staging/xlnxsync/Makefile
patching file drivers/staging/xlnxsync/dt-binding.txt
patching file drivers/staging/xlnxsync/xlnxsync.c
patching file drivers/staging/xroeframer/Kconfig
patching file drivers/staging/xroeframer/Makefile
patching file drivers/staging/xroeframer/README
patching file drivers/staging/xroeframer/dt-binding.txt
patching file drivers/staging/xroeframer/roe_framer_ctrl.h
patching file drivers/staging/xroeframer/sysfs_xroe.c
patching file drivers/staging/xroeframer/sysfs_xroe_framer_ipv4.c
patching file drivers/staging/xroeframer/sysfs_xroe_framer_ipv6.c
patching file drivers/staging/xroeframer/sysfs_xroe_framer_stats.c
patching file drivers/staging/xroeframer/sysfs_xroe_framer_udp.c
patching file drivers/staging/xroeframer/xroe_framer.c
patching file drivers/staging/xroeframer/xroe_framer.h
patching file drivers/staging/xroetrafficgen/Kconfig
patching file drivers/staging/xroetrafficgen/Makefile
patching file drivers/staging/xroetrafficgen/README
patching file drivers/staging/xroetrafficgen/dt-binding.txt
patching file drivers/staging/xroetrafficgen/roe_radio_ctrl.h
patching file drivers/staging/xroetrafficgen/xroe-traffic-gen-sysfs.c
patching file drivers/staging/xroetrafficgen/xroe-traffic-gen.c
patching file drivers/staging/xroetrafficgen/xroe-traffic-gen.h
patching file include/linux/xlnx/xilinx-hdcp1x-cipher.h
patching file include/linux/xlnx/xlnx_hdcp2x_cipher.h
patching file include/linux/xlnx/xlnx_hdcp2x_mmult.h
patching file include/linux/xlnx/xlnx_hdcp_common.h
patching file include/linux/xlnx/xlnx_hdcp_rng.h
patching file include/linux/xlnx/xlnx_timer.h
patching file include/uapi/linux/xlnxsync.h
git add --all
git commit -m '[patch] 248_drivers-staging.patch'
[linux-6.12.117-xlnx-v2025.1-1 dca7acaa9] [patch] 248_drivers-staging.patch
 93 files changed, 28719 insertions(+)
 create mode 100644 Documentation/devicetree/bindings/staging/display/amd,mmi-dptx.yaml
 create mode 100644 Documentation/devicetree/bindings/staging/net/xilinx-tsn-ethernet.txt
 create mode 100644 Documentation/devicetree/bindings/staging/net/xilinx_tsn.txt
 create mode 100644 Documentation/devicetree/bindings/staging/net/xilinx_tsn_ep.txt
 create mode 100644 Documentation/devicetree/bindings/staging/net/xilinx_tsn_ep_ex.txt
 create mode 100644 Documentation/devicetree/bindings/staging/net/xilinx_tsn_switch.txt
 create mode 100644 drivers/staging/fclk/Kconfig
 create mode 100644 drivers/staging/fclk/Makefile
 create mode 100644 drivers/staging/fclk/TODO
 create mode 100644 drivers/staging/fclk/xilinx_fclk.c
 create mode 100644 drivers/staging/uartlite-rs485/Kconfig
 create mode 100644 drivers/staging/uartlite-rs485/Makefile
 create mode 100644 drivers/staging/uartlite-rs485/uartlite-rs485.c
 create mode 100644 drivers/staging/xilinx-tsn/Kconfig
 create mode 100644 drivers/staging/xilinx-tsn/Makefile
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_axienet_main_tsn.c
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_axienet_mcdma_tsn.c
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_axienet_mdio_tsn.c
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_axienet_tsn.h
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_tsn_cb.c
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_tsn_ep.c
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_tsn_ep_ex.c
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_tsn_ip.c
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_tsn_preemption.c
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_tsn_preemption.h
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_tsn_ptp.h
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_tsn_ptp_clock.c
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_tsn_ptp_xmit.c
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_tsn_qci.c
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_tsn_shaper.c
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_tsn_shaper.h
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_tsn_switch.c
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_tsn_switch.h
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_tsn_switchdev.c
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_tsn_tadma.c
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_tsn_tadma.h
 create mode 100644 drivers/staging/xilinx-tsn/xilinx_tsn_timer.h
 create mode 100644 drivers/staging/xilinx_hdcp/Kconfig
 create mode 100644 drivers/staging/xilinx_hdcp/MAINTAINERS
 create mode 100644 drivers/staging/xilinx_hdcp/Makefile
 create mode 100644 drivers/staging/xilinx_hdcp/xlnx_hdcp2x_cipher.c
 create mode 100644 drivers/staging/xilinx_hdcp/xlnx_hdcp2x_mmult.c
 create mode 100644 drivers/staging/xilinx_hdcp/xlnx_hdcp_bigdigits.c
 create mode 100644 drivers/staging/xilinx_hdcp/xlnx_hdcp_rng.c
 create mode 100644 drivers/staging/xilinx_hdcp/xlnx_timer.c
 create mode 100644 drivers/staging/xlnx-mmi-dptx/Kconfig
 create mode 100644 drivers/staging/xlnx-mmi-dptx/Makefile
 create mode 100644 drivers/staging/xlnx-mmi-dptx/TODO
 create mode 100644 drivers/staging/xlnx-mmi-dptx/mmi_dp.c
 create mode 100644 drivers/staging/xlnx-mmi-dptx/mmi_dp.h
 create mode 100644 drivers/staging/xlnx-mmi-dptx/mmi_dp_config.c
 create mode 100644 drivers/staging/xlnx-mmi-dptx/mmi_dp_config.h
 create mode 100644 drivers/staging/xlnx-mmi-dptx/mmi_dp_intr.c
 create mode 100644 drivers/staging/xlnx-mmi-dptx/mmi_dp_link.c
 create mode 100644 drivers/staging/xlnx-mmi-dptx/mmi_dp_reg.h
 create mode 100644 drivers/staging/xlnx_hdcp1x/Kconfig
 create mode 100644 drivers/staging/xlnx_hdcp1x/MAINTAINERS
 create mode 100644 drivers/staging/xlnx_hdcp1x/Makefile
 create mode 100644 drivers/staging/xlnx_hdcp1x/xilinx-hdcp1x-cipher.c
 create mode 100644 drivers/staging/xlnxsync/Kconfig
 create mode 100644 drivers/staging/xlnxsync/MAINTAINERS
 create mode 100644 drivers/staging/xlnxsync/Makefile
 create mode 100644 drivers/staging/xlnxsync/dt-binding.txt
 create mode 100644 drivers/staging/xlnxsync/xlnxsync.c
 create mode 100644 drivers/staging/xroeframer/Kconfig
 create mode 100644 drivers/staging/xroeframer/Makefile
 create mode 100644 drivers/staging/xroeframer/README
 create mode 100644 drivers/staging/xroeframer/dt-binding.txt
 create mode 100644 drivers/staging/xroeframer/roe_framer_ctrl.h
 create mode 100644 drivers/staging/xroeframer/sysfs_xroe.c
 create mode 100644 drivers/staging/xroeframer/sysfs_xroe_framer_ipv4.c
 create mode 100644 drivers/staging/xroeframer/sysfs_xroe_framer_ipv6.c
 create mode 100644 drivers/staging/xroeframer/sysfs_xroe_framer_stats.c
 create mode 100644 drivers/staging/xroeframer/sysfs_xroe_framer_udp.c
 create mode 100644 drivers/staging/xroeframer/xroe_framer.c
 create mode 100644 drivers/staging/xroeframer/xroe_framer.h
 create mode 100644 drivers/staging/xroetrafficgen/Kconfig
 create mode 100644 drivers/staging/xroetrafficgen/Makefile
 create mode 100644 drivers/staging/xroetrafficgen/README
 create mode 100644 drivers/staging/xroetrafficgen/dt-binding.txt
 create mode 100644 drivers/staging/xroetrafficgen/roe_radio_ctrl.h
 create mode 100644 drivers/staging/xroetrafficgen/xroe-traffic-gen-sysfs.c
 create mode 100644 drivers/staging/xroetrafficgen/xroe-traffic-gen.c
 create mode 100644 drivers/staging/xroetrafficgen/xroe-traffic-gen.h
 create mode 100644 include/linux/xlnx/xilinx-hdcp1x-cipher.h
 create mode 100644 include/linux/xlnx/xlnx_hdcp2x_cipher.h
 create mode 100644 include/linux/xlnx/xlnx_hdcp2x_mmult.h
 create mode 100644 include/linux/xlnx/xlnx_hdcp_common.h
 create mode 100644 include/linux/xlnx/xlnx_hdcp_rng.h
 create mode 100644 include/linux/xlnx/xlnx_timer.h
 create mode 100644 include/uapi/linux/xlnxsync.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/248_drivers-staging.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/249_drivers-thermal.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/249_drivers-thermal.patch
patching file Documentation/devicetree/bindings/thermal/xlnx,versal-thermal.yaml
patching file drivers/thermal/Kconfig
patching file drivers/thermal/Makefile
patching file drivers/thermal/versal_thermal.c
git add --all
git commit -m '[patch] 249_drivers-thermal.patch'
[linux-6.12.117-xlnx-v2025.1-1 ea4648ee2] [patch] 249_drivers-thermal.patch
 4 files changed, 153 insertions(+)
 create mode 100644 Documentation/devicetree/bindings/thermal/xlnx,versal-thermal.yaml
 create mode 100644 drivers/thermal/versal_thermal.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/249_drivers-thermal.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/250_drivers-tty.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/250_drivers-tty.patch
patching file Documentation/devicetree/bindings/serial/pl011.yaml
patching file Documentation/devicetree/bindings/serial/xlnx,opb-uartlite.yaml
git add --all
git commit -m '[patch] 250_drivers-tty.patch'
[linux-6.12.117-xlnx-v2025.1-1 b560959e1] [patch] 250_drivers-tty.patch
 2 files changed, 4 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/250_drivers-tty.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/251_drivers-ufs.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/251_drivers-ufs.patch
patching file Documentation/devicetree/bindings/ufs/amd,versal2-ufs.yaml
patching file drivers/ufs/core/ufshcd-priv.h
patching file drivers/ufs/core/ufshcd.c
Hunk #1 succeeded at 7042 (offset 2 lines).
Hunk #2 succeeded at 8926 (offset -7 lines).
patching file drivers/ufs/host/Kconfig
patching file drivers/ufs/host/Makefile
patching file drivers/ufs/host/ufs-amd-versal2.c
patching file drivers/ufs/host/ufshcd-dwc.h
patching file drivers/ufs/host/ufshci-dwc.h
patching file include/ufs/ufshcd.h
patching file include/ufs/ufshci.h
patching file include/ufs/unipro.h
git add --all
git commit -m '[patch] 251_drivers-ufs.patch'
[linux-6.12.117-xlnx-v2025.1-1 a97bf8980] [patch] 251_drivers-ufs.patch
 12 files changed, 11622 insertions(+), 1 deletion(-)
 create mode 100644 Documentation/devicetree/bindings/ufs/amd,versal2-ufs.yaml
 create mode 100644 drivers/ufs/core/ufshcd.c.orig
 create mode 100644 drivers/ufs/host/ufs-amd-versal2.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/251_drivers-ufs.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/252_drivers-uio.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/252_drivers-uio.patch
patching file Documentation/devicetree/bindings/perf/xilinx-apm.yaml
patching file drivers/uio/Kconfig
patching file drivers/uio/Makefile
patching file drivers/uio/uio_core.c (renamed from drivers/uio/uio.c)
patching file drivers/uio/uio_dmabuf.c
patching file drivers/uio/uio_dmabuf.h
patching file drivers/uio/uio_xilinx_ai_engine.c
patching file drivers/uio/uio_xilinx_apm.c
patching file include/uapi/linux/uio/uio.h
git add --all
git commit -m '[patch] 252_drivers-uio.patch'
[linux-6.12.117-xlnx-v2025.1-1 8088bd1a0] [patch] 252_drivers-uio.patch
 9 files changed, 1167 insertions(+)
 create mode 100644 Documentation/devicetree/bindings/perf/xilinx-apm.yaml
 rename drivers/uio/{uio.c => uio_core.c} (96%)
 create mode 100644 drivers/uio/uio_dmabuf.c
 create mode 100644 drivers/uio/uio_dmabuf.h
 create mode 100644 drivers/uio/uio_xilinx_ai_engine.c
 create mode 100644 drivers/uio/uio_xilinx_apm.c
 create mode 100644 include/uapi/linux/uio/uio.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/252_drivers-uio.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/260_drivers-usb-core.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/260_drivers-usb-core.patch
patching file Documentation/devicetree/bindings/usb/usb-xhci.yaml
git add --all
git commit -m '[patch] 260_drivers-usb-core.patch'
[linux-6.12.117-xlnx-v2025.1-1 a2c7fdde1] [patch] 260_drivers-usb-core.patch
 1 file changed, 7 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/260_drivers-usb-core.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/261_drivers-usb-chipidea.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/261_drivers-usb-chipidea.patch
patching file drivers/usb/chipidea/ci_hdrc_usb2.c
git add --all
git commit -m '[patch] 261_drivers-usb-chipidea.patch'
[linux-6.12.117-xlnx-v2025.1-1 40947263c] [patch] 261_drivers-usb-chipidea.patch
 1 file changed, 10 insertions(+), 1 deletion(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/261_drivers-usb-chipidea.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/262_drivers-usb-dwc3.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/262_drivers-usb-dwc3.patch
patching file Documentation/devicetree/bindings/usb/dwc3-xilinx.yaml
patching file Documentation/devicetree/bindings/usb/snps,dwc3.yaml
patching file drivers/usb/dwc3/Kconfig
patching file drivers/usb/dwc3/Makefile
patching file drivers/usb/dwc3/core.c
patching file drivers/usb/dwc3/core.h
patching file drivers/usb/dwc3/debugfs.c
patching file drivers/usb/dwc3/dwc3-xilinx.c
patching file drivers/usb/dwc3/ep0.c
patching file drivers/usb/dwc3/gadget.c
patching file drivers/usb/dwc3/gadget.h
patching file drivers/usb/dwc3/gadget_hibernation.c
patching file drivers/usb/dwc3/host.c
patching file drivers/usb/dwc3/otg.c
patching file drivers/usb/dwc3/otg.h
patching file drivers/usb/dwc3/platform_data.h
git add --all
git commit -m '[patch] 262_drivers-usb-dwc3.patch'
[linux-6.12.117-xlnx-v2025.1-1 040d84335] [patch] 262_drivers-usb-dwc3.patch
 16 files changed, 4457 insertions(+), 144 deletions(-)
 create mode 100644 drivers/usb/dwc3/gadget_hibernation.c
 create mode 100644 drivers/usb/dwc3/otg.c
 create mode 100644 drivers/usb/dwc3/otg.h
 create mode 100644 drivers/usb/dwc3/platform_data.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/262_drivers-usb-dwc3.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/263_drivers-usb-gadget.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/263_drivers-usb-gadget.patch
patching file drivers/usb/gadget/function/f_tcm.c
git add --all
git commit -m '[patch] 263_drivers-usb-gadget.patch'
[linux-6.12.117-xlnx-v2025.1-1 28bec669f] [patch] 263_drivers-usb-gadget.patch
 1 file changed, 28 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/263_drivers-usb-gadget.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/264_drivers-usb-host.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/264_drivers-usb-host.patch
patching file drivers/usb/host/Kconfig
patching file drivers/usb/host/xhci-plat.c
patching file drivers/usb/host/xhci.c
patching file drivers/usb/host/xhci.h
git add --all
git commit -m '[patch] 264_drivers-usb-host.patch'
[linux-6.12.117-xlnx-v2025.1-1 a12e4de4e] [patch] 264_drivers-usb-host.patch
 4 files changed, 92 insertions(+), 1 deletion(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/264_drivers-usb-host.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/266_drivers-usb-phy.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/266_drivers-usb-phy.patch
patching file Documentation/devicetree/bindings/usb/ulpi-phy.yaml
patching file drivers/usb/phy/Kconfig
patching file drivers/usb/phy/phy-ulpi.c
git add --all
git commit -m '[patch] 266_drivers-usb-phy.patch'
[linux-6.12.117-xlnx-v2025.1-1 6a534e7a3] [patch] 266_drivers-usb-phy.patch
 3 files changed, 147 insertions(+), 1 deletion(-)
 create mode 100644 Documentation/devicetree/bindings/usb/ulpi-phy.yaml
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/266_drivers-usb-phy.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/271_drivers-video.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/271_drivers-video.patch
patching file drivers/video/hdmi.c
git add --all
git commit -m '[patch] 271_drivers-video.patch'
[linux-6.12.117-xlnx-v2025.1-1 b7e30c409] [patch] 271_drivers-video.patch
 1 file changed, 4 insertions(+), 4 deletions(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/271_drivers-video.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/272_drivers-virtio.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/272_drivers-virtio.patch
patching file drivers/virtio/virtio_ring.c
git add --all
git commit -m '[patch] 272_drivers-virtio.patch'
[linux-6.12.117-xlnx-v2025.1-1 cb1244f8f] [patch] 272_drivers-virtio.patch
 1 file changed, 1 insertion(+), 1 deletion(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/272_drivers-virtio.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/273_drivers-w1.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/273_drivers-w1.patch
patching file Documentation/devicetree/bindings/watchdog/xlnx,versal-wwdt.yaml
git add --all
git commit -m '[patch] 273_drivers-w1.patch'
[linux-6.12.117-xlnx-v2025.1-1 d2abb238a] [patch] 273_drivers-w1.patch
 1 file changed, 3 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/273_drivers-w1.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/275_drivers-xen.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/275_drivers-xen.patch
patching file drivers/xen/Kconfig
patching file drivers/xen/Makefile
patching file drivers/xen/pvcalls.c
patching file include/xen/pvcalls.h
patching file include/xen/xen.h
git add --all
git commit -m '[patch] 275_drivers-xen.patch'
[linux-6.12.117-xlnx-v2025.1-1 fcec297a0] [patch] 275_drivers-xen.patch
 5 files changed, 157 insertions(+), 1 deletion(-)
 create mode 100644 drivers/xen/pvcalls.c
 create mode 100644 include/xen/pvcalls.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/275_drivers-xen.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/301_sound-soc-xilinx.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/301_sound-soc-xilinx.patch
patching file Documentation/devicetree/bindings/sound/xlnx,audio-formatter.txt
patching file Documentation/devicetree/bindings/sound/xlnx,audio-formatter.yaml
patching file Documentation/devicetree/bindings/sound/xlnx,i2s.txt
patching file Documentation/devicetree/bindings/sound/xlnx,i2s.yaml
patching file Documentation/devicetree/bindings/sound/xlnx,spdif.txt
patching file Documentation/devicetree/bindings/sound/xlnx,spdif.yaml
patching file Documentation/devicetree/bindings/sound/xlnx,v-uhdsdi-audio.yaml
patching file sound/soc/xilinx/Kconfig
patching file sound/soc/xilinx/Makefile
patching file sound/soc/xilinx/xlnx_formatter_pcm.c
patching file sound/soc/xilinx/xlnx_i2s.c
patching file sound/soc/xilinx/xlnx_pl_snd_card.c
patching file sound/soc/xilinx/xlnx_sdi_audio.c
patching file sound/soc/xilinx/xlnx_snd_common.h
patching file sound/soc/xilinx/xlnx_spdif.c
git add --all
git commit -m '[patch] 301_sound-soc-xilinx.patch'
[linux-6.12.117-xlnx-v2025.1-1 5adf9f894] [patch] 301_sound-soc-xilinx.patch
 15 files changed, 1966 insertions(+), 284 deletions(-)
 delete mode 100644 Documentation/devicetree/bindings/sound/xlnx,audio-formatter.txt
 create mode 100644 Documentation/devicetree/bindings/sound/xlnx,audio-formatter.yaml
 delete mode 100644 Documentation/devicetree/bindings/sound/xlnx,i2s.txt
 create mode 100644 Documentation/devicetree/bindings/sound/xlnx,i2s.yaml
 delete mode 100644 Documentation/devicetree/bindings/sound/xlnx,spdif.txt
 create mode 100644 Documentation/devicetree/bindings/sound/xlnx,spdif.yaml
 create mode 100644 Documentation/devicetree/bindings/sound/xlnx,v-uhdsdi-audio.yaml
 create mode 100644 sound/soc/xilinx/xlnx_pl_snd_card.c
 create mode 100644 sound/soc/xilinx/xlnx_sdi_audio.c
 create mode 100644 sound/soc/xilinx/xlnx_snd_common.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/301_sound-soc-xilinx.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/999_other-document.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/../linux-6.12.116-xlnx-v2025.1/999_other-document.patch
patching file MAINTAINERS
git add --all
git commit -m '[patch] 999_other-document.patch'
[linux-6.12.117-xlnx-v2025.1-1 0a15925fc] [patch] 999_other-document.patch
 1 file changed, 435 insertions(+), 3 deletions(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.117-xlnx-v2025.1/999_other-document.patch
```

#### Prepare linux-6.12.117-xlnx-v2025.1-2

```console
shell$ cd linux-6.12.117-xlnx-v2025.1
shell$ git checkout v6.12.117
shell$ git checkout -b linux-6.12.117-xlnx-v2025.1-2
```

#### Fix patches/linux-6.12.117-xlnx-v2025.1

##### 101_net-ipv4.patch

###### net/ipv4/af_inet.c

```console
shell$ diff -p linux-6.12.116/net/ipv4/af_inet.c linux-6.12.117/net/ipv4/af_inet.c 
*** linux-6.12.116/net/ipv4/af_inet.c	2026-11-30 17:39:59.525712039 +0900
--- linux-6.12.117/net/ipv4/af_inet.c	2026-12-01 05:44:48.511633177 +0900
*************** struct sk_buff *inet_gso_segment(struct
*** 1380,1385 ****
--- 1380,1388 ----
  	int id;
  
  	skb_reset_network_header(skb);
+ 	if (unlikely(gso_recursion_inc_test(skb,
+ 					   IP_TUNNEL_RECURSION_LIMIT)))
+ 		goto out;
  	nhoff = skb_network_header(skb) - skb_mac_header(skb);
  	if (unlikely(!pskb_may_pull(skb, sizeof(*iph))))
  		goto out;
```

```cosole
shell$ diff -p linux-6.12.116/net/ipv4/af_inet.c linux-6.12.116-xlnx-v2025.1/net/ipv4/af_inet.c 
*** linux-6.12.116/net/ipv4/af_inet.c	2026-11-30 17:39:59.525712039 +0900
--- linux-6.12.116-xlnx-v2025.1/net/ipv4/af_inet.c	2026-11-30 17:50:27.588431499 +0900
***************
*** 122,127 ****
--- 122,128 ----
  #include <net/rps.h>
  
  #include <trace/events/sock.h>
+ #include <xen/pvcalls.h>
  
  /* The inetsw table contains everything that inet_create needs to
   * build a new socket.
*************** static int __init inet_init(void)
*** 1965,1970 ****
--- 1966,1976 ----
  	for (r = &inetsw[0]; r < &inetsw[SOCK_MAX]; ++r)
  		INIT_LIST_HEAD(r);
  
+ 	if (pvcalls) {
+ 		pr_info("Enabling pvcalls for AF_INET SOCK_STREAM\n");
+ 		inetsw_array[0].ops = &pvcalls_stream_ops;
+ 	}
+ 
  	for (q = inetsw_array; q < &inetsw_array[INETSW_ARRAY_LEN]; ++q)
  		inet_register_protosw(q);
  
```

###### Make 101_net-ipv4.patch

```console
shell$ cd linux-6.12.117-xlnx-v2025.1
shell$ git checkout linux-6.12.117-xlnx-v2025.1-2
shell$ patch -p1 < ../patches/linux-6.12.116-xlnx-v2025.1/101_net-ipv4.patch
patching file net/ipv4/af_inet.c
Hunk #2 succeeded at 1969 (offset 3 lines).
```

```console
shell$ rm net/ipv4/af_inet.c.orig
shell$ git add --all
shell$ git commit -m '[patch] 101_net-ipv4.patch'
shell$ git diff HEAD^ > ../patches/linux-6.12.117-xlnx-v2025.1/101_net-ipv4.patch
```

##### 210_drivers-gpu-drm.patch

###### drivers/gpu/drm/panel/panel-simple.c

```console
shell$ diff -p linux-6.12.116/drivers/gpu/drm/panel/panel-simple.c linux-6.12.117/drivers/gpu/drm/panel/panel-simple.c
*** linux-6.12.116/drivers/gpu/drm/panel/panel-simple.c	2026-11-30 17:39:56.776479699 +0900
--- linux-6.12.117/drivers/gpu/drm/panel/panel-simple.c	2026-12-01 05:44:46.071589497 +0900
*************** static const struct of_device_id platfor
*** 4895,4900 ****
--- 4895,4903 ----
  		.compatible = "koe,tx31d200vm0baa",
  		.data = &koe_tx31d200vm0baa,
  	}, {
+ 		.compatible = "kyo,tcg070wvlq",
+ 		.data = &lg_lb070wv8,
+ 	}, {
  		.compatible = "kyo,tcg121xglp",
  		.data = &kyo_tcg121xglp,
  	}, {
```

```console
shell$ diff -p linux-6.12.116/drivers/gpu/drm/panel/panel-simple.c linux-6.12.116-xlnx-v2025.1/drivers/gpu/drm/panel/panel-simple.c
*** linux-6.12.116/drivers/gpu/drm/panel/panel-simple.c	2026-11-30 17:39:56.776479699 +0900
--- linux-6.12.116-xlnx-v2025.1/drivers/gpu/drm/panel/panel-simple.c	2026-11-30 17:50:30.697842624 +0900
*************** static const struct panel_desc_dsi auo_b
*** 5191,5196 ****
--- 5191,5223 ----
  	.lanes = 4,
  };
  
+ static const struct drm_display_mode auo_b101uan01_mode = {
+ 	.clock = 154500,
+ 	.hdisplay = 1920,
+ 	.hsync_start = 1920 + 185,
+ 	.hsync_end = 1920 + 185,
+ 	.htotal = 1920 + 185 + 925,
+ 	.vdisplay = 1200,
+ 	.vsync_start = 1200 + 3,
+ 	.vsync_end = 1200 + 3 + 5,
+ 	.vtotal = 1200 + 3 + 5 + 4,
+ };
+ 
+ static const struct panel_desc_dsi auo_b101uan01 = {
+ 	.desc = {
+ 		.modes = &auo_b101uan01_mode,
+ 		.num_modes = 1,
+ 		.bpc = 8,
+ 		.size = {
+ 			.width = 108,
+ 			.height = 272,
+ 		},
+ 	},
+ 	.flags = MIPI_DSI_MODE_VIDEO | MIPI_DSI_MODE_VIDEO_SYNC_PULSE,
+ 	.format = MIPI_DSI_FMT_RGB888,
+ 	.lanes = 4,
+ };
+ 
  static const struct drm_display_mode boe_tv080wum_nl0_mode = {
  	.clock = 160000,
  	.hdisplay = 1200,
*************** static const struct of_device_id dsi_of_
*** 5370,5375 ****
--- 5397,5405 ----
  		.compatible = "auo,b080uan01",
  		.data = &auo_b080uan01
  	}, {
+ 		.compatible = "auo,b101uan01",
+ 		.data = &auo_b101uan01
+ 	}, {
  		.compatible = "boe,tv080wum-nl0",
  		.data = &boe_tv080wum_nl0
  	}, {
```

###### Make 210_drivers-gpu-drm.patch

```console
shell$ cd linux-6.12.117-xlnx-v2025.1
shell$ git checkout linux-6.12.117-xlnx-v2025.1-2
shell$ patch -p1 < ../patches/linux-6.12.116-xlnx-v2025.1/210_drivers-gpu-drm.patch
patching file Documentation/devicetree/bindings/display/xlnx/amd,mmi-dc.yaml
patching file Documentation/devicetree/bindings/display/xlnx/bridge.txt
patching file Documentation/devicetree/bindings/display/xlnx/xlnx,dp-tx.yaml
patching file Documentation/devicetree/bindings/display/xlnx/xlnx,dsi.txt
patching file Documentation/devicetree/bindings/display/xlnx/xlnx,mixer.txt
patching file Documentation/devicetree/bindings/display/xlnx/xlnx,pl-disp.txt
patching file Documentation/devicetree/bindings/display/xlnx/xlnx,sdi-tx.yaml
patching file Documentation/devicetree/bindings/display/xlnx/xlnx,v-hdmi-txss1.yaml
patching file Documentation/devicetree/bindings/display/xlnx/xlnx,vpss-csc.yaml
patching file Documentation/devicetree/bindings/display/xlnx/xlnx,vpss-scaler.yaml
patching file Documentation/devicetree/bindings/display/xlnx/xlnx,vtc.txt
patching file Documentation/devicetree/bindings/display/xlnx/xlnx,zynqmp-dpsub.yaml
patching file Documentation/gpu/drivers.rst
patching file Documentation/gpu/zynqmp.rst
patching file drivers/gpu/drm/display/drm_hdmi_helper.c
patching file drivers/gpu/drm/drm_atomic_state_helper.c
patching file drivers/gpu/drm/drm_atomic_uapi.c
patching file drivers/gpu/drm/drm_connector.c
patching file drivers/gpu/drm/drm_edid.c
patching file drivers/gpu/drm/drm_fb_dma_helper.c
patching file drivers/gpu/drm/drm_fourcc.c
patching file drivers/gpu/drm/drm_framebuffer.c
patching file drivers/gpu/drm/panel/panel-simple.c
Hunk #1 succeeded at 5194 (offset 3 lines).
Hunk #2 succeeded at 5399 (offset 3 lines).
patching file drivers/gpu/drm/xlnx/Kconfig
patching file drivers/gpu/drm/xlnx/Makefile
patching file drivers/gpu/drm/xlnx/hdcp/Makefile
patching file drivers/gpu/drm/xlnx/hdcp/xhdcp1x_tx.c
patching file drivers/gpu/drm/xlnx/hdcp/xhdcp1x_tx.h
patching file drivers/gpu/drm/xlnx/hdcp/xhdcp2x_tx.c
patching file drivers/gpu/drm/xlnx/hdcp/xhdcp2x_tx.h
patching file drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp1x_keymngt.c
patching file drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp1x_tx.c
patching file drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp1x_tx.h
patching file drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp2x_crypt.c
patching file drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp2x_tx.c
patching file drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp2x_tx.h
patching file drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp_sha1.c
patching file drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp_sha1.h
patching file drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp_tx.c
patching file drivers/gpu/drm/xlnx/hdcp/xlnx_hdcp_tx.h
patching file drivers/gpu/drm/xlnx/mmi_dc.c
patching file drivers/gpu/drm/xlnx/mmi_dc.h
patching file drivers/gpu/drm/xlnx/mmi_dc_kms.c
patching file drivers/gpu/drm/xlnx/mmi_dc_plane.c
patching file drivers/gpu/drm/xlnx/xlnx_bridge.c
patching file drivers/gpu/drm/xlnx/xlnx_bridge.h
patching file drivers/gpu/drm/xlnx/xlnx_crtc.c
patching file drivers/gpu/drm/xlnx/xlnx_crtc.h
patching file drivers/gpu/drm/xlnx/xlnx_csc.c
patching file drivers/gpu/drm/xlnx/xlnx_dptx.c
patching file drivers/gpu/drm/xlnx/xlnx_drv.c
patching file drivers/gpu/drm/xlnx/xlnx_drv.h
patching file drivers/gpu/drm/xlnx/xlnx_dsi.c
patching file drivers/gpu/drm/xlnx/xlnx_fb.c
patching file drivers/gpu/drm/xlnx/xlnx_fb.h
patching file drivers/gpu/drm/xlnx/xlnx_gem.c
patching file drivers/gpu/drm/xlnx/xlnx_gem.h
patching file drivers/gpu/drm/xlnx/xlnx_hdmi.c
patching file drivers/gpu/drm/xlnx/xlnx_mixer.c
patching file drivers/gpu/drm/xlnx/xlnx_pl_disp.c
patching file drivers/gpu/drm/xlnx/xlnx_scaler.c
patching file drivers/gpu/drm/xlnx/xlnx_sdi.c
patching file drivers/gpu/drm/xlnx/xlnx_sdi_modes.h
patching file drivers/gpu/drm/xlnx/xlnx_sdi_timing.c
patching file drivers/gpu/drm/xlnx/xlnx_sdi_timing.h
patching file drivers/gpu/drm/xlnx/xlnx_vtc.c
patching file drivers/gpu/drm/xlnx/zynqmp_disp.c
patching file drivers/gpu/drm/xlnx/zynqmp_disp.h
patching file drivers/gpu/drm/xlnx/zynqmp_disp_regs.h
patching file drivers/gpu/drm/xlnx/zynqmp_dp.c
patching file drivers/gpu/drm/xlnx/zynqmp_dp.h
patching file drivers/gpu/drm/xlnx/zynqmp_dp_audio.c
patching file drivers/gpu/drm/xlnx/zynqmp_dpsub.c
patching file drivers/gpu/drm/xlnx/zynqmp_dpsub.h
patching file drivers/gpu/drm/xlnx/zynqmp_kms.c
patching file include/drm/display/drm_dp.h
patching file include/drm/display/drm_hdmi_helper.h
patching file include/drm/drm_connector.h
patching file include/drm/drm_edid.h
patching file include/drm/drm_fourcc.h
patching file include/drm/drm_mode_config.h
patching file include/dt-bindings/drm/mipi-dsi.h
patching file include/uapi/drm/drm_fourcc.h
patching file include/uapi/drm/drm_mode.h
```

```console
shell$ rm drivers/gpu/drm/panel/panel-simple.c.orig
shell$ git add --all
shell$ git commit -m '[patch] 210_drivers-gpu-drm.patch'
shell$ git diff HEAD^ > ../patches/linux-6.12.117-xlnx-v2025.1/210_drivers-gpu-drm.patch
```

##### 228_drivers-mtd.patch

###### drivers/mtd/spi-nor/core.c

```console
shell$ diff -p linux-6.12.116/drivers/mtd/spi-nor/core.c linux-6.12.117/drivers/mtd/spi-nor/core.c
*** linux-6.12.116/drivers/mtd/spi-nor/core.c	2026-11-30 17:39:57.445985857 +0900
--- linux-6.12.117/drivers/mtd/spi-nor/core.c	2026-12-01 05:44:46.583594418 +0900
*************** int spi_nor_prep_and_lock(struct spi_nor
*** 1292,1297 ****
--- 1292,1300 ----
  		ret = wait_event_killable(nor->rww.wait,
  					  spi_nor_rww_start_exclusive(nor));
  
+ 	if (ret)
+ 		spi_nor_unprep(nor);
+ 
  	return ret;
  }
  
*************** static int spi_nor_prep_and_lock_pe(stru
*** 1369,1374 ****
--- 1372,1380 ----
  		ret = wait_event_killable(nor->rww.wait,
  					  spi_nor_rww_start_pe(nor, start, len));
  
+ 	if (ret)
+ 		spi_nor_unprep(nor);
+ 
  	return ret;
  }
  
*************** static int spi_nor_prep_and_lock_rd(stru
*** 1448,1453 ****
--- 1454,1462 ----
  		ret = wait_event_killable(nor->rww.wait,
  					  spi_nor_rww_start_rd(nor, start, len));
  
+ 	if (ret)
+ 		spi_nor_unprep(nor);
+ 
  	return ret;
  }
  
```

```console
shell$ diff -p linux-6.12.116/drivers/mtd/spi-nor/core.c linux-6.12.116-xlnx-v2025.1/drivers/mtd/spi-nor/core.c
*** linux-6.12.116/drivers/mtd/spi-nor/core.c	2026-11-30 17:39:57.445985857 +0900
--- linux-6.12.116-xlnx-v2025.1/drivers/mtd/spi-nor/core.c	2026-11-30 17:50:36.034739088 +0900
***************
*** 21,26 ****
--- 21,27 ----
  #include <linux/sizes.h>
  #include <linux/slab.h>
  #include <linux/spi/flash.h>
+ #include <linux/mtd/cfi.h>
  
  #include "core.h"
  
***************
*** 43,48 ****
--- 44,52 ----
  #define SPI_NOR_SRST_SLEEP_MIN 200
  #define SPI_NOR_SRST_SLEEP_MAX 400
  
+ /* Perform a device reset */
+ static int spi_nor_hw_reset(struct spi_nor *nor);
+ 
  /**
   * spi_nor_get_cmd_ext() - Get the command opcode extension based on the
   *			   extension type.
*************** static ssize_t spi_nor_spimem_write_data
*** 276,282 ****
  	if (spi_nor_spimem_bounce(nor, &op))
  		memcpy(nor->bouncebuf, buf, op.data.nbytes);
  
! 	if (nor->dirmap.wdesc) {
  		nbytes = spi_mem_dirmap_write(nor->dirmap.wdesc, op.addr.val,
  					      op.data.nbytes, op.data.buf.out);
  	} else {
--- 280,286 ----
  	if (spi_nor_spimem_bounce(nor, &op))
  		memcpy(nor->bouncebuf, buf, op.data.nbytes);
  
! 	if (nor->dirmap.wdesc && !(nor->info->flags & SST_WRITE)) {
  		nbytes = spi_mem_dirmap_write(nor->dirmap.wdesc, op.addr.val,
  					      op.data.nbytes, op.data.buf.out);
  	} else {
*************** static ssize_t spi_nor_spimem_write_data
*** 301,306 ****
--- 305,316 ----
  ssize_t spi_nor_write_data(struct spi_nor *nor, loff_t to, size_t len,
  			   const u8 *buf)
  {
+ 	int ret;
+ 
+ 	ret = spi_nor_write_enable(nor);
+ 	if (ret)
+ 		return ret;
+ 
  	if (nor->spimem)
  		return spi_nor_spimem_write_data(nor, to, len, buf);
  
*************** int spi_nor_read_id(struct spi_nor *nor,
*** 448,461 ****
   */
  int spi_nor_read_sr(struct spi_nor *nor, u8 *sr)
  {
  	int ret;
  
  	if (nor->spimem) {
  		struct spi_mem_op op = SPI_NOR_RDSR_OP(sr);
  
  		if (nor->reg_proto == SNOR_PROTO_8_8_8_DTR) {
! 			op.addr.nbytes = nor->params->rdsr_addr_nbytes;
! 			op.dummy.nbytes = nor->params->rdsr_dummy;
  			/*
  			 * We don't want to read only one byte in DTR mode. So,
  			 * read 2 and then discard the second byte.
--- 458,472 ----
   */
  int spi_nor_read_sr(struct spi_nor *nor, u8 *sr)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	int ret;
  
  	if (nor->spimem) {
  		struct spi_mem_op op = SPI_NOR_RDSR_OP(sr);
  
  		if (nor->reg_proto == SNOR_PROTO_8_8_8_DTR) {
! 			op.addr.nbytes = params->rdsr_addr_nbytes;
! 			op.dummy.nbytes = params->rdsr_dummy;
  			/*
  			 * We don't want to read only one byte in DTR mode. So,
  			 * read 2 and then discard the second byte.
*************** int spi_nor_read_sr(struct spi_nor *nor,
*** 463,479 ****
  			op.data.nbytes = 2;
  		}
  
  		spi_nor_spimem_setup_op(nor, &op, nor->reg_proto);
  
  		ret = spi_mem_exec_op(nor->spimem, &op);
  	} else {
! 		ret = spi_nor_controller_ops_read_reg(nor, SPINOR_OP_RDSR, sr,
! 						      1);
  	}
  
  	if (ret)
  		dev_dbg(nor->dev, "error %d reading SR\n", ret);
  
  	return ret;
  }
  
--- 474,502 ----
  			op.data.nbytes = 2;
  		}
  
+ 		if (nor->flags & SNOR_F_HAS_PARALLEL)
+ 			op.data.nbytes = 2;
+ 
  		spi_nor_spimem_setup_op(nor, &op, nor->reg_proto);
  
  		ret = spi_mem_exec_op(nor->spimem, &op);
  	} else {
! 		if (nor->flags & SNOR_F_HAS_PARALLEL)
! 			ret = spi_nor_controller_ops_read_reg(nor,
! 							      SPINOR_OP_RDSR,
! 							      sr, 2);
! 		else
! 			ret = spi_nor_controller_ops_read_reg(nor,
! 							      SPINOR_OP_RDSR,
! 							      sr, 1);
  	}
  
  	if (ret)
  		dev_dbg(nor->dev, "error %d reading SR\n", ret);
  
+ 	if (nor->flags & SNOR_F_HAS_PARALLEL)
+ 		sr[0] |= sr[1];
+ 
  	return ret;
  }
  
*************** int spi_nor_set_4byte_addr_mode_brwr(str
*** 603,608 ****
--- 626,748 ----
  }
  
  /**
+  * spi_nor_write_ear() - Write Extended Address Register.
+  * @nor:	pointer to 'struct spi_nor'.
+  * @addr:	value to write to the Extended Address Register.
+  *
+  * Return: 0 on success, -errno otherwise.
+  */
+ static int spi_nor_write_ear(struct spi_nor *nor, u32 addr)
+ {
+ 	u8 code = SPINOR_OP_WREAR;
+ 	u32 ear;
+ 	int ret;
+ 	struct mtd_info *mtd = &nor->mtd;
+ 
+ #define OFFSET_16_MB 0x1000000
+ 	/* Wait until finished previous write command. */
+ 	if (spi_nor_wait_till_ready(nor))
+ 		return 1;
+ 
+ 	ret = spi_nor_write_enable(nor);
+ 	if (ret)
+ 		return ret;
+ 
+ 	if (mtd->size <= OFFSET_16_MB)
+ 		return 0;
+ 	else if (((nor->flags & SNOR_F_HAS_PARALLEL) ||
+ 		  (nor->flags & SNOR_F_HAS_STACKED)) &&
+ 		 mtd->size <= OFFSET_16_MB * SNOR_FLASH_CNT_MAX)
+ 		return 0;
+ 
+ 	if (!(nor->flags & SNOR_F_HAS_PARALLEL) || !(nor->flags & SNOR_F_HAS_STACKED))
+ 		addr = addr % (u32)mtd->size;
+ 	else
+ 		addr = addr % (u32)(mtd->size >> 0x1);
+ 
+ 	ear = addr >> 24;
+ 
+ 	if (!(nor->flags & SNOR_F_HAS_STACKED) && ear == nor->curbank)
+ 		return 0;
+ 
+ 	if ((nor->flags & SNOR_F_HAS_STACKED) && mtd->size <= 0x2000000)
+ 		return 0;
+ 
+ 	if (nor->info->id->bytes[0] == CFI_MFR_AMD)
+ 		code = SPINOR_OP_BRWR;
+ 	if (nor->info->id->bytes[0] == CFI_MFR_ST ||
+ 	    nor->info->id->bytes[0] == CFI_MFR_MACRONIX ||
+ 	    nor->info->id->bytes[0] == CFI_MFR_PMC) {
+ 		spi_nor_write_enable(nor);
+ 		code = SPINOR_OP_WREAR;
+ 	}
+ 	nor->bouncebuf[0] = ear;
+ 
+ 	if (nor->spimem) {
+ 		struct spi_mem_op op =
+ 			SPI_MEM_OP(SPI_MEM_OP_CMD(code, 0),
+ 				   SPI_MEM_OP_NO_ADDR,
+ 				   SPI_MEM_OP_NO_DUMMY,
+ 				   SPI_MEM_OP_DATA_OUT(1, nor->bouncebuf, 0));
+ 
+ 		spi_nor_spimem_setup_op(nor, &op, nor->reg_proto);
+ 
+ 		ret = spi_mem_exec_op(nor->spimem, &op);
+ 	} else {
+ 		ret = spi_nor_controller_ops_write_reg(nor, code, nor->bouncebuf, 1);
+ 		if (ret < 0)
+ 			return ret;
+ 	}
+ 
+ 	nor->curbank = ear;
+ 
+ 	return ret;
+ }
+ 
+ /**
+  * read_ear - Get the extended/bank address register value
+  * @nor:	Pointer to the flash control structure
+  * @info:	Pointer to the flash info structure
+  *
+  * This routine reads the Extended/bank address register value
+  *
+  * Return:	Negative if error occurred.
+  */
+ static int read_ear(struct spi_nor *nor, struct flash_info *info)
+ {
+ 	int ret;
+ 	u8 code;
+ 
+ 	/* This is actually Spansion */
+ 	if (nor->info->id->bytes[0] == CFI_MFR_AMD)
+ 		code = SPINOR_OP_BRRD;
+ 	/* This is actually Micron */
+ 	else if (nor->info->id->bytes[0] == CFI_MFR_ST ||
+ 		 nor->info->id->bytes[0] == CFI_MFR_MACRONIX ||
+ 		 nor->info->id->bytes[0] == CFI_MFR_PMC)
+ 		code = SPINOR_OP_RDEAR;
+ 	else
+ 		return -EINVAL;
+ 	if (nor->spimem) {
+ 		struct spi_mem_op op =
+ 			SPI_MEM_OP(SPI_MEM_OP_CMD(code, 1),
+ 				   SPI_MEM_OP_NO_ADDR,
+ 				   SPI_MEM_OP_NO_DUMMY,
+ 				   SPI_MEM_OP_DATA_IN(1, nor->bouncebuf, 1));
+ 
+ 		ret = spi_mem_exec_op(nor->spimem, &op);
+ 	} else {
+ 		ret = nor->controller_ops->read_reg(nor, code, nor->bouncebuf, 1);
+ 	}
+ 	if (ret < 0) {
+ 		pr_err("error %d reading EAR\n", ret);
+ 		return ret;
+ 	}
+ 
+ 	return nor->bouncebuf[0];
+ }
+ 
+ /**
   * spi_nor_sr_ready() - Query the Status Register to see if the flash is ready
   * for new commands.
   * @nor:	pointer to 'struct spi_nor'.
*************** static void spi_nor_unlock_rdst(struct s
*** 688,701 ****
  static int spi_nor_ready(struct spi_nor *nor)
  {
  	int ret;
  
  	ret = spi_nor_lock_rdst(nor);
  	if (ret)
  		return 0;
  
  	/* Flashes might override the standard routine. */
! 	if (nor->params->ready)
! 		ret = nor->params->ready(nor);
  	else
  		ret = spi_nor_sr_ready(nor);
  
--- 828,842 ----
  static int spi_nor_ready(struct spi_nor *nor)
  {
  	int ret;
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  
  	ret = spi_nor_lock_rdst(nor);
  	if (ret)
  		return 0;
  
  	/* Flashes might override the standard routine. */
! 	if (params->ready)
! 		ret = params->ready(nor);
  	else
  		ret = spi_nor_sr_ready(nor);
  
*************** int spi_nor_global_block_unlock(struct s
*** 794,799 ****
--- 935,941 ----
   */
  int spi_nor_write_sr(struct spi_nor *nor, const u8 *sr, size_t len)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	int ret;
  
  	ret = spi_nor_write_enable(nor);
*************** int spi_nor_write_sr(struct spi_nor *nor
*** 803,808 ****
--- 945,953 ----
  	if (nor->spimem) {
  		struct spi_mem_op op = SPI_NOR_WRSR_OP(sr, len);
  
+ 		if (nor->reg_proto == SNOR_PROTO_8_8_8_DTR)
+ 			op.addr.nbytes = params->wrsr_dummy;
+ 
  		spi_nor_spimem_setup_op(nor, &op, nor->reg_proto);
  
  		ret = spi_mem_exec_op(nor->spimem, &op);
*************** static int spi_nor_write_sr1_and_check(s
*** 861,866 ****
--- 1006,1012 ----
   */
  static int spi_nor_write_16bit_sr_and_check(struct spi_nor *nor, u8 sr1)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	int ret;
  	u8 *sr_cr = nor->bouncebuf;
  	u8 cr_written;
*************** static int spi_nor_write_16bit_sr_and_ch
*** 872,878 ****
  			return ret;
  	} else if (spi_nor_get_protocol_width(nor->read_proto) == 4 &&
  		   spi_nor_get_protocol_width(nor->write_proto) == 4 &&
! 		   nor->params->quad_enable) {
  		/*
  		 * If the Status Register 2 Read command (35h) is not
  		 * supported, we should at least be sure we don't
--- 1018,1024 ----
  			return ret;
  	} else if (spi_nor_get_protocol_width(nor->read_proto) == 4 &&
  		   spi_nor_get_protocol_width(nor->write_proto) == 4 &&
! 		   params->quad_enable) {
  		/*
  		 * If the Status Register 2 Read command (35h) is not
  		 * supported, we should at least be sure we don't
*************** static int spi_nor_read_sr2(struct spi_n
*** 1069,1082 ****
   */
  static int spi_nor_erase_die(struct spi_nor *nor, loff_t addr, size_t die_size)
  {
  	bool multi_die = nor->mtd.size != die_size;
  	int ret;
  
  	dev_dbg(nor->dev, " %lldKiB\n", (long long)(die_size >> 10));
  
  	if (nor->spimem) {
  		struct spi_mem_op op =
! 			SPI_NOR_DIE_ERASE_OP(nor->params->die_erase_opcode,
  					     nor->addr_nbytes, addr, multi_die);
  
  		spi_nor_spimem_setup_op(nor, &op, nor->reg_proto);
--- 1215,1233 ----
   */
  static int spi_nor_erase_die(struct spi_nor *nor, loff_t addr, size_t die_size)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	bool multi_die = nor->mtd.size != die_size;
  	int ret;
  
  	dev_dbg(nor->dev, " %lldKiB\n", (long long)(die_size >> 10));
  
+ 	ret = spi_nor_write_enable(nor);
+ 	if (ret)
+ 		return ret;
+ 
  	if (nor->spimem) {
  		struct spi_mem_op op =
! 			SPI_NOR_DIE_ERASE_OP(params->die_erase_opcode,
  					     nor->addr_nbytes, addr, multi_die);
  
  		spi_nor_spimem_setup_op(nor, &op, nor->reg_proto);
*************** static u8 spi_nor_convert_3to4_erase(u8
*** 1158,1174 ****
  
  static bool spi_nor_has_uniform_erase(const struct spi_nor *nor)
  {
! 	return !!nor->params->erase_map.uniform_region.erase_mask;
  }
  
  static void spi_nor_set_4byte_opcodes(struct spi_nor *nor)
  {
  	nor->read_opcode = spi_nor_convert_3to4_read(nor->read_opcode);
  	nor->program_opcode = spi_nor_convert_3to4_program(nor->program_opcode);
  	nor->erase_opcode = spi_nor_convert_3to4_erase(nor->erase_opcode);
  
  	if (!spi_nor_has_uniform_erase(nor)) {
! 		struct spi_nor_erase_map *map = &nor->params->erase_map;
  		struct spi_nor_erase_type *erase;
  		int i;
  
--- 1309,1329 ----
  
  static bool spi_nor_has_uniform_erase(const struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
! 
! 	return !!params->erase_map.uniform_region.erase_mask;
  }
  
  static void spi_nor_set_4byte_opcodes(struct spi_nor *nor)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
+ 
  	nor->read_opcode = spi_nor_convert_3to4_read(nor->read_opcode);
  	nor->program_opcode = spi_nor_convert_3to4_program(nor->program_opcode);
  	nor->erase_opcode = spi_nor_convert_3to4_erase(nor->erase_opcode);
  
  	if (!spi_nor_has_uniform_erase(nor)) {
! 		struct spi_nor_erase_map *map = &params->erase_map;
  		struct spi_nor_erase_type *erase;
  		int i;
  
*************** void spi_nor_unlock_and_unprep(struct sp
*** 1310,1315 ****
--- 1465,1471 ----
  /* Internal locking helpers for program and erase operations */
  static bool spi_nor_rww_start_pe(struct spi_nor *nor, loff_t start, size_t len)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct spi_nor_rww *rww = &nor->rww;
  	unsigned int used_banks = 0;
  	bool started = false;
*************** static bool spi_nor_rww_start_pe(struct
*** 1321,1327 ****
  	if (rww->ongoing_io || rww->ongoing_rd || rww->ongoing_pe)
  		goto busy;
  
! 	spi_nor_offset_to_banks(nor->params->bank_size, start, len, &first, &last);
  	for (bank = first; bank <= last; bank++) {
  		if (rww->used_banks & BIT(bank))
  			goto busy;
--- 1477,1483 ----
  	if (rww->ongoing_io || rww->ongoing_rd || rww->ongoing_pe)
  		goto busy;
  
! 	spi_nor_offset_to_banks(params->bank_size, start, len, &first, &last);
  	for (bank = first; bank <= last; bank++) {
  		if (rww->used_banks & BIT(bank))
  			goto busy;
*************** busy:
*** 1340,1352 ****
  
  static void spi_nor_rww_end_pe(struct spi_nor *nor, loff_t start, size_t len)
  {
  	struct spi_nor_rww *rww = &nor->rww;
  	u8 first, last;
  	int bank;
  
  	mutex_lock(&nor->lock);
  
! 	spi_nor_offset_to_banks(nor->params->bank_size, start, len, &first, &last);
  	for (bank = first; bank <= last; bank++)
  		rww->used_banks &= ~BIT(bank);
  
--- 1496,1509 ----
  
  static void spi_nor_rww_end_pe(struct spi_nor *nor, loff_t start, size_t len)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct spi_nor_rww *rww = &nor->rww;
  	u8 first, last;
  	int bank;
  
  	mutex_lock(&nor->lock);
  
! 	spi_nor_offset_to_banks(params->bank_size, start, len, &first, &last);
  	for (bank = first; bank <= last; bank++)
  		rww->used_banks &= ~BIT(bank);
  
*************** static void spi_nor_unlock_and_unprep_pe
*** 1387,1392 ****
--- 1544,1550 ----
  /* Internal locking helpers for read operations */
  static bool spi_nor_rww_start_rd(struct spi_nor *nor, loff_t start, size_t len)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct spi_nor_rww *rww = &nor->rww;
  	unsigned int used_banks = 0;
  	bool started = false;
*************** static bool spi_nor_rww_start_rd(struct
*** 1398,1404 ****
  	if (rww->ongoing_io || rww->ongoing_rd)
  		goto busy;
  
! 	spi_nor_offset_to_banks(nor->params->bank_size, start, len, &first, &last);
  	for (bank = first; bank <= last; bank++) {
  		if (rww->used_banks & BIT(bank))
  			goto busy;
--- 1556,1562 ----
  	if (rww->ongoing_io || rww->ongoing_rd)
  		goto busy;
  
! 	spi_nor_offset_to_banks(params->bank_size, start, len, &first, &last);
  	for (bank = first; bank <= last; bank++) {
  		if (rww->used_banks & BIT(bank))
  			goto busy;
*************** busy:
*** 1418,1430 ****
  
  static void spi_nor_rww_end_rd(struct spi_nor *nor, loff_t start, size_t len)
  {
  	struct spi_nor_rww *rww = &nor->rww;
  	u8 first, last;
  	int bank;
  
  	mutex_lock(&nor->lock);
  
! 	spi_nor_offset_to_banks(nor->params->bank_size, start, len, &first, &last);
  	for (bank = first; bank <= last; bank++)
  		nor->rww.used_banks &= ~BIT(bank);
  
--- 1576,1589 ----
  
  static void spi_nor_rww_end_rd(struct spi_nor *nor, loff_t start, size_t len)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct spi_nor_rww *rww = &nor->rww;
  	u8 first, last;
  	int bank;
  
  	mutex_lock(&nor->lock);
  
! 	spi_nor_offset_to_banks(params->bank_size, start, len, &first, &last);
  	for (bank = first; bank <= last; bank++)
  		nor->rww.used_banks &= ~BIT(bank);
  
*************** static void spi_nor_unlock_and_unprep_rd
*** 1468,1474 ****
   */
  int spi_nor_erase_sector(struct spi_nor *nor, u32 addr)
  {
! 	int i;
  
  	if (nor->spimem) {
  		struct spi_mem_op op =
--- 1627,1637 ----
   */
  int spi_nor_erase_sector(struct spi_nor *nor, u32 addr)
  {
! 	int i, ret;
! 
! 	ret = spi_nor_write_enable(nor);
! 	if (ret)
! 		return ret;
  
  	if (nor->spimem) {
  		struct spi_mem_op op =
*************** static int spi_nor_init_erase_cmd_list(s
*** 1623,1629 ****
  				       struct list_head *erase_list,
  				       u64 addr, u32 len)
  {
! 	const struct spi_nor_erase_map *map = &nor->params->erase_map;
  	const struct spi_nor_erase_type *erase, *prev_erase = NULL;
  	struct spi_nor_erase_region *region;
  	struct spi_nor_erase_command *cmd = NULL;
--- 1786,1793 ----
  				       struct list_head *erase_list,
  				       u64 addr, u32 len)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
! 	const struct spi_nor_erase_map *map = &params->erase_map;
  	const struct spi_nor_erase_type *erase, *prev_erase = NULL;
  	struct spi_nor_erase_region *region;
  	struct spi_nor_erase_command *cmd = NULL;
*************** static int spi_nor_erase_multi_sectors(s
*** 1698,1709 ****
  			if (ret)
  				goto destroy_erase_cmd_list;
  
- 			ret = spi_nor_write_enable(nor);
- 			if (ret) {
- 				spi_nor_unlock_device(nor);
- 				goto destroy_erase_cmd_list;
- 			}
- 
  			ret = spi_nor_erase_sector(nor, addr);
  			spi_nor_unlock_device(nor);
  			if (ret)
--- 1862,1867 ----
*************** static int spi_nor_erase_dice(struct spi
*** 1744,1749 ****
--- 1902,1915 ----
  		      (unsigned long)(nor->mtd.size / SZ_2M));
  
  	do {
+ 		u64 offset = addr;
+ 
+ 		if (nor->flags & SNOR_F_HAS_PARALLEL) {
+ 			u64 aux = offset;
+ 
+ 			ret = do_div(offset, nor->num_flash);
+ 			offset = aux;
+ 		}
  		ret = spi_nor_lock_device(nor);
  		if (ret)
  			return ret;
*************** static int spi_nor_erase_dice(struct spi
*** 1754,1760 ****
  			return ret;
  		}
  
! 		ret = spi_nor_erase_die(nor, addr, die_size);
  
  		spi_nor_unlock_device(nor);
  		if (ret)
--- 1920,1926 ----
  			return ret;
  		}
  
! 		ret = spi_nor_erase_die(nor, offset, die_size);
  
  		spi_nor_unlock_device(nor);
  		if (ret)
*************** static int spi_nor_erase_dice(struct spi
*** 1779,1792 ****
  static int spi_nor_erase(struct mtd_info *mtd, struct erase_info *instr)
  {
  	struct spi_nor *nor = mtd_to_spi_nor(mtd);
! 	u8 n_dice = nor->params->n_dice;
  	bool multi_die_erase = false;
- 	u32 addr, len, rem;
  	size_t die_size;
  	int ret;
  
  	dev_dbg(nor->dev, "at 0x%llx, len %lld\n", (long long)instr->addr,
  			(long long)instr->len);
  
  	if (spi_nor_has_uniform_erase(nor)) {
  		div_u64_rem(instr->len, mtd->erasesize, &rem);
--- 1945,1963 ----
  static int spi_nor_erase(struct mtd_info *mtd, struct erase_info *instr)
  {
  	struct spi_nor *nor = mtd_to_spi_nor(mtd);
! 	u32 addr, len, rem, offset, cur_cs_num = 0;
! 	struct spi_nor_flash_parameter *params;
  	bool multi_die_erase = false;
  	size_t die_size;
+ 	u8 n_dice;
  	int ret;
+ 	u64 sz;
  
  	dev_dbg(nor->dev, "at 0x%llx, len %lld\n", (long long)instr->addr,
  			(long long)instr->len);
+ 	params = spi_nor_get_params(nor, 0);
+ 	n_dice = params->n_dice;
+ 	sz = params->size;
  
  	if (spi_nor_has_uniform_erase(nor)) {
  		div_u64_rem(instr->len, mtd->erasesize, &rem);
*************** static int spi_nor_erase(struct mtd_info
*** 1809,1840 ****
  	if (ret)
  		return ret;
  
  	/* chip (die) erase? */
  	if ((len == mtd->size && !(nor->flags & SNOR_F_NO_OP_CHIP_ERASE)) ||
  	    multi_die_erase) {
! 		ret = spi_nor_erase_dice(nor, addr, len, die_size);
! 		if (ret)
! 			goto erase_err;
! 
! 	/* REVISIT in some cases we could speed up erasing large regions
! 	 * by using SPINOR_OP_SE instead of SPINOR_OP_BE_4K.  We may have set up
! 	 * to use "small sector erase", but that's not always optimal.
! 	 */
  
  	/* "sector"-at-a-time erase */
  	} else if (spi_nor_has_uniform_erase(nor)) {
  		while (len) {
  			ret = spi_nor_lock_device(nor);
  			if (ret)
  				goto erase_err;
  
! 			ret = spi_nor_write_enable(nor);
! 			if (ret) {
! 				spi_nor_unlock_device(nor);
! 				goto erase_err;
  			}
  
- 			ret = spi_nor_erase_sector(nor, addr);
  			spi_nor_unlock_device(nor);
  			if (ret)
  				goto erase_err;
--- 1980,2050 ----
  	if (ret)
  		return ret;
  
+ 	reinit_completion(&nor->spimem->request_completion);
  	/* chip (die) erase? */
  	if ((len == mtd->size && !(nor->flags & SNOR_F_NO_OP_CHIP_ERASE)) ||
  	    multi_die_erase) {
! 		if (nor->flags & SNOR_F_HAS_PARALLEL) {
! 			nor->spimem->spi->cs_index_mask = SPI_NOR_ENABLE_MULTI_CS;
! 			ret = spi_nor_erase_dice(nor, addr, len, die_size);
! 			if (ret)
! 				goto erase_err;
! 		} else {
! 			while (cur_cs_num < nor->num_flash) {
! 				nor->spimem->spi->cs_index_mask = 0x01 << cur_cs_num;
! 				if (!multi_die_erase)
! 					die_size = params->size;
! 				ret = spi_nor_erase_dice(nor, addr, len, die_size);
! 				if (ret)
! 					goto erase_err;
! 				cur_cs_num++;
! 				params = spi_nor_get_params(nor, cur_cs_num);
! 			}
  
+ 		}
  	/* "sector"-at-a-time erase */
  	} else if (spi_nor_has_uniform_erase(nor)) {
+ 		if (!(nor->flags & SNOR_F_HAS_PARALLEL)) {
+ 			while ((cur_cs_num < nor->num_flash) && (addr > sz - 1)) {
+ 				cur_cs_num++;
+ 				params = spi_nor_get_params(nor, cur_cs_num);
+ 				sz += params->size;
+ 			}
+ 		}
  		while (len) {
  			ret = spi_nor_lock_device(nor);
  			if (ret)
  				goto erase_err;
  
! 			offset = addr;
! 			if (nor->flags & SNOR_F_HAS_STACKED) {
! 				params = spi_nor_get_params(nor, cur_cs_num);
! 				offset -= (sz - params->size);
  			}
+ 			nor->spimem->spi->cs_index_mask = 1 << cur_cs_num;
+ 			/*
+ 			 * ADD NOTE: for why we are dividing the address by 2
+ 			 */
+ 			if (nor->flags & SNOR_F_HAS_PARALLEL) {
+ 				u64 aux = offset;
+ 
+ 				ret = do_div(aux, nor->num_flash);
+ 				offset = aux;
+ 				nor->spimem->spi->cs_index_mask = SPI_NOR_ENABLE_MULTI_CS;
+ 			}
+ 
+ 			if (nor->addr_nbytes == 3) {
+ 				/* Update Extended Address Register */
+ 				ret = spi_nor_write_ear(nor, offset);
+ 				if (ret)
+ 					goto erase_err;
+ 			}
+ 			ret = spi_nor_wait_till_ready(nor);
+ 			if (ret)
+ 				goto erase_err;
+ 
+ 			ret = spi_nor_erase_sector(nor, offset);
  
  			spi_nor_unlock_device(nor);
  			if (ret)
  				goto erase_err;
*************** static int spi_nor_erase(struct mtd_info
*** 1845,1862 ****
  
  			addr += mtd->erasesize;
  			len -= mtd->erasesize;
- 		}
  
  	/* erase multiple sectors */
  	} else {
! 		ret = spi_nor_erase_multi_sectors(nor, addr, len);
! 		if (ret)
! 			goto erase_err;
  	}
  
  	ret = spi_nor_write_disable(nor);
  
  erase_err:
  	spi_nor_unlock_and_unprep_pe(nor, instr->addr, instr->len);
  
  	return ret;
--- 2055,2114 ----
  
  			addr += mtd->erasesize;
  			len -= mtd->erasesize;
  
+ 			/*
+ 			 * Flash cross over condition in stacked mode.
+ 			 */
+ 			if ((nor->flags & SNOR_F_HAS_STACKED) && (addr > sz - 1) &&
+ 			    (cur_cs_num != nor->num_flash - 1)) {
+ 				cur_cs_num++;
+ 				params = spi_nor_get_params(nor, cur_cs_num);
+ 				sz += params->size;
+ 			}
+ 		}
  	/* erase multiple sectors */
  	} else {
! 		if (nor->flags & SNOR_F_HAS_PARALLEL) {
! 			u64 aux = addr;
! 
! 			ret = do_div(aux, nor->num_flash);
! 			offset = aux;
! 			ret = spi_nor_erase_multi_sectors(nor, offset, len);
! 			if (ret)
! 				goto erase_err;
! 		} else {
! 			u64 erase_len = 0;
! 
! 			/* Determine the flash from which the operation need to start */
! 			while ((cur_cs_num < nor->num_flash) && (addr > sz - 1)) {
! 				cur_cs_num++;
! 				params = spi_nor_get_params(nor, cur_cs_num);
! 				sz += params->size;
! 			}
! 			/* perform multi sector erase onec per Flash*/
! 			while (len) {
! 				erase_len = (len > (sz - addr)) ? (sz - addr) : len;
! 				offset = addr;
! 				nor->spimem->spi->cs_index_mask = 1 << cur_cs_num;
! 				if (nor->flags & SNOR_F_HAS_STACKED) {
! 					params = spi_nor_get_params(nor, cur_cs_num);
! 					offset -= (sz - params->size);
! 				}
! 				ret = spi_nor_erase_multi_sectors(nor, offset, erase_len);
! 				if (ret)
! 					goto erase_err;
! 				len -= erase_len;
! 				addr += erase_len;
! 				params = spi_nor_get_params(nor, cur_cs_num);
! 				sz += params->size;
! 			}
! 		}
  	}
  
  	ret = spi_nor_write_disable(nor);
  
  erase_err:
+ 	complete(&nor->spimem->request_completion);
  	spi_nor_unlock_and_unprep_pe(nor, instr->addr, instr->len);
  
  	return ret;
*************** static const struct flash_info *spi_nor_
*** 1989,1994 ****
--- 2241,2249 ----
  	const struct flash_info *part;
  	unsigned int i, j;
  
+ 	for (i = 0; i < SPI_NOR_MAX_ID_LEN; i++)
+ 		nor->spimem->device_id[i] = id[i];
+ 
  	for (i = 0; i < ARRAY_SIZE(manufacturers); i++) {
  		for (j = 0; j < manufacturers[i]->nparts; j++) {
  			part = &manufacturers[i]->parts[j];
*************** static int spi_nor_read(struct mtd_info
*** 2111,2133 ****
  			size_t *retlen, u_char *buf)
  {
  	struct spi_nor *nor = mtd_to_spi_nor(mtd);
  	loff_t from_lock = from;
! 	size_t len_lock = len;
! 	ssize_t ret;
  
  	dev_dbg(nor->dev, "from 0x%08x, len %zd\n", (u32)from, len);
  
  	ret = spi_nor_prep_and_lock_rd(nor, from_lock, len_lock);
  	if (ret)
  		return ret;
  
  	while (len) {
! 		loff_t addr = from;
  
  		if (nor->read_proto == SNOR_PROTO_8_8_8_DTR)
! 			ret = spi_nor_octal_dtr_read(nor, addr, len, buf);
  		else
! 			ret = spi_nor_read_data(nor, addr, len, buf);
  
  		if (ret == 0) {
  			/* We shouldn't see 0-length reads */
--- 2366,2514 ----
  			size_t *retlen, u_char *buf)
  {
  	struct spi_nor *nor = mtd_to_spi_nor(mtd);
+ 	struct spi_nor_flash_parameter *params;
+ 	ssize_t ret, read_len, len_lock =  len;
+ 	u8 bank, cur_bank, nxt_bank;
+ 	bool is_ofst_odd = false;
  	loff_t from_lock = from;
! 	u32 rem_bank_len = 0;
! 	u32 cur_cs_num = 0;
! 	u_char *readbuf;
! 	u32 bank_size;
! 	loff_t addr;
! 	u64 sz = 0;
  
+ #define OFFSET_16_MB 0x1000000
  	dev_dbg(nor->dev, "from 0x%08x, len %zd\n", (u32)from, len);
  
  	ret = spi_nor_prep_and_lock_rd(nor, from_lock, len_lock);
  	if (ret)
  		return ret;
  
+ 	params = spi_nor_get_params(nor, 0);
+ 	sz = params->size;
+ 
+ 	/*
+ 	 * When even number of flashes are connected in parallel and the
+ 	 * requested read length is odd then read (len + 1) from offset + 1
+ 	 * and ignore offset[0] data.
+ 	 */
+ 	if ((nor->flags & SNOR_F_HAS_PARALLEL) && (!(nor->num_flash % 2)) && (from & 0x01)) {
+ 		from = (loff_t)(from - 1);
+ 		len = (size_t)(len + 1);
+ 		is_ofst_odd = true;
+ 		readbuf = kmalloc(len, GFP_KERNEL);
+ 		if (!readbuf)
+ 			return -ENOMEM;
+ 	} else {
+ 		readbuf = buf;
+ 	}
+ 
+ 	if (!(nor->flags & SNOR_F_HAS_PARALLEL)) {
+ 		/* Determine the flash from which the operation need to start */
+ 		while ((cur_cs_num < nor->num_flash) && (from > sz - 1)) {
+ 			cur_cs_num++;
+ 			params = spi_nor_get_params(nor, cur_cs_num);
+ 			sz += params->size;
+ 		}
+ 	}
+ 
+ 	reinit_completion(&nor->spimem->request_completion);
+ 
  	while (len) {
! 		if (nor->addr_nbytes == 3) {
! 			if (nor->flags & SNOR_F_HAS_PARALLEL) {
! 				bank = (u32)from / (OFFSET_16_MB << 0x01);
! 				rem_bank_len = ((OFFSET_16_MB << 0x01) *
! 						(bank + 1)) - from;
! 			} else {
! 				bank = (u32)from / (OFFSET_16_MB);
! 				rem_bank_len = ((OFFSET_16_MB) * (bank + 1)) - from;
! 			}
! 		}
! 
! 		addr = from;
! 
! 		if (nor->flags & SNOR_F_HAS_PARALLEL) {
! 			u64 aux = addr;
! 
! 			ret = do_div(aux, nor->num_flash);
! 			addr = aux;
! 			nor->spimem->spi->cs_index_mask = SPI_NOR_ENABLE_MULTI_CS;
! 			read_len = len;
! 		} else {
! 			nor->spimem->spi->cs_index_mask = 1 << cur_cs_num;
! 			read_len = (len > (sz - addr)) ? (sz - addr) : len;
! 			params = spi_nor_get_params(nor, cur_cs_num);
! 			addr -= (sz - params->size);
! 		}
! 		if (nor->addr_nbytes == 4) {
! 			/*
! 			 * Some flash devices like N25Q512 have multiple dies
! 			 * in it. Read operation in these devices is bounded
! 			 * by its die segment. In a continuous read, across
! 			 * multiple dies, when the last byte of the selected
! 			 * die segment is read, the next byte read is the
! 			 * first byte of the same die segment. This is Die
! 			 * cross over issue. So to handle this issue, split
! 			 * a read transaction, that spans across multiple
! 			 * banks, into one read per bank. Bank size is 16MB
! 			 * for single and dual stacked mode and 32MB for dual
! 			 * parallel mode.
! 			 */
! 			if (nor->spimem->spi->multi_die) {
! 				unsigned long long addr_tmp = addr;
! 
! 				bank_size = OFFSET_16_MB;
! 				if (nor->flags & SNOR_F_HAS_PARALLEL)
! 					bank_size <<= 1;
! 				ret = do_div(addr_tmp, bank_size);
! 				cur_bank = addr_tmp;
! 				addr_tmp = addr + len;
! 				ret = do_div(addr_tmp, bank_size);
! 				nxt_bank = addr_tmp;
! 				if (cur_bank != nxt_bank) {
! 					rem_bank_len = ((bank_size *
! 							(cur_bank + 1)) - addr);
! 					if (nor->flags & SNOR_F_HAS_PARALLEL)
! 						rem_bank_len <<= 1;
! 				} else {
! 					if (nor->flags & SNOR_F_HAS_PARALLEL)
! 						rem_bank_len = mtd->size - (addr << 1);
! 					else
! 						rem_bank_len = mtd->size - addr;
! 				}
! 			} else {
! 				if (nor->flags & SNOR_F_HAS_PARALLEL)
! 					rem_bank_len = mtd->size - (addr << 1);
! 				else
! 					rem_bank_len = mtd->size - addr;
! 			}
! 		}
! 		if (nor->addr_nbytes == 3) {
! 			ret = spi_nor_write_enable(nor);
! 			if (ret)
! 				goto read_err;
! 			ret = spi_nor_write_ear(nor, addr);
! 			if (ret) {
! 				dev_err(nor->dev, "While writing ear register\n");
! 				goto read_err;
! 			}
! 		}
! 		if (len < rem_bank_len)
! 			read_len = len;
! 		else
! 			read_len = rem_bank_len;
! 
! 		/* Wait till previous write/erase is done. */
! 		ret = spi_nor_wait_till_ready(nor);
! 		if (ret)
! 			goto read_err;
  
  		if (nor->read_proto == SNOR_PROTO_8_8_8_DTR)
! 			ret = spi_nor_octal_dtr_read(nor, addr, read_len, readbuf);
  		else
! 			ret = spi_nor_read_data(nor, addr, read_len, readbuf);
  
  		if (ret == 0) {
  			/* We shouldn't see 0-length reads */
*************** static int spi_nor_read(struct mtd_info
*** 2137,2153 ****
  		if (ret < 0)
  			goto read_err;
  
! 		WARN_ON(ret > len);
! 		*retlen += ret;
  		buf += ret;
  		from += ret;
  		len -= ret;
  	}
  	ret = 0;
  
  read_err:
! 	spi_nor_unlock_and_unprep_rd(nor, from_lock, len_lock);
  
  	return ret;
  }
  
--- 2518,2561 ----
  		if (ret < 0)
  			goto read_err;
  
! 		WARN_ON(ret > read_len);
! 		if (is_ofst_odd) {
! 			/*
! 			 * Cannot read from odd offset in parallel mode.
! 			 * So read len + 1 from offset + 1 from the flash
! 			 * and copy len data from readbuf[1].
! 			 */
! 			memcpy(buf, (readbuf + 1), (len - 1));
! 			*retlen += (ret - 1);
! 		} else {
! 			*retlen += ret;
! 		}
  		buf += ret;
+ 		if (!is_ofst_odd)
+ 			readbuf += ret;
  		from += ret;
  		len -= ret;
+ 
+ 		/*
+ 		 * Flash cross over condition in stacked mode.
+ 		 *
+ 		 */
+ 		if ((nor->flags & SNOR_F_HAS_STACKED) && (from > sz - 1) &&
+ 		    (cur_cs_num != nor->num_flash - 1)) {
+ 			cur_cs_num++;
+ 			params = spi_nor_get_params(nor, cur_cs_num);
+ 			sz += params->size;
+ 		}
+ 
  	}
  	ret = 0;
  
  read_err:
! 	if (is_ofst_odd)
! 		kfree(readbuf);
  
+ 	complete(&nor->spimem->request_completion);
+ 	spi_nor_unlock_and_unprep_rd(nor, from_lock, len_lock);
  	return ret;
  }
  
*************** read_err:
*** 2161,2166 ****
--- 2569,2576 ----
  static int spi_nor_octal_dtr_write(struct spi_nor *nor, loff_t to, size_t len,
  				   const u8 *buf)
  {
+ 	struct spi_nor_flash_parameter *params;
+ 	u32 page_size;
  	u8 *tmp_buf;
  	size_t bytes_written;
  	loff_t start, end;
*************** static int spi_nor_octal_dtr_write(struc
*** 2169,2179 ****
  	if (IS_ALIGNED(to, 2) && IS_ALIGNED(len, 2))
  		return spi_nor_write_data(nor, to, len, buf);
  
! 	tmp_buf = kmalloc(nor->params->page_size, GFP_KERNEL);
  	if (!tmp_buf)
  		return -ENOMEM;
  
! 	memset(tmp_buf, 0xff, nor->params->page_size);
  
  	start = round_down(to, 2);
  	end = round_up(to + len, 2);
--- 2579,2592 ----
  	if (IS_ALIGNED(to, 2) && IS_ALIGNED(len, 2))
  		return spi_nor_write_data(nor, to, len, buf);
  
! 	params = spi_nor_get_params(nor, 0);
! 	page_size = params->page_size;
! 
! 	tmp_buf = kmalloc(page_size, GFP_KERNEL);
  	if (!tmp_buf)
  		return -ENOMEM;
  
! 	memset(tmp_buf, 0xff, page_size);
  
  	start = round_down(to, 2);
  	end = round_up(to + len, 2);
*************** static int spi_nor_write(struct mtd_info
*** 2222,2260 ****
  	size_t *retlen, const u_char *buf)
  {
  	struct spi_nor *nor = mtd_to_spi_nor(mtd);
! 	size_t i;
  	ssize_t ret;
! 	u32 page_size = nor->params->page_size;
  
  	dev_dbg(nor->dev, "to 0x%08x, len %zd\n", (u32)to, len);
  
  	ret = spi_nor_prep_and_lock_pe(nor, to, len);
  	if (ret)
  		return ret;
  
  	for (i = 0; i < len; ) {
  		ssize_t written;
! 		loff_t addr = to + i;
! 		size_t page_offset = addr & (page_size - 1);
  		/* the size of data remaining on the first page */
  		size_t page_remain = min_t(size_t, page_size - page_offset, len - i);
  
  		ret = spi_nor_lock_device(nor);
  		if (ret)
  			goto write_err;
  
- 		ret = spi_nor_write_enable(nor);
- 		if (ret) {
- 			spi_nor_unlock_device(nor);
- 			goto write_err;
- 		}
- 
  		if (nor->write_proto == SNOR_PROTO_8_8_8_DTR)
  			ret = spi_nor_octal_dtr_write(nor, addr, page_remain,
  						      buf + i);
! 		else
  			ret = spi_nor_write_data(nor, addr, page_remain,
  						 buf + i);
  		spi_nor_unlock_device(nor);
  		if (ret < 0)
  			goto write_err;
--- 2635,2781 ----
  	size_t *retlen, const u_char *buf)
  {
  	struct spi_nor *nor = mtd_to_spi_nor(mtd);
! 	struct spi_nor_flash_parameter *params;
! 	size_t page_offset, i;
! 	u32 page_size, cur_cs_num = 0, rem_bank_len = 0;
! 	loff_t addr;
  	ssize_t ret;
! 	u8 bank;
! 	u64 sz;
  
+ #define OFFSET_16_MB 0x1000000
  	dev_dbg(nor->dev, "to 0x%08x, len %zd\n", (u32)to, len);
  
  	ret = spi_nor_prep_and_lock_pe(nor, to, len);
  	if (ret)
  		return ret;
  
+ 	params = spi_nor_get_params(nor, 0);
+ 	page_size = params->page_size;
+ 	sz = params->size;
+ 
+ 	if (nor->flags & SNOR_F_HAS_PARALLEL) {
+ 		/*
+ 		 * When even number of flashes are connected in parallel and the
+ 		 * requested write length is odd then first write 2 bytes.
+ 		 */
+ 		if ((!(nor->num_flash % 2)) && (to & 0x01)) {
+ 			u8 two[2] = {0xff, buf[0]};
+ 			size_t written_len;
+ 
+ 			ret = spi_nor_write(mtd, to & ~1, 2, &written_len, two);
+ 			if (ret < 0)
+ 				return ret;
+ 			*retlen += 1; /* We've written only one actual byte */
+ 			++buf;
+ 			--len;
+ 			++to;
+ 		}
+ 		/*
+ 		 * Write operation are performed in page size chunks and in
+ 		 * parallel memories both the flashes are written simultaneously,
+ 		 * hence increase the page_size in multiple of the number of flash
+ 		 * connected in parallel.
+ 		 */
+ 		page_size *= nor->num_flash;
+ 
+ 	} else {
+ 		/* Determine the flash from which the operation need to start */
+ 		while ((cur_cs_num < nor->num_flash) && (to > sz - 1)) {
+ 			cur_cs_num++;
+ 			params = spi_nor_get_params(nor, cur_cs_num);
+ 			sz += params->size;
+ 		}
+ 	}
+ 
+ 	reinit_completion(&nor->spimem->request_completion);
+ 
  	for (i = 0; i < len; ) {
  		ssize_t written;
! 
! 		if (nor->addr_nbytes == 3) {
! 			if (nor->flags & SNOR_F_HAS_PARALLEL) {
! 				bank = (u32)to / (OFFSET_16_MB << 0x01);
! 				rem_bank_len = ((OFFSET_16_MB << 0x01) *
! 						(bank + 1)) - to;
! 			} else {
! 				bank = (u32)to / (OFFSET_16_MB);
! 				rem_bank_len = ((OFFSET_16_MB) * (bank + 1)) - to;
! 			}
! 		}
! 		addr = to + i;
! 
! 		/*
! 		 * If page_size is a power of two, the offset can be quickly
! 		 * calculated with an AND operation. On the other cases we
! 		 * need to do a modulus operation (more expensive).
! 		 */
! 		if (is_power_of_2(page_size)) {
! 			page_offset = addr & (page_size - 1);
! 		} else {
! 			u64 aux = addr;
! 
! 			page_offset = do_div(aux, page_size);
! 		}
  		/* the size of data remaining on the first page */
  		size_t page_remain = min_t(size_t, page_size - page_offset, len - i);
+ 		page_remain = min_t(size_t, page_size - page_offset, len - i);
+ 
+ 		if (nor->flags & SNOR_F_HAS_PARALLEL) {
+ 			u64 aux = addr;
+ 
+ 			ret = do_div(aux, nor->num_flash);
+ 			addr = aux;
+ 			nor->spimem->spi->cs_index_mask = SPI_NOR_ENABLE_MULTI_CS;
+ 		} else {
+ 			nor->spimem->spi->cs_index_mask = 1 << cur_cs_num;
+ 			params = spi_nor_get_params(nor, cur_cs_num);
+ 			addr -= (sz - params->size);
+ 		}
+ 		if (nor->addr_nbytes == 4)
+ 			rem_bank_len = mtd->size - addr;
+ 		if (nor->addr_nbytes == 3) {
+ 			ret = spi_nor_write_enable(nor);
+ 			if (ret)
+ 				goto write_err;
+ 			ret = spi_nor_write_ear(nor, addr);
+ 			if (ret) {
+ 				dev_err(nor->dev, "While writing ear register\n");
+ 				goto write_err;
+ 			}
+ 		}
+ 
+ 		if (nor->flags & SNOR_F_HAS_STACKED) {
+ 			if ((len - i) <= rem_bank_len) {
+ 				page_remain = min_t(size_t,
+ 						    page_size -
+ 						    page_offset, len - i);
+ 			} else {
+ 				/*
+ 				 * the size of data remaining
+ 				 * on the first page
+ 				 */
+ 				page_remain = min_t(size_t,
+ 						    page_size -
+ 						    page_offset, rem_bank_len);
+ 			}
+ 		} else {
+ 			page_remain = min_t(size_t,
+ 					    page_size -
+ 					    page_offset, len - i);
+ 		}
  
  		ret = spi_nor_lock_device(nor);
  		if (ret)
  			goto write_err;
  
  		if (nor->write_proto == SNOR_PROTO_8_8_8_DTR)
  			ret = spi_nor_octal_dtr_write(nor, addr, page_remain,
  						      buf + i);
!                 else
  			ret = spi_nor_write_data(nor, addr, page_remain,
  						 buf + i);
+ 
  		spi_nor_unlock_device(nor);
  		if (ret < 0)
  			goto write_err;
*************** static int spi_nor_write(struct mtd_info
*** 2265,2275 ****
  			goto write_err;
  		*retlen += written;
  		i += written;
  	}
  
  write_err:
  	spi_nor_unlock_and_unprep_pe(nor, to, len);
- 
  	return ret;
  }
  
--- 2786,2813 ----
  			goto write_err;
  		*retlen += written;
  		i += written;
+ 		if (written != page_remain) {
+ 			dev_err(nor->dev,
+ 				"While writing %zu bytes written %zd bytes\n",
+ 				page_remain, written);
+ 			ret = -EIO;
+ 			goto write_err;
+ 		}
+ 
+ 		/*
+ 		 * Flash cross over condition in stacked mode.
+ 		 */
+ 		if ((nor->flags & SNOR_F_HAS_STACKED) && ((to + i) > sz - 1) &&
+ 		    (cur_cs_num != nor->num_flash - 1)) {
+ 			cur_cs_num++;
+ 			params = spi_nor_get_params(nor, cur_cs_num);
+ 			sz += params->size;
+ 		}
  	}
  
  write_err:
+ 	complete(&nor->spimem->request_completion);
  	spi_nor_unlock_and_unprep_pe(nor, to, len);
  	return ret;
  }
  
*************** static int spi_nor_spimem_check_op(struc
*** 2386,2392 ****
  	 */
  	op->addr.nbytes = 4;
  	if (!spi_mem_supports_op(nor->spimem, op)) {
! 		if (nor->params->size > SZ_16M)
  			return -EOPNOTSUPP;
  
  		/* If flash size <= 16MB, 3 address bytes are sufficient */
--- 2924,2930 ----
  	 */
  	op->addr.nbytes = 4;
  	if (!spi_mem_supports_op(nor->spimem, op)) {
! 		if (nor->mtd.size > SZ_16M)
  			return -EOPNOTSUPP;
  
  		/* If flash size <= 16MB, 3 address bytes are sufficient */
*************** static int spi_nor_spimem_check_pp(struc
*** 2450,2456 ****
  static void
  spi_nor_spimem_adjust_hwcaps(struct spi_nor *nor, u32 *hwcaps)
  {
! 	struct spi_nor_flash_parameter *params = nor->params;
  	unsigned int cap;
  
  	/* X-X-X modes are not supported yet, mask them all. */
--- 2988,2994 ----
  static void
  spi_nor_spimem_adjust_hwcaps(struct spi_nor *nor, u32 *hwcaps)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	unsigned int cap;
  
  	/* X-X-X modes are not supported yet, mask them all. */
*************** static int spi_nor_select_read(struct sp
*** 2550,2555 ****
--- 3088,3094 ----
  			       u32 shared_hwcaps)
  {
  	int cmd, best_match = fls(shared_hwcaps & SNOR_HWCAPS_READ_MASK) - 1;
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	const struct spi_nor_read_command *read;
  
  	if (best_match < 0)
*************** static int spi_nor_select_read(struct sp
*** 2559,2565 ****
  	if (cmd < 0)
  		return -EINVAL;
  
! 	read = &nor->params->reads[cmd];
  	nor->read_opcode = read->opcode;
  	nor->read_proto = read->proto;
  
--- 3098,3104 ----
  	if (cmd < 0)
  		return -EINVAL;
  
! 	read = &params->reads[cmd];
  	nor->read_opcode = read->opcode;
  	nor->read_proto = read->proto;
  
*************** static int spi_nor_select_read(struct sp
*** 2580,2585 ****
--- 3119,3125 ----
  static int spi_nor_select_pp(struct spi_nor *nor,
  			     u32 shared_hwcaps)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	int cmd, best_match = fls(shared_hwcaps & SNOR_HWCAPS_PP_MASK) - 1;
  	const struct spi_nor_pp_command *pp;
  
*************** static int spi_nor_select_pp(struct spi_
*** 2590,2596 ****
  	if (cmd < 0)
  		return -EINVAL;
  
! 	pp = &nor->params->page_programs[cmd];
  	nor->program_opcode = pp->opcode;
  	nor->write_proto = pp->proto;
  	return 0;
--- 3130,3136 ----
  	if (cmd < 0)
  		return -EINVAL;
  
! 	pp = &params->page_programs[cmd];
  	nor->program_opcode = pp->opcode;
  	nor->write_proto = pp->proto;
  	return 0;
*************** spi_nor_select_uniform_erase(struct spi_
*** 2655,2661 ****
  
  static int spi_nor_select_erase(struct spi_nor *nor)
  {
! 	struct spi_nor_erase_map *map = &nor->params->erase_map;
  	const struct spi_nor_erase_type *erase = NULL;
  	struct mtd_info *mtd = &nor->mtd;
  	int i;
--- 3195,3202 ----
  
  static int spi_nor_select_erase(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
! 	struct spi_nor_erase_map *map = &params->erase_map;
  	const struct spi_nor_erase_type *erase = NULL;
  	struct mtd_info *mtd = &nor->mtd;
  	int i;
*************** static int spi_nor_select_erase(struct s
*** 2673,2679 ****
  		if (!erase)
  			return -EINVAL;
  		nor->erase_opcode = erase->opcode;
! 		mtd->erasesize = erase->size;
  		return 0;
  	}
  
--- 3214,3228 ----
  		if (!erase)
  			return -EINVAL;
  		nor->erase_opcode = erase->opcode;
! 		/*
! 		 * In parallel-memories the erase operation is
! 		 * performed on both the flashes simultaneously
! 		 * so, double the erasesize.
! 		 */
! 		if (nor->flags & SNOR_F_HAS_PARALLEL)
! 			mtd->erasesize = erase->size * 2;
! 		else
! 			mtd->erasesize = erase->size;
  		return 0;
  	}
  
*************** static int spi_nor_select_erase(struct s
*** 2691,2704 ****
  	if (!erase)
  		return -EINVAL;
  
! 	mtd->erasesize = erase->size;
  	return 0;
  }
  
  static int spi_nor_set_addr_nbytes(struct spi_nor *nor)
  {
! 	if (nor->params->addr_nbytes) {
! 		nor->addr_nbytes = nor->params->addr_nbytes;
  	} else if (nor->read_proto == SNOR_PROTO_8_8_8_DTR) {
  		/*
  		 * In 8D-8D-8D mode, one byte takes half a cycle to transfer. So
--- 3240,3267 ----
  	if (!erase)
  		return -EINVAL;
  
! 	/*
! 	 * In parallel-memories the erase operation is
! 	 * performed on both the flashes simultaneously
! 	 * so, double the erasesize.
! 	 */
! 	if (nor->flags & SNOR_F_HAS_PARALLEL)
! 		mtd->erasesize = erase->size * 2;
! 	else
! 		mtd->erasesize = erase->size;
  	return 0;
  }
  
  static int spi_nor_set_addr_nbytes(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
! 	struct device_node *np = spi_nor_get_flash_node(nor);
! 	struct device_node *np_spi;
! 	int status;
! 	int idx;
! 
! 	if (params->addr_nbytes) {
! 		nor->addr_nbytes = params->addr_nbytes;
  	} else if (nor->read_proto == SNOR_PROTO_8_8_8_DTR) {
  		/*
  		 * In 8D-8D-8D mode, one byte takes half a cycle to transfer. So
*************** static int spi_nor_set_addr_nbytes(struc
*** 2719,2727 ****
  		nor->addr_nbytes = 3;
  	}
  
! 	if (nor->addr_nbytes == 3 && nor->params->size > 0x1000000) {
! 		/* enable 4-byte addressing if the device exceeds 16MiB */
! 		nor->addr_nbytes = 4;
  	}
  
  	if (nor->addr_nbytes > SPI_NOR_MAX_ADDR_NBYTES) {
--- 3282,3348 ----
  		nor->addr_nbytes = 3;
  	}
  
! 	if (nor->addr_nbytes == 3 && params->size > 0x1000000) {
! 		np_spi = of_get_next_parent(np);
! 		if (of_property_match_string(np_spi, "compatible",
! 					     "xlnx,zynq-qspi-1.0") >= 0) {
! 			nor->addr_nbytes = 3;
! 			if (nor->flags & SNOR_F_HAS_PARALLEL) {
! 				/*
! 				 * In parallel mode both chip selects i.e., CS0 &
! 				 * CS1 need to be asserted simulatneously.
! 				 */
! 				nor->spimem->spi->cs_index_mask = SPI_NOR_ENABLE_MULTI_CS;
! 				params->set_4byte_addr_mode(nor, false);
! 			} else {
! 				for (idx = 0; idx < SNOR_FLASH_CNT_MAX; idx++) {
! 					params = spi_nor_get_params(nor, idx);
! 					if (params) {
! 						/*
! 						 * Set the appropriate CS index before
! 						 * issuing the command.
! 						 */
! 						nor->spimem->spi->cs_index_mask = 0x01 << idx;
! 						params->set_4byte_addr_mode(nor, false);
! 					}
! 				}
! 			}
! 			nor->spimem->spi->cs_index_mask = 0x01;
! 			status = read_ear(nor, (struct flash_info *)nor->info);
! 			if (status < 0)
! 				dev_warn(nor->dev, "failed to read ear reg\n");
! 			else
! 				nor->curbank = status & EAR_SEGMENT_MASK;
! 		} else if (of_property_match_string(np_spi, "compatible",
! 						    "xlnx,xps-spi-2.00.a") >= 0) {
! 			nor->addr_nbytes = 3;
! 			nor->spimem->spi->cs_index_mask = 0x01;
! 			params->set_4byte_addr_mode(nor, false);
! 
! 		} else {
! 			/* enable 4-byte addressing if the device exceeds 16MiB */
! 			nor->addr_nbytes = 4;
! 			if (nor->flags & SNOR_F_HAS_PARALLEL) {
! 				/*
! 				 * In parallel mode both chip selects i.e., CS0 &
! 				 * CS1 need to be asserted simulatneously.
! 				 */
! 				nor->spimem->spi->cs_index_mask = SPI_NOR_ENABLE_MULTI_CS;
! 				params->set_4byte_addr_mode(nor, true);
! 			} else {
! 				for (idx = 0; idx < SNOR_FLASH_CNT_MAX; idx++) {
! 					params = spi_nor_get_params(nor, idx);
! 					if (params) {
! 						/*
! 						 * Set the appropriate CS index before
! 						 * issuing the command.
! 						 */
! 						nor->spimem->spi->cs_index_mask = 0x01 << idx;
! 						params->set_4byte_addr_mode(nor, true);
! 					}
! 				}
! 			}
! 		}
  	}
  
  	if (nor->addr_nbytes > SPI_NOR_MAX_ADDR_NBYTES) {
*************** static int spi_nor_set_addr_nbytes(struc
*** 2741,2747 ****
  static int spi_nor_setup(struct spi_nor *nor,
  			 const struct spi_nor_hwcaps *hwcaps)
  {
! 	struct spi_nor_flash_parameter *params = nor->params;
  	u32 ignored_mask, shared_mask;
  	int err;
  
--- 3362,3368 ----
  static int spi_nor_setup(struct spi_nor *nor,
  			 const struct spi_nor_hwcaps *hwcaps)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	u32 ignored_mask, shared_mask;
  	int err;
  
*************** static void spi_nor_manufacturer_init_pa
*** 2825,2831 ****
   */
  static void spi_nor_no_sfdp_init_params(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = nor->params;
  	struct spi_nor_erase_map *map = &params->erase_map;
  	const struct flash_info *info = nor->info;
  	const u8 no_sfdp_flags = info->no_sfdp_flags;
--- 3446,3452 ----
   */
  static void spi_nor_no_sfdp_init_params(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct spi_nor_erase_map *map = &params->erase_map;
  	const struct flash_info *info = nor->info;
  	const u8 no_sfdp_flags = info->no_sfdp_flags;
*************** static void spi_nor_no_sfdp_init_params(
*** 2895,2900 ****
--- 3516,3522 ----
   */
  static void spi_nor_init_flags(struct spi_nor *nor)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct device_node *np = spi_nor_get_flash_node(nor);
  	const u16 flags = nor->info->flags;
  
*************** static void spi_nor_init_flags(struct sp
*** 2916,2928 ****
  			nor->flags |= SNOR_F_HAS_SR_TB_BIT6;
  	}
  
  	if (flags & SPI_NOR_4BIT_BP) {
  		nor->flags |= SNOR_F_HAS_4BIT_BP;
  		if (flags & SPI_NOR_BP3_SR_BIT6)
  			nor->flags |= SNOR_F_HAS_SR_BP3_BIT6;
  	}
  
! 	if (flags & SPI_NOR_RWW && nor->params->n_banks > 1 &&
  	    !nor->controller_ops)
  		nor->flags |= SNOR_F_RWW;
  }
--- 3538,3558 ----
  			nor->flags |= SNOR_F_HAS_SR_TB_BIT6;
  	}
  
+ 	if (flags & SPI_NOR_HAS_CR_TB)
+ 		nor->flags |= SNOR_F_HAS_CR_TB;
+ 
  	if (flags & SPI_NOR_4BIT_BP) {
  		nor->flags |= SNOR_F_HAS_4BIT_BP;
  		if (flags & SPI_NOR_BP3_SR_BIT6)
  			nor->flags |= SNOR_F_HAS_SR_BP3_BIT6;
+ 		else if (flags & SPI_NOR_BP3_SR_BIT5)
+ 			nor->flags |= SNOR_F_HAS_SR_BP3_BIT5;
  	}
  
! 	if (flags & NO_CHIP_ERASE)
! 		nor->flags |= SNOR_F_NO_OP_CHIP_ERASE;
! 
! 	if (flags & SPI_NOR_RWW && params->n_banks > 1 &&
  	    !nor->controller_ops)
  		nor->flags |= SNOR_F_RWW;
  }
*************** static void spi_nor_init_fixup_flags(str
*** 2956,2963 ****
   */
  static int spi_nor_late_init_params(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = nor->params;
! 	int ret;
  
  	if (nor->manufacturer && nor->manufacturer->fixups &&
  	    nor->manufacturer->fixups->late_init) {
--- 3586,3596 ----
   */
  static int spi_nor_late_init_params(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
! 	struct device_node *np = spi_nor_get_flash_node(nor);
! 	u64 flash_size[SNOR_FLASH_CNT_MAX];
! 	u32 idx = 0;
! 	int rc, ret;
  
  	if (nor->manufacturer && nor->manufacturer->fixups &&
  	    nor->manufacturer->fixups->late_init) {
*************** static int spi_nor_late_init_params(stru
*** 2975,2982 ****
  			return ret;
  	}
  
! 	if (!nor->params->die_erase_opcode)
! 		nor->params->die_erase_opcode = SPINOR_OP_CHIP_ERASE;
  
  	/* Default method kept for backward compatibility. */
  	if (!params->set_4byte_addr_mode)
--- 3608,3615 ----
  			return ret;
  	}
  
! 	if (!params->die_erase_opcode)
! 		params->die_erase_opcode = SPINOR_OP_CHIP_ERASE;
  
  	/* Default method kept for backward compatibility. */
  	if (!params->set_4byte_addr_mode)
*************** static int spi_nor_late_init_params(stru
*** 2988,2999 ****
  	 * NOR protection support. When locking_ops are not provided, we pick
  	 * the default ones.
  	 */
! 	if (nor->flags & SNOR_F_HAS_LOCK && !nor->params->locking_ops)
  		spi_nor_init_default_locking_ops(nor);
  
  	if (params->n_banks > 1)
  		params->bank_size = div_u64(params->size, params->n_banks);
  
  	return 0;
  }
  
--- 3621,3681 ----
  	 * NOR protection support. When locking_ops are not provided, we pick
  	 * the default ones.
  	 */
! 	if (nor->flags & SNOR_F_HAS_LOCK && !params->locking_ops)
  		spi_nor_init_default_locking_ops(nor);
  
  	if (params->n_banks > 1)
  		params->bank_size = div_u64(params->size, params->n_banks);
  
+ 	nor->num_flash = 0;
+ 
+ 	/*
+ 	 * The flashes that are connected in stacked mode should be of same make.
+ 	 * Except the flash size all other properties are identical for all the
+ 	 * flashes connected in stacked mode.
+ 	 * The flashes that are connected in parallel mode should be identical.
+ 	 */
+ 	while (idx < SNOR_FLASH_CNT_MAX) {
+ 		rc = of_property_read_u64_index(np, "stacked-memories", idx, &flash_size[idx]);
+ 		if (rc)
+ 			break;
+ 		idx++;
+ 		if (!(nor->flags & SNOR_F_HAS_STACKED))
+ 			nor->flags |= SNOR_F_HAS_STACKED;
+ 
+ 		nor->num_flash++;
+ 	}
+ 	idx = 0;
+ 	while (idx < SNOR_FLASH_CNT_MAX) {
+ 		rc = of_property_read_u64_index(np, "parallel-memories", idx, &flash_size[idx]);
+ 		if (rc)
+ 			break;
+ 		idx++;
+ 		if (!(nor->flags & SNOR_F_HAS_PARALLEL))
+ 			nor->flags |= SNOR_F_HAS_PARALLEL;
+ 
+ 		nor->num_flash++;
+ 	}
+ 
+ 	/*
+ 	 * By default one flash device should be connected
+ 	 * so, nor->num_flash is 1.
+ 	 */
+ 	if (!nor->num_flash)
+ 		nor->num_flash = 1;
+ 
+ 	if (nor->flags & (SNOR_F_HAS_STACKED | SNOR_F_HAS_PARALLEL)) {
+ 		for (idx = 1; idx < nor->num_flash; idx++) {
+ 			params = spi_nor_get_params(nor, idx);
+ 			params = devm_kzalloc(nor->dev, sizeof(*params), GFP_KERNEL);
+ 			if (params) {
+ 				memcpy(params, spi_nor_get_params(nor, 0), sizeof(*params));
+ 				params->size = flash_size[idx];
+ 				spi_nor_set_params(nor, idx, params);
+ 			}
+ 		}
+ 	}
+ 
  	return 0;
  }
  
*************** static int spi_nor_late_init_params(stru
*** 3007,3018 ****
   */
  static void spi_nor_sfdp_init_params_deprecated(struct spi_nor *nor)
  {
  	struct spi_nor_flash_parameter sfdp_params;
  
! 	memcpy(&sfdp_params, nor->params, sizeof(sfdp_params));
  
  	if (spi_nor_parse_sfdp(nor)) {
! 		memcpy(nor->params, &sfdp_params, sizeof(*nor->params));
  		nor->flags &= ~SNOR_F_4B_OPCODES;
  	}
  }
--- 3689,3701 ----
   */
  static void spi_nor_sfdp_init_params_deprecated(struct spi_nor *nor)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct spi_nor_flash_parameter sfdp_params;
  
! 	memcpy(&sfdp_params, params, sizeof(sfdp_params));
  
  	if (spi_nor_parse_sfdp(nor)) {
! 		memcpy(params, &sfdp_params, sizeof(*params));
  		nor->flags &= ~SNOR_F_4B_OPCODES;
  	}
  }
*************** static void spi_nor_init_params_deprecat
*** 3047,3053 ****
   */
  static void spi_nor_init_default_params(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = nor->params;
  	const struct flash_info *info = nor->info;
  	struct device_node *np = spi_nor_get_flash_node(nor);
  
--- 3730,3736 ----
   */
  static void spi_nor_init_default_params(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	const struct flash_info *info = nor->info;
  	struct device_node *np = spi_nor_get_flash_node(nor);
  
*************** static void spi_nor_init_default_params(
*** 3129,3140 ****
   */
  static int spi_nor_init_params(struct spi_nor *nor)
  {
  	int ret;
  
! 	nor->params = devm_kzalloc(nor->dev, sizeof(*nor->params), GFP_KERNEL);
! 	if (!nor->params)
  		return -ENOMEM;
  
  	spi_nor_init_default_params(nor);
  
  	if (spi_nor_needs_sfdp(nor)) {
--- 3812,3826 ----
   */
  static int spi_nor_init_params(struct spi_nor *nor)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	int ret;
  
! 	params = devm_kzalloc(nor->dev, sizeof(*params), GFP_KERNEL);
! 	if (!params)
  		return -ENOMEM;
  
+ 	spi_nor_set_params(nor, 0, params);
+ 
  	spi_nor_init_default_params(nor);
  
  	if (spi_nor_needs_sfdp(nor)) {
*************** static int spi_nor_init_params(struct sp
*** 3153,3159 ****
  	if (ret)
  		return ret;
  
! 	if (WARN_ON(!is_power_of_2(nor->params->page_size)))
  		return -EINVAL;
  
  	return 0;
--- 3839,3845 ----
  	if (ret)
  		return ret;
  
! 	if (WARN_ON(!is_power_of_2(params->page_size)))
  		return -EINVAL;
  
  	return 0;
*************** static int spi_nor_init_params(struct sp
*** 3167,3175 ****
   */
  static int spi_nor_set_octal_dtr(struct spi_nor *nor, bool enable)
  {
! 	int ret;
  
! 	if (!nor->params->set_octal_dtr)
  		return 0;
  
  	if (!(nor->read_proto == SNOR_PROTO_8_8_8_DTR &&
--- 3853,3862 ----
   */
  static int spi_nor_set_octal_dtr(struct spi_nor *nor, bool enable)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
! 	int ret, idx, num_flash = 1;
  
! 	if (!params->set_octal_dtr)
  		return 0;
  
  	if (!(nor->read_proto == SNOR_PROTO_8_8_8_DTR &&
*************** static int spi_nor_set_octal_dtr(struct
*** 3179,3188 ****
  	if (!(nor->flags & SNOR_F_IO_MODE_EN_VOLATILE))
  		return 0;
  
! 	ret = nor->params->set_octal_dtr(nor, enable);
! 	if (ret)
! 		return ret;
  
  	if (enable)
  		nor->reg_proto = SNOR_PROTO_8_8_8_DTR;
  	else
--- 3866,3887 ----
  	if (!(nor->flags & SNOR_F_IO_MODE_EN_VOLATILE))
  		return 0;
  
! 	if (nor->flags & SNOR_F_HAS_STACKED)
! 		num_flash = nor->num_flash;
! 
! 	for (idx = 0; idx < num_flash; idx++) {
! 		params = spi_nor_get_params(nor, idx);
! 		/*
! 		 * Select the appropriate CS index before
! 		 * issuing the command.
! 		 */
! 		nor->spimem->spi->cs_index_mask = 1 << idx;
! 		ret = params->set_octal_dtr(nor, enable);
! 		if (ret)
! 			return ret;
! 	}
  
+ 	nor->spimem->spi->cs_index_mask = 1;
  	if (enable)
  		nor->reg_proto = SNOR_PROTO_8_8_8_DTR;
  	else
*************** static int spi_nor_set_octal_dtr(struct
*** 3199,3212 ****
   */
  static int spi_nor_quad_enable(struct spi_nor *nor)
  {
! 	if (!nor->params->quad_enable)
! 		return 0;
  
! 	if (!(spi_nor_get_protocol_width(nor->read_proto) == 4 ||
! 	      spi_nor_get_protocol_width(nor->write_proto) == 4))
! 		return 0;
  
! 	return nor->params->quad_enable(nor);
  }
  
  /**
--- 3898,3943 ----
   */
  static int spi_nor_quad_enable(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params;
! 	int err, idx;
  
! 	if (nor->flags & SNOR_F_HAS_PARALLEL) {
! 		params = spi_nor_get_params(nor, 0);
! 		if (!params->quad_enable)
! 			return 0;
! 
! 		if (!(spi_nor_get_protocol_width(nor->read_proto) == 4 ||
! 		      spi_nor_get_protocol_width(nor->write_proto) == 4))
! 			return 0;
! 		/*
! 		 * In parallel mode both chip selects i.e., CS0 &
! 		 * CS1 need to be asserted simulatneously.
! 		 */
! 		nor->spimem->spi->cs_index_mask = SPI_NOR_ENABLE_MULTI_CS;
! 		err = params->quad_enable(nor);
! 		if (err)
! 			return err;
! 	} else {
! 		for (idx = 0; idx < nor->num_flash; idx++) {
! 			params = spi_nor_get_params(nor, idx);
! 			if (!params->quad_enable)
! 				return 0;
! 
! 			if (!(spi_nor_get_protocol_width(nor->read_proto) == 4 ||
! 			      spi_nor_get_protocol_width(nor->write_proto) == 4))
! 				return 0;
! 			/*
! 			 * Set the appropriate CS index before
! 			 * issuing the command.
! 			 */
! 			nor->spimem->spi->cs_index_mask = 1 << idx;
  
! 			err = params->quad_enable(nor);
! 			if (err)
! 				return err;
! 		}
! 	}
! 	return err;
  }
  
  /**
*************** static int spi_nor_quad_enable(struct sp
*** 3218,3224 ****
   */
  int spi_nor_set_4byte_addr_mode(struct spi_nor *nor, bool enable)
  {
! 	struct spi_nor_flash_parameter *params = nor->params;
  	int ret;
  
  	if (enable) {
--- 3949,3955 ----
   */
  int spi_nor_set_4byte_addr_mode(struct spi_nor *nor, bool enable)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	int ret;
  
  	if (enable) {
*************** int spi_nor_set_4byte_addr_mode(struct s
*** 3250,3256 ****
  
  static int spi_nor_init(struct spi_nor *nor)
  {
! 	int err;
  
  	err = spi_nor_set_octal_dtr(nor, true);
  	if (err) {
--- 3981,3996 ----
  
  static int spi_nor_init(struct spi_nor *nor)
  {
! 	int err, idx;
! 
! 	if (nor->info->id->bytes[0] == CFI_MFR_ATMEL ||
! 	    nor->info->id->bytes[0] == CFI_MFR_INTEL ||
! 	    nor->info->id->bytes[0] == CFI_MFR_SST ||
! 	    nor->info->id->bytes[0] & SNOR_F_HAS_LOCK) {
! 		spi_nor_write_enable(nor);
! 		nor->bouncebuf[0] = 0;
! 		spi_nor_write_sr(nor, nor->bouncebuf, 1);
! 	}
  
  	err = spi_nor_set_octal_dtr(nor, true);
  	if (err) {
*************** static int spi_nor_init(struct spi_nor *
*** 3281,3288 ****
  
  	if (nor->addr_nbytes == 4 &&
  	    nor->read_proto != SNOR_PROTO_8_8_8_DTR &&
! 	    !(nor->flags & SNOR_F_4B_OPCODES))
! 		return spi_nor_set_4byte_addr_mode(nor, true);
  
  	return 0;
  }
--- 4021,4049 ----
  
  	if (nor->addr_nbytes == 4 &&
  	    nor->read_proto != SNOR_PROTO_8_8_8_DTR &&
! 	    !(nor->flags & SNOR_F_4B_OPCODES)) {
! 		if (nor->flags & SNOR_F_HAS_PARALLEL) {
! 			/*
! 			 * In parallel mode both chip selects i.e., CS0 &
! 			 * CS1 need to be asserted simulatneously.
! 			 */
! 			nor->spimem->spi->cs_index_mask = SPI_NOR_ENABLE_MULTI_CS;
! 			err = spi_nor_set_4byte_addr_mode(nor, true);
! 			if (err)
! 				return err;
! 		} else {
! 			for (idx = 0; idx < nor->num_flash; idx++) {
! 				/*
! 				 * Select the appropriate CS index before
! 				 * issuing the command.
! 				 */
! 				nor->spimem->spi->cs_index_mask = 1 << idx;
! 				err = spi_nor_set_4byte_addr_mode(nor, true);
! 				if (err)
! 					return err;
! 			}
! 		}
! 	}
  
  	return 0;
  }
*************** static void spi_nor_resume(struct mtd_in
*** 3357,3362 ****
--- 4118,4127 ----
  	struct device *dev = nor->dev;
  	int ret;
  
+ 	ret = spi_nor_hw_reset(nor);
+ 	if (ret)
+ 		dev_err(dev, "device reset failed during resume()\n");
+ 
  	/* re-initialize the nor chip */
  	ret = spi_nor_init(nor);
  	if (ret)
*************** static void spi_nor_put_device(struct mt
*** 3397,3414 ****
  static void spi_nor_restore(struct spi_nor *nor)
  {
  	int ret;
  
  	/* restore the addressing mode */
  	if (nor->addr_nbytes == 4 && !(nor->flags & SNOR_F_4B_OPCODES) &&
  	    nor->flags & SNOR_F_BROKEN_RESET) {
! 		ret = spi_nor_set_4byte_addr_mode(nor, false);
! 		if (ret)
  			/*
! 			 * Do not stop the execution in the hope that the flash
! 			 * will default to the 3-byte address mode after the
! 			 * software reset.
  			 */
! 			dev_err(nor->dev, "Failed to exit 4-byte address mode, err = %d\n", ret);
  	}
  
  	if (nor->flags & SNOR_F_SOFT_RESET)
--- 4162,4207 ----
  static void spi_nor_restore(struct spi_nor *nor)
  {
  	int ret;
+ 	int idx;
  
  	/* restore the addressing mode */
  	if (nor->addr_nbytes == 4 && !(nor->flags & SNOR_F_4B_OPCODES) &&
  	    nor->flags & SNOR_F_BROKEN_RESET) {
! 		if (nor->flags & SNOR_F_HAS_PARALLEL) {
  			/*
! 			 * In parallel mode both chip selects i.e., CS0 &
! 			 * CS1 need to be asserted simulatneously.
  			 */
! 			nor->spimem->spi->cs_index_mask = SPI_NOR_ENABLE_MULTI_CS;
! 			ret = spi_nor_set_4byte_addr_mode(nor, false);
! 			if (ret)
! 				/*
! 				 * Do not stop the execution in the hope that the flash
! 				 * will default to the 3-byte address mode after the
! 				 * software reset.
! 				 */
! 				dev_err(nor->dev,
! 					"Failed to exit 4-byte address mode, err = %d\n",
! 					ret);
! 		} else {
! 			for (idx = 0; idx < nor->num_flash; idx++) {
! 				/*
! 				 * Select the appropriate CS index before
! 				 * issuing the command.
! 				 */
! 				nor->spimem->spi->cs_index_mask = 1 << idx;
! 				ret = spi_nor_set_4byte_addr_mode(nor, false);
! 				if (ret)
! 					/*
! 					 * Do not stop the execution in the hope that the
! 					 * flash will default to the 3-byte address mode
! 					 * after the software reset.
! 					 */
! 					dev_err(nor->dev,
! 						"Failed to exit 4-byte address mode, err = %d\n",
! 						ret);
! 			}
! 		}
  	}
  
  	if (nor->flags & SNOR_F_SOFT_RESET)
*************** spi_nor_get_region_erasesize(const struc
*** 3486,3492 ****
  
  static int spi_nor_set_mtd_eraseregions(struct spi_nor *nor)
  {
! 	const struct spi_nor_erase_map *map = &nor->params->erase_map;
  	const struct spi_nor_erase_region *region = map->regions;
  	struct mtd_erase_region_info *mtd_region;
  	struct mtd_info *mtd = &nor->mtd;
--- 4279,4286 ----
  
  static int spi_nor_set_mtd_eraseregions(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
! 	const struct spi_nor_erase_map *map = &params->erase_map;
  	const struct spi_nor_erase_region *region = map->regions;
  	struct mtd_erase_region_info *mtd_region;
  	struct mtd_info *mtd = &nor->mtd;
*************** static int spi_nor_set_mtd_eraseregions(
*** 3516,3523 ****
--- 4310,4320 ----
  
  static int spi_nor_set_mtd_info(struct spi_nor *nor)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct mtd_info *mtd = &nor->mtd;
  	struct device *dev = nor->dev;
+ 	u64 total_sz = 0;
+ 	int idx;
  
  	spi_nor_set_mtd_locking_ops(nor);
  	spi_nor_set_mtd_otp_ops(nor);
*************** static int spi_nor_set_mtd_info(struct s
*** 3534,3542 ****
  		mtd->flags |= MTD_NO_ERASE;
  	else
  		mtd->_erase = spi_nor_erase;
! 	mtd->writesize = nor->params->writesize;
! 	mtd->writebufsize = nor->params->page_size;
! 	mtd->size = nor->params->size;
  	mtd->_read = spi_nor_read;
  	/* Might be already set by some SST flashes. */
  	if (!mtd->_write)
--- 4331,4352 ----
  		mtd->flags |= MTD_NO_ERASE;
  	else
  		mtd->_erase = spi_nor_erase;
! 	mtd->writesize = params->writesize;
! 	/*
! 	 * In parallel-memories the write operation is
! 	 * performed on both the flashes simultaneously
! 	 * one page per flash, so double the writebufsize.
! 	 */
! 	if (nor->flags & SNOR_F_HAS_PARALLEL)
! 		mtd->writebufsize = params->page_size << 1;
! 	else
! 		mtd->writebufsize = params->page_size;
! 
! 	for (idx = 0; idx < nor->num_flash; idx++) {
! 		params = spi_nor_get_params(nor, idx);
! 		total_sz += params->size;
! 	}
! 	mtd->size = total_sz;
  	mtd->_read = spi_nor_read;
  	/* Might be already set by some SST flashes. */
  	if (!mtd->_write)
*************** static int spi_nor_set_mtd_info(struct s
*** 3554,3573 ****
  
  static int spi_nor_hw_reset(struct spi_nor *nor)
  {
! 	struct gpio_desc *reset;
! 
! 	reset = devm_gpiod_get_optional(nor->dev, "reset", GPIOD_OUT_LOW);
! 	if (IS_ERR_OR_NULL(reset))
! 		return PTR_ERR_OR_ZERO(reset);
! 
  	/*
  	 * Experimental delay values by looking at different flash device
  	 * vendors datasheets.
  	 */
  	usleep_range(1, 5);
! 	gpiod_set_value_cansleep(reset, 1);
  	usleep_range(100, 150);
! 	gpiod_set_value_cansleep(reset, 0);
  	usleep_range(1000, 1200);
  
  	return 0;
--- 4364,4382 ----
  
  static int spi_nor_hw_reset(struct spi_nor *nor)
  {
! 	if (!nor->reset) {
! 		nor->reset = devm_gpiod_get_optional(nor->dev, "reset", GPIOD_OUT_LOW);
! 		if (IS_ERR_OR_NULL(nor->reset))
! 			return PTR_ERR_OR_ZERO(nor->reset);
! 	}
  	/*
  	 * Experimental delay values by looking at different flash device
  	 * vendors datasheets.
  	 */
  	usleep_range(1, 5);
! 	gpiod_set_value_cansleep(nor->reset, 1);
  	usleep_range(100, 150);
! 	gpiod_set_value_cansleep(nor->reset, 0);
  	usleep_range(1000, 1200);
  
  	return 0;
*************** int spi_nor_scan(struct spi_nor *nor, co
*** 3593,3599 ****
  	 * We need the bounce buffer early to read/write registers when going
  	 * through the spi-mem layer (buffers have to be DMA-able).
  	 * For spi-mem drivers, we'll reallocate a new buffer if
! 	 * nor->params->page_size turns out to be greater than PAGE_SIZE (which
  	 * shouldn't happen before long since NOR pages are usually less
  	 * than 1KB) after spi_nor_scan() returns.
  	 */
--- 4402,4408 ----
  	 * We need the bounce buffer early to read/write registers when going
  	 * through the spi-mem layer (buffers have to be DMA-able).
  	 * For spi-mem drivers, we'll reallocate a new buffer if
! 	 * params->page_size turns out to be greater than PAGE_SIZE (which
  	 * shouldn't happen before long since NOR pages are usually less
  	 * than 1KB) after spi_nor_scan() returns.
  	 */
*************** EXPORT_SYMBOL_GPL(spi_nor_scan);
*** 3653,3665 ****
  
  static int spi_nor_create_read_dirmap(struct spi_nor *nor)
  {
  	struct spi_mem_dirmap_info info = {
  		.op_tmpl = SPI_MEM_OP(SPI_MEM_OP_CMD(nor->read_opcode, 0),
  				      SPI_MEM_OP_ADDR(nor->addr_nbytes, 0, 0),
  				      SPI_MEM_OP_DUMMY(nor->read_dummy, 0),
  				      SPI_MEM_OP_DATA_IN(0, NULL, 0)),
  		.offset = 0,
! 		.length = nor->params->size,
  	};
  	struct spi_mem_op *op = &info.op_tmpl;
  
--- 4462,4475 ----
  
  static int spi_nor_create_read_dirmap(struct spi_nor *nor)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct spi_mem_dirmap_info info = {
  		.op_tmpl = SPI_MEM_OP(SPI_MEM_OP_CMD(nor->read_opcode, 0),
  				      SPI_MEM_OP_ADDR(nor->addr_nbytes, 0, 0),
  				      SPI_MEM_OP_DUMMY(nor->read_dummy, 0),
  				      SPI_MEM_OP_DATA_IN(0, NULL, 0)),
  		.offset = 0,
! 		.length = params->size,
  	};
  	struct spi_mem_op *op = &info.op_tmpl;
  
*************** static int spi_nor_create_read_dirmap(st
*** 3684,3696 ****
  
  static int spi_nor_create_write_dirmap(struct spi_nor *nor)
  {
  	struct spi_mem_dirmap_info info = {
  		.op_tmpl = SPI_MEM_OP(SPI_MEM_OP_CMD(nor->program_opcode, 0),
  				      SPI_MEM_OP_ADDR(nor->addr_nbytes, 0, 0),
  				      SPI_MEM_OP_NO_DUMMY,
  				      SPI_MEM_OP_DATA_OUT(0, NULL, 0)),
  		.offset = 0,
! 		.length = nor->params->size,
  	};
  	struct spi_mem_op *op = &info.op_tmpl;
  
--- 4494,4507 ----
  
  static int spi_nor_create_write_dirmap(struct spi_nor *nor)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct spi_mem_dirmap_info info = {
  		.op_tmpl = SPI_MEM_OP(SPI_MEM_OP_CMD(nor->program_opcode, 0),
  				      SPI_MEM_OP_ADDR(nor->addr_nbytes, 0, 0),
  				      SPI_MEM_OP_NO_DUMMY,
  				      SPI_MEM_OP_DATA_OUT(0, NULL, 0)),
  		.offset = 0,
! 		.length = params->size,
  	};
  	struct spi_mem_op *op = &info.op_tmpl;
  
*************** static int spi_nor_create_write_dirmap(s
*** 3713,3718 ****
--- 4524,4530 ----
  
  static int spi_nor_probe(struct spi_mem *spimem)
  {
+ 	struct spi_nor_flash_parameter *params;
  	struct spi_device *spi = spimem->spi;
  	struct flash_platform_data *data = dev_get_platdata(&spi->dev);
  	struct spi_nor *nor;
*************** static int spi_nor_probe(struct spi_mem
*** 3732,3737 ****
--- 4544,4552 ----
  	nor->dev = &spi->dev;
  	spi_nor_set_flash_node(nor, spi->dev.of_node);
  
+ 	if (nor->spimem)
+ 		init_completion(&nor->spimem->request_completion);
+ 
  	spi_mem_set_drvdata(spimem, nor);
  
  	if (data && data->name)
*************** static int spi_nor_probe(struct spi_mem
*** 3759,3771 ****
  
  	spi_nor_debugfs_register(nor);
  
  	/*
  	 * None of the existing parts have > 512B pages, but let's play safe
  	 * and add this logic so that if anyone ever adds support for such
  	 * a NOR we don't end up with buffer overflows.
  	 */
! 	if (nor->params->page_size > PAGE_SIZE) {
! 		nor->bouncebuf_size = nor->params->page_size;
  		devm_kfree(nor->dev, nor->bouncebuf);
  		nor->bouncebuf = devm_kmalloc(nor->dev,
  					      nor->bouncebuf_size,
--- 4574,4588 ----
  
  	spi_nor_debugfs_register(nor);
  
+ 	params = spi_nor_get_params(nor, 0);
+ 
  	/*
  	 * None of the existing parts have > 512B pages, but let's play safe
  	 * and add this logic so that if anyone ever adds support for such
  	 * a NOR we don't end up with buffer overflows.
  	 */
! 	if (params->page_size > PAGE_SIZE) {
! 		nor->bouncebuf_size = params->page_size;
  		devm_kfree(nor->dev, nor->bouncebuf);
  		nor->bouncebuf = devm_kmalloc(nor->dev,
  					      nor->bouncebuf_size,
*************** static void spi_nor_shutdown(struct spi_
*** 3800,3805 ****
--- 4617,4626 ----
  {
  	struct spi_nor *nor = spi_mem_get_drvdata(spimem);
  
+ 	if (nor->addr_nbytes == 3) {
+ 		spi_nor_write_enable(nor);
+ 		spi_nor_write_ear(nor, 0x00);
+ 	}
  	spi_nor_restore(nor);
  }
  
```

###### drivers/mtd/spi-nor/sfdp.c

```console
shell$ diff -p linux-6.12.116/drivers/mtd/spi-nor/sfdp.c linux-6.12.117/drivers/mtd/spi-nor/sfdp.c
*** linux-6.12.116/drivers/mtd/spi-nor/sfdp.c	2026-11-30 17:39:57.445985857 +0900
--- linux-6.12.117/drivers/mtd/spi-nor/sfdp.c	2026-12-01 05:44:46.583594418 +0900
*************** out:
*** 1171,1176 ****
--- 1171,1177 ----
  #define PROFILE1_DWORD5_DUMMY_166MHZ		GENMASK(31, 27)
  #define PROFILE1_DWORD5_DUMMY_133MHZ		GENMASK(21, 17)
  #define PROFILE1_DWORD5_DUMMY_100MHZ		GENMASK(11, 7)
+ #define SFDP_PROFILE1_DWORD_MIN			5
  
  /**
   * spi_nor_parse_profile1() - parse the xSPI Profile 1.0 table
*************** static int spi_nor_parse_profile1(struct
*** 1188,1193 ****
--- 1189,1197 ----
  	int ret;
  	u8 dummy, opcode;
  
+ 	if (profile1_header->length < SFDP_PROFILE1_DWORD_MIN)
+ 		return -EINVAL;
+ 
  	len = profile1_header->length * sizeof(*dwords);
  	dwords = kmalloc(len, GFP_KERNEL);
  	if (!dwords)
*************** out:
*** 1258,1263 ****
--- 1262,1268 ----
  }
  
  #define SCCR_DWORD22_OCTAL_DTR_EN_VOLATILE		BIT(31)
+ #define SFDP_SCCR_DWORD_MIN				22
  
  /**
   * spi_nor_parse_sccr() - Parse the Status, Control and Configuration Register
*************** static int spi_nor_parse_sccr(struct spi
*** 1276,1281 ****
--- 1281,1289 ----
  	size_t len;
  	int ret;
  
+ 	if (sccr_header->length < SFDP_SCCR_DWORD_MIN)
+ 		return -EINVAL;
+ 
  	len = sccr_header->length * sizeof(*dwords);
  	dwords = kmalloc(len, GFP_KERNEL);
  	if (!dwords)
```

```console
shell$ diff -p linux-6.12.116/drivers/mtd/spi-nor/sfdp.c linux-6.12.116-xlnx-v2025.1/drivers/mtd/spi-nor/sfdp.c
*** linux-6.12.116/drivers/mtd/spi-nor/sfdp.c	2026-11-30 17:39:57.445985857 +0900
--- linux-6.12.116-xlnx-v2025.1/drivers/mtd/spi-nor/sfdp.c	2026-11-30 17:50:36.034739088 +0900
*************** static void spi_nor_regions_sort_erase_t
*** 432,438 ****
  static int spi_nor_parse_bfpt(struct spi_nor *nor,
  			      const struct sfdp_parameter_header *bfpt_header)
  {
! 	struct spi_nor_flash_parameter *params = nor->params;
  	struct spi_nor_erase_map *map = &params->erase_map;
  	struct spi_nor_erase_type *erase_type = map->erase_type;
  	struct sfdp_bfpt bfpt;
--- 432,438 ----
  static int spi_nor_parse_bfpt(struct spi_nor *nor,
  			      const struct sfdp_parameter_header *bfpt_header)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct spi_nor_erase_map *map = &params->erase_map;
  	struct spi_nor_erase_type *erase_type = map->erase_type;
  	struct sfdp_bfpt bfpt;
*************** static int spi_nor_parse_bfpt(struct spi
*** 682,687 ****
--- 682,689 ----
   */
  static u8 spi_nor_smpt_addr_nbytes(const struct spi_nor *nor, const u32 settings)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
+ 
  	switch (settings & SMPT_CMD_ADDRESS_LEN_MASK) {
  	case SMPT_CMD_ADDRESS_LEN_0:
  		return 0;
*************** static u8 spi_nor_smpt_addr_nbytes(const
*** 691,697 ****
  		return 4;
  	case SMPT_CMD_ADDRESS_LEN_USE_CURRENT:
  	default:
! 		return nor->params->addr_mode_nbytes;
  	}
  }
  
--- 693,699 ----
  		return 4;
  	case SMPT_CMD_ADDRESS_LEN_USE_CURRENT:
  	default:
! 		return params->addr_mode_nbytes;
  	}
  }
  
*************** spi_nor_region_check_overlay(struct spi_
*** 859,865 ****
  static int spi_nor_init_non_uniform_erase_map(struct spi_nor *nor,
  					      const u32 *smpt)
  {
! 	struct spi_nor_erase_map *map = &nor->params->erase_map;
  	struct spi_nor_erase_type *erase = map->erase_type;
  	struct spi_nor_erase_region *region;
  	u64 offset;
--- 861,868 ----
  static int spi_nor_init_non_uniform_erase_map(struct spi_nor *nor,
  					      const u32 *smpt)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
! 	struct spi_nor_erase_map *map = &params->erase_map;
  	struct spi_nor_erase_type *erase = map->erase_type;
  	struct spi_nor_erase_region *region;
  	u64 offset;
*************** static int spi_nor_init_non_uniform_eras
*** 948,953 ****
--- 951,957 ----
  static int spi_nor_parse_smpt(struct spi_nor *nor,
  			      const struct sfdp_parameter_header *smpt_header)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	const u32 *sector_map;
  	u32 *smpt;
  	size_t len;
*************** static int spi_nor_parse_smpt(struct spi
*** 978,984 ****
  	if (ret)
  		goto out;
  
! 	spi_nor_regions_sort_erase_types(&nor->params->erase_map);
  	/* fall through */
  out:
  	kfree(smpt);
--- 982,988 ----
  	if (ret)
  		goto out;
  
! 	spi_nor_regions_sort_erase_types(&params->erase_map);
  	/* fall through */
  out:
  	kfree(smpt);
*************** static int spi_nor_parse_4bait(struct sp
*** 1020,1026 ****
  		{ 0u /* not used */,		BIT(11) },
  		{ 0u /* not used */,		BIT(12) },
  	};
! 	struct spi_nor_flash_parameter *params = nor->params;
  	struct spi_nor_pp_command *params_pp = params->page_programs;
  	struct spi_nor_erase_map *map = &params->erase_map;
  	struct spi_nor_erase_type *erase_type = map->erase_type;
--- 1024,1030 ----
  		{ 0u /* not used */,		BIT(11) },
  		{ 0u /* not used */,		BIT(12) },
  	};
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct spi_nor_pp_command *params_pp = params->page_programs;
  	struct spi_nor_erase_map *map = &params->erase_map;
  	struct spi_nor_erase_type *erase_type = map->erase_type;
*************** out:
*** 1183,1188 ****
--- 1187,1193 ----
  static int spi_nor_parse_profile1(struct spi_nor *nor,
  				  const struct sfdp_parameter_header *profile1_header)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	u32 *dwords, addr;
  	size_t len;
  	int ret;
*************** static int spi_nor_parse_profile1(struct
*** 1205,1218 ****
  
  	 /* Set the Read Status Register dummy cycles and dummy address bytes. */
  	if (dwords[SFDP_DWORD(1)] & PROFILE1_DWORD1_RDSR_DUMMY)
! 		nor->params->rdsr_dummy = 8;
  	else
! 		nor->params->rdsr_dummy = 4;
  
  	if (dwords[SFDP_DWORD(1)] & PROFILE1_DWORD1_RDSR_ADDR_BYTES)
! 		nor->params->rdsr_addr_nbytes = 4;
  	else
! 		nor->params->rdsr_addr_nbytes = 0;
  
  	/*
  	 * We don't know what speed the controller is running at. Find the
--- 1210,1223 ----
  
  	 /* Set the Read Status Register dummy cycles and dummy address bytes. */
  	if (dwords[SFDP_DWORD(1)] & PROFILE1_DWORD1_RDSR_DUMMY)
! 		params->rdsr_dummy = 8;
  	else
! 		params->rdsr_dummy = 4;
  
  	if (dwords[SFDP_DWORD(1)] & PROFILE1_DWORD1_RDSR_ADDR_BYTES)
! 		params->rdsr_addr_nbytes = 4;
  	else
! 		params->rdsr_addr_nbytes = 0;
  
  	/*
  	 * We don't know what speed the controller is running at. Find the
*************** static int spi_nor_parse_profile1(struct
*** 1241,1248 ****
  	dummy = round_up(dummy, 2);
  
  	/* Update the fast read settings. */
! 	nor->params->hwcaps.mask |= SNOR_HWCAPS_READ_8_8_8_DTR;
! 	spi_nor_set_read_settings(&nor->params->reads[SNOR_CMD_READ_8_8_8_DTR],
  				  0, dummy, opcode,
  				  SNOR_PROTO_8_8_8_DTR);
  
--- 1246,1253 ----
  	dummy = round_up(dummy, 2);
  
  	/* Update the fast read settings. */
! 	params->hwcaps.mask |= SNOR_HWCAPS_READ_8_8_8_DTR;
! 	spi_nor_set_read_settings(&params->reads[SNOR_CMD_READ_8_8_8_DTR],
  				  0, dummy, opcode,
  				  SNOR_PROTO_8_8_8_DTR);
  
*************** static int spi_nor_parse_profile1(struct
*** 1250,1256 ****
  	 * Page Program is "Required Command" in the xSPI Profile 1.0. Update
  	 * the params->hwcaps.mask here.
  	 */
! 	nor->params->hwcaps.mask |= SNOR_HWCAPS_PP_8_8_8_DTR;
  
  out:
  	kfree(dwords);
--- 1255,1261 ----
  	 * Page Program is "Required Command" in the xSPI Profile 1.0. Update
  	 * the params->hwcaps.mask here.
  	 */
! 	params->hwcaps.mask |= SNOR_HWCAPS_PP_8_8_8_DTR;
  
  out:
  	kfree(dwords);
*************** out:
*** 1271,1277 ****
  static int spi_nor_parse_sccr(struct spi_nor *nor,
  			      const struct sfdp_parameter_header *sccr_header)
  {
! 	struct spi_nor_flash_parameter *params = nor->params;
  	u32 *dwords, addr;
  	size_t len;
  	int ret;
--- 1276,1282 ----
  static int spi_nor_parse_sccr(struct spi_nor *nor,
  			      const struct sfdp_parameter_header *sccr_header)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	u32 *dwords, addr;
  	size_t len;
  	int ret;
*************** out:
*** 1322,1328 ****
  static int spi_nor_parse_sccr_mc(struct spi_nor *nor,
  				 const struct sfdp_parameter_header *sccr_mc_header)
  {
! 	struct spi_nor_flash_parameter *params = nor->params;
  	u32 *dwords, addr;
  	u8 i, n_dice;
  	size_t len;
--- 1327,1333 ----
  static int spi_nor_parse_sccr_mc(struct spi_nor *nor,
  				 const struct sfdp_parameter_header *sccr_mc_header)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	u32 *dwords, addr;
  	u8 i, n_dice;
  	size_t len;
*************** int spi_nor_parse_sfdp(struct spi_nor *n
*** 1571,1577 ****
  			break;
  
  		case SFDP_4BAIT_ID:
! 			err = spi_nor_parse_4bait(nor, param_header);
  			break;
  
  		case SFDP_PROFILE1_ID:
--- 1576,1590 ----
  			break;
  
  		case SFDP_4BAIT_ID:
! 			/*
! 			 * Some SPI controllers lack support for 4-byte addressing mode.
! 			 * It uses 3-byte addressing along with the Extended Address
! 			 * Register(EAR) to access memory address greater than 16MB.
! 			 * Avoid parsing the 4-Byte Address Instruction Table, if the
! 			 * controller does not support 4-byte addressing.
! 			 */
! 			if (!(nor->spimem->spi->controller->flags & SPI_CONTROLLER_NO_4B))
! 				err = spi_nor_parse_4bait(nor, param_header);
  			break;
  
  		case SFDP_PROFILE1_ID:
```

###### Make 228_drivers-mtd.patch

```console
shell$ cd linux-6.12.117-xlnx-v2025.1
shell$ git checkout linux-6.12.117-xlnx-v2025.1-2
shell$ patch -p1 < ../patches/linux-6.12.116-xlnx-v2025.1/228_drivers-mtd.patch
patching file Documentation/devicetree/bindings/mtd/arasan,nand-controller.yaml
patching file drivers/mtd/spi-nor/atmel.c
patching file drivers/mtd/spi-nor/core.c
Hunk #15 succeeded at 1468 (offset 3 lines).
Hunk #16 succeeded at 1480 (offset 3 lines).
Hunk #17 succeeded at 1499 (offset 3 lines).
Hunk #18 succeeded at 1550 (offset 6 lines).
Hunk #19 succeeded at 1562 (offset 6 lines).
Hunk #20 succeeded at 1582 (offset 6 lines).
Hunk #21 succeeded at 1636 (offset 9 lines).
Hunk #22 succeeded at 1795 (offset 9 lines).
Hunk #23 succeeded at 1871 (offset 9 lines).
Hunk #24 succeeded at 1911 (offset 9 lines).
Hunk #25 succeeded at 1929 (offset 9 lines).
Hunk #26 succeeded at 1954 (offset 9 lines).
Hunk #27 succeeded at 1989 (offset 9 lines).
Hunk #28 succeeded at 2064 (offset 9 lines).
Hunk #29 succeeded at 2250 (offset 9 lines).
Hunk #30 succeeded at 2375 (offset 9 lines).
Hunk #31 succeeded at 2527 (offset 9 lines).
Hunk #32 succeeded at 2578 (offset 9 lines).
Hunk #33 succeeded at 2588 (offset 9 lines).
Hunk #34 succeeded at 2644 (offset 9 lines).
Hunk #35 succeeded at 2795 (offset 9 lines).
Hunk #36 succeeded at 2933 (offset 9 lines).
Hunk #37 succeeded at 2997 (offset 9 lines).
Hunk #38 succeeded at 3097 (offset 9 lines).
Hunk #39 succeeded at 3107 (offset 9 lines).
Hunk #40 succeeded at 3128 (offset 9 lines).
Hunk #41 succeeded at 3139 (offset 9 lines).
Hunk #42 succeeded at 3204 (offset 9 lines).
Hunk #43 succeeded at 3223 (offset 9 lines).
Hunk #44 succeeded at 3249 (offset 9 lines).
Hunk #45 succeeded at 3291 (offset 9 lines).
Hunk #46 succeeded at 3371 (offset 9 lines).
Hunk #47 succeeded at 3455 (offset 9 lines).
Hunk #48 succeeded at 3525 (offset 9 lines).
Hunk #49 succeeded at 3547 (offset 9 lines).
Hunk #50 succeeded at 3595 (offset 9 lines).
Hunk #51 succeeded at 3617 (offset 9 lines).
Hunk #52 succeeded at 3630 (offset 9 lines).
Hunk #53 succeeded at 3698 (offset 9 lines).
Hunk #54 succeeded at 3739 (offset 9 lines).
Hunk #55 succeeded at 3821 (offset 9 lines).
Hunk #56 succeeded at 3848 (offset 9 lines).
Hunk #57 succeeded at 3862 (offset 9 lines).
Hunk #58 succeeded at 3875 (offset 9 lines).
Hunk #59 succeeded at 3907 (offset 9 lines).
Hunk #60 succeeded at 3958 (offset 9 lines).
Hunk #61 succeeded at 3990 (offset 9 lines).
Hunk #62 succeeded at 4030 (offset 9 lines).
Hunk #63 succeeded at 4127 (offset 9 lines).
Hunk #64 succeeded at 4171 (offset 9 lines).
Hunk #65 succeeded at 4288 (offset 9 lines).
Hunk #66 succeeded at 4319 (offset 9 lines).
Hunk #67 succeeded at 4340 (offset 9 lines).
Hunk #68 succeeded at 4373 (offset 9 lines).
Hunk #69 succeeded at 4411 (offset 9 lines).
Hunk #70 succeeded at 4471 (offset 9 lines).
Hunk #71 succeeded at 4503 (offset 9 lines).
Hunk #72 succeeded at 4533 (offset 9 lines).
Hunk #73 succeeded at 4553 (offset 9 lines).
Hunk #74 succeeded at 4583 (offset 9 lines).
Hunk #75 succeeded at 4626 (offset 9 lines).
patching file drivers/mtd/spi-nor/core.h
patching file drivers/mtd/spi-nor/debugfs.c
patching file drivers/mtd/spi-nor/everspin.c
patching file drivers/mtd/spi-nor/gigadevice.c
patching file drivers/mtd/spi-nor/issi.c
patching file drivers/mtd/spi-nor/macronix.c
patching file drivers/mtd/spi-nor/micron-st.c
patching file drivers/mtd/spi-nor/otp.c
patching file drivers/mtd/spi-nor/sfdp.c
Hunk #8 succeeded at 1188 (offset 1 line).
Hunk #9 succeeded at 1214 (offset 4 lines).
Hunk #10 succeeded at 1250 (offset 4 lines).
Hunk #11 succeeded at 1259 (offset 4 lines).
Hunk #12 succeeded at 1281 (offset 5 lines).
Hunk #13 succeeded at 1335 (offset 8 lines).
Hunk #14 succeeded at 1584 (offset 8 lines).
patching file drivers/mtd/spi-nor/spansion.c
patching file drivers/mtd/spi-nor/sst.c
patching file drivers/mtd/spi-nor/swp.c
patching file drivers/mtd/spi-nor/winbond.c
patching file include/linux/mtd/spi-nor.h
```

```console
shell$ rm drivers/mtd/spi-nor/core.c.orig
shell$ rm drivers/mtd/spi-nor/sfdp.c.orig
shell$ git add --all
shell$ git commit -m '[patch] 228_drivers-mtd.patch'
shell$ git diff HEAD^ > ../patches/linux-6.12.117-xlnx-v2025.1/228_drivers-mtd.patch
```

##### 247_drivers-spi.patch

###### drivers/spi/spi-cadence-quadspi.c

```console
shell$ diff -p linux-6.12.116/drivers/spi/spi-cadence-quadspi.c linux-6.12.117/drivers/spi/spi-cadence-quadspi.c
*** linux-6.12.116/drivers/spi/spi-cadence-quadspi.c	2026-11-30 17:39:58.374391581 +0900
--- linux-6.12.117/drivers/spi/spi-cadence-quadspi.c	2026-12-01 05:44:47.367602529 +0900
*************** static int cqspi_write_setup(struct cqsp
*** 1033,1040 ****
  	 * care of polling the status register.
  	 */
  	if (cqspi->wr_completion) {
! 		reg = readl(reg_base + CQSPI_REG_WR_COMPLETION_CTRL);
! 		reg |= CQSPI_REG_WR_DISABLE_AUTO_POLL;
  		writel(reg, reg_base + CQSPI_REG_WR_COMPLETION_CTRL);
  		/*
  		 * DAC mode require auto polling as flash needs to be polled
--- 1033,1039 ----
  	 * care of polling the status register.
  	 */
  	if (cqspi->wr_completion) {
! 		reg = CQSPI_REG_WR_DISABLE_AUTO_POLL;
  		writel(reg, reg_base + CQSPI_REG_WR_COMPLETION_CTRL);
  		/*
  		 * DAC mode require auto polling as flash needs to be polled
```

```console
shell$ diff -p linux-6.12.116/drivers/spi/spi-cadence-quadspi.c linux-6.12.116-xlnx-v2025.1/drivers/spi/spi-cadence-quadspi.c
*** linux-6.12.116/drivers/spi/spi-cadence-quadspi.c	2026-11-30 17:39:58.374391581 +0900
--- linux-6.12.116-xlnx-v2025.1/drivers/spi/spi-cadence-quadspi.c	2026-11-30 17:50:40.002307689 +0900
***************
*** 29,37 ****
--- 29,39 ----
  #include <linux/spi/spi.h>
  #include <linux/spi/spi-mem.h>
  #include <linux/timer.h>
+ #include <linux/workqueue.h>
  
  #define CQSPI_NAME			"cadence-qspi"
  #define CQSPI_MAX_CHIPSELECT		4
+ #define CQSPI_MIN_CHIPSELECT		1
  
  static_assert(CQSPI_MAX_CHIPSELECT <= SPI_CS_CNT_MAX);
  
*************** static_assert(CQSPI_MAX_CHIPSELECT <= SP
*** 43,49 ****
  #define CQSPI_SLOW_SRAM		BIT(4)
  #define CQSPI_NEEDS_APB_AHB_HAZARD_WAR	BIT(5)
  #define CQSPI_RD_NO_IRQ			BIT(6)
! #define CQSPI_DISABLE_STIG_MODE		BIT(7)
  
  /* Capabilities */
  #define CQSPI_SUPPORTS_OCTAL		BIT(0)
--- 45,53 ----
  #define CQSPI_SLOW_SRAM		BIT(4)
  #define CQSPI_NEEDS_APB_AHB_HAZARD_WAR	BIT(5)
  #define CQSPI_RD_NO_IRQ			BIT(6)
! #define CQSPI_DMA_SET_MASK		BIT(7)
! #define CQSPI_SUPPORT_DEVICE_RESET	BIT(8)
! #define CQSPI_DISABLE_STIG_MODE		BIT(9)
  
  /* Capabilities */
  #define CQSPI_SUPPORTS_OCTAL		BIT(0)
*************** struct cqspi_flash_pdata {
*** 66,71 ****
--- 70,76 ----
  	u32		tsd2d_ns;
  	u32		tchsh_ns;
  	u32		tslch_ns;
+ 	bool		dtr;
  	u8		cs;
  };
  
*************** struct cqspi_st {
*** 109,119 ****
  	refcount_t		inflight_ops;
  
  	const struct cqspi_driver_platdata *ddata;
  };
  
  struct cqspi_driver_platdata {
  	u32 hwcaps_mask;
! 	u8 quirks;
  	int (*indirect_read_dma)(struct cqspi_flash_pdata *f_pdata,
  				 u_char *rxbuf, loff_t from_addr, size_t n_rx);
  	u32 (*get_dma_status)(struct cqspi_st *cqspi);
--- 114,129 ----
  	refcount_t		inflight_ops;
  
  	const struct cqspi_driver_platdata *ddata;
+ 	bool			extra_dummy;
+ 	bool			clk_tuned;
+ 	struct completion	tuning_complete;
+ 	struct spi_mem_op	tuning_op;
+ 	bool			tuning_scheduled;
  };
  
  struct cqspi_driver_platdata {
  	u32 hwcaps_mask;
! 	u16 quirks;
  	int (*indirect_read_dma)(struct cqspi_flash_pdata *f_pdata,
  				 u_char *rxbuf, loff_t from_addr, size_t n_rx);
  	u32 (*get_dma_status)(struct cqspi_st *cqspi);
*************** struct cqspi_driver_platdata {
*** 128,133 ****
--- 138,145 ----
  
  /* Runtime_pm autosuspend delay */
  #define CQSPI_AUTOSUSPEND_TIMEOUT		2000
+ #define CQSPI_TUNING_TIMEOUT_MS			5000
+ #define CQSPI_TUNING_PERIODICITY_MS		300000
  
  #define CQSPI_DUMMY_CLKS_PER_BYTE		8
  #define CQSPI_DUMMY_BYTES_MAX			4
*************** struct cqspi_driver_platdata {
*** 138,143 ****
--- 150,156 ----
  /* Register map */
  #define CQSPI_REG_CONFIG			0x00
  #define CQSPI_REG_CONFIG_ENABLE_MASK		BIT(0)
+ #define CQSPI_REG_CONFIG_PHY_ENABLE_MASK	BIT(3)
  #define CQSPI_REG_CONFIG_ENB_DIR_ACC_CTRL	BIT(7)
  #define CQSPI_REG_CONFIG_DECODE_MASK		BIT(9)
  #define CQSPI_REG_CONFIG_CHIPSELECT_LSB		10
*************** struct cqspi_driver_platdata {
*** 148,153 ****
--- 161,168 ----
  #define CQSPI_REG_CONFIG_IDLE_LSB		31
  #define CQSPI_REG_CONFIG_CHIPSELECT_MASK	0xF
  #define CQSPI_REG_CONFIG_BAUD_MASK		0xF
+ #define CQSPI_REG_CONFIG_RESET_PIN_FLD_MASK    BIT(5)
+ #define CQSPI_REG_CONFIG_RESET_CFG_FLD_MASK    BIT(6)
  
  #define CQSPI_REG_RD_INSTR			0x04
  #define CQSPI_REG_RD_INSTR_OPCODE_LSB		0
*************** struct cqspi_driver_platdata {
*** 180,185 ****
--- 195,201 ----
  #define CQSPI_REG_READCAPTURE_BYPASS_LSB	0
  #define CQSPI_REG_READCAPTURE_DELAY_LSB		1
  #define CQSPI_REG_READCAPTURE_DELAY_MASK	0xF
+ #define CQSPI_REG_READCAPTURE_DQS_ENABLE	BIT(8)
  
  #define CQSPI_REG_SIZE				0x14
  #define CQSPI_REG_SIZE_ADDRESS_LSB		0
*************** struct cqspi_driver_platdata {
*** 209,217 ****
--- 225,236 ----
  
  #define CQSPI_REG_WR_COMPLETION_CTRL		0x38
  #define CQSPI_REG_WR_DISABLE_AUTO_POLL		BIT(14)
+ #define CQSPI_REG_WRCOMPLETION_POLLCNT_MASK	0xFF0000
+ #define CQSPI_REG_WRCOMPLETION_POLLCNY_LSB	16
  
  #define CQSPI_REG_IRQSTATUS			0x40
  #define CQSPI_REG_IRQMASK			0x44
+ #define CQSPI_REG_VERSAL_ECO			0x48
  
  #define CQSPI_REG_INDIRECTRD			0x60
  #define CQSPI_REG_INDIRECTRD_START_MASK		BIT(0)
*************** struct cqspi_driver_platdata {
*** 258,263 ****
--- 277,295 ----
  #define CQSPI_REG_POLLING_STATUS		0xB0
  #define CQSPI_REG_POLLING_STATUS_DUMMY_LSB	16
  
+ #define CQSPI_REG_PHY_CONFIG			0xB4
+ #define CQSPI_REG_PHY_CONFIG_RESYNC_FLD_MASK	0x80000000
+ #define CQSPI_REG_PHY_CONFIG_RESET_FLD_MASK	0x40000000
+ #define CQSPI_REG_PHY_CONFIG_TX_DLL_DLY_LSB	16
+ 
+ #define CQSPI_REG_PHY_MASTER_CTRL		0xB8
+ #define CQSPI_REG_DLL_LOWER			0xBC
+ #define CQSPI_REG_DLL_LOWER_LPBK_LOCK_MASK	0x8000
+ #define CQSPI_REG_DLL_LOWER_DLL_LOCK_MASK	0x1
+ 
+ #define CQSPI_REG_DLL_OBSVBLE_UPPER		0xC0
+ #define CQSPI_REG_DLL_UPPER_RX_FLD_MASK		0x7F
+ 
  #define CQSPI_REG_OP_EXT_LOWER			0xE0
  #define CQSPI_REG_OP_EXT_READ_LSB		24
  #define CQSPI_REG_OP_EXT_WRITE_LSB		16
*************** struct cqspi_driver_platdata {
*** 274,279 ****
--- 306,312 ----
  #define CQSPI_REG_VERSAL_DMA_DST_I_EN		0x1818
  #define CQSPI_REG_VERSAL_DMA_DST_I_DIS		0x181C
  #define CQSPI_REG_VERSAL_DMA_DST_DONE_MASK	BIT(1)
+ #define CQSPI_REG_VERSAL_DMA_DST_ALL_I_DIS_MASK	0xFE
  
  #define CQSPI_REG_VERSAL_DMA_DST_ADDR_MSB	0x1828
  
*************** struct cqspi_driver_platdata {
*** 302,307 ****
--- 335,355 ----
  #define CQSPI_DMA_UNALIGN		0x3
  
  #define CQSPI_REG_VERSAL_DMA_VAL		0x602
+ #define CQSPI_READ_ID_LEN		6
+ #define VERSAL_OSPI_RESET		0xc10402e
+ #define SILICON_VER_MASK		0xFF
+ #define SILICON_VER_1			0x10
+ #define CQSPI_DLL_MODE_MASTER		0
+ #define CQSPI_DLL_MODE_BYPASS		1
+ #define TAP_GRAN_SEL_MIN_FREQ		120000000
+ #define CQSPI_TX_TAP_MASTER		0x1E
+ #define CQSPI_MAX_DLL_TAPS		127
+ 
+ #define	CQSPI_SELECT_LOWER_CS		BIT(0)
+ 
+ static unsigned int read_timeout_ms = CQSPI_READ_TIMEOUT_MS;
+ module_param(read_timeout_ms, uint, 0644);
+ MODULE_PARM_DESC(read_timeout_ms, "Read transfer timeout in msec");
  
  static int cqspi_wait_for_bit(const struct cqspi_driver_platdata *ddata,
  			      void __iomem *reg, const u32 mask, bool clr,
*************** static bool cqspi_is_idle(struct cqspi_s
*** 333,346 ****
  	return reg & (1UL << CQSPI_REG_CONFIG_IDLE_LSB);
  }
  
- static u32 cqspi_get_rd_sram_level(struct cqspi_st *cqspi)
- {
- 	u32 reg = readl(cqspi->iobase + CQSPI_REG_SDRAMLEVEL);
- 
- 	reg >>= CQSPI_REG_SDRAMLEVEL_RD_LSB;
- 	return reg & CQSPI_REG_SDRAMLEVEL_RD_MASK;
- }
- 
  static u32 cqspi_get_versal_dma_status(struct cqspi_st *cqspi)
  {
  	u32 dma_status;
--- 381,386 ----
*************** static int cqspi_command_read(struct cqs
*** 555,560 ****
--- 595,608 ----
  
  	reg = opcode << CQSPI_REG_CMDCTRL_OPCODE_LSB;
  
+ 	if (op->addr.nbytes) {
+ 		reg |= (0x1 << CQSPI_REG_CMDCTRL_ADDR_EN_LSB);
+ 		reg |= ((op->addr.nbytes - 1) &
+ 			CQSPI_REG_CMDCTRL_ADD_BYTES_MASK) <<
+ 			CQSPI_REG_CMDCTRL_ADD_BYTES_LSB;
+ 		writel(op->addr.val, reg_base + CQSPI_REG_CMDADDRESS);
+ 	}
+ 
  	rdreg = cqspi_calc_rdreg(op);
  	writel(rdreg, reg_base + CQSPI_REG_RD_INSTR);
  
*************** static int cqspi_command_read(struct cqs
*** 562,567 ****
--- 610,618 ----
  	if (dummy_clk > CQSPI_DUMMY_CLKS_MAX)
  		return -EOPNOTSUPP;
  
+ 	if (cqspi->extra_dummy)
+ 		dummy_clk++;
+ 
  	if (dummy_clk)
  		reg |= (dummy_clk & CQSPI_REG_CMDCTRL_DUMMY_MASK)
  		     << CQSPI_REG_CMDCTRL_DUMMY_LSB;
*************** static int cqspi_command_read(struct cqs
*** 606,611 ****
--- 657,926 ----
  	return 0;
  }
  
+ static int cqspi_setdlldelay(struct spi_mem *mem, const struct spi_mem_op *op)
+ {
+ 	struct cqspi_st *cqspi = spi_controller_get_devdata(mem->spi->controller);
+ 	u8 dummy_incr, dummy_flag = 0, max_tap, count, windowsize, avg_rxtap;
+ 	u8 min_rxtap = 0, max_rxtap = 0, max_index = 0, min_index = 0, j;
+ 	struct platform_device *pdev = cqspi->pdev;
+ 	struct cqspi_flash_pdata *f_pdata;
+ 	u8 *id = op->data.buf.in;
+ 	int i, ret;
+ 	unsigned int reg;
+ 	bool id_matched, rxtapfound = false;
+ 	u32 txtap = 0;
+ 	s8 max_windowsize = -1;
+ 
+ 	reg = readl(cqspi->iobase + CQSPI_REG_CONFIG);
+ 	reg &= CQSPI_REG_CONFIG_ENABLE_MASK;
+ 	if (!reg)
+ 		return 0;
+ 
+ 	f_pdata = &cqspi->f_pdata[spi_get_chipselect(mem->spi, 0)];
+ 
+ 	/* Drive DLL reset bit to low */
+ 	writel(0, cqspi->iobase + CQSPI_REG_PHY_CONFIG);
+ 
+ 	/* Set initial delay value */
+ 	writel(0x4, cqspi->iobase + CQSPI_REG_PHY_MASTER_CTRL);
+ 
+ 	/* Set DLL reset bit */
+ 	writel(CQSPI_REG_PHY_CONFIG_RESET_FLD_MASK,
+ 	       cqspi->iobase + CQSPI_REG_PHY_CONFIG);
+ 
+ 	/* Check for loopback lock */
+ 	ret = cqspi_wait_for_bit(cqspi->ddata, cqspi->iobase + CQSPI_REG_DLL_LOWER,
+ 				 CQSPI_REG_DLL_LOWER_LPBK_LOCK_MASK, 0, false);
+ 	if (ret) {
+ 		dev_err(&pdev->dev,
+ 			"Loopback lock bit error (%i)\n", ret);
+ 		return ret;
+ 	}
+ 
+ 	/* Re-synchronize slave DLLs */
+ 	writel(CQSPI_REG_PHY_CONFIG_RESET_FLD_MASK,
+ 	       cqspi->iobase + CQSPI_REG_PHY_CONFIG);
+ 	writel(CQSPI_REG_PHY_CONFIG_RESET_FLD_MASK |
+ 	       CQSPI_REG_PHY_CONFIG_RESYNC_FLD_MASK,
+ 	       cqspi->iobase + CQSPI_REG_PHY_CONFIG);
+ 
+ 	txtap = CQSPI_TX_TAP_MASTER <<
+ 		CQSPI_REG_PHY_CONFIG_TX_DLL_DLY_LSB;
+ 	max_tap = CQSPI_MAX_DLL_TAPS;
+ 
+ 	cqspi->extra_dummy = false;
+ 	for (dummy_incr = 0; dummy_incr <= 1; dummy_incr++) {
+ 		if (dummy_incr)
+ 			cqspi->extra_dummy = true;
+ 		for (i = 0; i <= max_tap; i++) {
+ 			writel((txtap | i |
+ 			       CQSPI_REG_PHY_CONFIG_RESET_FLD_MASK),
+ 			       cqspi->iobase + CQSPI_REG_PHY_CONFIG);
+ 			writel((CQSPI_REG_PHY_CONFIG_RESYNC_FLD_MASK | txtap |
+ 			       i | CQSPI_REG_PHY_CONFIG_RESET_FLD_MASK),
+ 			       cqspi->iobase + CQSPI_REG_PHY_CONFIG);
+ 			ret = cqspi_wait_for_bit(cqspi->ddata, cqspi->iobase +
+ 						 CQSPI_REG_DLL_LOWER,
+ 				CQSPI_REG_DLL_LOWER_DLL_LOCK_MASK, 0, false);
+ 			if (ret)
+ 				return ret;
+ 
+ 			count = 0;
+ 			do {
+ 				count += 1;
+ 				ret = cqspi_command_read(f_pdata, op);
+ 				if (ret < 0) {
+ 					dev_err(&pdev->dev,
+ 						"error %d reading JEDEC ID\n", ret);
+ 					return ret;
+ 				}
+ 
+ 				id_matched = true;
+ 				for (j = 0; j < op->data.nbytes; j++) {
+ 					if (mem->device_id[j] != id[j]) {
+ 						id_matched = false;
+ 						break;
+ 					}
+ 				}
+ 			} while (id_matched && (count <= 10));
+ 
+ 			if (id_matched && !rxtapfound) {
+ 				min_rxtap = readl(cqspi->iobase +
+ 						  CQSPI_REG_DLL_OBSVBLE_UPPER) &
+ 						  CQSPI_REG_DLL_UPPER_RX_FLD_MASK;
+ 				max_rxtap = min_rxtap;
+ 				max_index = i;
+ 				min_index = i;
+ 				rxtapfound = true;
+ 			}
+ 
+ 			if (id_matched && rxtapfound) {
+ 				max_rxtap = readl(cqspi->iobase +
+ 						  CQSPI_REG_DLL_OBSVBLE_UPPER) &
+ 						  CQSPI_REG_DLL_UPPER_RX_FLD_MASK;
+ 				max_index = i;
+ 			}
+ 			if ((!id_matched || i == max_tap) && rxtapfound) {
+ 				windowsize = max_rxtap - min_rxtap + 1;
+ 				if (windowsize > max_windowsize) {
+ 					dummy_flag = dummy_incr;
+ 					max_windowsize = windowsize;
+ 					avg_rxtap = (max_index + min_index);
+ 					avg_rxtap /= 2;
+ 				}
+ 
+ 				if (windowsize >= 3)
+ 					i = max_tap;
+ 
+ 				rxtapfound = false;
+ 			}
+ 		}
+ 		if (!dummy_incr) {
+ 			rxtapfound = false;
+ 			min_rxtap = 0;
+ 			max_rxtap = 0;
+ 		}
+ 	}
+ 	if (!dummy_flag)
+ 		cqspi->extra_dummy = false;
+ 
+ 	if (max_windowsize < 3)
+ 		return -EINVAL;
+ 
+ 	writel((txtap | avg_rxtap | CQSPI_REG_PHY_CONFIG_RESET_FLD_MASK),
+ 	       cqspi->iobase + CQSPI_REG_PHY_CONFIG);
+ 	writel((CQSPI_REG_PHY_CONFIG_RESYNC_FLD_MASK | txtap | avg_rxtap |
+ 	       CQSPI_REG_PHY_CONFIG_RESET_FLD_MASK),
+ 	       cqspi->iobase + CQSPI_REG_PHY_CONFIG);
+ 	ret = cqspi_wait_for_bit(cqspi->ddata, cqspi->iobase + CQSPI_REG_DLL_LOWER,
+ 				 CQSPI_REG_DLL_LOWER_DLL_LOCK_MASK, 0, false);
+ 	if (ret)
+ 		return ret;
+ 
+ 	cqspi->clk_tuned = true;
+ 
+ 	return 0;
+ }
+ 
+ static void cqspi_setup_ddrmode(struct cqspi_st *cqspi)
+ {
+ 	u32 reg;
+ 
+ 	reg = readl(cqspi->iobase + CQSPI_REG_CONFIG);
+ 	reg &= ~CQSPI_REG_CONFIG_ENABLE_MASK;
+ 	writel(reg, cqspi->iobase + CQSPI_REG_CONFIG);
+ 
+ 	reg = readl(cqspi->iobase + CQSPI_REG_CONFIG);
+ 	reg |= (CQSPI_REG_CONFIG_PHY_ENABLE_MASK);
+ 	writel(reg, cqspi->iobase + CQSPI_REG_CONFIG);
+ 
+ 	/* Program POLL_CNT */
+ 	reg = readl(cqspi->iobase + CQSPI_REG_WR_COMPLETION_CTRL);
+ 	reg &= ~CQSPI_REG_WRCOMPLETION_POLLCNT_MASK;
+ 	reg |= (0x3 << CQSPI_REG_WRCOMPLETION_POLLCNY_LSB);
+ 	writel(reg, cqspi->iobase + CQSPI_REG_WR_COMPLETION_CTRL);
+ 
+ 	reg = readl(cqspi->iobase + CQSPI_REG_READCAPTURE);
+ 	reg |= CQSPI_REG_READCAPTURE_DQS_ENABLE;
+ 	writel(reg, cqspi->iobase + CQSPI_REG_READCAPTURE);
+ 
+ 	reg = readl(cqspi->iobase + CQSPI_REG_CONFIG);
+ 	reg |= CQSPI_REG_CONFIG_ENABLE_MASK;
+ 	writel(reg, cqspi->iobase + CQSPI_REG_CONFIG);
+ }
+ 
+ static void cqspi_setup_sdrmode(struct cqspi_st *cqspi)
+ {
+ 	u32 reg;
+ 
+ 	reg = readl(cqspi->iobase + CQSPI_REG_CONFIG);
+ 	reg &= ~CQSPI_REG_CONFIG_ENABLE_MASK;
+ 	writel(reg, cqspi->iobase + CQSPI_REG_CONFIG);
+ 
+ 	reg &= ~CQSPI_REG_CONFIG_DTR_PROTO;
+ 	reg &= ~CQSPI_REG_CONFIG_DUAL_OPCODE;
+ 	reg &= ~CQSPI_REG_CONFIG_PHY_ENABLE_MASK;
+ 	writel(reg, cqspi->iobase + CQSPI_REG_CONFIG);
+ 
+ 	/* Program POLL_CNT */
+ 	reg = readl(cqspi->iobase + CQSPI_REG_WR_COMPLETION_CTRL);
+ 	reg &= ~CQSPI_REG_WRCOMPLETION_POLLCNT_MASK;
+ 	reg |= (1 << CQSPI_REG_WRCOMPLETION_POLLCNY_LSB);
+ 	writel(reg, cqspi->iobase + CQSPI_REG_WR_COMPLETION_CTRL);
+ 
+ 	reg = readl(cqspi->iobase + CQSPI_REG_READCAPTURE);
+ 	reg &= ~CQSPI_REG_READCAPTURE_DQS_ENABLE;
+ 	reg |= (1 & CQSPI_REG_READCAPTURE_DELAY_MASK)
+ 		<< CQSPI_REG_READCAPTURE_DELAY_LSB;
+ 	writel(reg, cqspi->iobase + CQSPI_REG_READCAPTURE);
+ 
+ 	writel(CQSPI_REG_PHY_CONFIG_RESET_FLD_MASK,
+ 	       cqspi->iobase + CQSPI_REG_PHY_CONFIG);
+ 
+ 	reg = readl(cqspi->iobase + CQSPI_REG_CONFIG);
+ 	reg |= CQSPI_REG_CONFIG_ENABLE_MASK;
+ 	writel(reg, cqspi->iobase + CQSPI_REG_CONFIG);
+ 
+ 	cqspi->clk_tuned = false;
+ 	cqspi->extra_dummy = false;
+ }
+ 
+ static void cqspi_periodictuning(struct work_struct *work)
+ {
+ 	struct delayed_work *d = to_delayed_work(work);
+ 	struct spi_mem *mem = container_of(d, struct spi_mem, complete_work);
+ 	struct cqspi_st *cqspi = spi_controller_get_devdata(mem->spi->controller);
+ 	u8 buf[CQSPI_READ_ID_LEN];
+ 	int ret;
+ 
+ 	if (!mem->request_completion.done)
+ 		wait_for_completion(&mem->request_completion);
+ 
+ 	reinit_completion(&cqspi->tuning_complete);
+ 	cqspi->tuning_op.data.buf.in = buf;
+ 	cqspi->tuning_op.data.nbytes = CQSPI_READ_ID_LEN;
+ 	ret = cqspi_setdlldelay(mem, &cqspi->tuning_op);
+ 	complete_all(&cqspi->tuning_complete);
+ 	if (ret) {
+ 		dev_err(&cqspi->pdev->dev,
+ 			"Setting dll delay error (%i)\n", ret);
+ 	} else {
+ 		schedule_delayed_work(&mem->complete_work,
+ 				      msecs_to_jiffies(CQSPI_TUNING_PERIODICITY_MS));
+ 	}
+ }
+ 
+ static int cqspi_setup_edgemode(struct spi_mem *mem,
+ 				const struct spi_mem_op *op)
+ {
+ 	struct cqspi_st *cqspi = spi_controller_get_devdata(mem->spi->controller);
+ 	int ret;
+ 
+ 	cqspi_setup_ddrmode(cqspi);
+ 
+ 	if (cqspi->clk_tuned)
+ 		return 0;
+ 	memcpy(&cqspi->tuning_op, op, sizeof(struct spi_mem_op));
+ 
+ 	cqspi->f_pdata[spi_get_chipselect(mem->spi, 0)].dtr = true;
+ 
+ 	ret = cqspi_setdlldelay(mem, op);
+ 	if (ret)
+ 		return ret;
+ 
+ 	complete_all(&cqspi->tuning_complete);
+ 	if (cqspi->tuning_scheduled) {
+ 		cancel_delayed_work_sync(&mem->complete_work);
+ 		flush_delayed_work(&mem->complete_work);
+ 	}
+ 	INIT_DELAYED_WORK(&mem->complete_work, cqspi_periodictuning);
+ 	schedule_delayed_work(&mem->complete_work,
+ 			      msecs_to_jiffies(CQSPI_TUNING_PERIODICITY_MS));
+ 	cqspi->tuning_scheduled = true;
+ 
+ 	return 0;
+ }
+ 
  static int cqspi_command_write(struct cqspi_flash_pdata *f_pdata,
  			       const struct spi_mem_op *op)
  {
*************** static int cqspi_read_setup(struct cqspi
*** 703,708 ****
--- 1018,1026 ----
  	if (dummy_clk > CQSPI_DUMMY_CLKS_MAX)
  		return -EOPNOTSUPP;
  
+ 	if (cqspi->extra_dummy)
+ 		dummy_clk++;
+ 
  	if (dummy_clk)
  		reg |= (dummy_clk & CQSPI_REG_RD_INSTR_DUMMY_MASK)
  		       << CQSPI_REG_RD_INSTR_DUMMY_LSB;
*************** static int cqspi_indirect_read_execute(s
*** 731,743 ****
  	unsigned int mod_bytes = n_rx % 4;
  	unsigned int bytes_to_read = 0;
  	u8 *rxbuf_end = rxbuf + n_rx;
  	int ret = 0;
  
  	if (!refcount_read(&cqspi->refcount))
  		return -ENODEV;
  
  	writel(from_addr, reg_base + CQSPI_REG_INDIRECTRDSTARTADDR);
! 	writel(remaining, reg_base + CQSPI_REG_INDIRECTRDBYTES);
  
  	/* Clear all interrupts. */
  	writel(CQSPI_IRQ_STATUS_MASK, reg_base + CQSPI_REG_IRQSTATUS);
--- 1049,1079 ----
  	unsigned int mod_bytes = n_rx % 4;
  	unsigned int bytes_to_read = 0;
  	u8 *rxbuf_end = rxbuf + n_rx;
+ 	u8 *rxbuf_start = rxbuf;
  	int ret = 0;
+ 	u8 extra_bytes = 0;
+ 	u32 req_bytes;
+ 	u32 threshold_val;
+ 	bool is_unaligned_cnt = false;
  
  	if (!refcount_read(&cqspi->refcount))
  		return -ENODEV;
  
+ 	if (n_rx % 2)
+ 		is_unaligned_cnt = true;
+ 
  	writel(from_addr, reg_base + CQSPI_REG_INDIRECTRDSTARTADDR);
! 	if (f_pdata->dtr && (from_addr % 2) != 0) {
! 		mod_bytes += 1;
! 		if (!is_unaligned_cnt)
! 			extra_bytes = 2;
! 	}
! 
! 	if (f_pdata->dtr && (from_addr % 2) != 0)
! 		writel(from_addr - 1, reg_base + CQSPI_REG_INDIRECTRDSTARTADDR);
! 
! 	req_bytes = remaining + is_unaligned_cnt + extra_bytes;
! 	writel(req_bytes, reg_base + CQSPI_REG_INDIRECTRDBYTES);
  
  	/* Clear all interrupts. */
  	writel(CQSPI_IRQ_STATUS_MASK, reg_base + CQSPI_REG_IRQSTATUS);
*************** static int cqspi_indirect_read_execute(s
*** 755,761 ****
  	else if (use_irq)
  		writel(CQSPI_IRQ_MASK_RD, reg_base + CQSPI_REG_IRQMASK);
  	else
! 		writel(0, reg_base + CQSPI_REG_IRQMASK);
  
  	reinit_completion(&cqspi->transfer_complete);
  	writel(CQSPI_REG_INDIRECTRD_START_MASK,
--- 1091,1098 ----
  	else if (use_irq)
  		writel(CQSPI_IRQ_MASK_RD, reg_base + CQSPI_REG_IRQMASK);
  	else
! 		writel(CQSPI_REG_IRQ_WATERMARK, reg_base + CQSPI_REG_IRQMASK);
! 	threshold_val = readl(reg_base + CQSPI_REG_INDIRECTRDWATERMARK);
  
  	reinit_completion(&cqspi->transfer_complete);
  	writel(CQSPI_REG_INDIRECTRD_START_MASK,
*************** static int cqspi_indirect_read_execute(s
*** 784,790 ****
  		if (use_irq)
  			reinit_completion(&cqspi->transfer_complete);
  
! 		bytes_to_read = cqspi_get_rd_sram_level(cqspi);
  
  		if (ret && bytes_to_read == 0) {
  			dev_err(dev, "Indirect read timeout, no bytes\n");
--- 1121,1130 ----
  		if (use_irq)
  			reinit_completion(&cqspi->transfer_complete);
  
! 		if (req_bytes > (threshold_val + cqspi->fifo_width))
! 			bytes_to_read = threshold_val + cqspi->fifo_width;
! 		else
! 			bytes_to_read = req_bytes;
  
  		if (ret && bytes_to_read == 0) {
  			dev_err(dev, "Indirect read timeout, no bytes\n");
*************** static int cqspi_indirect_read_execute(s
*** 793,818 ****
  
  		while (bytes_to_read != 0) {
  			unsigned int word_remain = round_down(remaining, 4);
  
- 			bytes_to_read *= cqspi->fifo_width;
  			bytes_to_read = bytes_to_read > remaining ?
  					remaining : bytes_to_read;
  			bytes_to_read = round_down(bytes_to_read, 4);
  			/* Read 4 byte word chunks then single bytes */
  			if (bytes_to_read) {
! 				ioread32_rep(ahb_base, rxbuf,
! 					     (bytes_to_read / 4));
  			} else if (!word_remain && mod_bytes) {
  				unsigned int temp = ioread32(ahb_base);
  
! 				bytes_to_read = mod_bytes;
! 				memcpy(rxbuf, &temp, min((unsigned int)
! 							 (rxbuf_end - rxbuf),
! 							 bytes_to_read));
  			}
! 			rxbuf += bytes_to_read;
! 			remaining -= bytes_to_read;
! 			bytes_to_read = cqspi_get_rd_sram_level(cqspi);
  		}
  
  		if (use_irq && remaining > 0) {
--- 1133,1179 ----
  
  		while (bytes_to_read != 0) {
  			unsigned int word_remain = round_down(remaining, 4);
+ 			unsigned int bytes_read = 0;
  
  			bytes_to_read = bytes_to_read > remaining ?
  					remaining : bytes_to_read;
  			bytes_to_read = round_down(bytes_to_read, 4);
  			/* Read 4 byte word chunks then single bytes */
  			if (bytes_to_read) {
! 				u8 offset = 0;
! 
! 				if (f_pdata->dtr && ((from_addr % 2) != 0) &&
! 				    rxbuf == rxbuf_start) {
! 					unsigned int temp = ioread32(ahb_base);
! 
! 					temp >>= 8;
! 					memcpy(rxbuf, &temp, 3);
! 					bytes_to_read -= 3;
! 					offset = 3;
! 					bytes_read += 3;
! 				}
! 				if (bytes_to_read >= 4) {
! 					ioread32_rep(ahb_base, rxbuf + offset,
! 						     (bytes_to_read / 4));
! 					bytes_read += (bytes_to_read / 4) * 4;
! 				}
  			} else if (!word_remain && mod_bytes) {
  				unsigned int temp = ioread32(ahb_base);
  
! 				if (f_pdata->dtr && ((from_addr % 2) != 0) &&
! 				    rxbuf == rxbuf_start)
! 					temp >>= 8;
! 
! 				bytes_to_read = min(remaining, mod_bytes);
! 				bytes_read = min((unsigned int)
! 						    (rxbuf_end - rxbuf),
! 						     bytes_to_read);
! 				memcpy(rxbuf, &temp, bytes_read);
  			}
! 			rxbuf += bytes_read;
! 			remaining -= bytes_read;
! 			req_bytes -= bytes_read;
! 			bytes_to_read -= bytes_read;
  		}
  
  		if (use_irq && remaining > 0) {
*************** failrd:
*** 847,852 ****
--- 1208,1232 ----
  	return ret;
  }
  
+ static void cqspi_device_reset(struct cqspi_st *cqspi)
+ {
+ 	u32 reg;
+ 
+ 	reg = readl(cqspi->iobase + CQSPI_REG_CONFIG);
+ 	reg |= CQSPI_REG_CONFIG_RESET_CFG_FLD_MASK;
+ 	writel(reg, cqspi->iobase + CQSPI_REG_CONFIG);
+ 	/*
+ 	 * NOTE: Delay timing implementation is derived from
+ 	 * spi_nor_hw_reset()
+ 	 */
+ 	writel(reg & ~CQSPI_REG_CONFIG_RESET_PIN_FLD_MASK, cqspi->iobase + CQSPI_REG_CONFIG);
+ 	usleep_range(1, 5);
+ 	writel(reg | CQSPI_REG_CONFIG_RESET_PIN_FLD_MASK, cqspi->iobase + CQSPI_REG_CONFIG);
+ 	usleep_range(100, 150);
+ 	writel(reg & ~CQSPI_REG_CONFIG_RESET_PIN_FLD_MASK, cqspi->iobase + CQSPI_REG_CONFIG);
+ 	usleep_range(1000, 1200);
+ }
+ 
  static void cqspi_controller_enable(struct cqspi_st *cqspi, bool enable)
  {
  	void __iomem *reg_base = cqspi->iobase;
*************** static int cqspi_versal_indirect_read_dm
*** 879,886 ****
  	bytes_rem = n_rx % 4;
  	bytes_to_dma = (n_rx - bytes_rem);
  
! 	if (!bytes_to_dma)
  		goto nondmard;
  
  	ret = zynqmp_pm_ospi_mux_select(cqspi->pd_dev_id, PM_OSPI_MUX_SEL_DMA);
  	if (ret)
--- 1259,1269 ----
  	bytes_rem = n_rx % 4;
  	bytes_to_dma = (n_rx - bytes_rem);
  
! 	if (!bytes_to_dma || (f_pdata->dtr && ((from_addr % 2) != 0))) {
! 		bytes_to_dma = 0;
! 		bytes_rem = n_rx;
  		goto nondmard;
+ 	}
  
  	ret = zynqmp_pm_ospi_mux_select(cqspi->pd_dev_id, PM_OSPI_MUX_SEL_DMA);
  	if (ret)
*************** static int cqspi_indirect_write_execute(
*** 1062,1073 ****
  	unsigned int remaining = n_tx;
  	unsigned int write_bytes;
  	int ret;
  
  	if (!refcount_read(&cqspi->refcount))
  		return -ENODEV;
  
  	writel(to_addr, reg_base + CQSPI_REG_INDIRECTWRSTARTADDR);
! 	writel(remaining, reg_base + CQSPI_REG_INDIRECTWRBYTES);
  
  	/* Clear all interrupts. */
  	writel(CQSPI_IRQ_STATUS_MASK, reg_base + CQSPI_REG_IRQSTATUS);
--- 1445,1461 ----
  	unsigned int remaining = n_tx;
  	unsigned int write_bytes;
  	int ret;
+ 	u8 unaligned_bytes = 0;
  
  	if (!refcount_read(&cqspi->refcount))
  		return -ENODEV;
  
+ 	if (f_pdata->dtr && ((n_tx % 2) != 0))
+ 		unaligned_bytes = 1;
+ 
  	writel(to_addr, reg_base + CQSPI_REG_INDIRECTWRSTARTADDR);
! 	writel(remaining + unaligned_bytes,
! 	       reg_base + CQSPI_REG_INDIRECTWRBYTES);
  
  	/* Clear all interrupts. */
  	writel(CQSPI_IRQ_STATUS_MASK, reg_base + CQSPI_REG_IRQSTATUS);
*************** static int cqspi_indirect_write_execute(
*** 1110,1116 ****
  		if (mod_bytes) {
  			unsigned int temp = 0xFFFFFFFF;
  
! 			memcpy(&temp, txbuf, mod_bytes);
  			iowrite32(temp, cqspi->ahb_base);
  			txbuf += mod_bytes;
  		}
--- 1498,1504 ----
  		if (mod_bytes) {
  			unsigned int temp = 0xFFFFFFFF;
  
! 			memcpy(&temp, txbuf, mod_bytes + unaligned_bytes);
  			iowrite32(temp, cqspi->ahb_base);
  			txbuf += mod_bytes;
  		}
*************** static int cqspi_exec_mem_op(struct spi_
*** 1457,1462 ****
--- 1845,1851 ----
  	int ret;
  	struct cqspi_st *cqspi = spi_controller_get_devdata(mem->spi->controller);
  	struct device *dev = &cqspi->pdev->dev;
+ 	struct cqspi_flash_pdata *f_pdata;
  
  	if (refcount_read(&cqspi->inflight_ops) == 0)
  		return -ENODEV;
*************** static int cqspi_exec_mem_op(struct spi_
*** 1478,1483 ****
--- 1867,1897 ----
  		goto dec_inflight_refcount;
  	}
  
+ 	f_pdata = &cqspi->f_pdata[spi_get_chipselect(mem->spi, 0)];
+ 
+ 	if (mem->spi->cs_index_mask & CQSPI_SELECT_LOWER_CS)
+ 		f_pdata->cs = spi_get_chipselect(mem->spi, 0);
+ 	else
+ 		f_pdata->cs = spi_get_chipselect(mem->spi, 1);
+ 
+ 	if (op->cmd.dtr &&
+ 	    (!op->addr.nbytes || op->addr.dtr) &&
+ 	    (!op->data.nbytes || op->data.dtr)) {
+ 		ret = cqspi_setup_edgemode(mem, op);
+ 		if (ret)
+ 			return ret;
+ 	} else {
+ 		f_pdata->dtr = false;
+ 		if (cqspi->clk_tuned)
+ 			cqspi_setup_sdrmode(cqspi);
+ 	}
+ 
+ 	if (f_pdata->dtr && !cqspi->tuning_complete.done &&
+ 	    !wait_for_completion_timeout(&cqspi->tuning_complete,
+ 		msecs_to_jiffies(CQSPI_TUNING_TIMEOUT_MS))) {
+ 		return -ETIMEDOUT;
+ 	}
+ 
  	ret = cqspi_mem_process(mem, op);
  
  	pm_runtime_mark_last_busy(dev);
*************** static void cqspi_controller_init(struct
*** 1638,1643 ****
--- 2052,2073 ----
  	}
  }
  
+ static void cqspi_controller_reset_phy(struct cqspi_st *cqspi)
+ {
+ 	u32 reg;
+ 
+ 	/* Reset the Delay lines */
+ 	writel(CQSPI_REG_PHY_CONFIG_RESET_FLD_MASK,
+ 	       cqspi->iobase + CQSPI_REG_PHY_CONFIG);
+ 
+ 	/* Reset PHY */
+ 	if (cqspi->use_dma_read) {
+ 		reg = readl(cqspi->iobase + CQSPI_REG_CONFIG);
+ 		reg &= ~CQSPI_REG_CONFIG_PHY_ENABLE_MASK;
+ 		writel(reg, cqspi->iobase + CQSPI_REG_CONFIG);
+ 	}
+ }
+ 
  static void cqspi_controller_detect_fifo_depth(struct cqspi_st *cqspi)
  {
  	struct device *dev = &cqspi->pdev->dev;
*************** static int cqspi_setup_flash(struct cqsp
*** 1710,1725 ****
  	struct platform_device *pdev = cqspi->pdev;
  	struct device *dev = &pdev->dev;
  	struct cqspi_flash_pdata *f_pdata;
  	int ret, cs, max_cs = -1;
  
  	/* Get flash device data */
  	for_each_available_child_of_node_scoped(dev->of_node, np) {
! 		ret = of_property_read_u32(np, "reg", &cs);
! 		if (ret) {
  			dev_err(dev, "Couldn't determine chip select.\n");
  			return ret;
  		}
  
  		if (cs >= cqspi->num_chipselect) {
  			dev_err(dev, "Chip select %d out of range.\n", cs);
  			return -EINVAL;
--- 2140,2170 ----
  	struct platform_device *pdev = cqspi->pdev;
  	struct device *dev = &pdev->dev;
  	struct cqspi_flash_pdata *f_pdata;
+ 	unsigned int cs_num[2] = {0};
  	int ret, cs, max_cs = -1;
  
  	/* Get flash device data */
  	for_each_available_child_of_node_scoped(dev->of_node, np) {
! 		ret = of_property_read_variable_u32_array(np, "reg", &cs_num[0],
! 							  CQSPI_MIN_CHIPSELECT,
! 							  CQSPI_MAX_CHIPSELECT);
! 		if (ret < 0) {
  			dev_err(dev, "Couldn't determine chip select.\n");
  			return ret;
  		}
+ 		cs = cs_num[0];
  
+ 		f_pdata = &cqspi->f_pdata[cs];
+ 		f_pdata->cqspi = cqspi;
+ 		f_pdata->cs = cs;
+ 
+ 		if (ret > CQSPI_MIN_CHIPSELECT) {
+ 			/* Obtain the maximum CS value between the two CS values */
+ 			for (int i = CQSPI_MIN_CHIPSELECT; i < ret; i++) {
+ 				if (cs < cs_num[i])
+ 					cs = cs_num[i];
+ 			}
+ 		}
  		if (cs >= cqspi->num_chipselect) {
  			dev_err(dev, "Chip select %d out of range.\n", cs);
  			return -EINVAL;
*************** static int cqspi_probe(struct platform_d
*** 1852,1857 ****
--- 2297,2303 ----
  	cqspi->ahb_size = resource_size(res_ahb);
  
  	init_completion(&cqspi->transfer_complete);
+ 	init_completion(&cqspi->tuning_complete);
  
  	/* Obtain IRQ line. */
  	irq = platform_get_irq(pdev, 0);
*************** static int cqspi_probe(struct platform_d
*** 1934,1944 ****
  		if (ddata->quirks & CQSPI_DISABLE_STIG_MODE)
  			cqspi->disable_stig_mode = true;
  
! 		if (of_device_is_compatible(pdev->dev.of_node,
! 					    "xlnx,versal-ospi-1.0")) {
  			ret = dma_set_mask(&pdev->dev, DMA_BIT_MASK(64));
  			if (ret)
  				goto probe_reset_failed;
  		}
  	}
  
--- 2380,2392 ----
  		if (ddata->quirks & CQSPI_DISABLE_STIG_MODE)
  			cqspi->disable_stig_mode = true;
  
! 		if (ddata->quirks & CQSPI_DMA_SET_MASK) {
  			ret = dma_set_mask(&pdev->dev, DMA_BIT_MASK(64));
  			if (ret)
  				goto probe_reset_failed;
+ 
+ 			if (cqspi->master_ref_clk_hz >= TAP_GRAN_SEL_MIN_FREQ)
+ 				writel(0x1, cqspi->iobase + CQSPI_REG_VERSAL_ECO);
  		}
  	}
  
*************** static int cqspi_probe(struct platform_d
*** 1956,1964 ****
--- 2404,2415 ----
  	cqspi_controller_enable(cqspi, 0);
  	cqspi_controller_detect_fifo_depth(cqspi);
  	cqspi_controller_init(cqspi);
+ 	cqspi_controller_reset_phy(cqspi);
  	cqspi_controller_enable(cqspi, 1);
  	cqspi->current_cs = -1;
  	cqspi->sclk = 0;
+ 	cqspi->extra_dummy = false;
+ 	cqspi->clk_tuned = false;
  
  	ret = cqspi_setup_flash(cqspi);
  	if (ret) {
*************** static int cqspi_probe(struct platform_d
*** 1968,1973 ****
--- 2419,2427 ----
  
  	host->num_chipselect = cqspi->num_chipselect;
  
+ 	if (ddata->quirks & CQSPI_SUPPORT_DEVICE_RESET)
+ 		cqspi_device_reset(cqspi);
+ 
  	if (cqspi->use_direct_mode) {
  		ret = cqspi_request_mmap_dma(cqspi);
  		if (ret == -EPROBE_DEFER)
*************** static void cqspi_remove(struct platform
*** 2032,2037 ****
--- 2486,2502 ----
  static int cqspi_runtime_suspend(struct device *dev)
  {
  	struct cqspi_st *cqspi = dev_get_drvdata(dev);
+ 	int ret;
+ 
+ 	ret = spi_controller_suspend(cqspi->host);
+ 	if (ret)
+ 		return ret;
+ 
+ 	if (cqspi->clk_tuned && !cqspi->tuning_complete.done &&
+ 	    !wait_for_completion_timeout(&cqspi->tuning_complete,
+ 		msecs_to_jiffies(CQSPI_TUNING_TIMEOUT_MS))) {
+ 		return -ETIMEDOUT;
+ 	}
  
  	cqspi_controller_enable(cqspi, 0);
  	clk_disable_unprepare(cqspi->clk);
*************** static int cqspi_resume(struct device *d
*** 2075,2080 ****
--- 2540,2561 ----
  		dev_err(dev, "pm_runtime_force_resume failed on resume\n");
  		return ret;
  	}
+ 	cqspi_controller_enable(cqspi, 0);
+ 	cqspi_controller_reset_phy(cqspi);
+ 	cqspi_controller_enable(cqspi, 1);
+ 	cqspi->extra_dummy = false;
+ 	cqspi->clk_tuned = false;
+ 
+ 	ret = cqspi_setup_flash(cqspi);
+ 	if (ret) {
+ 		dev_err(dev, "failed to setup flash parameters %d\n", ret);
+ 		return ret;
+ 	}
+ 
+ 	ret = zynqmp_pm_ospi_mux_select(cqspi->pd_dev_id,
+ 					PM_OSPI_MUX_SEL_LINEAR);
+ 	if (ret)
+ 		return ret;
  
  	return spi_controller_resume(cqspi->host);
  }
*************** static const struct cqspi_driver_platdat
*** 2110,2116 ****
  
  static const struct cqspi_driver_platdata versal_ospi = {
  	.hwcaps_mask = CQSPI_SUPPORTS_OCTAL,
! 	.quirks = CQSPI_DISABLE_DAC_MODE | CQSPI_SUPPORT_EXTERNAL_DMA,
  	.indirect_read_dma = cqspi_versal_indirect_read_dma,
  	.get_dma_status = cqspi_get_versal_dma_status,
  };
--- 2591,2608 ----
  
  static const struct cqspi_driver_platdata versal_ospi = {
  	.hwcaps_mask = CQSPI_SUPPORTS_OCTAL,
! 	.quirks = CQSPI_DISABLE_DAC_MODE | CQSPI_SUPPORT_EXTERNAL_DMA
! 			| CQSPI_DISABLE_STIG_MODE
! 			| CQSPI_DMA_SET_MASK,
! 	.indirect_read_dma = cqspi_versal_indirect_read_dma,
! 	.get_dma_status = cqspi_get_versal_dma_status,
! };
! 
! static const struct cqspi_driver_platdata versal2_ospi = {
! 	.hwcaps_mask = CQSPI_SUPPORTS_OCTAL,
! 	.quirks = CQSPI_DISABLE_DAC_MODE | CQSPI_SUPPORT_EXTERNAL_DMA
! 			| CQSPI_DMA_SET_MASK
! 			| CQSPI_SUPPORT_DEVICE_RESET,
  	.indirect_read_dma = cqspi_versal_indirect_read_dma,
  	.get_dma_status = cqspi_get_versal_dma_status,
  };
*************** static const struct of_device_id cqspi_d
*** 2167,2172 ****
--- 2659,2668 ----
  		.compatible = "mobileye,eyeq5-ospi",
  		.data = &mobileye_eyeq5_ospi,
  	},
+ 	{
+ 		.compatible = "amd,versal2-ospi",
+ 		.data = &versal2_ospi,
+ 	},
  	{ /* end of table */ }
  };
  
```

###### drivers/spi/spi-zynq-qspi.c

```console
shell$ diff -p linux-6.12.116/drivers/spi/spi-zynq-qspi.c linux-6.12.117/drivers/spi/spi-zynq-qspi.c
*** linux-6.12.116/drivers/spi/spi-zynq-qspi.c	2026-11-30 17:39:58.382359837 +0900
--- linux-6.12.117/drivers/spi/spi-zynq-qspi.c	2026-12-01 05:44:47.375602744 +0900
*************** static bool zynq_qspi_supports_op(struct
*** 229,239 ****
  		return false;
  
  	/*
! 	 * The number of address bytes should be equal to or less than 3 bytes.
  	 */
! 	if (op->addr.nbytes > 3)
  		return false;
- 
  	return true;
  }
  
--- 229,238 ----
  		return false;
  
  	/*
! 	 * The number of address bytes should be equal to or less than 4 bytes.
  	 */
! 	if (op->addr.nbytes > 4)
  		return false;
  	return true;
  }
  
*************** static int zynq_qspi_exec_mem_op(struct
*** 524,529 ****
--- 523,529 ----
  				 const struct spi_mem_op *op)
  {
  	struct zynq_qspi *xqspi = spi_controller_get_devdata(mem->spi->controller);
+ 	u8 opaddr[4] __aligned(4);
  	int err = 0, i;
  	u8 *tmpbuf;
  
*************** static int zynq_qspi_exec_mem_op(struct
*** 549,560 ****
  	}
  
  	if (op->addr.nbytes) {
! 		for (i = 0; i < op->addr.nbytes; i++) {
! 			xqspi->txbuf[i] = op->addr.val >>
  					(8 * (op->addr.nbytes - i - 1));
- 		}
  
  		reinit_completion(&xqspi->data_completion);
  		xqspi->rxbuf = NULL;
  		xqspi->tx_bytes = op->addr.nbytes;
  		xqspi->rx_bytes = op->addr.nbytes;
--- 549,561 ----
  	}
  
  	if (op->addr.nbytes) {
! 		for (i = 0; i < op->addr.nbytes; i++)
! 			opaddr[i] = op->addr.val >>
  					(8 * (op->addr.nbytes - i - 1));
  
  		reinit_completion(&xqspi->data_completion);
+ 		xqspi->txbuf = opaddr;
+ 
  		xqspi->rxbuf = NULL;
  		xqspi->tx_bytes = op->addr.nbytes;
  		xqspi->rx_bytes = op->addr.nbytes;
```

```console
shell$ diff -p linux-6.12.116/drivers/spi/spi-zynq-qspi.c linux-6.12.116-xlnx-v2025.1/drivers/spi/spi-zynq-qspi.c
*** linux-6.12.116/drivers/spi/spi-zynq-qspi.c	2026-11-30 17:39:58.382359837 +0900
--- linux-6.12.116-xlnx-v2025.1/drivers/spi/spi-zynq-qspi.c	2026-11-30 17:50:40.002307689 +0900
***************
*** 16,21 ****
--- 16,22 ----
  #include <linux/spi/spi.h>
  #include <linux/workqueue.h>
  #include <linux/spi/spi-mem.h>
+ #include <linux/mtd/spi-nor.h>
  
  /* Register offset definitions */
  #define ZYNQ_QSPI_CONFIG_OFFSET		0x00 /* Configuration  Register, RW */
***************
*** 53,58 ****
--- 54,61 ----
  #define ZYNQ_QSPI_CONFIG_FWIDTH_MASK	GENMASK(7, 6) /* FIFO width */
  #define ZYNQ_QSPI_CONFIG_MSTREN_MASK	BIT(0) /* Master Mode */
  
+ #define ZYNQ_QSPI_CS0_MASK		BIT(0)
+ #define ZYNQ_QSPI_CS1_MASK		BIT(1)
  /*
   * QSPI Configuration Register - Baud rate and target select
   *
***************
*** 117,124 ****
--- 120,130 ----
  /* Maximum number of chip selects */
  #define ZYNQ_QSPI_MAX_NUM_CS		2
  
+ /* Maximum address width */
+ #define ZYNQ_QSPI_MAX_ADDR_WIDTH	3
  /**
   * struct zynq_qspi - Defines qspi driver instance
+  * @ctlr:		Pointer to the spi controller information
   * @dev:		Pointer to the this device's information
   * @regs:		Virtual address of the QSPI controller registers
   * @refclk:		Pointer to the peripheral clock
***************
*** 128,136 ****
--- 134,146 ----
   * @rxbuf:		Pointer to the RX buffer
   * @tx_bytes:		Number of bytes left to transfer
   * @rx_bytes:		Number of bytes left to receive
+  * @flags:		Flag to indicate connection mode of flashes
   * @data_completion:	completion structure
+  * @is_stripe:		Flag to indicate if data needs to be split between flashes
+  *			(Used in dual parallel configuration)
   */
  struct zynq_qspi {
+ 	struct spi_controller *ctlr;
  	struct device *dev;
  	void __iomem *regs;
  	struct clk *refclk;
*************** struct zynq_qspi {
*** 140,148 ****
--- 150,188 ----
  	u8 *rxbuf;
  	int tx_bytes;
  	int rx_bytes;
+ 	u32 flags;
+ #define	ZYNQ_QSPI_MEM_CONFIG		BIT(0)
+ #define	ZYNQ_QSPI_IS_PARALLEL		BIT(1)
+ #define	ZYNQ_QSPI_IS_STACKED		BIT(2)
+ 	bool is_stripe;
  	struct completion data_completion;
  };
  
+ /**
+  * zynq_qspi_update_stripe - For Zynq QSPI controller data stripe capabilities
+  * @op: Pointer to mem ops
+  * Return:      Status of the data stripe
+  *
+  * Returns true if data stripe need to be enabled, else returns false
+  */
+ static bool zynq_qspi_update_stripe(const struct spi_mem_op *op)
+ {
+ 	if (op->cmd.opcode ==  SPINOR_OP_BE_4K ||
+ 	    op->cmd.opcode ==  SPINOR_OP_BE_32K ||
+ 	    op->cmd.opcode ==  SPINOR_OP_CHIP_ERASE ||
+ 	    op->cmd.opcode ==  SPINOR_OP_SE ||
+ 	    op->cmd.opcode ==  SPINOR_OP_BE_32K_4B ||
+ 	    op->cmd.opcode ==  SPINOR_OP_SE_4B ||
+ 	    op->cmd.opcode == SPINOR_OP_BE_4K_4B ||
+ 	    op->cmd.opcode ==  SPINOR_OP_WRSR ||
+ 	    op->cmd.opcode ==  SPINOR_OP_WREAR ||
+ 	    op->cmd.opcode ==  SPINOR_OP_BRWR ||
+ 	    (op->cmd.opcode ==  SPINOR_OP_WRSR2 && !op->addr.nbytes))
+ 		return false;
+ 
+ 	return true;
+ }
+ 
  /*
   * Inline functions for the QSPI controller read/write
   */
*************** static bool zynq_qspi_supports_op(struct
*** 228,239 ****
  	if (!spi_mem_default_supports_op(mem, op))
  		return false;
  
- 	/*
- 	 * The number of address bytes should be equal to or less than 3 bytes.
- 	 */
- 	if (op->addr.nbytes > 3)
- 		return false;
- 
  	return true;
  }
  
--- 268,273 ----
*************** static bool zynq_qspi_supports_op(struct
*** 244,255 ****
   */
  static void zynq_qspi_rxfifo_op(struct zynq_qspi *xqspi, unsigned int size)
  {
  	u32 data;
  
  	data = zynq_qspi_read(xqspi, ZYNQ_QSPI_RXD_OFFSET);
  
  	if (xqspi->rxbuf) {
! 		memcpy(xqspi->rxbuf, ((u8 *)&data) + 4 - size, size);
  		xqspi->rxbuf += size;
  	}
  
--- 278,293 ----
   */
  static void zynq_qspi_rxfifo_op(struct zynq_qspi *xqspi, unsigned int size)
  {
+ 	unsigned int xsize;
  	u32 data;
  
  	data = zynq_qspi_read(xqspi, ZYNQ_QSPI_RXD_OFFSET);
  
  	if (xqspi->rxbuf) {
! 		xsize = size;
! 		if (xqspi->is_stripe && (size % 2))
! 			xsize++;
! 		memcpy(xqspi->rxbuf, ((u8 *)&data) + 4 - xsize, size);
  		xqspi->rxbuf += size;
  	}
  
*************** static void zynq_qspi_txfifo_op(struct z
*** 268,273 ****
--- 306,312 ----
  	static const unsigned int offset[4] = {
  		ZYNQ_QSPI_TXD_00_01_OFFSET, ZYNQ_QSPI_TXD_00_10_OFFSET,
  		ZYNQ_QSPI_TXD_00_11_OFFSET, ZYNQ_QSPI_TXD_00_00_OFFSET };
+ 	unsigned int xsize;
  	u32 data;
  
  	if (xqspi->txbuf) {
*************** static void zynq_qspi_txfifo_op(struct z
*** 279,285 ****
  	}
  
  	xqspi->tx_bytes -= size;
! 	zynq_qspi_write(xqspi, offset[size - 1], data);
  }
  
  /**
--- 318,327 ----
  	}
  
  	xqspi->tx_bytes -= size;
! 	xsize = size;
! 	if (xqspi->is_stripe && (size % 2))
! 		xsize++;
! 	zynq_qspi_write(xqspi, offset[xsize - 1], data);
  }
  
  /**
*************** static void zynq_qspi_chipselect(struct
*** 292,305 ****
  	struct spi_controller *ctlr = spi->controller;
  	struct zynq_qspi *xqspi = spi_controller_get_devdata(ctlr);
  	u32 config_reg;
  
  	/* Select the lower (CS0) or upper (CS1) memory */
  	if (ctlr->num_chipselect > 1) {
  		config_reg = zynq_qspi_read(xqspi, ZYNQ_QSPI_LINEAR_CFG_OFFSET);
! 		if (!spi_get_chipselect(spi, 0))
! 			config_reg &= ~ZYNQ_QSPI_LCFG_U_PAGE;
! 		else
! 			config_reg |= ZYNQ_QSPI_LCFG_U_PAGE;
  
  		zynq_qspi_write(xqspi, ZYNQ_QSPI_LINEAR_CFG_OFFSET, config_reg);
  	}
--- 334,353 ----
  	struct spi_controller *ctlr = spi->controller;
  	struct zynq_qspi *xqspi = spi_controller_get_devdata(ctlr);
  	u32 config_reg;
+ 	u8 idx = 0;
  
  	/* Select the lower (CS0) or upper (CS1) memory */
  	if (ctlr->num_chipselect > 1) {
  		config_reg = zynq_qspi_read(xqspi, ZYNQ_QSPI_LINEAR_CFG_OFFSET);
! 		if (!(xqspi->flags & ZYNQ_QSPI_IS_PARALLEL)) {
! 			if (spi->cs_index_mask & ZYNQ_QSPI_CS1_MASK)
! 				idx = 1;
! 
! 			if (!spi_get_chipselect(spi, idx))
! 				config_reg &= ~ZYNQ_QSPI_LCFG_U_PAGE;
! 			else
! 				config_reg |= ZYNQ_QSPI_LCFG_U_PAGE;
! 		}
  
  		zynq_qspi_write(xqspi, ZYNQ_QSPI_LINEAR_CFG_OFFSET, config_reg);
  	}
*************** static void zynq_qspi_chipselect(struct
*** 334,340 ****
--- 382,398 ----
  static int zynq_qspi_config_op(struct zynq_qspi *xqspi, struct spi_device *spi)
  {
  	u32 config_reg, baud_rate_val = 0;
+ 	u32 lqspi_cfg_reg = 0;
  
+ 	lqspi_cfg_reg = zynq_qspi_read(xqspi, ZYNQ_QSPI_LINEAR_CFG_OFFSET);
+ 	/* In dual parallel enable two memories on separate buses */
+ 	if ((spi->cs_index_mask & ZYNQ_QSPI_CS0_MASK) &&
+ 	    (spi->cs_index_mask & ZYNQ_QSPI_CS1_MASK)) {
+ 		lqspi_cfg_reg |= ZYNQ_QSPI_LCFG_SEP_BUS;
+ 		xqspi->flags |= ZYNQ_QSPI_IS_PARALLEL;
+ 	}
+ 	lqspi_cfg_reg |= ((1 << ZYNQ_QSPI_LCFG_DUMMY_SHIFT) | ZYNQ_QSPI_FAST_READ_QOUT_CODE);
+ 	zynq_qspi_write(xqspi, ZYNQ_QSPI_LINEAR_CFG_OFFSET, lqspi_cfg_reg);
  	/*
  	 * Set the clock frequency
  	 * The baud rate divisor is not a direct mapping to the value written
*************** static int zynq_qspi_config_op(struct zy
*** 352,359 ****
  	config_reg = zynq_qspi_read(xqspi, ZYNQ_QSPI_CONFIG_OFFSET);
  
  	/* Set the QSPI clock phase and clock polarity */
- 	config_reg &= (~ZYNQ_QSPI_CONFIG_CPHA_MASK) &
- 		      (~ZYNQ_QSPI_CONFIG_CPOL_MASK);
  	if (spi->mode & SPI_CPHA)
  		config_reg |= ZYNQ_QSPI_CONFIG_CPHA_MASK;
  	if (spi->mode & SPI_CPOL)
--- 410,415 ----
*************** static int zynq_qspi_setup_op(struct spi
*** 379,388 ****
--- 435,455 ----
  {
  	struct spi_controller *ctlr = spi->controller;
  	struct zynq_qspi *qspi = spi_controller_get_devdata(ctlr);
+ 	int ret;
  
  	if (ctlr->busy)
  		return -EBUSY;
  
+ 	ret = clk_enable(qspi->refclk);
+ 	if (ret)
+ 		return ret;
+ 
+ 	ret = clk_enable(qspi->pclk);
+ 	if (ret) {
+ 		clk_disable(qspi->refclk);
+ 		return ret;
+ 	}
+ 
  	zynq_qspi_write(qspi, ZYNQ_QSPI_ENABLE_OFFSET,
  			ZYNQ_QSPI_ENABLE_ENABLE_MASK);
  
*************** static int zynq_qspi_exec_mem_op(struct
*** 524,529 ****
--- 591,597 ----
  				 const struct spi_mem_op *op)
  {
  	struct zynq_qspi *xqspi = spi_controller_get_devdata(mem->spi->controller);
+ 	u8 opaddr[ZYNQ_QSPI_MAX_ADDR_WIDTH];
  	int err = 0, i;
  	u8 *tmpbuf;
  
*************** static int zynq_qspi_exec_mem_op(struct
*** 531,538 ****
  		op->cmd.opcode, op->cmd.buswidth, op->addr.buswidth,
  		op->dummy.buswidth, op->data.buswidth);
  
! 	zynq_qspi_chipselect(mem->spi, true);
  	zynq_qspi_config_op(xqspi, mem->spi);
  
  	if (op->cmd.opcode) {
  		reinit_completion(&xqspi->data_completion);
--- 599,609 ----
  		op->cmd.opcode, op->cmd.buswidth, op->addr.buswidth,
  		op->dummy.buswidth, op->data.buswidth);
  
! 	if (op->addr.nbytes > ZYNQ_QSPI_MAX_ADDR_WIDTH)
! 		return -EINVAL;
! 
  	zynq_qspi_config_op(xqspi, mem->spi);
+ 	zynq_qspi_chipselect(mem->spi, true);
  
  	if (op->cmd.opcode) {
  		reinit_completion(&xqspi->data_completion);
*************** static int zynq_qspi_exec_mem_op(struct
*** 549,554 ****
--- 620,626 ----
  	}
  
  	if (op->addr.nbytes) {
+ 		xqspi->txbuf = opaddr;
  		for (i = 0; i < op->addr.nbytes; i++) {
  			xqspi->txbuf[i] = op->addr.val >>
  					(8 * (op->addr.nbytes - i - 1));
*************** static int zynq_qspi_exec_mem_op(struct
*** 588,593 ****
--- 660,667 ----
  	}
  
  	if (op->data.nbytes) {
+ 		if (xqspi->flags & ZYNQ_QSPI_IS_PARALLEL)
+ 			xqspi->is_stripe = zynq_qspi_update_stripe(op);
  		reinit_completion(&xqspi->data_completion);
  		if (op->data.dir == SPI_MEM_DATA_OUT) {
  			xqspi->txbuf = (u8 *)op->data.buf.out;
*************** static int zynq_qspi_exec_mem_op(struct
*** 608,613 ****
--- 682,690 ----
  							       msecs_to_jiffies(1000)))
  			err = -ETIMEDOUT;
  	}
+ 	if (xqspi->is_stripe)
+ 		xqspi->is_stripe = false;
+ 
  	zynq_qspi_chipselect(mem->spi, false);
  
  	return err;
*************** static int zynq_qspi_probe(struct platfo
*** 641,654 ****
  
  	xqspi = spi_controller_get_devdata(ctlr);
  	xqspi->dev = dev;
! 	platform_set_drvdata(pdev, ctlr);
  	xqspi->regs = devm_platform_ioremap_resource(pdev, 0);
  	if (IS_ERR(xqspi->regs)) {
  		ret = PTR_ERR(xqspi->regs);
  		goto remove_ctlr;
  	}
  
! 	xqspi->pclk = devm_clk_get_enabled(&pdev->dev, "pclk");
  	if (IS_ERR(xqspi->pclk)) {
  		dev_err(&pdev->dev, "pclk clock not found.\n");
  		ret = PTR_ERR(xqspi->pclk);
--- 718,732 ----
  
  	xqspi = spi_controller_get_devdata(ctlr);
  	xqspi->dev = dev;
! 	xqspi->ctlr = ctlr;
! 	platform_set_drvdata(pdev, xqspi);
  	xqspi->regs = devm_platform_ioremap_resource(pdev, 0);
  	if (IS_ERR(xqspi->regs)) {
  		ret = PTR_ERR(xqspi->regs);
  		goto remove_ctlr;
  	}
  
! 	xqspi->pclk = devm_clk_get(&pdev->dev, "pclk");
  	if (IS_ERR(xqspi->pclk)) {
  		dev_err(&pdev->dev, "pclk clock not found.\n");
  		ret = PTR_ERR(xqspi->pclk);
*************** static int zynq_qspi_probe(struct platfo
*** 657,680 ****
  
  	init_completion(&xqspi->data_completion);
  
! 	xqspi->refclk = devm_clk_get_enabled(&pdev->dev, "ref_clk");
  	if (IS_ERR(xqspi->refclk)) {
  		dev_err(&pdev->dev, "ref_clk clock not found.\n");
  		ret = PTR_ERR(xqspi->refclk);
  		goto remove_ctlr;
  	}
  
  	xqspi->irq = platform_get_irq(pdev, 0);
  	if (xqspi->irq < 0) {
  		ret = xqspi->irq;
! 		goto remove_ctlr;
  	}
  	ret = devm_request_irq(&pdev->dev, xqspi->irq, zynq_qspi_irq,
  			       0, pdev->name, xqspi);
  	if (ret != 0) {
  		ret = -ENXIO;
  		dev_err(&pdev->dev, "request_irq failed\n");
! 		goto remove_ctlr;
  	}
  
  	ret = of_property_read_u32(np, "num-cs",
--- 735,770 ----
  
  	init_completion(&xqspi->data_completion);
  
! 	xqspi->refclk = devm_clk_get(&pdev->dev, "ref_clk");
  	if (IS_ERR(xqspi->refclk)) {
  		dev_err(&pdev->dev, "ref_clk clock not found.\n");
  		ret = PTR_ERR(xqspi->refclk);
  		goto remove_ctlr;
  	}
  
+ 	ret = clk_prepare_enable(xqspi->pclk);
+ 	if (ret) {
+ 		dev_err(&pdev->dev, "Unable to enable APB clock.\n");
+ 		goto remove_ctlr;
+ 	}
+ 
+ 	ret = clk_prepare_enable(xqspi->refclk);
+ 	if (ret) {
+ 		dev_err(&pdev->dev, "Unable to enable device clock.\n");
+ 		goto clk_dis_pclk;
+ 	}
+ 
  	xqspi->irq = platform_get_irq(pdev, 0);
  	if (xqspi->irq < 0) {
  		ret = xqspi->irq;
! 		goto clk_dis_all;
  	}
  	ret = devm_request_irq(&pdev->dev, xqspi->irq, zynq_qspi_irq,
  			       0, pdev->name, xqspi);
  	if (ret != 0) {
  		ret = -ENXIO;
  		dev_err(&pdev->dev, "request_irq failed\n");
! 		goto clk_dis_all;
  	}
  
  	ret = of_property_read_u32(np, "num-cs",
*************** static int zynq_qspi_probe(struct platfo
*** 684,712 ****
  	} else if (num_cs > ZYNQ_QSPI_MAX_NUM_CS) {
  		ret = -EINVAL;
  		dev_err(&pdev->dev, "only 2 chip selects are available\n");
! 		goto remove_ctlr;
  	} else {
  		ctlr->num_chipselect = num_cs;
  	}
  
! 	ctlr->mode_bits =  SPI_RX_DUAL | SPI_RX_QUAD |
  			    SPI_TX_DUAL | SPI_TX_QUAD;
  	ctlr->mem_ops = &zynq_qspi_mem_ops;
  	ctlr->setup = zynq_qspi_setup_op;
  	ctlr->max_speed_hz = clk_get_rate(xqspi->refclk) / 2;
  	ctlr->dev.of_node = np;
  
  	/* QSPI controller initializations */
  	zynq_qspi_init_hw(xqspi, ctlr->num_chipselect);
  
! 	ret = spi_register_controller(ctlr);
  	if (ret) {
! 		dev_err(&pdev->dev, "failed to register controller\n");
! 		goto remove_ctlr;
  	}
  
  	return ret;
  
  remove_ctlr:
  	spi_controller_put(ctlr);
  
--- 774,807 ----
  	} else if (num_cs > ZYNQ_QSPI_MAX_NUM_CS) {
  		ret = -EINVAL;
  		dev_err(&pdev->dev, "only 2 chip selects are available\n");
! 		goto clk_dis_all;
  	} else {
  		ctlr->num_chipselect = num_cs;
  	}
  
! 	ctlr->mode_bits =  SPI_CPOL | SPI_CPHA | SPI_RX_DUAL | SPI_RX_QUAD |
  			    SPI_TX_DUAL | SPI_TX_QUAD;
  	ctlr->mem_ops = &zynq_qspi_mem_ops;
  	ctlr->setup = zynq_qspi_setup_op;
  	ctlr->max_speed_hz = clk_get_rate(xqspi->refclk) / 2;
  	ctlr->dev.of_node = np;
+ 	ctlr->flags |= SPI_CONTROLLER_MULTI_CS | SPI_CONTROLLER_NO_4B;
  
  	/* QSPI controller initializations */
  	zynq_qspi_init_hw(xqspi, ctlr->num_chipselect);
  
! 	ret = devm_spi_register_controller(&pdev->dev, ctlr);
  	if (ret) {
! 		dev_err(&pdev->dev, "devm_spi_register_controller failed\n");
! 		goto clk_dis_all;
  	}
  
  	return ret;
  
+ clk_dis_all:
+ 	clk_disable_unprepare(xqspi->refclk);
+ clk_dis_pclk:
+ 	clk_disable_unprepare(xqspi->pclk);
  remove_ctlr:
  	spi_controller_put(ctlr);
  
*************** remove_ctlr:
*** 725,740 ****
   */
  static void zynq_qspi_remove(struct platform_device *pdev)
  {
! 	struct spi_controller *ctlr = platform_get_drvdata(pdev);
! 	struct zynq_qspi *xqspi = spi_controller_get_devdata(ctlr);
! 
! 	spi_controller_get(ctlr);
! 
! 	spi_unregister_controller(ctlr);
  
  	zynq_qspi_write(xqspi, ZYNQ_QSPI_ENABLE_OFFSET, 0);
  
! 	spi_controller_put(ctlr);
  }
  
  static const struct of_device_id zynq_qspi_of_match[] = {
--- 820,831 ----
   */
  static void zynq_qspi_remove(struct platform_device *pdev)
  {
! 	struct zynq_qspi *xqspi = platform_get_drvdata(pdev);
  
  	zynq_qspi_write(xqspi, ZYNQ_QSPI_ENABLE_OFFSET, 0);
  
! 	clk_disable_unprepare(xqspi->refclk);
! 	clk_disable_unprepare(xqspi->pclk);
  }
  
  static const struct of_device_id zynq_qspi_of_match[] = {
```

###### Make 247_drivers-spi.patch

```console
shell$ cd linux-6.12.117-xlnx-v2025.1
shell$ git checkout linux-6.12.117-xlnx-v2025.1-2
shell$ patch -p1 < ../patches/linux-6.12.116-xlnx-v2025.1/247_drivers-spi.patch
patching file Documentation/devicetree/bindings/spi/cdns,qspi-nor.yaml
patching file Documentation/devicetree/bindings/spi/spi-controller.yaml
patching file Documentation/devicetree/bindings/spi/spi-peripheral-props.yaml
patching file Documentation/devicetree/bindings/spi/spi-zynqmp-qspi.yaml
patching file Documentation/devicetree/bindings/trivial-devices.yaml
patching file drivers/spi/spi-cadence-quadspi.c
Hunk #24 succeeded at 1444 (offset -1 lines).
Hunk #25 succeeded at 1497 (offset -1 lines).
Hunk #26 succeeded at 1844 (offset -1 lines).
Hunk #27 succeeded at 1866 (offset -1 lines).
Hunk #28 succeeded at 2051 (offset -1 lines).
Hunk #29 succeeded at 2139 (offset -1 lines).
Hunk #30 succeeded at 2296 (offset -1 lines).
Hunk #31 succeeded at 2379 (offset -1 lines).
Hunk #32 succeeded at 2403 (offset -1 lines).
Hunk #33 succeeded at 2418 (offset -1 lines).
Hunk #34 succeeded at 2485 (offset -1 lines).
Hunk #35 succeeded at 2539 (offset -1 lines).
Hunk #36 succeeded at 2590 (offset -1 lines).
Hunk #37 succeeded at 2658 (offset -1 lines).
patching file drivers/spi/spi-mem.c
patching file drivers/spi/spi-xilinx.c
patching file drivers/spi/spi-zynq-qspi.c
Hunk #6 FAILED at 268.
Hunk #7 succeeded at 283 (offset -1 lines).
Hunk #8 succeeded at 311 (offset -1 lines).
Hunk #9 succeeded at 323 (offset -1 lines).
Hunk #10 succeeded at 339 (offset -1 lines).
Hunk #11 succeeded at 387 (offset -1 lines).
Hunk #12 succeeded at 415 (offset -1 lines).
Hunk #13 succeeded at 440 (offset -1 lines).
Hunk #14 FAILED at 597.
Hunk #16 FAILED at 625.
Hunk #17 succeeded at 665 (offset 1 line).
Hunk #18 succeeded at 687 (offset 1 line).
Hunk #19 succeeded at 723 (offset 1 line).
Hunk #20 succeeded at 740 (offset 1 line).
Hunk #21 succeeded at 779 (offset 1 line).
Hunk #22 succeeded at 825 (offset 1 line).
3 out of 22 hunks FAILED -- saving rejects to file drivers/spi/spi-zynq-qspi.c.rej
patching file drivers/spi/spi-zynqmp-gqspi.c
patching file drivers/spi/spi.c
patching file include/linux/spi/spi-mem.h
patching file include/linux/spi/spi.h
```

```console
shell$ rm drivers/spi/spi-cadence-quadspi.c.orig
shell$ rm drivers/spi/spi-zynq-qspi.c.orig
shell$ cp ../linux-6.12.116-xlnx-v2025.1/drivers/spi/spi-zynq-qspi.c drivers/spi/spi-zynq-qspi.c
shell$ patch drivers/spi/spi-zynq-qspi.c << 'EOT'
--- drivers/spi/spi-zynq-qspi.c	2026-12-01 11:56:24.549676618 +0900
+++ drivers/spi/spi-zynq-qspi.c	2026-12-01 11:55:24.563570445 +0900
@@ -120,8 +120,6 @@
 /* Maximum number of chip selects */
 #define ZYNQ_QSPI_MAX_NUM_CS		2
 
-/* Maximum address width */
-#define ZYNQ_QSPI_MAX_ADDR_WIDTH	3
 /**
  * struct zynq_qspi - Defines qspi driver instance
  * @ctlr:		Pointer to the spi controller information
@@ -268,6 +266,11 @@
 	if (!spi_mem_default_supports_op(mem, op))
 		return false;
 
+	/*
+	 * The number of address bytes should be equal to or less than 4 bytes.
+	 */
+	if (op->addr.nbytes > 4)
+		return false;
 	return true;
 }
 
@@ -591,7 +594,7 @@
 				 const struct spi_mem_op *op)
 {
 	struct zynq_qspi *xqspi = spi_controller_get_devdata(mem->spi->controller);
-	u8 opaddr[ZYNQ_QSPI_MAX_ADDR_WIDTH];
+	u8 opaddr[4] __aligned(4);
 	int err = 0, i;
 	u8 *tmpbuf;
 
@@ -599,7 +602,7 @@
 		op->cmd.opcode, op->cmd.buswidth, op->addr.buswidth,
 		op->dummy.buswidth, op->data.buswidth);
 
-	if (op->addr.nbytes > ZYNQ_QSPI_MAX_ADDR_WIDTH)
+	if (op->addr.nbytes > 4)
 		return -EINVAL;
 
 	zynq_qspi_config_op(xqspi, mem->spi);
@@ -620,13 +623,13 @@
 	}
 
 	if (op->addr.nbytes) {
-		xqspi->txbuf = opaddr;
-		for (i = 0; i < op->addr.nbytes; i++) {
-			xqspi->txbuf[i] = op->addr.val >>
+		for (i = 0; i < op->addr.nbytes; i++)
+			opaddr[i] = op->addr.val >>
 					(8 * (op->addr.nbytes - i - 1));
-		}
 
 		reinit_completion(&xqspi->data_completion);
+		xqspi->txbuf = opaddr;
+
 		xqspi->rxbuf = NULL;
 		xqspi->tx_bytes = op->addr.nbytes;
 		xqspi->rx_bytes = op->addr.nbytes;
EOT
shell$ git add --all
shell$ git commit -m '[patch] 247_drivers-spi.patch'
shell$ git diff HEAD^ > ../patches/linux-6.12.117-xlnx-v2025.1/247_drivers-spi.patch
```

##### 251_drivers-ufs.patch

###### drivers/ufs/core/ufshcd.c

```console
shell$ diff -p linux-6.12.116/drivers/ufs/core/ufshcd.c linux-6.12.117/drivers/ufs/core/ufshcd.c
*** linux-6.12.116/drivers/ufs/core/ufshcd.c	2026-11-30 17:39:58.505867819 +0900
--- linux-6.12.117/drivers/ufs/core/ufshcd.c	2026-12-01 05:44:47.471605321 +0900
*************** int ufshcd_dme_set_attr(struct ufs_hba *
*** 4181,4189 ****
  	do {
  		/* for peer attributes we retry upon failure */
  		ret = ufshcd_send_uic_cmd(hba, &uic_cmd);
! 		if (ret)
  			dev_dbg(hba->dev, "%s: attr-id 0x%x val 0x%x error code %d\n",
  				set, UIC_GET_ATTR_ID(attr_sel), mib_val, ret);
  	} while (ret && peer && --retries);
  
  	if (ret)
--- 4181,4192 ----
  	do {
  		/* for peer attributes we retry upon failure */
  		ret = ufshcd_send_uic_cmd(hba, &uic_cmd);
! 		if (ret) {
  			dev_dbg(hba->dev, "%s: attr-id 0x%x val 0x%x error code %d\n",
  				set, UIC_GET_ATTR_ID(attr_sel), mib_val, ret);
+ 			uic_cmd.argument2 &= ~MASK_UIC_COMMAND_RESULT;
+ 			uic_cmd.argument3 = mib_val;
+ 		}
  	} while (ret && peer && --retries);
  
  	if (ret)
*************** int ufshcd_dme_get_attr(struct ufs_hba *
*** 4247,4255 ****
  	do {
  		/* for peer attributes we retry upon failure */
  		ret = ufshcd_send_uic_cmd(hba, &uic_cmd);
! 		if (ret)
  			dev_dbg(hba->dev, "%s: attr-id 0x%x error code %d\n",
  				get, UIC_GET_ATTR_ID(attr_sel), ret);
  	} while (ret && peer && --retries);
  
  	if (ret)
--- 4250,4260 ----
  	do {
  		/* for peer attributes we retry upon failure */
  		ret = ufshcd_send_uic_cmd(hba, &uic_cmd);
! 		if (ret) {
  			dev_dbg(hba->dev, "%s: attr-id 0x%x error code %d\n",
  				get, UIC_GET_ATTR_ID(attr_sel), ret);
+ 			uic_cmd.argument2 &= ~MASK_UIC_COMMAND_RESULT;
+ 		}
  	} while (ret && peer && --retries);
  
  	if (ret)
*************** static int ufshcd_poll(struct Scsi_Host
*** 5668,5676 ****
  	spin_lock_irqsave(&hba->outstanding_lock, flags);
  	tr_doorbell = ufshcd_readl(hba, REG_UTP_TRANSFER_REQ_DOOR_BELL);
  	completed_reqs = ~tr_doorbell & hba->outstanding_reqs;
- 	WARN_ONCE(completed_reqs & ~hba->outstanding_reqs,
- 		  "completed: %#lx; outstanding: %#lx\n", completed_reqs,
- 		  hba->outstanding_reqs);
  	if (queue_num == UFSHCD_POLL_FROM_INTERRUPT_CONTEXT) {
  		/* Do not complete polled requests from interrupt context. */
  		ufshcd_clear_polled(hba, &completed_reqs);
--- 5673,5678 ----
*************** static int ufshcd_abort(struct scsi_cmnd
*** 7698,7712 ****
  	}
  	hba->req_abort_count++;
  
- 	if (!hba->mcq_enabled && !(reg & (1 << tag))) {
- 		/* only execute this code in single doorbell mode */
- 		dev_err(hba->dev,
- 		"%s: cmd was completed, but without a notifying intr, tag = %d",
- 		__func__, tag);
- 		__ufshcd_transfer_req_compl(hba, 1UL << tag);
- 		goto release;
- 	}
- 
  	/*
  	 * Task abort to the device W-LUN is illegal. When this command
  	 * will fail, due to spec violation, scsi err handling next step
--- 7700,7705 ----
```

```console
shell$ diff -p linux-6.12.116/drivers/ufs/core/ufshcd.c linux-6.12.116-xlnx-v2025.1/drivers/ufs/core/ufshcd.c
*** linux-6.12.116/drivers/ufs/core/ufshcd.c	2026-11-30 17:39:58.505867819 +0900
--- linux-6.12.116-xlnx-v2025.1/drivers/ufs/core/ufshcd.c	2026-11-30 17:50:41.310146403 +0900
*************** static irqreturn_t ufshcd_sl_intr(struct
*** 7040,7045 ****
--- 7040,7048 ----
  	if (intr_status & MCQ_CQ_EVENT_STATUS)
  		retval |= ufshcd_handle_mcq_cq_events(hba);
  
+ 	if (intr_status & UFSHCD_VENDOR_IS_MASK)
+ 		retval |= ufshcd_vops_isr(hba, intr_status);
+ 
  	return retval;
  }
  
*************** static int ufshcd_device_init(struct ufs
*** 8930,8935 ****
--- 8933,8940 ----
  
  	ufshcd_set_timestamp_attr(hba);
  
+ 	hba->max_pwr_info.is_valid = false;
+ 
  	/* Gear up to HS gear if supported */
  	if (hba->max_pwr_info.is_valid) {
  		/*
```

###### Make 251_drivers-ufs.patch

```console
shell$ cd linux-6.12.117-xlnx-v2025.1
shell$ git checkout linux-6.12.117-xlnx-v2025.1-2
shell$ patch -p1 < ../patches/linux-6.12.116-xlnx-v2025.1/251_drivers-ufs.patch
patching file Documentation/devicetree/bindings/ufs/amd,versal2-ufs.yaml
patching file drivers/ufs/core/ufshcd-priv.h
patching file drivers/ufs/core/ufshcd.c
Hunk #1 succeeded at 7042 (offset 2 lines).
Hunk #2 succeeded at 8926 (offset -7 lines).
patching file drivers/ufs/host/Kconfig
patching file drivers/ufs/host/Makefile
patching file drivers/ufs/host/ufs-amd-versal2.c
patching file drivers/ufs/host/ufshcd-dwc.h
patching file drivers/ufs/host/ufshci-dwc.h
patching file include/ufs/ufshcd.h
patching file include/ufs/ufshci.h
patching file include/ufs/unipro.h
```

```console
shell$ rm drivers/ufs/core/ufshcd.c.orig
shell$ git add --all
shell$ git commit -m '[patch] 251_drivers-ufs.patch'
shell$ git diff HEAD^ > ../patches/linux-6.12.117-xlnx-v2025.1/251_drivers-ufs.patch
```

##### 226_drivers-misc-fix.patch

###### Make 226_drivers-misc-fix.patch

```console
shell$ cd linux-6.12.117-xlnx-v2025.1
shell$ git checkout linux-6.12.117-xlnx-v2025.1-2
shell$ patch -p1 < ../patches/linux-6.12.116-xlnx-v2025.1/226_drivers-misc-fix.patch
patching file include/linux/xlnx-ai-engine.h
patching file include/uapi/linux/xlnx-ai-engine.h
```

```console
shell$ git add --all
shell$ git commit -m '[patch] 226_drivers-misc-fix.patch'
shell$ git diff HEAD^ > ../patches/linux-6.12.117-xlnx-v2025.1/226_drivers-misc-fix.patch
```

##### 001_Makefile.patch

###### Make 001_Makefile.patch

```console
shell$ cp patches/linux-6.12.116-xlnx-v2025.1/001_Makefile.patch patches/linux-6.12.117-xlnx-v2025.1/001_Makefile.patch
shell$ patch patches/linux-6.12.117-xlnx-v2025.1/001_Makefile.patch << 'EOT'
*** patches/linux-6.12.116-xlnx-v2025.1/001_Makefile.patch	2026-12-01 05:36:39.819028821 +0900
--- patches/linux-6.12.117-xlnx-v2025.1/001_Makefile.new.patch	2026-12-01 12:22:19.735986897 +0900
*************** index 02c02eda6..d83d0edfa 100644
*** 5,11 ****
  @@ -2,7 +2,7 @@
   VERSION = 6
   PATCHLEVEL = 12
!  SUBLEVEL = 116
  -EXTRAVERSION =
  +EXTRAVERSION = -zynqmp-fpga
   NAME = Baby Opossum Posse
--- 5,11 ----
  @@ -2,7 +2,7 @@
   VERSION = 6
   PATCHLEVEL = 12
!  SUBLEVEL = 117
  -EXTRAVERSION =
  +EXTRAVERSION = -zynqmp-fpga
   NAME = Baby Opossum Posse
EOT
```