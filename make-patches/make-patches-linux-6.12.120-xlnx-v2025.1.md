Make ./paches/linux-6.12.120-xlnx-v2025.1/
------------------------------------------------------------------------------------

### Get linux-6.12.117

```console
shell$ git clone --depth 1 -b v6.12.117 git://git.kernel.org/pub/scm/linux/kernel/git/stable/linux-stable.git linux-6.12.117
```

### Get linux-6.12.117-xlnx-v2025.1

```console
shell$ git clone --depth 1 -b v6.12.117 git://git.kernel.org/pub/scm/linux/kernel/git/stable/linux-stable.git linux-6.12.117-xlnx-v2025.1
shell$ cd linux-6.12.117-xlnx-v2025.1
shell$ git checkout -b linux-6.12.117-xlnx-v2025.1
shell$ sh ../patches/linux-6.12.117-xlnx-v2025.1/origin_patch.sh
shell$ cd ..
```

### Get linux-6.12.120

```console
shell$ git clone --depth 1 -b v6.12.120 git://git.kernel.org/pub/scm/linux/kernel/git/stable/linux-stable.git linux-6.12.120
```

### Make diff-linux-6.12.117-xlnx-v2025.1.txt

```console
shell$ ruby ./make-patches/source-tree-diff-list.rb -t linux-6.12.117-xlnx-v2025.1 -A linux-6.12.117 -B linux-6.12.117-xlnx-v2025.1 -o ./make-patches/diff-linux-6.12.117-xlnx-v2025.1.txt linux-6.12.117 linux-6.12.117-xlnx-v2025.1 -v
## source-tree-diff-list.rb 0.1.1
## NAME: linux-6.12.117-xlnx-v2025.1
## A   : {name: linux-6.12.117, path: linux-6.12.117}
## B   : {name: linux-6.12.117-xlnx-v2025.1, path: linux-6.12.117-xlnx-v2025.1}
## OUT : ./make-patches/diff-linux-6.12.117-xlnx-v2025.1.txt
```

### Make diff-linux-6.12.117-6.12.120.txt

```console
shell$ ruby ./make-patches/source-tree-diff-list.rb -t linux-6.12.117-6.12.120 -A linux-6.12.117 -B linux-6.12.120 -o ./make-patches/diff-linux-6.12.117-6.12.120.txt linux-6.12.117 linux-6.12.120 -v
## source-tree-diff-list.rb 0.1.1
## NAME: linux-6.12.117-6.12.120
## A   : {name: linux-6.12.117, path: linux-6.12.117}
## B   : {name: linux-6.12.120, path: linux-6.12.120}
## OUT : ./make-patches/diff-linux-6.12.117-6.12.120.txt
```

### Compare diff-linux-6.12.117-6.12.120.txt and diff-linux-6.12.117-xlnx-v2025.1.txt

```console
shell$ ruby make-patches/compare-diff-list.rb make-patches/diff-linux-6.12.117-6.12.120.txt make-patches/diff-linux-6.12.117-xlnx-v2025.1.txt
contents: 
 - U: MAINTAINERS
 - U: drivers/dma/xilinx/zynqmp_dma.c
 - U: drivers/gpu/drm/drm_connector.c
 - U: drivers/mtd/spi-nor/spansion.c
 - U: drivers/net/ethernet/xilinx/xilinx_axienet_main.c
 - U: drivers/net/phy/Kconfig
 - U: drivers/net/phy/Makefile
 - U: drivers/remoteproc/xlnx_r5_remoteproc.c
 - U: drivers/spi/spi-cadence-quadspi.c
 - U: drivers/spi/spi.c
 - U: drivers/ufs/core/ufshcd.c
 - U: drivers/usb/dwc3/core.h
 - U: drivers/usb/dwc3/dwc3-xilinx.c
 - U: drivers/usb/dwc3/ep0.c
 - U: drivers/usb/dwc3/gadget.c
 - U: drivers/usb/host/xhci.c
 - U: sound/soc/xilinx/xlnx_formatter_pcm.c
 ```

### Make linux-6.12.120-xlnx-v2025.1

#### Make patches/linux-6.12.120-xlnx-v2025.1

```console
shell$ mkdir patches/linux-6.12.120-xlnx-v2025.1
```

#### Make patches/linux-6.12.120-xlnx-v2025.1/xxx_update.sh

```patches/linux-6.12.120-xlnx-v2025.1/xxx_update.sh
PATCH_DIR=$(cd $(dirname $0); pwd)
BASE_PATCH_DIR="$PATCH_DIR/../linux-6.12.117-xlnx-v2025.1"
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

#### Make linux-6.12.120-xlnx-v2025.1

```console
shell$ git clone --depth 1 -b v6.12.120 git://git.kernel.org/pub/scm/linux/kernel/git/stable/linux-stable.git linux-6.12.120-xlnx-v2025.1
shell$ cd linux-6.12.120-xlnx-v2025.1
shell$ git checkout -b linux-6.12.120-xlnx-v2025.1-1
```

#### Run patches/linux-6.12.120-xlnx-v2025.1/xxx_update.sh

```console
shell$ sh ../patches/linux-6.12.120-xlnx-v2025.1/xxx_update.sh
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/002_include.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/002_include.patch
patching file include/linux/regmap.h
git add --all
git commit -m '[patch] 002_include.patch'
[linux-6.12.120-xlnx-v2025.1-1 cb9b6fd39] [patch] 002_include.patch
 1 file changed, 16 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/002_include.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/010_arch-arm-mach-zynq.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/010_arch-arm-mach-zynq.patch
patching file arch/arm/mach-zynq/Makefile
patching file arch/arm/mach-zynq/common.c
patching file arch/arm/mach-zynq/common.h
patching file arch/arm/mach-zynq/efuse.c
patching file arch/arm/mach-zynq/platsmp.c
git add --all
git commit -m '[patch] 010_arch-arm-mach-zynq.patch'
[linux-6.12.120-xlnx-v2025.1-1 542dab986] [patch] 010_arch-arm-mach-zynq.patch
 5 files changed, 86 insertions(+), 2 deletions(-)
 create mode 100644 arch/arm/mach-zynq/efuse.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/010_arch-arm-mach-zynq.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/011_arch-arm-configs.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/011_arch-arm-configs.patch
patching file arch/arm/configs/xilinx_zynq_defconfig
git add --all
git commit -m '[patch] 011_arch-arm-configs.patch'
[linux-6.12.120-xlnx-v2025.1-1 84445612a] [patch] 011_arch-arm-configs.patch
 1 file changed, 222 insertions(+)
 create mode 100644 arch/arm/configs/xilinx_zynq_defconfig
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/011_arch-arm-configs.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/012_arch-arm-boot-dts.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/012_arch-arm-boot-dts.patch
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
[linux-6.12.120-xlnx-v2025.1-1 2a86ab3af] [patch] 012_arch-arm-boot-dts.patch
 13 files changed, 421 insertions(+), 69 deletions(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/012_arch-arm-boot-dts.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/020_arch-arm64.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/020_arch-arm64.patch
patching file Documentation/devicetree/bindings/arm/zynq/zynq-efuse.txt
patching file arch/arm64/kernel/irq.c
git add --all
git commit -m '[patch] 020_arch-arm64.patch'
[linux-6.12.120-xlnx-v2025.1-1 afc3d0411] [patch] 020_arch-arm64.patch
 2 files changed, 19 insertions(+)
 create mode 100644 Documentation/devicetree/bindings/arm/zynq/zynq-efuse.txt
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/020_arch-arm64.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/021_arch-arm64-configs.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/021_arch-arm64-configs.patch
patching file arch/arm64/configs/defconfig
patching file arch/arm64/configs/xilinx_defconfig
git add --all
git commit -m '[patch] 021_arch-arm64-configs.patch'
[linux-6.12.120-xlnx-v2025.1-1 a37113c19] [patch] 021_arch-arm64-configs.patch
 2 files changed, 670 insertions(+)
 create mode 100644 arch/arm64/configs/xilinx_defconfig
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/021_arch-arm64-configs.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/022_arch-arm64-boot-dts.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/022_arch-arm64-boot-dts.patch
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
[linux-6.12.120-xlnx-v2025.1-1 74ee0d90c] [patch] 022_arch-arm64-boot-dts.patch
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
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/022_arch-arm64-boot-dts.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/030_arch-microblaze.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/030_arch-microblaze.patch
patching file arch/microblaze/configs/mmu_defconfig
patching file arch/microblaze/include/asm/sections.h
patching file arch/microblaze/kernel/head.S
patching file arch/microblaze/kernel/setup.c
patching file arch/microblaze/kernel/vmlinux.lds.S
patching file arch/microblaze/mm/init.c
git add --all
git commit -m '[patch] 030_arch-microblaze.patch'
[linux-6.12.120-xlnx-v2025.1-1 9cb37bec0] [patch] 030_arch-microblaze.patch
 6 files changed, 22 insertions(+), 11 deletions(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/030_arch-microblaze.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/100_kernel-irq.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/100_kernel-irq.patch
patching file kernel/irq/handle.c
git add --all
git commit -m '[patch] 100_kernel-irq.patch'
[linux-6.12.120-xlnx-v2025.1-1 d86dd4587] [patch] 100_kernel-irq.patch
 1 file changed, 4 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/100_kernel-irq.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/101_net-ipv4.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/101_net-ipv4.patch
patching file net/ipv4/af_inet.c
git add --all
git commit -m '[patch] 101_net-ipv4.patch'
[linux-6.12.120-xlnx-v2025.1-1 9d520a370] [patch] 101_net-ipv4.patch
 1 file changed, 6 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/101_net-ipv4.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/102_crypto.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/102_crypto.patch
patching file crypto/ecdsa.c
git add --all
git commit -m '[patch] 102_crypto.patch'
[linux-6.12.120-xlnx-v2025.1-1 593132274] [patch] 102_crypto.patch
 1 file changed, 4 insertions(+), 8 deletions(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/102_crypto.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/202_drivers-clk.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/202_drivers-clk.patch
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
[linux-6.12.120-xlnx-v2025.1-1 8592a60ce] [patch] 202_drivers-clk.patch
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
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/202_drivers-clk.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/203_drivers-clocksource.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/203_drivers-clocksource.patch
patching file drivers/clocksource/timer-cadence-ttc.c
git add --all
git commit -m '[patch] 203_drivers-clocksource.patch'
[linux-6.12.120-xlnx-v2025.1-1 fe60ace6f] [patch] 203_drivers-clocksource.patch
 1 file changed, 7 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/203_drivers-clocksource.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/204_drivers-crypto.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/204_drivers-crypto.patch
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
[linux-6.12.120-xlnx-v2025.1-1 da1a3e553] [patch] 204_drivers-crypto.patch
 10 files changed, 2385 insertions(+), 258 deletions(-)
 create mode 100644 drivers/crypto/xilinx/xilinx-ecdsa.c
 create mode 100644 drivers/crypto/xilinx/xilinx-rsa.c
 create mode 100644 drivers/crypto/xilinx/xilinx_ecdsasig.asn1
 create mode 100644 drivers/crypto/xilinx/zynqmp-rsa.c
 create mode 100644 include/crypto/ecdsa.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/204_drivers-crypto.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/205_drivers-dma.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/205_drivers-dma.patch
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
[linux-6.12.120-xlnx-v2025.1-1 51ba0e0a3] [patch] 205_drivers-dma.patch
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
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/205_drivers-dma.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/206_drivers-edac.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/206_drivers-edac.patch
patching file Documentation/ABI/testing/sysfs-driver-xilsem-edac
patching file Documentation/devicetree/bindings/edac/xlnx,versal-xilsem-edac.yaml
patching file drivers/edac/Kconfig
patching file drivers/edac/Makefile
patching file drivers/edac/versal_edac.c
patching file drivers/edac/xilinx_xilsem_edac.c
git add --all
git commit -m '[patch] 206_drivers-edac.patch'
[linux-6.12.120-xlnx-v2025.1-1 7028809b4] [patch] 206_drivers-edac.patch
 6 files changed, 1671 insertions(+), 11 deletions(-)
 create mode 100644 Documentation/ABI/testing/sysfs-driver-xilsem-edac
 create mode 100644 Documentation/devicetree/bindings/edac/xlnx,versal-xilsem-edac.yaml
 create mode 100644 drivers/edac/xilinx_xilsem_edac.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/206_drivers-edac.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/207_drivers-firmware.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/207_drivers-firmware.patch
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
[linux-6.12.120-xlnx-v2025.1-1 89b6c2e64] [patch] 207_drivers-firmware.patch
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
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/207_drivers-firmware.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/208_drivers-fpga.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/208_drivers-fpga.patch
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
[linux-6.12.120-xlnx-v2025.1-1 a56ed9b59] [patch] 208_drivers-fpga.patch
 14 files changed, 982 insertions(+), 6 deletions(-)
 create mode 100644 Documentation/devicetree/bindings/fpga/xlnx,afi-fpga.txt
 create mode 100644 Documentation/devicetree/bindings/fpga/xlnx,zynq-afi-fpga.yaml
 create mode 100644 drivers/fpga/xilinx-afi.c
 create mode 100644 drivers/fpga/zynq-afi.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/208_drivers-fpga.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/210_drivers-gpu-drm.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/210_drivers-gpu-drm.patch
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
Hunk #1 succeeded at 1534 (offset 3 lines).
Hunk #2 succeeded at 1706 (offset 3 lines).
patching file drivers/gpu/drm/drm_edid.c
patching file drivers/gpu/drm/drm_fb_dma_helper.c
patching file drivers/gpu/drm/drm_fourcc.c
patching file drivers/gpu/drm/drm_framebuffer.c
patching file drivers/gpu/drm/panel/panel-simple.c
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
[linux-6.12.120-xlnx-v2025.1-1 72ef18266] [patch] 210_drivers-gpu-drm.patch
 85 files changed, 36091 insertions(+), 168 deletions(-)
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
 create mode 100644 drivers/gpu/drm/drm_connector.c.orig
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
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/210_drivers-gpu-drm.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/211_drivers-hwmon.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/211_drivers-hwmon.patch
patching file Documentation/devicetree/bindings/hwmon/pmbus/ti,ucd90320.yaml
git add --all
git commit -m '[patch] 211_drivers-hwmon.patch'
[linux-6.12.120-xlnx-v2025.1-1 5b4794652] [patch] 211_drivers-hwmon.patch
 1 file changed, 9 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/211_drivers-hwmon.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/212_drivers-i2c.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/212_drivers-i2c.patch
patching file drivers/i2c/busses/i2c-cadence.c
patching file drivers/i2c/busses/i2c-xiic.c
patching file drivers/i2c/i2c-atr.c
patching file include/linux/i2c-atr.h
git add --all
git commit -m '[patch] 212_drivers-i2c.patch'
[linux-6.12.120-xlnx-v2025.1-1 b23fb025d] [patch] 212_drivers-i2c.patch
 4 files changed, 967 insertions(+), 334 deletions(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/212_drivers-i2c.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/213_drivers-i3c.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/213_drivers-i3c.patch
patching file Documentation/devicetree/bindings/i3c/snps,dw-i3c-master.yaml
git add --all
git commit -m '[patch] 213_drivers-i3c.patch'
[linux-6.12.120-xlnx-v2025.1-1 0ab6e5a61] [patch] 213_drivers-i3c.patch
 1 file changed, 3 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/213_drivers-i3c.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/214_drivers-iio.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/214_drivers-iio.patch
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
[linux-6.12.120-xlnx-v2025.1-1 f34d7a060] [patch] 214_drivers-iio.patch
 11 files changed, 3051 insertions(+), 38 deletions(-)
 create mode 100644 Documentation/devicetree/bindings/iio/adc/xlnx,versal-sysmon.yaml
 create mode 100644 drivers/iio/adc/ina260-adc.c
 create mode 100644 drivers/iio/adc/versal-sysmon-core.c
 create mode 100644 drivers/iio/adc/versal-sysmon-i2c.c
 create mode 100644 drivers/iio/adc/versal-sysmon.c
 create mode 100644 drivers/iio/adc/versal-sysmon.h
 create mode 100644 include/linux/iio/adc/versal-sysmon-events.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/214_drivers-iio.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/216_drivers-irqchip.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/216_drivers-irqchip.patch
patching file Documentation/devicetree/bindings/interrupt-controller/xilinx,intc.txt
patching file drivers/irqchip/Kconfig
patching file drivers/irqchip/irq-xilinx-intc.c
patching file drivers/irqchip/irqchip.c
patching file include/linux/irq.h
patching file include/linux/irqchip.h
patching file include/linux/of_irq.h
git add --all
git commit -m '[patch] 216_drivers-irqchip.patch'
[linux-6.12.120-xlnx-v2025.1-1 5d7db727e] [patch] 216_drivers-irqchip.patch
 7 files changed, 286 insertions(+), 10 deletions(-)
 create mode 100644 Documentation/devicetree/bindings/interrupt-controller/xilinx,intc.txt
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/216_drivers-irqchip.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/217_drivers-mailbox.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/217_drivers-mailbox.patch
patching file Documentation/devicetree/bindings/mailbox/xlnx,zynqmp-ipi-mailbox.yaml
patching file drivers/mailbox/zynqmp-ipi-mailbox.c
git add --all
git commit -m '[patch] 217_drivers-mailbox.patch'
[linux-6.12.120-xlnx-v2025.1-1 a4e999711] [patch] 217_drivers-mailbox.patch
 2 files changed, 6 insertions(+), 2 deletions(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/217_drivers-mailbox.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/218_drivers-media-common.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/218_drivers-media-common.patch
patching file drivers/media/common/v4l2-tpg/v4l2-tpg-core.c
git add --all
git commit -m '[patch] 218_drivers-media-common.patch'
[linux-6.12.120-xlnx-v2025.1-1 654df3145] [patch] 218_drivers-media-common.patch
 1 file changed, 10 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/218_drivers-media-common.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/219_drivers-media-i2c.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/219_drivers-media-i2c.patch
patching file Documentation/devicetree/bindings/media/i2c/onnn,ap1302.yaml
patching file drivers/media/i2c/Kconfig
patching file drivers/media/i2c/Makefile
patching file drivers/media/i2c/ap1302.c
patching file drivers/media/i2c/ds90ub913.c
patching file drivers/media/i2c/ds90ub953.c
patching file drivers/media/i2c/ds90ub960.c
git add --all
git commit -m '[patch] 219_drivers-media-i2c.patch'
[linux-6.12.120-xlnx-v2025.1-1 9d923f5bc] [patch] 219_drivers-media-i2c.patch
 7 files changed, 3246 insertions(+), 24 deletions(-)
 create mode 100644 Documentation/devicetree/bindings/media/i2c/onnn,ap1302.yaml
 create mode 100644 drivers/media/i2c/ap1302.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/219_drivers-media-i2c.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/220_drivers-media-mc.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/220_drivers-media-mc.patch
patching file drivers/media/mc/mc-entity.c
git add --all
git commit -m '[patch] 220_drivers-media-mc.patch'
[linux-6.12.120-xlnx-v2025.1-1 ca146e313] [patch] 220_drivers-media-mc.patch
 1 file changed, 29 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/220_drivers-media-mc.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/221_drivers-media-platform.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/221_drivers-media-platform.patch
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
[linux-6.12.120-xlnx-v2025.1-1 aace0aef4] [patch] 221_drivers-media-platform.patch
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
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/221_drivers-media-platform.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/222_drivers-media-test-drivers.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/222_drivers-media-test-drivers.patch
patching file drivers/media/test-drivers/vivid/vivid-vid-common.c
git add --all
git commit -m '[patch] 222_drivers-media-test-drivers.patch'
[linux-6.12.120-xlnx-v2025.1-1 584d018bc] [patch] 222_drivers-media-test-drivers.patch
 1 file changed, 8 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/222_drivers-media-test-drivers.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/224_drivers-media-v4l2.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/224_drivers-media-v4l2.patch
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
[linux-6.12.120-xlnx-v2025.1-1 23f852dc0] [patch] 224_drivers-media-v4l2.patch
 21 files changed, 1592 insertions(+), 125 deletions(-)
 create mode 100644 include/media/hdr-ctrls.h
 create mode 100644 include/uapi/linux/xilinx-dprxss.h
 create mode 100644 include/uapi/linux/xilinx-hdmirxss.h
 create mode 100644 include/uapi/linux/xilinx-hls.h
 create mode 100644 include/uapi/linux/xilinx-sdirxss.h
 create mode 100644 include/uapi/linux/xilinx-v4l2-events.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/224_drivers-media-v4l2.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/225_drivers-mfd.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/225_drivers-mfd.patch
patching file Documentation/devicetree/bindings/mfd/syscon.yaml
patching file drivers/mfd/rsmu_core.c
patching file drivers/mfd/rsmu_i2c.c
patching file include/linux/mfd/idt82p33_reg.h
patching file include/linux/mfd/idt8a340_reg.h
patching file include/linux/mfd/rsmu.h
patching file include/linux/mfd/syscon/xlnx-vcu.h
git add --all
git commit -m '[patch] 225_drivers-mfd.patch'
[linux-6.12.120-xlnx-v2025.1-1 4cd64a6a3] [patch] 225_drivers-mfd.patch
 7 files changed, 470 insertions(+), 291 deletions(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/225_drivers-mfd.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/226_drivers-misc.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/226_drivers-misc.patch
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
[linux-6.12.120-xlnx-v2025.1-1 41592e6d9] [patch] 226_drivers-misc.patch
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
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/226_drivers-misc.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/228_drivers-mtd.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/228_drivers-mtd.patch
patching file Documentation/devicetree/bindings/mtd/arasan,nand-controller.yaml
patching file drivers/mtd/spi-nor/atmel.c
patching file drivers/mtd/spi-nor/core.c
patching file drivers/mtd/spi-nor/core.h
patching file drivers/mtd/spi-nor/debugfs.c
patching file drivers/mtd/spi-nor/everspin.c
patching file drivers/mtd/spi-nor/gigadevice.c
patching file drivers/mtd/spi-nor/issi.c
patching file drivers/mtd/spi-nor/macronix.c
patching file drivers/mtd/spi-nor/micron-st.c
patching file drivers/mtd/spi-nor/otp.c
patching file drivers/mtd/spi-nor/sfdp.c
patching file drivers/mtd/spi-nor/spansion.c
Hunk #25 succeeded at 881 (offset -7 lines).
Hunk #26 succeeded at 895 (offset -7 lines).
Hunk #27 succeeded at 920 (offset -7 lines).
Hunk #28 succeeded at 934 (offset -7 lines).
Hunk #29 succeeded at 979 (offset -7 lines).
Hunk #30 succeeded at 1015 (offset -7 lines).
Hunk #31 succeeded at 1036 (offset -7 lines).
Hunk #32 succeeded at 1067 (offset -7 lines).
Hunk #33 succeeded at 1133 (offset -7 lines).
patching file drivers/mtd/spi-nor/sst.c
patching file drivers/mtd/spi-nor/swp.c
patching file drivers/mtd/spi-nor/winbond.c
patching file include/linux/mtd/spi-nor.h
git add --all
git commit -m '[patch] 228_drivers-mtd.patch'
[linux-6.12.120-xlnx-v2025.1-1 a525e1d4e] [patch] 228_drivers-mtd.patch
 18 files changed, 3426 insertions(+), 365 deletions(-)
 create mode 100644 drivers/mtd/spi-nor/spansion.c.orig
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/228_drivers-mtd.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/230_drivers-net-ethernet.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/230_drivers-net-ethernet.patch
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
Hunk #4 succeeded at 169 with fuzz 1.
Hunk #5 FAILED at 234.
Hunk #6 succeeded at 331 (offset 50 lines).
Hunk #7 succeeded at 350 (offset 50 lines).
Hunk #8 succeeded at 410 (offset 50 lines).
Hunk #9 succeeded at 442 (offset 50 lines).
Hunk #10 succeeded at 452 (offset 50 lines).
Hunk #11 succeeded at 498 (offset 50 lines).
Hunk #12 succeeded at 628 (offset 50 lines).
Hunk #13 succeeded at 987 (offset 50 lines).
Hunk #14 succeeded at 1033 (offset 50 lines).
Hunk #15 succeeded at 1074 (offset 50 lines).
Hunk #16 succeeded at 1089 (offset 50 lines).
Hunk #17 succeeded at 1138 (offset 50 lines).
Hunk #18 succeeded at 1483 (offset 50 lines).
Hunk #19 succeeded at 1507 (offset 50 lines).
Hunk #20 succeeded at 1518 (offset 50 lines).
Hunk #21 succeeded at 1681 (offset 50 lines).
Hunk #22 succeeded at 1713 (offset 50 lines).
Hunk #23 succeeded at 2029 (offset 50 lines).
Hunk #24 succeeded at 2224 (offset 50 lines).
Hunk #25 succeeded at 2289 (offset 50 lines).
Hunk #26 succeeded at 2521 (offset 50 lines).
Hunk #27 succeeded at 2652 (offset 50 lines).
Hunk #28 succeeded at 2723 (offset 50 lines).
Hunk #29 succeeded at 2794 (offset 50 lines).
Hunk #30 succeeded at 2855 (offset 50 lines).
Hunk #31 succeeded at 2867 (offset 50 lines).
Hunk #32 succeeded at 3024 (offset 50 lines).
Hunk #33 succeeded at 3035 (offset 50 lines).
Hunk #34 succeeded at 3057 (offset 50 lines).
Hunk #35 succeeded at 3121 (offset 50 lines).
Hunk #36 succeeded at 3169 (offset 50 lines).
Hunk #37 succeeded at 3192 (offset 50 lines).
Hunk #38 succeeded at 3351 (offset 50 lines).
Hunk #39 succeeded at 3377 (offset 50 lines).
Hunk #40 succeeded at 3437 (offset 50 lines).
Hunk #41 succeeded at 3536 (offset 50 lines).
Hunk #42 succeeded at 3604 (offset 50 lines).
Hunk #43 succeeded at 3626 (offset 50 lines).
Hunk #44 succeeded at 3651 (offset 50 lines).
Hunk #45 succeeded at 3727 (offset 50 lines).
Hunk #46 succeeded at 3739 (offset 50 lines).
Hunk #47 succeeded at 3757 (offset 50 lines).
Hunk #48 succeeded at 3801 (offset 50 lines).
Hunk #49 succeeded at 3831 (offset 50 lines).
Hunk #50 succeeded at 3992 (offset 50 lines).
Hunk #51 succeeded at 4126 (offset 50 lines).
Hunk #52 succeeded at 4383 (offset 50 lines).
Hunk #53 succeeded at 4399 (offset 50 lines).
Hunk #54 succeeded at 4470 (offset 50 lines).
Hunk #55 succeeded at 4499 (offset 50 lines).
Hunk #56 succeeded at 4525 (offset 50 lines).
Hunk #57 FAILED at 4525.
Hunk #58 succeeded at 4658 (offset 28 lines).
Hunk #59 succeeded at 4701 (offset 28 lines).
Hunk #60 succeeded at 4713 (offset 28 lines).
Hunk #61 succeeded at 4752 (offset 28 lines).
Hunk #62 succeeded at 4811 (offset 28 lines).
Hunk #63 succeeded at 5098 (offset 28 lines).
Hunk #64 succeeded at 5224 (offset 28 lines).
Hunk #65 succeeded at 5239 (offset 28 lines).
Hunk #66 succeeded at 5293 (offset 28 lines).
Hunk #67 succeeded at 5408 (offset 28 lines).
Hunk #68 succeeded at 5435 (offset 28 lines).
Hunk #69 succeeded at 5452 (offset 28 lines).
Hunk #70 succeeded at 5471 (offset 28 lines).
2 out of 70 hunks FAILED -- saving rejects to file drivers/net/ethernet/xilinx/xilinx_axienet_main.c.rej
patching file drivers/net/ethernet/xilinx/xilinx_axienet_mcdma.c
patching file drivers/net/ethernet/xilinx/xilinx_emaclite.c
git add --all
git commit -m '[patch] 230_drivers-net-ethernet.patch'
[linux-6.12.120-xlnx-v2025.1-1 de407dd38] [patch] 230_drivers-net-ethernet.patch
 16 files changed, 10412 insertions(+), 775 deletions(-)
 create mode 100644 drivers/net/ethernet/xilinx/xilinx_axienet_dma.c
 create mode 100644 drivers/net/ethernet/xilinx/xilinx_axienet_eoe.c
 create mode 100644 drivers/net/ethernet/xilinx/xilinx_axienet_eoe.h
 create mode 100644 drivers/net/ethernet/xilinx/xilinx_axienet_main.c.orig
 create mode 100644 drivers/net/ethernet/xilinx/xilinx_axienet_main.c.rej
 create mode 100644 drivers/net/ethernet/xilinx/xilinx_axienet_mcdma.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/230_drivers-net-ethernet.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/231_drivers-net-phy.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/231_drivers-net-phy.patch
patching file Documentation/devicetree/bindings/net/xilinx-phy.txt
patching file drivers/net/phy/Kconfig
Hunk #1 succeeded at 423 (offset -3 lines).
patching file drivers/net/phy/Makefile
patching file drivers/net/phy/phy-core.c
patching file drivers/net/phy/phylink.c
patching file drivers/net/phy/xilinx_phy.c
patching file include/linux/phy.h
patching file include/linux/xilinx_phy.h
git add --all
git commit -m '[patch] 231_drivers-net-phy.patch'
[linux-6.12.120-xlnx-v2025.1-1 1ea107d8f] [patch] 231_drivers-net-phy.patch
 9 files changed, 683 insertions(+)
 create mode 100644 Documentation/devicetree/bindings/net/xilinx-phy.txt
 create mode 100644 drivers/net/phy/Kconfig.orig
 create mode 100644 drivers/net/phy/xilinx_phy.c
 create mode 100644 include/linux/xilinx_phy.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/231_drivers-net-phy.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/234_drivers-nvmem.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/234_drivers-nvmem.patch
patching file Documentation/devicetree/bindings/nvmem/xlnx,versal-sec-cfg.yaml
patching file drivers/nvmem/Kconfig
patching file drivers/nvmem/Makefile
patching file drivers/nvmem/xlnx_secure_config.c
git add --all
git commit -m '[patch] 234_drivers-nvmem.patch'
[linux-6.12.120-xlnx-v2025.1-1 0f651331a] [patch] 234_drivers-nvmem.patch
 4 files changed, 1300 insertions(+)
 create mode 100644 Documentation/devicetree/bindings/nvmem/xlnx,versal-sec-cfg.yaml
 create mode 100644 drivers/nvmem/xlnx_secure_config.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/234_drivers-nvmem.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/235_drivers-of.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/235_drivers-of.patch
patching file Documentation/devicetree/configfs-overlays.txt
patching file drivers/of/Kconfig
patching file drivers/of/Makefile
patching file drivers/of/configfs.c
patching file drivers/of/overlay.c
git add --all
git commit -m '[patch] 235_drivers-of.patch'
[linux-6.12.120-xlnx-v2025.1-1 bc1725398] [patch] 235_drivers-of.patch
 5 files changed, 341 insertions(+)
 create mode 100644 Documentation/devicetree/configfs-overlays.txt
 create mode 100644 drivers/of/configfs.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/235_drivers-of.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/236_drivers-pci.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/236_drivers-pci.patch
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
[linux-6.12.120-xlnx-v2025.1-1 04eb8db0f] [patch] 236_drivers-pci.patch
 9 files changed, 827 insertions(+), 127 deletions(-)
 create mode 100644 Documentation/devicetree/bindings/pci/amd,versal2-mdb-host.yaml
 create mode 100644 drivers/pci/controller/dwc/pcie-amd-mdb.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/236_drivers-pci.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/237_drivers-phy.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/237_drivers-phy.patch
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
[linux-6.12.120-xlnx-v2025.1-1 3fc304752] [patch] 237_drivers-phy.patch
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
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/237_drivers-phy.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/238_drivers-pinctrl.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/238_drivers-pinctrl.patch
patching file Documentation/devicetree/bindings/pinctrl/xlnx,versal-pinctrl.yaml
patching file drivers/pinctrl/pinctrl-zynqmp.c
git add --all
git commit -m '[patch] 238_drivers-pinctrl.patch'
[linux-6.12.120-xlnx-v2025.1-1 469bb61cc] [patch] 238_drivers-pinctrl.patch
 2 files changed, 413 insertions(+), 5 deletions(-)
 create mode 100644 Documentation/devicetree/bindings/pinctrl/xlnx,versal-pinctrl.yaml
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/238_drivers-pinctrl.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/240_drivers-ptp.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/240_drivers-ptp.patch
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
[linux-6.12.120-xlnx-v2025.1-1 793683aa0] [patch] 240_drivers-ptp.patch
 8 files changed, 715 insertions(+), 122 deletions(-)
 create mode 100644 Documentation/devicetree/bindings/ptp/ptp-xilinx.yaml
 create mode 100644 drivers/ptp/ptp_xilinx.c
 create mode 100644 include/linux/ptp/ptp_xilinx.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/240_drivers-ptp.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/241_drivers-pwm.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/241_drivers-pwm.patch
patching file drivers/pwm/Kconfig
patching file drivers/pwm/Makefile
patching file drivers/pwm/pwm-cadence.c
git add --all
git commit -m '[patch] 241_drivers-pwm.patch'
[linux-6.12.120-xlnx-v2025.1-1 8eef70793] [patch] 241_drivers-pwm.patch
 3 files changed, 375 insertions(+)
 create mode 100644 drivers/pwm/pwm-cadence.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/241_drivers-pwm.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/242_drivers-remoteproc.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/242_drivers-remoteproc.patch
patching file drivers/remoteproc/xlnx_r5_remoteproc.c
Hunk #2 succeeded at 389 (offset 4 lines).
Hunk #3 succeeded at 422 (offset 4 lines).
Hunk #4 succeeded at 1374 (offset 4 lines).
git add --all
git commit -m '[patch] 242_drivers-remoteproc.patch'
[linux-6.12.120-xlnx-v2025.1-1 009e5d6cb] [patch] 242_drivers-remoteproc.patch
 2 files changed, 1568 insertions(+), 4 deletions(-)
 create mode 100644 drivers/remoteproc/xlnx_r5_remoteproc.c.orig
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/242_drivers-remoteproc.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/243_drivers-reset.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/243_drivers-reset.patch
patching file Documentation/devicetree/bindings/power/reset/xlnx,zynqmp-power.yaml
git add --all
git commit -m '[patch] 243_drivers-reset.patch'
[linux-6.12.120-xlnx-v2025.1-1 23cf83151] [patch] 243_drivers-reset.patch
 1 file changed, 1 deletion(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/243_drivers-reset.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/246_drivers-soc-xilinx.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/246_drivers-soc-xilinx.patch
patching file Documentation/devicetree/bindings/soc/xilinx/xilinx.yaml
patching file Documentation/devicetree/bindings/soc/xilinx/xlnx,ai_engine.txt
patching file drivers/soc/xilinx/xlnx_event_manager.c
patching file drivers/soc/xilinx/zynqmp_power.c
git add --all
git commit -m '[patch] 246_drivers-soc-xilinx.patch'
[linux-6.12.120-xlnx-v2025.1-1 42437176e] [patch] 246_drivers-soc-xilinx.patch
 4 files changed, 88 insertions(+), 7 deletions(-)
 create mode 100644 Documentation/devicetree/bindings/soc/xilinx/xlnx,ai_engine.txt
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/246_drivers-soc-xilinx.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/247_drivers-spi.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/247_drivers-spi.patch
patching file Documentation/devicetree/bindings/spi/cdns,qspi-nor.yaml
patching file Documentation/devicetree/bindings/spi/spi-controller.yaml
patching file Documentation/devicetree/bindings/spi/spi-peripheral-props.yaml
patching file Documentation/devicetree/bindings/spi/spi-zynqmp-qspi.yaml
patching file Documentation/devicetree/bindings/trivial-devices.yaml
patching file drivers/spi/spi-cadence-quadspi.c
patching file drivers/spi/spi-mem.c
patching file drivers/spi/spi-xilinx.c
patching file drivers/spi/spi-zynq-qspi.c
patching file drivers/spi/spi-zynqmp-gqspi.c
patching file drivers/spi/spi.c
patching file include/linux/spi/spi-mem.h
patching file include/linux/spi/spi.h
git add --all
git commit -m '[patch] 247_drivers-spi.patch'
[linux-6.12.120-xlnx-v2025.1-1 a6d25f9f0] [patch] 247_drivers-spi.patch
 13 files changed, 1482 insertions(+), 384 deletions(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/247_drivers-spi.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/248_drivers-staging.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/248_drivers-staging.patch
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
[linux-6.12.120-xlnx-v2025.1-1 099c75aec] [patch] 248_drivers-staging.patch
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
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/248_drivers-staging.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/249_drivers-thermal.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/249_drivers-thermal.patch
patching file Documentation/devicetree/bindings/thermal/xlnx,versal-thermal.yaml
patching file drivers/thermal/Kconfig
patching file drivers/thermal/Makefile
patching file drivers/thermal/versal_thermal.c
git add --all
git commit -m '[patch] 249_drivers-thermal.patch'
[linux-6.12.120-xlnx-v2025.1-1 fac5b7cf4] [patch] 249_drivers-thermal.patch
 4 files changed, 153 insertions(+)
 create mode 100644 Documentation/devicetree/bindings/thermal/xlnx,versal-thermal.yaml
 create mode 100644 drivers/thermal/versal_thermal.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/249_drivers-thermal.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/250_drivers-tty.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/250_drivers-tty.patch
patching file Documentation/devicetree/bindings/serial/pl011.yaml
patching file Documentation/devicetree/bindings/serial/xlnx,opb-uartlite.yaml
git add --all
git commit -m '[patch] 250_drivers-tty.patch'
[linux-6.12.120-xlnx-v2025.1-1 5699c46fb] [patch] 250_drivers-tty.patch
 2 files changed, 4 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/250_drivers-tty.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/251_drivers-ufs.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/251_drivers-ufs.patch
patching file Documentation/devicetree/bindings/ufs/amd,versal2-ufs.yaml
patching file drivers/ufs/core/ufshcd-priv.h
patching file drivers/ufs/core/ufshcd.c
Hunk #1 succeeded at 7071 (offset 29 lines).
Hunk #2 succeeded at 8950 (offset 24 lines).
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
[linux-6.12.120-xlnx-v2025.1-1 1b06d3ae1] [patch] 251_drivers-ufs.patch
 12 files changed, 11646 insertions(+), 1 deletion(-)
 create mode 100644 Documentation/devicetree/bindings/ufs/amd,versal2-ufs.yaml
 create mode 100644 drivers/ufs/core/ufshcd.c.orig
 create mode 100644 drivers/ufs/host/ufs-amd-versal2.c
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/251_drivers-ufs.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/252_drivers-uio.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/252_drivers-uio.patch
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
[linux-6.12.120-xlnx-v2025.1-1 8ab0970e6] [patch] 252_drivers-uio.patch
 9 files changed, 1167 insertions(+)
 create mode 100644 Documentation/devicetree/bindings/perf/xilinx-apm.yaml
 rename drivers/uio/{uio.c => uio_core.c} (96%)
 create mode 100644 drivers/uio/uio_dmabuf.c
 create mode 100644 drivers/uio/uio_dmabuf.h
 create mode 100644 drivers/uio/uio_xilinx_ai_engine.c
 create mode 100644 drivers/uio/uio_xilinx_apm.c
 create mode 100644 include/uapi/linux/uio/uio.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/252_drivers-uio.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/260_drivers-usb-core.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/260_drivers-usb-core.patch
patching file Documentation/devicetree/bindings/usb/usb-xhci.yaml
git add --all
git commit -m '[patch] 260_drivers-usb-core.patch'
[linux-6.12.120-xlnx-v2025.1-1 5ef8b6204] [patch] 260_drivers-usb-core.patch
 1 file changed, 7 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/260_drivers-usb-core.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/261_drivers-usb-chipidea.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/261_drivers-usb-chipidea.patch
patching file drivers/usb/chipidea/ci_hdrc_usb2.c
git add --all
git commit -m '[patch] 261_drivers-usb-chipidea.patch'
[linux-6.12.120-xlnx-v2025.1-1 746f3f99a] [patch] 261_drivers-usb-chipidea.patch
 1 file changed, 10 insertions(+), 1 deletion(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/261_drivers-usb-chipidea.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/262_drivers-usb-dwc3.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/262_drivers-usb-dwc3.patch
patching file Documentation/devicetree/bindings/usb/dwc3-xilinx.yaml
patching file Documentation/devicetree/bindings/usb/snps,dwc3.yaml
patching file drivers/usb/dwc3/Kconfig
patching file drivers/usb/dwc3/Makefile
patching file drivers/usb/dwc3/core.c
patching file drivers/usb/dwc3/core.h
Hunk #7 succeeded at 1031 (offset 1 line).
Hunk #8 succeeded at 1060 (offset 1 line).
Hunk #9 succeeded at 1083 (offset 1 line).
Hunk #10 succeeded at 1134 (offset 1 line).
Hunk #11 succeeded at 1152 (offset 1 line).
Hunk #12 succeeded at 1193 (offset 1 line).
Hunk #13 succeeded at 1212 (offset 1 line).
Hunk #14 succeeded at 1229 (offset 1 line).
Hunk #15 succeeded at 1289 (offset 1 line).
Hunk #16 succeeded at 1304 (offset 1 line).
Hunk #17 succeeded at 1386 (offset 1 line).
Hunk #18 succeeded at 1412 (offset 1 line).
Hunk #19 succeeded at 1427 (offset 1 line).
Hunk #20 succeeded at 1453 (offset 1 line).
Hunk #21 succeeded at 1471 (offset 1 line).
Hunk #22 succeeded at 1646 (offset 1 line).
Hunk #23 succeeded at 1694 (offset 1 line).
Hunk #24 FAILED at 1722.
Hunk #25 succeeded at 1745 (offset 2 lines).
Hunk #26 succeeded at 1771 (offset 2 lines).
Hunk #27 succeeded at 1803 (offset 2 lines).
1 out of 27 hunks FAILED -- saving rejects to file drivers/usb/dwc3/core.h.rej
patching file drivers/usb/dwc3/debugfs.c
patching file drivers/usb/dwc3/dwc3-xilinx.c
Hunk #16 FAILED at 906.
Hunk #17 succeeded at 932 (offset 13 lines).
1 out of 17 hunks FAILED -- saving rejects to file drivers/usb/dwc3/dwc3-xilinx.c.rej
patching file drivers/usb/dwc3/ep0.c
Hunk #3 FAILED at 299.
1 out of 9 hunks FAILED -- saving rejects to file drivers/usb/dwc3/ep0.c.rej
patching file drivers/usb/dwc3/gadget.c
Hunk #3 succeeded at 947 (offset 48 lines).
Hunk #4 succeeded at 955 (offset 48 lines).
Hunk #5 succeeded at 971 (offset 48 lines).
Hunk #6 succeeded at 992 (offset 48 lines).
Hunk #7 FAILED at 966.
Hunk #8 FAILED at 999.
Hunk #9 FAILED at 1027.
Hunk #10 succeeded at 1076 (offset 13 lines).
Hunk #11 succeeded at 1689 (offset 24 lines).
Hunk #12 succeeded at 1745 (offset 24 lines).
Hunk #13 succeeded at 1778 (offset 26 lines).
Hunk #14 succeeded at 1791 (offset 26 lines).
Hunk #15 succeeded at 1821 with fuzz 2 (offset 29 lines).
Hunk #16 succeeded at 1923 (offset 29 lines).
Hunk #17 succeeded at 2013 (offset 29 lines).
Hunk #18 succeeded at 2057 (offset 30 lines).
Hunk #19 succeeded at 2078 (offset 30 lines).
Hunk #20 succeeded at 2230 (offset 30 lines).
Hunk #21 succeeded at 2307 (offset 30 lines).
Hunk #22 succeeded at 2504 (offset 30 lines).
Hunk #23 succeeded at 2691 (offset 30 lines).
Hunk #24 succeeded at 2766 (offset 30 lines).
Hunk #25 succeeded at 2827 (offset 30 lines).
Hunk #26 succeeded at 2858 (offset 30 lines).
Hunk #27 succeeded at 2905 (offset 30 lines).
Hunk #28 succeeded at 2916 (offset 30 lines).
Hunk #29 succeeded at 2929 (offset 30 lines).
Hunk #30 succeeded at 2943 (offset 30 lines).
Hunk #31 succeeded at 3046 (offset 31 lines).
Hunk #32 succeeded at 3109 (offset 40 lines).
Hunk #33 succeeded at 3127 (offset 40 lines).
Hunk #34 succeeded at 3474 (offset 40 lines).
Hunk #35 succeeded at 3576 (offset 40 lines).
Hunk #36 succeeded at 3809 (offset 40 lines).
Hunk #37 succeeded at 3819 (offset 40 lines).
Hunk #38 succeeded at 3879 (offset 40 lines).
Hunk #39 succeeded at 4076 (offset 50 lines).
Hunk #40 succeeded at 4130 (offset 50 lines).
Hunk #41 succeeded at 4193 (offset 50 lines).
Hunk #42 succeeded at 4237 (offset 50 lines).
Hunk #43 succeeded at 4312 (offset 50 lines).
Hunk #44 succeeded at 4366 (offset 50 lines).
Hunk #45 succeeded at 4492 (offset 50 lines).
Hunk #46 succeeded at 4531 (offset 50 lines).
Hunk #47 succeeded at 4544 (offset 50 lines).
Hunk #48 succeeded at 4687 (offset 50 lines).
Hunk #49 succeeded at 4730 (offset 50 lines).
Hunk #50 succeeded at 4772 (offset 50 lines).
Hunk #51 succeeded at 4797 (offset 50 lines).
Hunk #52 succeeded at 4810 (offset 50 lines).
Hunk #53 succeeded at 4873 (offset 50 lines).
Hunk #54 succeeded at 4937 (offset 50 lines).
Hunk #55 succeeded at 4956 (offset 50 lines).
Hunk #56 succeeded at 5050 (offset 50 lines).
Hunk #57 succeeded at 5145 (offset 50 lines).
Hunk #58 succeeded at 5238 (offset 50 lines).
3 out of 58 hunks FAILED -- saving rejects to file drivers/usb/dwc3/gadget.c.rej
patching file drivers/usb/dwc3/gadget.h
patching file drivers/usb/dwc3/gadget_hibernation.c
patching file drivers/usb/dwc3/host.c
patching file drivers/usb/dwc3/otg.c
patching file drivers/usb/dwc3/otg.h
patching file drivers/usb/dwc3/platform_data.h
git add --all
git commit -m '[patch] 262_drivers-usb-dwc3.patch'
[linux-6.12.120-xlnx-v2025.1-1 d31e36150] [patch] 262_drivers-usb-dwc3.patch
 24 files changed, 13001 insertions(+), 120 deletions(-)
 create mode 100644 drivers/usb/dwc3/core.h.orig
 create mode 100644 drivers/usb/dwc3/core.h.rej
 create mode 100644 drivers/usb/dwc3/dwc3-xilinx.c.orig
 create mode 100644 drivers/usb/dwc3/dwc3-xilinx.c.rej
 create mode 100644 drivers/usb/dwc3/ep0.c.orig
 create mode 100644 drivers/usb/dwc3/ep0.c.rej
 create mode 100644 drivers/usb/dwc3/gadget.c.orig
 create mode 100644 drivers/usb/dwc3/gadget.c.rej
 create mode 100644 drivers/usb/dwc3/gadget_hibernation.c
 create mode 100644 drivers/usb/dwc3/otg.c
 create mode 100644 drivers/usb/dwc3/otg.h
 create mode 100644 drivers/usb/dwc3/platform_data.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/262_drivers-usb-dwc3.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/263_drivers-usb-gadget.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/263_drivers-usb-gadget.patch
patching file drivers/usb/gadget/function/f_tcm.c
git add --all
git commit -m '[patch] 263_drivers-usb-gadget.patch'
[linux-6.12.120-xlnx-v2025.1-1 95389947f] [patch] 263_drivers-usb-gadget.patch
 1 file changed, 28 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/263_drivers-usb-gadget.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/264_drivers-usb-host.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/264_drivers-usb-host.patch
patching file drivers/usb/host/Kconfig
patching file drivers/usb/host/xhci-plat.c
patching file drivers/usb/host/xhci.c
patching file drivers/usb/host/xhci.h
git add --all
git commit -m '[patch] 264_drivers-usb-host.patch'
[linux-6.12.120-xlnx-v2025.1-1 65e270fac] [patch] 264_drivers-usb-host.patch
 4 files changed, 92 insertions(+), 1 deletion(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/264_drivers-usb-host.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/266_drivers-usb-phy.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/266_drivers-usb-phy.patch
patching file Documentation/devicetree/bindings/usb/ulpi-phy.yaml
patching file drivers/usb/phy/Kconfig
patching file drivers/usb/phy/phy-ulpi.c
git add --all
git commit -m '[patch] 266_drivers-usb-phy.patch'
[linux-6.12.120-xlnx-v2025.1-1 7965f3b5a] [patch] 266_drivers-usb-phy.patch
 3 files changed, 147 insertions(+), 1 deletion(-)
 create mode 100644 Documentation/devicetree/bindings/usb/ulpi-phy.yaml
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/266_drivers-usb-phy.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/271_drivers-video.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/271_drivers-video.patch
patching file drivers/video/hdmi.c
git add --all
git commit -m '[patch] 271_drivers-video.patch'
[linux-6.12.120-xlnx-v2025.1-1 45ff2ab46] [patch] 271_drivers-video.patch
 1 file changed, 4 insertions(+), 4 deletions(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/271_drivers-video.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/272_drivers-virtio.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/272_drivers-virtio.patch
patching file drivers/virtio/virtio_ring.c
git add --all
git commit -m '[patch] 272_drivers-virtio.patch'
[linux-6.12.120-xlnx-v2025.1-1 5a0ba4e46] [patch] 272_drivers-virtio.patch
 1 file changed, 1 insertion(+), 1 deletion(-)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/272_drivers-virtio.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/273_drivers-w1.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/273_drivers-w1.patch
patching file Documentation/devicetree/bindings/watchdog/xlnx,versal-wwdt.yaml
git add --all
git commit -m '[patch] 273_drivers-w1.patch'
[linux-6.12.120-xlnx-v2025.1-1 491c699c7] [patch] 273_drivers-w1.patch
 1 file changed, 3 insertions(+)
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/273_drivers-w1.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/275_drivers-xen.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/275_drivers-xen.patch
patching file drivers/xen/Kconfig
patching file drivers/xen/Makefile
patching file drivers/xen/pvcalls.c
patching file include/xen/pvcalls.h
patching file include/xen/xen.h
git add --all
git commit -m '[patch] 275_drivers-xen.patch'
[linux-6.12.120-xlnx-v2025.1-1 14fc2e40d] [patch] 275_drivers-xen.patch
 5 files changed, 157 insertions(+), 1 deletion(-)
 create mode 100644 drivers/xen/pvcalls.c
 create mode 100644 include/xen/pvcalls.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/275_drivers-xen.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/301_sound-soc-xilinx.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/301_sound-soc-xilinx.patch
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
Hunk #1 FAILED at 1.
Hunk #2 FAILED at 57.
Hunk #3 succeeded at 84 (offset 1 line).
Hunk #4 succeeded at 116 (offset 1 line).
Hunk #5 succeeded at 254 (offset 1 line).
Hunk #6 succeeded at 275 (offset 1 line).
Hunk #7 succeeded at 290 (offset 1 line).
Hunk #8 succeeded at 308 (offset 1 line).
Hunk #9 succeeded at 336 (offset 1 line).
Hunk #10 succeeded at 373 (offset 1 line).
Hunk #11 succeeded at 420 (offset 1 line).
Hunk #12 succeeded at 442 (offset 1 line).
Hunk #13 succeeded at 465 (offset 1 line).
Hunk #14 succeeded at 477 (offset 1 line).
Hunk #15 succeeded at 510 (offset 1 line).
Hunk #16 FAILED at 530.
Hunk #17 FAILED at 556.
Hunk #18 succeeded at 586 (offset 2 lines).
Hunk #19 succeeded at 605 (offset 2 lines).
Hunk #20 succeeded at 745 (offset 2 lines).
Hunk #21 succeeded at 783 (offset 2 lines).
Hunk #22 succeeded at 807 (offset 2 lines).
Hunk #23 succeeded at 818 (offset 2 lines).
4 out of 23 hunks FAILED -- saving rejects to file sound/soc/xilinx/xlnx_formatter_pcm.c.rej
patching file sound/soc/xilinx/xlnx_i2s.c
patching file sound/soc/xilinx/xlnx_pl_snd_card.c
patching file sound/soc/xilinx/xlnx_sdi_audio.c
patching file sound/soc/xilinx/xlnx_snd_common.h
patching file sound/soc/xilinx/xlnx_spdif.c
git add --all
git commit -m '[patch] 301_sound-soc-xilinx.patch'
[linux-6.12.120-xlnx-v2025.1-1 a404337c4] [patch] 301_sound-soc-xilinx.patch
 17 files changed, 2776 insertions(+), 268 deletions(-)
 delete mode 100644 Documentation/devicetree/bindings/sound/xlnx,audio-formatter.txt
 create mode 100644 Documentation/devicetree/bindings/sound/xlnx,audio-formatter.yaml
 delete mode 100644 Documentation/devicetree/bindings/sound/xlnx,i2s.txt
 create mode 100644 Documentation/devicetree/bindings/sound/xlnx,i2s.yaml
 delete mode 100644 Documentation/devicetree/bindings/sound/xlnx,spdif.txt
 create mode 100644 Documentation/devicetree/bindings/sound/xlnx,spdif.yaml
 create mode 100644 Documentation/devicetree/bindings/sound/xlnx,v-uhdsdi-audio.yaml
 create mode 100644 sound/soc/xilinx/xlnx_formatter_pcm.c.orig
 create mode 100644 sound/soc/xilinx/xlnx_formatter_pcm.c.rej
 create mode 100644 sound/soc/xilinx/xlnx_pl_snd_card.c
 create mode 100644 sound/soc/xilinx/xlnx_sdi_audio.c
 create mode 100644 sound/soc/xilinx/xlnx_snd_common.h
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/301_sound-soc-xilinx.patch
## make patch /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/999_other-document.patch
patch -p1 < /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/../linux-6.12.117-xlnx-v2025.1/999_other-document.patch
patching file MAINTAINERS
Hunk #3 succeeded at 7837 (offset 1 line).
Hunk #4 succeeded at 9006 (offset 1 line).
Hunk #5 succeeded at 11172 (offset 1 line).
Hunk #6 succeeded at 19817 (offset 1 line).
Hunk #7 succeeded at 21140 (offset 1 line).
Hunk #8 succeeded at 23848 (offset 1 line).
Hunk #9 succeeded at 24244 (offset 1 line).
Hunk #10 succeeded at 24271 (offset 1 line).
Hunk #11 succeeded at 25482 (offset 1 line).
Hunk #12 succeeded at 25544 (offset 1 line).
Hunk #13 succeeded at 25624 (offset 1 line).
Hunk #14 succeeded at 25732 (offset 1 line).
Hunk #15 succeeded at 25845 (offset 1 line).
Hunk #16 succeeded at 25881 (offset 1 line).
Hunk #17 succeeded at 25911 (offset 1 line).
git add --all
git commit -m '[patch] 999_other-document.patch'
[linux-6.12.120-xlnx-v2025.1-1 9bb946fe8] [patch] 999_other-document.patch
 2 files changed, 26153 insertions(+), 3 deletions(-)
 create mode 100644 MAINTAINERS.orig
git diff HEAD^ > /home/ichiro/work/ZynqMP-FPGA-Linux-Kernel-6.12/patches/linux-6.12.120-xlnx-v2025.1/999_other-document.patch
```

#### Prepare linux-6.12.120-xlnx-v2025.1-2

```console
shell$ cd linux-6.12.120-xlnx-v2025.1
shell$ git checkout v6.12.120
shell$ git checkout -b linux-6.12.120-xlnx-v2025.1-2
```

#### Fix patches/linux-6.12.117-xlnx-v2025.1

##### 210_drivers-gpu-drm.patch

###### drivers/gpu/drm/drm_connector.c

```console
shell$ diff -p linux-6.12.117/drivers/gpu/drm/drm_connector.c linux-6.12.120/drivers/gpu/drm/drm_connector.c
*** linux-6.12.117/drivers/gpu/drm/drm_connector.c	2026-12-01 05:44:45.935588182 +0900
--- linux-6.12.120/drivers/gpu/drm/drm_connector.c	2026-12-02 03:25:15.358625060 +0900
*************** int drmm_connector_hdmi_init(struct drm_
*** 526,533 ****
  	 * drm_connector_attach_max_bpc_property() requires the
  	 * connector to have a state.
  	 */
! 	if (connector->funcs->reset)
  		connector->funcs->reset(connector);
  
  	drm_connector_attach_max_bpc_property(connector, 8, max_bpc);
  	connector->max_bpc = max_bpc;
--- 526,536 ----
  	 * drm_connector_attach_max_bpc_property() requires the
  	 * connector to have a state.
  	 */
! 	if (connector->funcs->reset) {
  		connector->funcs->reset(connector);
+ 		if (!connector->state)
+ 			return -ENOMEM;
+ 	}
  
  	drm_connector_attach_max_bpc_property(connector, 8, max_bpc);
  	connector->max_bpc = max_bpc;
```

```console
shell$ diff -p linux-6.12.117/drivers/gpu/drm/drm_connector.c linux-6.12.117-xlnx-v2025.1/drivers/gpu/drm/drm_connector.c
*** linux-6.12.117/drivers/gpu/drm/drm_connector.c	2026-12-01 05:44:45.935588182 +0900
--- linux-6.12.117-xlnx-v2025.1/drivers/gpu/drm/drm_connector.c	2026-12-02 03:23:08.528787099 +0900
*************** EXPORT_SYMBOL(drm_hdmi_connector_get_out
*** 1531,1536 ****
--- 1531,1544 ----
   *	hdmi_drm_infoframe_pack() to pack the infoframe as per spec, in case of
   *	HDMI encoder.
   *
+  * GEN_HDR_OUTPUT_METADATA:
+  *  This connector property is functionally the same as HDR_OUTPUT_METADATA.
+  *  However, the existing structures for HDR_OUTPUT_METADATA are not flexible
+  *  enough for dynamic HDR or other connectivity devices like SDI. So, this
+  *  property was created to utilize more generic structures that would be
+  *  scalable in the future. This is currently experimental and may possibly
+  *  be merged with the original HDR_OUTPUT_METADATA property in the future.
+  *
   * max bpc:
   *	This range property is used by userspace to limit the bit depth. When
   *	used the driver would limit the bpc in accordance with the valid range
*************** int drm_connector_create_standard_proper
*** 1695,1700 ****
--- 1703,1714 ----
  		return -ENOMEM;
  	dev->mode_config.hdr_output_metadata_property = prop;
  
+ 	prop = drm_property_create(dev, DRM_MODE_PROP_BLOB,
+ 				   "GEN_HDR_OUTPUT_METADATA", 0);
+ 	if (!prop)
+ 		return -ENOMEM;
+ 	dev->mode_config.gen_hdr_output_metadata_property = prop;
+ 
  	return 0;
  }
  
```

###### Make 210_drivers-gpu-drm.patch

```console
shell$ cd linux-6.12.120-xlnx-v2025.1
shell$ git checkout linux-6.12.120-xlnx-v2025.1-2
shell$ patch -p1 < ../patches/linux-6.12.117-xlnx-v2025.1/210_drivers-gpu-drm.patch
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
Hunk #1 succeeded at 1534 (offset 3 lines).
Hunk #2 succeeded at 1706 (offset 3 lines).
patching file drivers/gpu/drm/drm_edid.c
patching file drivers/gpu/drm/drm_fb_dma_helper.c
patching file drivers/gpu/drm/drm_fourcc.c
patching file drivers/gpu/drm/drm_framebuffer.c
patching file drivers/gpu/drm/panel/panel-simple.c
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
shell$ rm drivers/gpu/drm/drm_connector.c.orig
shell$ git add --all
shell$ git commit -m '[patch] 210_drivers-gpu-drm.patch'
shell$ git diff HEAD^ > ../patches/linux-6.12.120-xlnx-v2025.1/210_drivers-gpu-drm.patch
```

##### 228_drivers-mtd.patch

###### drivers/mtd/spi-nor/spansion.c

```console
shell$ diff -p linux-6.12.117/drivers/mtd/spi-nor/spansion.c linux-6.12.120/drivers/mtd/spi-nor/spansion.c
*** linux-6.12.117/drivers/mtd/spi-nor/spansion.c	2026-12-01 05:44:46.583594418 +0900
--- linux-6.12.120/drivers/mtd/spi-nor/spansion.c	2026-12-02 03:25:16.051187976 +0900
*************** static const struct flash_info spansion_
*** 830,842 ****
  		.no_sfdp_flags = SPI_NOR_SKIP_SFDP | SPI_NOR_DUAL_READ | SPI_NOR_QUAD_READ,
  		.mfr_flags = USE_CLSR,
  	}, {
- 		.id = SNOR_ID(0x01, 0x02, 0x19, 0x4d, 0x00, 0x81),
- 		.name = "s25fs256s0",
- 		.size = SZ_32M,
- 		.sector_size = SZ_256K,
- 		.no_sfdp_flags = SPI_NOR_DUAL_READ | SPI_NOR_QUAD_READ,
- 		.mfr_flags = USE_CLSR,
- 	}, {
  		.id = SNOR_ID(0x01, 0x02, 0x19, 0x4d, 0x01, 0x80),
  		.name = "s25fl256s1",
  		.size = SZ_32M,
--- 830,835 ----
```

```console
shell$ diff -p linux-6.12.117/drivers/mtd/spi-nor/spansion.c linux-6.12.117-xlnx-v2025.1/drivers/mtd/spi-nor/spansion.c
*** linux-6.12.117/drivers/mtd/spi-nor/spansion.c	2026-12-01 05:44:46.583594418 +0900
--- linux-6.12.117-xlnx-v2025.1/drivers/mtd/spi-nor/spansion.c	2026-12-02 03:23:13.501377184 +0900
***************
*** 17,23 ****
  
  #define SPINOR_OP_CLSR		0x30	/* Clear status register 1 */
  #define SPINOR_OP_CLPEF		0x82	/* Clear program/erase failure flags */
- #define SPINOR_OP_CYPRESS_EX4B	0xB8	/* Exit 4-byte address mode */
  #define SPINOR_OP_CYPRESS_DIE_ERASE		0x61	/* Chip (die) erase */
  #define SPINOR_OP_RD_ANY_REG			0x65	/* Read any register */
  #define SPINOR_OP_WR_ANY_REG			0x71	/* Write any register */
--- 17,22 ----
***************
*** 34,39 ****
--- 33,40 ----
  #define SPINOR_REG_CYPRESS_CFR2_MEMLAT_11_24	0xb
  #define SPINOR_REG_CYPRESS_CFR2_ADRBYT		BIT(7)
  #define SPINOR_REG_CYPRESS_CFR3			0x4
+ #define SPINOR_REG_CYPRESS_CFR4			0x5
+ #define SPINOR_REG_CYPRESS_CFR4_BIT3		BIT(3)
  #define SPINOR_REG_CYPRESS_CFR3_PGSZ		BIT(4) /* Page size. */
  #define SPINOR_REG_CYPRESS_CFR5			0x6
  #define SPINOR_REG_CYPRESS_CFR5_BIT6		BIT(6)
***************
*** 59,71 ****
  		   SPI_MEM_OP_DUMMY(ndummy, 0),				\
  		   SPI_MEM_OP_DATA_IN(1, buf, 0))
  
- #define CYPRESS_NOR_EN4B_EX4B_OP(enable)				\
- 	SPI_MEM_OP(SPI_MEM_OP_CMD(enable ? SPINOR_OP_EN4B :		\
- 					   SPINOR_OP_CYPRESS_EX4B, 0),	\
- 		   SPI_MEM_OP_NO_ADDR,					\
- 		   SPI_MEM_OP_NO_DUMMY,					\
- 		   SPI_MEM_OP_NO_DATA)
- 
  #define SPANSION_OP(opcode)						\
  	SPI_MEM_OP(SPI_MEM_OP_CMD(opcode, 0),				\
  		   SPI_MEM_OP_NO_ADDR,					\
--- 60,65 ----
*************** struct spansion_nor_params {
*** 87,93 ****
   */
  static void spansion_nor_clear_sr(struct spi_nor *nor)
  {
! 	const struct spansion_nor_params *priv_params = nor->params->priv;
  	int ret;
  
  	if (nor->spimem) {
--- 81,88 ----
   */
  static void spansion_nor_clear_sr(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
! 	const struct spansion_nor_params *priv_params = params->priv;
  	int ret;
  
  	if (nor->spimem) {
*************** static void spansion_nor_clear_sr(struct
*** 107,113 ****
  
  static int cypress_nor_sr_ready_and_clear_reg(struct spi_nor *nor, u64 addr)
  {
! 	struct spi_nor_flash_parameter *params = nor->params;
  	struct spi_mem_op op =
  		CYPRESS_NOR_RD_ANY_REG_OP(params->addr_mode_nbytes, addr,
  					  0, nor->bouncebuf);
--- 102,108 ----
  
  static int cypress_nor_sr_ready_and_clear_reg(struct spi_nor *nor, u64 addr)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct spi_mem_op op =
  		CYPRESS_NOR_RD_ANY_REG_OP(params->addr_mode_nbytes, addr,
  					  0, nor->bouncebuf);
*************** static int cypress_nor_sr_ready_and_clea
*** 150,156 ****
   */
  static int cypress_nor_sr_ready_and_clear(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = nor->params;
  	u64 addr;
  	int ret;
  	u8 i;
--- 145,151 ----
   */
  static int cypress_nor_sr_ready_and_clear(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	u64 addr;
  	int ret;
  	u8 i;
*************** static int cypress_nor_sr_ready_and_clea
*** 169,178 ****
  
  static int cypress_nor_set_memlat(struct spi_nor *nor, u64 addr)
  {
  	struct spi_mem_op op;
  	u8 *buf = nor->bouncebuf;
  	int ret;
! 	u8 addr_mode_nbytes = nor->params->addr_mode_nbytes;
  
  	op = (struct spi_mem_op)
  		CYPRESS_NOR_RD_ANY_REG_OP(addr_mode_nbytes, addr, 0, buf);
--- 164,174 ----
  
  static int cypress_nor_set_memlat(struct spi_nor *nor, u64 addr)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct spi_mem_op op;
  	u8 *buf = nor->bouncebuf;
  	int ret;
! 	u8 addr_mode_nbytes = params->addr_mode_nbytes;
  
  	op = (struct spi_mem_op)
  		CYPRESS_NOR_RD_ANY_REG_OP(addr_mode_nbytes, addr, 0, buf);
*************** static int cypress_nor_set_memlat(struct
*** 199,211 ****
  
  static int cypress_nor_set_octal_dtr_bits(struct spi_nor *nor, u64 addr)
  {
  	struct spi_mem_op op;
  	u8 *buf = nor->bouncebuf;
  
  	/* Set the octal and DTR enable bits. */
  	buf[0] = SPINOR_REG_CYPRESS_CFR5_OCT_DTR_EN;
  	op = (struct spi_mem_op)
! 		CYPRESS_NOR_WR_ANY_REG_OP(nor->params->addr_mode_nbytes,
  					  addr, 1, buf);
  
  	return spi_nor_write_any_volatile_reg(nor, &op, nor->reg_proto);
--- 195,208 ----
  
  static int cypress_nor_set_octal_dtr_bits(struct spi_nor *nor, u64 addr)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct spi_mem_op op;
  	u8 *buf = nor->bouncebuf;
  
  	/* Set the octal and DTR enable bits. */
  	buf[0] = SPINOR_REG_CYPRESS_CFR5_OCT_DTR_EN;
  	op = (struct spi_mem_op)
! 		CYPRESS_NOR_WR_ANY_REG_OP(params->addr_mode_nbytes,
  					  addr, 1, buf);
  
  	return spi_nor_write_any_volatile_reg(nor, &op, nor->reg_proto);
*************** static int cypress_nor_set_octal_dtr_bit
*** 213,219 ****
  
  static int cypress_nor_octal_dtr_en(struct spi_nor *nor)
  {
! 	const struct spi_nor_flash_parameter *params = nor->params;
  	u8 *buf = nor->bouncebuf;
  	u64 addr;
  	int i, ret;
--- 210,216 ----
  
  static int cypress_nor_octal_dtr_en(struct spi_nor *nor)
  {
! 	const struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	u8 *buf = nor->bouncebuf;
  	u64 addr;
  	int i, ret;
*************** static int cypress_nor_set_single_spi_bi
*** 263,269 ****
  
  static int cypress_nor_octal_dtr_dis(struct spi_nor *nor)
  {
! 	const struct spi_nor_flash_parameter *params = nor->params;
  	u8 *buf = nor->bouncebuf;
  	u64 addr;
  	int i, ret;
--- 260,266 ----
  
  static int cypress_nor_octal_dtr_dis(struct spi_nor *nor)
  {
! 	const struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	u8 *buf = nor->bouncebuf;
  	u64 addr;
  	int i, ret;
*************** static int cypress_nor_octal_dtr_dis(str
*** 290,297 ****
  
  static int cypress_nor_quad_enable_volatile_reg(struct spi_nor *nor, u64 addr)
  {
  	struct spi_mem_op op;
! 	u8 addr_mode_nbytes = nor->params->addr_mode_nbytes;
  	u8 cfr1v_written;
  	int ret;
  
--- 287,295 ----
  
  static int cypress_nor_quad_enable_volatile_reg(struct spi_nor *nor, u64 addr)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct spi_mem_op op;
! 	u8 addr_mode_nbytes = params->addr_mode_nbytes;
  	u8 cfr1v_written;
  	int ret;
  
*************** static int cypress_nor_quad_enable_volat
*** 349,355 ****
   */
  static int cypress_nor_quad_enable_volatile(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = nor->params;
  	u64 addr;
  	u8 i;
  	int ret;
--- 347,353 ----
   */
  static int cypress_nor_quad_enable_volatile(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	u64 addr;
  	u8 i;
  	int ret;
*************** static int cypress_nor_quad_enable_volat
*** 364,383 ****
  	return 0;
  }
  
- static int cypress_nor_set_4byte_addr_mode(struct spi_nor *nor, bool enable)
- {
- 	int ret;
- 	struct spi_mem_op op = CYPRESS_NOR_EN4B_EX4B_OP(enable);
- 
- 	spi_nor_spimem_setup_op(nor, &op, nor->reg_proto);
- 
- 	ret = spi_mem_exec_op(nor->spimem, &op);
- 	if (ret)
- 		dev_dbg(nor->dev, "error %d setting 4-byte mode\n", ret);
- 
- 	return ret;
- }
- 
  /**
   * cypress_nor_determine_addr_mode_by_sr1() - Determine current address mode
   *                                            (3 or 4-byte) by querying status
--- 362,367 ----
*************** static int cypress_nor_determine_addr_mo
*** 442,447 ****
--- 426,432 ----
   */
  static int cypress_nor_set_addr_mode_nbytes(struct spi_nor *nor)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct spi_mem_op op;
  	u8 addr_mode;
  	int ret;
*************** static int cypress_nor_set_addr_mode_nby
*** 483,490 ****
  			return spi_nor_set_4byte_addr_mode(nor, true);
  	}
  
! 	nor->params->addr_nbytes = addr_mode;
! 	nor->params->addr_mode_nbytes = addr_mode;
  
  	return 0;
  }
--- 468,475 ----
  			return spi_nor_set_4byte_addr_mode(nor, true);
  	}
  
! 	params->addr_nbytes = addr_mode;
! 	params->addr_mode_nbytes = addr_mode;
  
  	return 0;
  }
*************** static int cypress_nor_set_addr_mode_nby
*** 501,510 ****
   */
  static int cypress_nor_get_page_size(struct spi_nor *nor)
  {
  	struct spi_mem_op op =
! 		CYPRESS_NOR_RD_ANY_REG_OP(nor->params->addr_mode_nbytes,
  					  0, 0, nor->bouncebuf);
- 	struct spi_nor_flash_parameter *params = nor->params;
  	int ret;
  	u8 i;
  
--- 486,495 ----
   */
  static int cypress_nor_get_page_size(struct spi_nor *nor)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct spi_mem_op op =
! 		CYPRESS_NOR_RD_ANY_REG_OP(params->addr_mode_nbytes,
  					  0, 0, nor->bouncebuf);
  	int ret;
  	u8 i;
  
*************** static int cypress_nor_get_page_size(str
*** 531,563 ****
  
  static void cypress_nor_ecc_init(struct spi_nor *nor)
  {
  	/*
  	 * Programming is supported only in 16-byte ECC data unit granularity.
  	 * Byte-programming, bit-walking, or multiple program operations to the
  	 * same ECC data unit without an erase are not allowed.
  	 */
! 	nor->params->writesize = 16;
  	nor->flags |= SNOR_F_ECC;
  }
  
  static int
  s25fs256t_post_bfpt_fixup(struct spi_nor *nor,
  			  const struct sfdp_parameter_header *bfpt_header,
  			  const struct sfdp_bfpt *bfpt)
  {
  	struct spi_mem_op op;
  	int ret;
  
- 	/* Assign 4-byte address mode method that is not determined in BFPT */
- 	nor->params->set_4byte_addr_mode = cypress_nor_set_4byte_addr_mode;
- 
  	ret = cypress_nor_set_addr_mode_nbytes(nor);
  	if (ret)
  		return ret;
  
  	/* Read Architecture Configuration Register (ARCFN) */
  	op = (struct spi_mem_op)
! 		CYPRESS_NOR_RD_ANY_REG_OP(nor->params->addr_mode_nbytes,
  					  SPINOR_REG_CYPRESS_ARCFN, 1,
  					  nor->bouncebuf);
  	ret = spi_nor_read_any_reg(nor, &op, nor->reg_proto);
--- 516,595 ----
  
  static void cypress_nor_ecc_init(struct spi_nor *nor)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
+ 
  	/*
  	 * Programming is supported only in 16-byte ECC data unit granularity.
  	 * Byte-programming, bit-walking, or multiple program operations to the
  	 * same ECC data unit without an erase are not allowed.
  	 */
! 	params->writesize = 16;
  	nor->flags |= SNOR_F_ECC;
  }
  
+ static int cypress_nor_disable_ecc(struct spi_nor *nor)
+ {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
+ 	struct spi_mem_op op;
+ 	int ret;
+ 
+ 	params->writesize = 1;
+ 
+ 	/*
+ 	 * In S28HS02GT with the default ECC configuration(2-bit error detection)
+ 	 * byte-programming( < 16bytes) is not allowed. Set the ECC configuration
+ 	 * to 1-bit error detection/correction to enable byte-programming.
+ 	 */
+ 	op = (struct spi_mem_op)
+ 		CYPRESS_NOR_RD_ANY_REG_OP(params->addr_mode_nbytes,
+ 					  params->vreg_offset[0] + SPINOR_REG_CYPRESS_CFR4,
+ 					  0, nor->bouncebuf);
+ 	ret = spi_nor_read_any_reg(nor, &op, nor->reg_proto);
+ 	if (ret)
+ 		return ret;
+ 
+ 	nor->bouncebuf[0] &= (u8)(~SPINOR_REG_CYPRESS_CFR4_BIT3);
+ 
+ 	op = (struct spi_mem_op)
+ 		CYPRESS_NOR_WR_ANY_REG_OP(params->addr_mode_nbytes,
+ 					  params->vreg_offset[0] + SPINOR_REG_CYPRESS_CFR4,
+ 					  1, nor->bouncebuf);
+ 	ret = spi_nor_write_any_volatile_reg(nor, &op, nor->reg_proto);
+ 	if (ret)
+ 		return ret;
+ 
+ 	op = (struct spi_mem_op)
+ 		CYPRESS_NOR_RD_ANY_REG_OP(params->addr_mode_nbytes,
+ 					  params->vreg_offset[0] + SPINOR_REG_CYPRESS_CFR4,
+ 					  0, nor->bouncebuf);
+ 	ret = spi_nor_read_any_reg(nor, &op, nor->reg_proto);
+ 	if (ret)
+ 		return ret;
+ 
+ 	if (nor->bouncebuf[0] & (u8)SPINOR_REG_CYPRESS_CFR4_BIT3) {
+ 		dev_err(nor->dev, "Failed to disable 2-bit ECC detection.\n");
+ 		return -EOPNOTSUPP;
+ 	}
+ 
+ 	return 0;
+ }
+ 
  static int
  s25fs256t_post_bfpt_fixup(struct spi_nor *nor,
  			  const struct sfdp_parameter_header *bfpt_header,
  			  const struct sfdp_bfpt *bfpt)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct spi_mem_op op;
  	int ret;
  
  	ret = cypress_nor_set_addr_mode_nbytes(nor);
  	if (ret)
  		return ret;
  
  	/* Read Architecture Configuration Register (ARCFN) */
  	op = (struct spi_mem_op)
! 		CYPRESS_NOR_RD_ANY_REG_OP(params->addr_mode_nbytes,
  					  SPINOR_REG_CYPRESS_ARCFN, 1,
  					  nor->bouncebuf);
  	ret = spi_nor_read_any_reg(nor, &op, nor->reg_proto);
*************** s25fs256t_post_bfpt_fixup(struct spi_nor
*** 573,579 ****
  
  static int s25fs256t_post_sfdp_fixup(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = nor->params;
  
  	/*
  	 * S25FS256T does not define the SCCR map, but we would like to use the
--- 605,611 ----
  
  static int s25fs256t_post_sfdp_fixup(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  
  	/*
  	 * S25FS256T does not define the SCCR map, but we would like to use the
*************** s25hx_t_post_bfpt_fixup(struct spi_nor *
*** 615,637 ****
  			const struct sfdp_bfpt *bfpt)
  {
  	int ret;
! 
! 	/* Assign 4-byte address mode method that is not determined in BFPT */
! 	nor->params->set_4byte_addr_mode = cypress_nor_set_4byte_addr_mode;
  
  	ret = cypress_nor_set_addr_mode_nbytes(nor);
  	if (ret)
  		return ret;
  
  	/* Replace Quad Enable with volatile version */
! 	nor->params->quad_enable = cypress_nor_quad_enable_volatile;
  
  	return 0;
  }
  
  static int s25hx_t_post_sfdp_fixup(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = nor->params;
  	struct spi_nor_erase_type *erase_type = params->erase_map.erase_type;
  	unsigned int i;
  
--- 647,667 ----
  			const struct sfdp_bfpt *bfpt)
  {
  	int ret;
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  
  	ret = cypress_nor_set_addr_mode_nbytes(nor);
  	if (ret)
  		return ret;
  
  	/* Replace Quad Enable with volatile version */
! 	params->quad_enable = cypress_nor_quad_enable_volatile;
  
  	return 0;
  }
  
  static int s25hx_t_post_sfdp_fixup(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct spi_nor_erase_type *erase_type = params->erase_map.erase_type;
  	unsigned int i;
  
*************** static int s25hx_t_post_sfdp_fixup(struc
*** 667,673 ****
  
  static int s25hx_t_late_init(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = nor->params;
  
  	/* Fast Read 4B requires mode cycles */
  	params->reads[SNOR_CMD_READ_FAST].num_mode_clocks = 8;
--- 697,703 ----
  
  static int s25hx_t_late_init(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  
  	/* Fast Read 4B requires mode cycles */
  	params->reads[SNOR_CMD_READ_FAST].num_mode_clocks = 8;
*************** static int cypress_nor_set_octal_dtr(str
*** 704,710 ****
  
  static int s28hx_t_post_sfdp_fixup(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = nor->params;
  
  	if (!params->n_dice || !params->vreg_offset) {
  		dev_err(nor->dev, "%s failed. The volatile register offset could not be retrieved from SFDP.\n",
--- 734,740 ----
  
  static int s28hx_t_post_sfdp_fixup(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  
  	if (!params->n_dice || !params->vreg_offset) {
  		dev_err(nor->dev, "%s failed. The volatile register offset could not be retrieved from SFDP.\n",
*************** static int s28hx_t_post_bfpt_fixup(struc
*** 748,762 ****
  				   const struct sfdp_parameter_header *bfpt_header,
  				   const struct sfdp_bfpt *bfpt)
  {
- 	/* Assign 4-byte address mode method that is not determined in BFPT */
- 	nor->params->set_4byte_addr_mode = cypress_nor_set_4byte_addr_mode;
- 
  	return cypress_nor_set_addr_mode_nbytes(nor);
  }
  
  static int s28hx_t_late_init(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = nor->params;
  
  	params->set_octal_dtr = cypress_nor_set_octal_dtr;
  	params->ready = cypress_nor_sr_ready_and_clear;
--- 778,789 ----
  				   const struct sfdp_parameter_header *bfpt_header,
  				   const struct sfdp_bfpt *bfpt)
  {
  	return cypress_nor_set_addr_mode_nbytes(nor);
  }
  
  static int s28hx_t_late_init(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  
  	params->set_octal_dtr = cypress_nor_set_octal_dtr;
  	params->ready = cypress_nor_sr_ready_and_clear;
*************** static int s28hx_t_late_init(struct spi_
*** 765,788 ****
  	return 0;
  }
  
  static const struct spi_nor_fixups s28hx_t_fixups = {
  	.post_sfdp = s28hx_t_post_sfdp_fixup,
  	.post_bfpt = s28hx_t_post_bfpt_fixup,
  	.late_init = s28hx_t_late_init,
  };
  
  static int
  s25fs_s_nor_post_bfpt_fixups(struct spi_nor *nor,
  			     const struct sfdp_parameter_header *bfpt_header,
  			     const struct sfdp_bfpt *bfpt)
  {
  	/*
  	 * The S25FS-S chip family reports 512-byte pages in BFPT but
  	 * in reality the write buffer still wraps at the safe default
  	 * of 256 bytes.  Overwrite the page size advertised by BFPT
  	 * to get the writes working.
  	 */
! 	nor->params->page_size = 256;
  
  	return 0;
  }
--- 792,835 ----
  	return 0;
  }
  
+ static int s28hs02gt_late_init(struct spi_nor *nor)
+ {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
+ 	int ret = 0;
+ 
+ 	params->set_octal_dtr = cypress_nor_set_octal_dtr;
+ 	params->ready = cypress_nor_sr_ready_and_clear;
+ 	ret = cypress_nor_disable_ecc(nor);
+ 
+ 	return ret;
+ }
+ 
  static const struct spi_nor_fixups s28hx_t_fixups = {
  	.post_sfdp = s28hx_t_post_sfdp_fixup,
  	.post_bfpt = s28hx_t_post_bfpt_fixup,
  	.late_init = s28hx_t_late_init,
  };
  
+ static const struct spi_nor_fixups s28hs02gt_fixups = {
+ 	.post_sfdp = s28hx_t_post_sfdp_fixup,
+ 	.post_bfpt = s28hx_t_post_bfpt_fixup,
+ 	.late_init = s28hs02gt_late_init,
+ };
+ 
  static int
  s25fs_s_nor_post_bfpt_fixups(struct spi_nor *nor,
  			     const struct sfdp_parameter_header *bfpt_header,
  			     const struct sfdp_bfpt *bfpt)
  {
+ 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
+ 
  	/*
  	 * The S25FS-S chip family reports 512-byte pages in BFPT but
  	 * in reality the write buffer still wraps at the safe default
  	 * of 256 bytes.  Overwrite the page size advertised by BFPT
  	 * to get the writes working.
  	 */
! 	params->page_size = 256;
  
  	return 0;
  }
*************** static const struct flash_info spansion_
*** 827,832 ****
--- 874,880 ----
  		.name = "s25fl256s0",
  		.size = SZ_32M,
  		.sector_size = SZ_256K,
+ 		.flags = SPI_NOR_HAS_LOCK,
  		.no_sfdp_flags = SPI_NOR_SKIP_SFDP | SPI_NOR_DUAL_READ | SPI_NOR_QUAD_READ,
  		.mfr_flags = USE_CLSR,
  	}, {
*************** static const struct flash_info spansion_
*** 840,845 ****
--- 888,894 ----
  		.id = SNOR_ID(0x01, 0x02, 0x19, 0x4d, 0x01, 0x80),
  		.name = "s25fl256s1",
  		.size = SZ_32M,
+ 		.flags = SPI_NOR_HAS_LOCK,
  		.no_sfdp_flags = SPI_NOR_DUAL_READ | SPI_NOR_QUAD_READ,
  		.mfr_flags = USE_CLSR,
  	}, {
*************** static const struct flash_info spansion_
*** 853,859 ****
  		.name = "s25fl512s",
  		.size = SZ_64M,
  		.sector_size = SZ_256K,
! 		.flags = SPI_NOR_HAS_LOCK,
  		.no_sfdp_flags = SPI_NOR_DUAL_READ | SPI_NOR_QUAD_READ,
  		.mfr_flags = USE_CLSR,
  	}, {
--- 902,908 ----
  		.name = "s25fl512s",
  		.size = SZ_64M,
  		.sector_size = SZ_256K,
! 		.flags = SPI_NOR_HAS_LOCK | SPI_NOR_HAS_TB,
  		.no_sfdp_flags = SPI_NOR_DUAL_READ | SPI_NOR_QUAD_READ,
  		.mfr_flags = USE_CLSR,
  	}, {
*************** static const struct flash_info spansion_
*** 878,883 ****
--- 927,933 ----
  		.name = "s25fl128s0",
  		.size = SZ_16M,
  		.sector_size = SZ_256K,
+ 		.flags = SPI_NOR_HAS_LOCK,
  		.no_sfdp_flags = SPI_NOR_DUAL_READ | SPI_NOR_QUAD_READ,
  		.mfr_flags = USE_CLSR,
  	}, {
*************** static const struct flash_info spansion_
*** 891,896 ****
--- 941,947 ----
  		.id = SNOR_ID(0x01, 0x20, 0x18, 0x4d, 0x01, 0x80),
  		.name = "s25fl128s1",
  		.size = SZ_16M,
+ 		.flags = SPI_NOR_HAS_LOCK,
  		.no_sfdp_flags = SPI_NOR_DUAL_READ | SPI_NOR_QUAD_READ,
  		.mfr_flags = USE_CLSR,
  	}, {
*************** static const struct flash_info spansion_
*** 935,952 ****
--- 986,1006 ----
  		.id = SNOR_ID(0x01, 0x60, 0x17),
  		.name = "s25fl064l",
  		.size = SZ_8M,
+ 		.flags = SPI_NOR_HAS_LOCK | SPI_NOR_HAS_TB,
  		.no_sfdp_flags = SECT_4K | SPI_NOR_DUAL_READ | SPI_NOR_QUAD_READ,
  		.fixup_flags = SPI_NOR_4B_OPCODES,
  	}, {
  		.id = SNOR_ID(0x01, 0x60, 0x18),
  		.name = "s25fl128l",
  		.size = SZ_16M,
+ 		.flags = SPI_NOR_HAS_LOCK | SPI_NOR_HAS_TB,
  		.no_sfdp_flags = SECT_4K | SPI_NOR_DUAL_READ | SPI_NOR_QUAD_READ,
  		.fixup_flags = SPI_NOR_4B_OPCODES,
  	}, {
  		.id = SNOR_ID(0x01, 0x60, 0x19),
  		.name = "s25fl256l",
  		.size = SZ_32M,
+ 		.flags = SPI_NOR_HAS_LOCK | SPI_NOR_HAS_TB,
  		.no_sfdp_flags = SECT_4K | SPI_NOR_DUAL_READ | SPI_NOR_QUAD_READ,
  		.fixup_flags = SPI_NOR_4B_OPCODES,
  	}, {
*************** static const struct flash_info spansion_
*** 968,973 ****
--- 1022,1028 ----
  	}, {
  		.id = SNOR_ID(0x34, 0x2a, 0x1c, 0x0f, 0x00, 0x90),
  		.name = "s25hl02gt",
+ 		.flags = NO_CHIP_ERASE,
  		.mfr_flags = USE_CLPEF,
  		.fixups = &s25hx_t_fixups
  	}, {
*************** static const struct flash_info spansion_
*** 988,993 ****
--- 1043,1049 ----
  	}, {
  		.id = SNOR_ID(0x34, 0x2b, 0x1c, 0x0f, 0x00, 0x90),
  		.name = "s25hs02gt",
+ 		.flags = NO_CHIP_ERASE,
  		.mfr_flags = USE_CLPEF,
  		.fixups = &s25hx_t_fixups
  	}, {
*************** static const struct flash_info spansion_
*** 1018,1024 ****
  		.id = SNOR_ID(0x34, 0x5b, 0x1c),
  		.name = "s28hs02gt",
  		.mfr_flags = USE_CLPEF,
! 		.fixups = &s28hx_t_fixups,
  	}, {
  		.id = SNOR_ID(0xef, 0x40, 0x13),
  		.name = "s25fl004k",
--- 1074,1081 ----
  		.id = SNOR_ID(0x34, 0x5b, 0x1c),
  		.name = "s28hs02gt",
  		.mfr_flags = USE_CLPEF,
! 		.flags = SPI_NOR_HAS_LOCK | SPI_NOR_HAS_TB,
! 		.fixups = &s28hs02gt_fixups,
  	}, {
  		.id = SNOR_ID(0xef, 0x40, 0x13),
  		.name = "s25fl004k",
*************** static int spansion_nor_sr_ready_and_cle
*** 1083,1089 ****
  
  static int spansion_nor_late_init(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = nor->params;
  	struct spansion_nor_params *priv_params;
  	u8 mfr_flags = nor->info->mfr_flags;
  
--- 1140,1146 ----
  
  static int spansion_nor_late_init(struct spi_nor *nor)
  {
! 	struct spi_nor_flash_parameter *params = spi_nor_get_params(nor, 0);
  	struct spansion_nor_params *priv_params;
  	u8 mfr_flags = nor->info->mfr_flags;
  
```

###### Make 228_drivers-mtd.patch

```console
shell$ cd linux-6.12.120-xlnx-v2025.1
shell$ git checkout linux-6.12.120-xlnx-v2025.1-2
shell$ patch -p1 < ../patches/linux-6.12.117-xlnx-v2025.1/228_drivers-mtd.patch
patching file Documentation/devicetree/bindings/mtd/arasan,nand-controller.yaml
patching file drivers/mtd/spi-nor/atmel.c
patching file drivers/mtd/spi-nor/core.c
patching file drivers/mtd/spi-nor/core.h
patching file drivers/mtd/spi-nor/debugfs.c
patching file drivers/mtd/spi-nor/everspin.c
patching file drivers/mtd/spi-nor/gigadevice.c
patching file drivers/mtd/spi-nor/issi.c
patching file drivers/mtd/spi-nor/macronix.c
patching file drivers/mtd/spi-nor/micron-st.c
patching file drivers/mtd/spi-nor/otp.c
patching file drivers/mtd/spi-nor/sfdp.c
patching file drivers/mtd/spi-nor/spansion.c
Hunk #25 succeeded at 881 (offset -7 lines).
Hunk #26 succeeded at 895 (offset -7 lines).
Hunk #27 succeeded at 920 (offset -7 lines).
Hunk #28 succeeded at 934 (offset -7 lines).
Hunk #29 succeeded at 979 (offset -7 lines).
Hunk #30 succeeded at 1015 (offset -7 lines).
Hunk #31 succeeded at 1036 (offset -7 lines).
Hunk #32 succeeded at 1067 (offset -7 lines).
Hunk #33 succeeded at 1133 (offset -7 lines).
patching file drivers/mtd/spi-nor/sst.c
patching file drivers/mtd/spi-nor/swp.c
patching file drivers/mtd/spi-nor/winbond.c
patching file include/linux/mtd/spi-nor.h
```

```console
shell$ rm drivers/mtd/spi-nor/spansion.c.orig
shell$ git add --all
shell$ git commit -m '[patch] 228_drivers-mtd.patch'
shell$ git diff HEAD^ > ../patches/linux-6.12.120-xlnx-v2025.1/228_drivers-mtd.patch
```

##### 230_drivers-net-ethernet.patch

###### drivers/net/ethernet/xilinx/xilinx_axienet_main.c

```console
shell$ diff -p linux-6.12.117/drivers/net/ethernet/xilinx/xilinx_axienet_main.c linux-6.12.120/drivers/net/ethernet/xilinx/xilinx_axienet_main.c
*** linux-6.12.117/drivers/net/ethernet/xilinx/xilinx_axienet_main.c	2026-12-01 05:44:46.859597068 +0900
--- linux-6.12.120/drivers/net/ethernet/xilinx/xilinx_axienet_main.c	2026-12-02 03:25:16.352656540 +0900
*************** static dma_addr_t desc_get_phys_addr(str
*** 174,179 ****
--- 174,219 ----
  }
  
  /**
+  * axienet_free_tx_bufs - Release the buffers still held by the TX ring
+  * @lp:		Pointer to the axienet_local structure
+  *
+  * Unmap every descriptor whose mapping is still live, free any skb still
+  * attached, and clear the descriptor for reuse.  axienet_free_tx_chain()
+  * clears cntrl when it reclaims a descriptor, so a non-zero value means
+  * the mapping is live.  The DMA engine must be stopped.
+  */
+ static void axienet_free_tx_bufs(struct axienet_local *lp)
+ {
+ 	struct axidma_bd *cur_p;
+ 	u32 i;
+ 
+ 	for (i = 0; i < lp->tx_bd_num; i++) {
+ 		cur_p = &lp->tx_bd_v[i];
+ 		if (cur_p->cntrl) {
+ 			dma_addr_t addr = desc_get_phys_addr(lp, cur_p);
+ 
+ 			dma_unmap_single(lp->dev, addr,
+ 					 (cur_p->cntrl &
+ 					  XAXIDMA_BD_CTRL_LENGTH_MASK),
+ 					 DMA_TO_DEVICE);
+ 		}
+ 		/* not reclaimed by axienet_free_tx_chain(), so a drop */
+ 		if (cur_p->skb)
+ 			dev_kfree_skb_any(cur_p->skb);
+ 		cur_p->phys = 0;
+ 		cur_p->phys_msb = 0;
+ 		cur_p->cntrl = 0;
+ 		cur_p->status = 0;
+ 		cur_p->app0 = 0;
+ 		cur_p->app1 = 0;
+ 		cur_p->app2 = 0;
+ 		cur_p->app3 = 0;
+ 		cur_p->app4 = 0;
+ 		cur_p->skb = NULL;
+ 	}
+ }
+ 
+ /**
   * axienet_dma_bd_release - Release buffer descriptor rings
   * @ndev:	Pointer to the net_device structure
   *
*************** static void axienet_dma_bd_release(struc
*** 186,196 ****
  	int i;
  	struct axienet_local *lp = netdev_priv(ndev);
  
! 	/* If we end up here, tx_bd_v must have been DMA allocated. */
  	dma_free_coherent(lp->dev,
  			  sizeof(*lp->tx_bd_v) * lp->tx_bd_num,
  			  lp->tx_bd_v,
  			  lp->tx_bd_p);
  
  	if (!lp->rx_bd_v)
  		return;
--- 226,243 ----
  	int i;
  	struct axienet_local *lp = netdev_priv(ndev);
  
! 	/* tx_bd_v is NULL if axienet_dma_bd_init() did not get as far as
! 	 * allocating it, and is cleared below once the ring is freed;
! 	 * dma_free_coherent() accepts NULL.
! 	 */
! 	if (lp->tx_bd_v)
! 		axienet_free_tx_bufs(lp);
! 
  	dma_free_coherent(lp->dev,
  			  sizeof(*lp->tx_bd_v) * lp->tx_bd_num,
  			  lp->tx_bd_v,
  			  lp->tx_bd_p);
+ 	lp->tx_bd_v = NULL;
  
  	if (!lp->rx_bd_v)
  		return;
*************** static void axienet_dma_bd_release(struc
*** 198,210 ****
  	for (i = 0; i < lp->rx_bd_num; i++) {
  		dma_addr_t phys;
  
! 		/* A NULL skb means this descriptor has not been initialised
! 		 * at all.
  		 */
  		if (!lp->rx_bd_v[i].skb)
! 			break;
! 
! 		dev_kfree_skb(lp->rx_bd_v[i].skb);
  
  		/* For each descriptor, we programmed cntrl with the (non-zero)
  		 * descriptor size, after it had been successfully allocated.
--- 245,257 ----
  	for (i = 0; i < lp->rx_bd_num; i++) {
  		dma_addr_t phys;
  
! 		/* A NULL skb means the descriptor holds no buffer: it was
! 		 * never filled, or axienet_rx_poll() took its skb and could
! 		 * not refill it, having already unmapped the old buffer.
! 		 * Such slots can sit anywhere in a ring that has been running.
  		 */
  		if (!lp->rx_bd_v[i].skb)
! 			continue;
  
  		/* For each descriptor, we programmed cntrl with the (non-zero)
  		 * descriptor size, after it had been successfully allocated.
*************** static void axienet_dma_bd_release(struc
*** 215,226 ****
--- 262,276 ----
  			dma_unmap_single(lp->dev, phys,
  					 lp->max_frm_size, DMA_FROM_DEVICE);
  		}
+ 
+ 		dev_kfree_skb(lp->rx_bd_v[i].skb);
  	}
  
  	dma_free_coherent(lp->dev,
  			  sizeof(*lp->rx_bd_v) * lp->rx_bd_num,
  			  lp->rx_bd_v,
  			  lp->rx_bd_p);
+ 	lp->rx_bd_v = NULL;
  }
  
  /**
*************** static void axienet_dma_err_handler(stru
*** 2537,2565 ****
  
  	axienet_dma_stop(lp);
  
! 	for (i = 0; i < lp->tx_bd_num; i++) {
! 		cur_p = &lp->tx_bd_v[i];
! 		if (cur_p->cntrl) {
! 			dma_addr_t addr = desc_get_phys_addr(lp, cur_p);
! 
! 			dma_unmap_single(lp->dev, addr,
! 					 (cur_p->cntrl &
! 					  XAXIDMA_BD_CTRL_LENGTH_MASK),
! 					 DMA_TO_DEVICE);
! 		}
! 		if (cur_p->skb)
! 			dev_kfree_skb_irq(cur_p->skb);
! 		cur_p->phys = 0;
! 		cur_p->phys_msb = 0;
! 		cur_p->cntrl = 0;
! 		cur_p->status = 0;
! 		cur_p->app0 = 0;
! 		cur_p->app1 = 0;
! 		cur_p->app2 = 0;
! 		cur_p->app3 = 0;
! 		cur_p->app4 = 0;
! 		cur_p->skb = NULL;
! 	}
  
  	for (i = 0; i < lp->rx_bd_num; i++) {
  		cur_p = &lp->rx_bd_v[i];
--- 2587,2593 ----
  
  	axienet_dma_stop(lp);
  
! 	axienet_free_tx_bufs(lp);
  
  	for (i = 0; i < lp->rx_bd_num; i++) {
  		cur_p = &lp->rx_bd_v[i];
```

###### Make 230_drivers-net-ethernet.patch

```console
shell$ cd linux-6.12.120-xlnx-v2025.1
shell$ git checkout linux-6.12.120-xlnx-v2025.1-2
shell$ patch -p1 < ../patches/linux-6.12.117-xlnx-v2025.1/230_drivers-net-ethernet.patch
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
Hunk #4 succeeded at 169 with fuzz 1.
Hunk #5 FAILED at 234.
Hunk #6 succeeded at 331 (offset 50 lines).
Hunk #7 succeeded at 350 (offset 50 lines).
Hunk #8 succeeded at 410 (offset 50 lines).
Hunk #9 succeeded at 442 (offset 50 lines).
Hunk #10 succeeded at 452 (offset 50 lines).
Hunk #11 succeeded at 498 (offset 50 lines).
Hunk #12 succeeded at 628 (offset 50 lines).
Hunk #13 succeeded at 987 (offset 50 lines).
Hunk #14 succeeded at 1033 (offset 50 lines).
Hunk #15 succeeded at 1074 (offset 50 lines).
Hunk #16 succeeded at 1089 (offset 50 lines).
Hunk #17 succeeded at 1138 (offset 50 lines).
Hunk #18 succeeded at 1483 (offset 50 lines).
Hunk #19 succeeded at 1507 (offset 50 lines).
Hunk #20 succeeded at 1518 (offset 50 lines).
Hunk #21 succeeded at 1681 (offset 50 lines).
Hunk #22 succeeded at 1713 (offset 50 lines).
Hunk #23 succeeded at 2029 (offset 50 lines).
Hunk #24 succeeded at 2224 (offset 50 lines).
Hunk #25 succeeded at 2289 (offset 50 lines).
Hunk #26 succeeded at 2521 (offset 50 lines).
Hunk #27 succeeded at 2652 (offset 50 lines).
Hunk #28 succeeded at 2723 (offset 50 lines).
Hunk #29 succeeded at 2794 (offset 50 lines).
Hunk #30 succeeded at 2855 (offset 50 lines).
Hunk #31 succeeded at 2867 (offset 50 lines).
Hunk #32 succeeded at 3024 (offset 50 lines).
Hunk #33 succeeded at 3035 (offset 50 lines).
Hunk #34 succeeded at 3057 (offset 50 lines).
Hunk #35 succeeded at 3121 (offset 50 lines).
Hunk #36 succeeded at 3169 (offset 50 lines).
Hunk #37 succeeded at 3192 (offset 50 lines).
Hunk #38 succeeded at 3351 (offset 50 lines).
Hunk #39 succeeded at 3377 (offset 50 lines).
Hunk #40 succeeded at 3437 (offset 50 lines).
Hunk #41 succeeded at 3536 (offset 50 lines).
Hunk #42 succeeded at 3604 (offset 50 lines).
Hunk #43 succeeded at 3626 (offset 50 lines).
Hunk #44 succeeded at 3651 (offset 50 lines).
Hunk #45 succeeded at 3727 (offset 50 lines).
Hunk #46 succeeded at 3739 (offset 50 lines).
Hunk #47 succeeded at 3757 (offset 50 lines).
Hunk #48 succeeded at 3801 (offset 50 lines).
Hunk #49 succeeded at 3831 (offset 50 lines).
Hunk #50 succeeded at 3992 (offset 50 lines).
Hunk #51 succeeded at 4126 (offset 50 lines).
Hunk #52 succeeded at 4383 (offset 50 lines).
Hunk #53 succeeded at 4399 (offset 50 lines).
Hunk #54 succeeded at 4470 (offset 50 lines).
Hunk #55 succeeded at 4499 (offset 50 lines).
Hunk #56 succeeded at 4525 (offset 50 lines).
Hunk #57 FAILED at 4525.
Hunk #58 succeeded at 4658 (offset 28 lines).
Hunk #59 succeeded at 4701 (offset 28 lines).
Hunk #60 succeeded at 4713 (offset 28 lines).
Hunk #61 succeeded at 4752 (offset 28 lines).
Hunk #62 succeeded at 4811 (offset 28 lines).
Hunk #63 succeeded at 5098 (offset 28 lines).
Hunk #64 succeeded at 5224 (offset 28 lines).
Hunk #65 succeeded at 5239 (offset 28 lines).
Hunk #66 succeeded at 5293 (offset 28 lines).
Hunk #67 succeeded at 5408 (offset 28 lines).
Hunk #68 succeeded at 5435 (offset 28 lines).
Hunk #69 succeeded at 5452 (offset 28 lines).
Hunk #70 succeeded at 5471 (offset 28 lines).
2 out of 70 hunks FAILED -- saving rejects to file drivers/net/ethernet/xilinx/xilinx_axienet_main.c.rej
patching file drivers/net/ethernet/xilinx/xilinx_axienet_mcdma.c
patching file drivers/net/ethernet/xilinx/xilinx_emaclite.c
```

```console
shell$ rm drivers/net/ethernet/xilinx/xilinx_axienet_main.c.orig
shell$ rm drivers/net/ethernet/xilinx/xilinx_axienet_main.c.rej
shell$ cp ../linux-6.12.117-xlnx-v2025.1/drivers/net/ethernet/xilinx/xilinx_axienet_main.c drivers/net/ethernet/xilinx/xilinx_axienet_main.c
shell$ git add --all
shell$ git commit -m '[patch] 230_drivers-net-ethernet.patch'
shell$ git diff HEAD^ > ../patches/linux-6.12.120-xlnx-v2025.1/230_drivers-net-ethernet.patch
```

##### 231_drivers-net-phy.patch

###### drivers/net/phy/Kconfig

```console
shell$ diff -p linux-6.12.117/drivers/net/phy/Kconfig linux-6.12.120/drivers/net/phy/Kconfig
*** linux-6.12.117/drivers/net/phy/Kconfig	2026-12-01 05:44:46.875597223 +0900
--- linux-6.12.120/drivers/net/phy/Kconfig	2026-12-02 03:25:16.368952138 +0900
*************** config QSEMI_PHY
*** 343,352 ****
  	help
  	  Currently supports the qs6612
  
! config REALTEK_PHY
! 	tristate "Realtek PHYs"
! 	help
! 	  Supports the Realtek 821x PHY.
  
  config RENESAS_PHY
  	tristate "Renesas PHYs"
--- 343,349 ----
  	help
  	  Currently supports the qs6612
  
! source "drivers/net/phy/realtek/Kconfig"
  
  config RENESAS_PHY
  	tristate "Renesas PHYs"
```

###### Make 231_drivers-net-phy.patch

```console
shell$ cd linux-6.12.120-xlnx-v2025.1
shell$ git checkout linux-6.12.120-xlnx-v2025.1-2
shell$ patch -p1 < ../patches/linux-6.12.117-xlnx-v2025.1/231_drivers-net-phy.patch
patching file Documentation/devicetree/bindings/net/xilinx-phy.txt
patching file drivers/net/phy/Kconfig
Hunk #1 succeeded at 423 (offset -3 lines).
patching file drivers/net/phy/Makefile
patching file drivers/net/phy/phy-core.c
patching file drivers/net/phy/phylink.c
patching file drivers/net/phy/xilinx_phy.c
patching file include/linux/phy.h
patching file include/linux/xilinx_phy.h
```

```console
shell$ rm drivers/net/phy/Kconfig.orig
shell$ git add --all
shell$ git commit -m '[patch] 231_drivers-net-phy.patch'
shell$ git diff HEAD^ > ../patches/linux-6.12.120-xlnx-v2025.1/231_drivers-net-phy.patch
```

##### 242_drivers-remoteproc.patch

###### drivers/remoteproc/xlnx_r5_remoteproc.c

```console
shell$ diff -p linux-6.12.117/drivers/remoteproc/xlnx_r5_remoteproc.c linux-6.12.120/drivers/remoteproc/xlnx_r5_remoteproc.c
*** linux-6.12.117/drivers/remoteproc/xlnx_r5_remoteproc.c	2026-12-01 05:44:47.231600611 +0900
--- linux-6.12.120/drivers/remoteproc/xlnx_r5_remoteproc.c	2026-12-02 03:25:16.703011896 +0900
*************** static struct mbox_info *zynqmp_r5_setup
*** 271,276 ****
--- 271,278 ----
  	if (!ipi)
  		return NULL;
  
+ 	INIT_WORK(&ipi->mbox_work, handle_event_notified);
+ 
  	mbox_cl = &ipi->mbox_cl;
  	mbox_cl->rx_callback = zynqmp_r5_mb_rx_cb;
  	mbox_cl->tx_block = false;
*************** static struct mbox_info *zynqmp_r5_setup
*** 282,287 ****
--- 284,290 ----
  	ipi->tx_chan = mbox_request_channel_byname(mbox_cl, "tx");
  	if (IS_ERR(ipi->tx_chan)) {
  		ipi->tx_chan = NULL;
+ 		cancel_work_sync(&ipi->mbox_work);
  		kfree(ipi);
  		dev_warn(cdev, "mbox tx channel request failed\n");
  		return NULL;
*************** static struct mbox_info *zynqmp_r5_setup
*** 292,304 ****
  		mbox_free_channel(ipi->tx_chan);
  		ipi->rx_chan = NULL;
  		ipi->tx_chan = NULL;
  		kfree(ipi);
  		dev_warn(cdev, "mbox rx channel request failed\n");
  		return NULL;
  	}
  
- 	INIT_WORK(&ipi->mbox_work, handle_event_notified);
- 
  	return ipi;
  }
  
--- 295,306 ----
  		mbox_free_channel(ipi->tx_chan);
  		ipi->rx_chan = NULL;
  		ipi->tx_chan = NULL;
+ 		cancel_work_sync(&ipi->mbox_work);
  		kfree(ipi);
  		dev_warn(cdev, "mbox rx channel request failed\n");
  		return NULL;
  	}
  
  	return ipi;
  }
  
*************** static void zynqmp_r5_free_mbox(struct m
*** 317,322 ****
--- 319,326 ----
  		ipi->rx_chan = NULL;
  	}
  
+ 	cancel_work_sync(&ipi->mbox_work);
+ 
  	kfree(ipi);
  }
  
```

```console
shell$ diff -p linux-6.12.117/drivers/remoteproc/xlnx_r5_remoteproc.c linux-6.12.117-xlnx-v2025.1/drivers/remoteproc/xlnx_r5_remoteproc.c
*** linux-6.12.117/drivers/remoteproc/xlnx_r5_remoteproc.c	2026-12-01 05:44:47.231600611 +0900
--- linux-6.12.117-xlnx-v2025.1/drivers/remoteproc/xlnx_r5_remoteproc.c	2026-12-02 03:23:16.286494307 +0900
*************** static struct mbox_info *zynqmp_r5_setup
*** 267,272 ****
--- 267,275 ----
  	struct mbox_client *mbox_cl;
  	struct mbox_info *ipi;
  
+ 	if (!of_property_present(dev_of_node(cdev), "mbox-names"))
+ 		return NULL;
+ 
  	ipi = kzalloc(sizeof(*ipi), GFP_KERNEL);
  	if (!ipi)
  		return NULL;
*************** static int zynqmp_r5_rproc_start(struct
*** 382,387 ****
--- 385,402 ----
  	dev_dbg(r5_core->dev, "RPU boot addr 0x%llx from %s.", rproc->bootaddr,
  		bootmem == PM_RPU_BOOTMEM_HIVEC ? "OCM" : "TCM");
  
+ 	/* Request node before starting RPU core if new version of API is supported */
+ 	if (zynqmp_pm_feature(PM_REQUEST_NODE) > 1) {
+ 		ret = zynqmp_pm_request_node(r5_core->pm_domain_id,
+ 					     ZYNQMP_PM_CAPABILITY_ACCESS, 0,
+ 					     ZYNQMP_PM_REQUEST_ACK_BLOCKING);
+ 		if (ret < 0) {
+ 			dev_err(r5_core->dev, "failed to request 0x%x",
+ 				r5_core->pm_domain_id);
+ 			return ret;
+ 		}
+ 	}
+ 
  	ret = zynqmp_pm_request_wake(r5_core->pm_domain_id, 1,
  				     bootmem, ZYNQMP_PM_REQUEST_ACK_NO);
  	if (ret)
*************** static int zynqmp_r5_rproc_stop(struct r
*** 403,412 ****
  	struct zynqmp_r5_core *r5_core = rproc->priv;
  	int ret;
  
  	ret = zynqmp_pm_force_pwrdwn(r5_core->pm_domain_id,
  				     ZYNQMP_PM_REQUEST_ACK_BLOCKING);
  	if (ret)
! 		dev_err(r5_core->dev, "failed to stop remoteproc RPU %d\n", ret);
  
  	return ret;
  }
--- 418,441 ----
  	struct zynqmp_r5_core *r5_core = rproc->priv;
  	int ret;
  
+ 	/* Use release node API to stop core if new version of API is supported */
+ 	if (zynqmp_pm_feature(PM_RELEASE_NODE) > 1) {
+ 		ret = zynqmp_pm_release_node(r5_core->pm_domain_id);
+ 		if (ret)
+ 			dev_err(r5_core->dev, "failed to stop remoteproc RPU %d\n", ret);
+ 		return ret;
+ 	}
+ 
+ 	if (zynqmp_pm_feature(PM_FORCE_POWERDOWN) < 1) {
+ 		dev_dbg(r5_core->dev, "EEMI interface %d not supported\n",
+ 			PM_FORCE_POWERDOWN);
+ 		return -EINVAL;
+ 	}
+ 
  	ret = zynqmp_pm_force_pwrdwn(r5_core->pm_domain_id,
  				     ZYNQMP_PM_REQUEST_ACK_BLOCKING);
  	if (ret)
! 		dev_err(r5_core->dev, "core force power down failed\n");
  
  	return ret;
  }
*************** static int zynqmp_r5_cluster_init(struct
*** 1341,1349 ****
  	if (core_count == 0) {
  		dev_err(dev, "Invalid number of r5 cores %d", core_count);
  		return -EINVAL;
- 	} else if (cluster_mode == SPLIT_MODE && core_count != 2) {
- 		dev_err(dev, "Invalid number of r5 cores for split mode\n");
- 		return -EINVAL;
  	} else if (cluster_mode == LOCKSTEP_MODE && core_count == 2) {
  		dev_warn(dev, "Only r5 core0 will be used\n");
  		core_count = 1;
--- 1370,1375 ----
```

###### Make 242_drivers-remoteproc.patch

```console
shell$ cd linux-6.12.120-xlnx-v2025.1
shell$ git checkout linux-6.12.120-xlnx-v2025.1-2
shell$ patch -p1 < ../patches/linux-6.12.117-xlnx-v2025.1/242_drivers-remoteproc.patch
patching file drivers/remoteproc/xlnx_r5_remoteproc.c
Hunk #2 succeeded at 389 (offset 4 lines).
Hunk #3 succeeded at 422 (offset 4 lines).
Hunk #4 succeeded at 1374 (offset 4 lines).
```

```console
shell$ rm drivers/remoteproc/xlnx_r5_remoteproc.c.orig
shell$ git add --all
shell$ git commit -m '[patch] 242_drivers-remoteproc.patch'
shell$ git diff HEAD^ > ../patches/linux-6.12.120-xlnx-v2025.1/242_drivers-remoteproc.patch
```

##### 251_drivers-ufs.patch

###### drivers/ufs/core/ufshcd.c

```console
shell$ diff -p linux-6.12.117/drivers/ufs/core/ufshcd.c linux-6.12.120/drivers/ufs/core/ufshcd.c
*** linux-6.12.117/drivers/ufs/core/ufshcd.c	2026-12-01 05:44:47.471605321 +0900
--- linux-6.12.120/drivers/ufs/core/ufshcd.c	2026-12-02 03:25:16.955593667 +0900
*************** static void ufshcd_clear_polled(struct u
*** 5654,5659 ****
--- 5654,5690 ----
  }
  
  /*
+  * Return a bitmask of the transfer requests cleared from
+  * @hba->outstanding_reqs.
+  */
+ static unsigned long __ufshcd_clear_outstanding_reqs(struct ufs_hba *hba,
+ 						     unsigned long mask,
+ 						     bool from_irq)
+ 	__must_hold(&hba->outstanding_lock)
+ {
+ 	unsigned long completed_reqs = mask & hba->outstanding_reqs;
+ 
+ 	if (from_irq) {
+ 		/* Do not complete polled requests from interrupt context. */
+ 		ufshcd_clear_polled(hba, &completed_reqs);
+ 	}
+ 	hba->outstanding_reqs &= ~completed_reqs;
+ 
+ 	return completed_reqs;
+ }
+ 
+ /*
+  * Return a bitmask of the transfer requests cleared from
+  * @hba->outstanding_reqs.
+  */
+ static unsigned long ufshcd_clear_outstanding_reqs(struct ufs_hba *hba,
+ 						   unsigned long mask)
+ {
+ 	guard(spinlock_irqsave)(&hba->outstanding_lock);
+ 	return __ufshcd_clear_outstanding_reqs(hba, mask, false);
+ }
+ 
+ /*
   * Return: > 0 if one or more commands have been completed or 0 if no
   * requests have been completed.
   */
*************** static int ufshcd_poll(struct Scsi_Host
*** 5663,5668 ****
--- 5694,5700 ----
  	unsigned long completed_reqs, flags;
  	u32 tr_doorbell;
  	struct ufs_hw_queue *hwq;
+ 	bool from_irq;
  
  	if (hba->mcq_enabled) {
  		hwq = &hba->uhq[queue_num];
*************** static int ufshcd_poll(struct Scsi_Host
*** 5672,5683 ****
  
  	spin_lock_irqsave(&hba->outstanding_lock, flags);
  	tr_doorbell = ufshcd_readl(hba, REG_UTP_TRANSFER_REQ_DOOR_BELL);
! 	completed_reqs = ~tr_doorbell & hba->outstanding_reqs;
! 	if (queue_num == UFSHCD_POLL_FROM_INTERRUPT_CONTEXT) {
! 		/* Do not complete polled requests from interrupt context. */
! 		ufshcd_clear_polled(hba, &completed_reqs);
! 	}
! 	hba->outstanding_reqs &= ~completed_reqs;
  	spin_unlock_irqrestore(&hba->outstanding_lock, flags);
  
  	if (completed_reqs)
--- 5704,5712 ----
  
  	spin_lock_irqsave(&hba->outstanding_lock, flags);
  	tr_doorbell = ufshcd_readl(hba, REG_UTP_TRANSFER_REQ_DOOR_BELL);
! 	from_irq = queue_num == UFSHCD_POLL_FROM_INTERRUPT_CONTEXT;
! 	completed_reqs = __ufshcd_clear_outstanding_reqs(hba, ~tr_doorbell,
! 							 from_irq);
  	spin_unlock_irqrestore(&hba->outstanding_lock, flags);
  
  	if (completed_reqs)
*************** static int ufshcd_abort(struct scsi_cmnd
*** 7662,7668 ****
  	struct ufshcd_lrb *lrbp = &hba->lrb[tag];
  	unsigned long flags;
  	int err = FAILED;
- 	bool outstanding;
  	u32 reg;
  
  	ufshcd_hold(hba);
--- 7691,7696 ----
*************** static int ufshcd_abort(struct scsi_cmnd
*** 7743,7753 ****
  	 * Clear the corresponding bit from outstanding_reqs since the command
  	 * has been aborted successfully.
  	 */
! 	spin_lock_irqsave(&hba->outstanding_lock, flags);
! 	outstanding = __test_and_clear_bit(tag, &hba->outstanding_reqs);
! 	spin_unlock_irqrestore(&hba->outstanding_lock, flags);
! 
! 	if (outstanding)
  		ufshcd_release_scsi_cmd(hba, lrbp);
  
  	err = SUCCESS;
--- 7771,7777 ----
  	 * Clear the corresponding bit from outstanding_reqs since the command
  	 * has been aborted successfully.
  	 */
! 	if (ufshcd_clear_outstanding_reqs(hba, BIT(tag)))
  		ufshcd_release_scsi_cmd(hba, lrbp);
  
  	err = SUCCESS;
```

###### Make 251_drivers-ufs.patch

```console
shell$ cd linux-6.12.120-xlnx-v2025.1
shell$ git checkout linux-6.12.120-xlnx-v2025.1-2
shell$ patch -p1 < ../patches/linux-6.12.117-xlnx-v2025.1/251_drivers-ufs.patch
patching file Documentation/devicetree/bindings/ufs/amd,versal2-ufs.yaml
patching file drivers/ufs/core/ufshcd-priv.h
patching file drivers/ufs/core/ufshcd.c
Hunk #1 succeeded at 7071 (offset 29 lines).
Hunk #2 succeeded at 8950 (offset 24 lines).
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
shell$ git diff HEAD^ > ../patches/linux-6.12.120-xlnx-v2025.1/251_drivers-ufs.patch
```

##### 262_drivers-usb-dwc3.patch

###### drivers/usb/dwc3/core.h

```console
shell$ diff -p linux-6.12.117/drivers/usb/dwc3/core.h linux-6.12.120/drivers/usb/dwc3/core.h
*** linux-6.12.117/drivers/usb/dwc3/core.h	2026-12-01 05:44:47.483605643 +0900
--- linux-6.12.120/drivers/usb/dwc3/core.h	2026-12-02 03:25:16.971889265 +0900
*************** struct dwc3_ep {
*** 771,776 ****
--- 771,777 ----
  #define DWC3_EP_TXFIFO_RESIZED		BIT(12)
  #define DWC3_EP_DELAY_STOP             BIT(13)
  #define DWC3_EP_RESOURCE_ALLOCATED	BIT(14)
+ #define DWC3_EP_PENDING_NOOP_START	BIT(15)
  
  	/* This last one is specific to EP0 */
  #define DWC3_EP0_DIR_IN			BIT(31)
*************** int dwc3_send_gadget_ep_cmd(struct dwc3_
*** 1662,1668 ****
  int dwc3_send_gadget_generic_command(struct dwc3 *dwc, unsigned int cmd,
  		u32 param);
  void dwc3_gadget_clear_tx_fifos(struct dwc3 *dwc);
! void dwc3_remove_requests(struct dwc3 *dwc, struct dwc3_ep *dep, int status);
  #else
  static inline int dwc3_gadget_init(struct dwc3 *dwc)
  { return 0; }
--- 1663,1670 ----
  int dwc3_send_gadget_generic_command(struct dwc3 *dwc, unsigned int cmd,
  		u32 param);
  void dwc3_gadget_clear_tx_fifos(struct dwc3 *dwc);
! void dwc3_remove_requests(struct dwc3 *dwc, struct dwc3_ep *dep, int status,
! 			  bool interrupt);
  #else
  static inline int dwc3_gadget_init(struct dwc3 *dwc)
  { return 0; }
```

###### drivers/usb/dwc3/dwc3-xilinx.c

```console
shell$ diff -p linux-6.12.117/drivers/usb/dwc3/dwc3-xilinx.c linux-6.12.120/drivers/usb/dwc3/dwc3-xilinx.c
*** linux-6.12.117/drivers/usb/dwc3/dwc3-xilinx.c	2026-12-01 05:44:47.487605749 +0900
--- linux-6.12.120/drivers/usb/dwc3/dwc3-xilinx.c	2026-12-02 03:25:16.971889265 +0900
*************** static int __maybe_unused dwc3_xlnx_runt
*** 384,396 ****
  static int __maybe_unused dwc3_xlnx_suspend(struct device *dev)
  {
  	struct dwc3_xlnx *priv_data = dev_get_drvdata(dev);
  
! 	phy_exit(priv_data->usb3_phy);
  
  	/* Disable the clocks */
  	clk_bulk_disable(priv_data->num_clocks, priv_data->clks);
  
  	return 0;
  }
  
  static int __maybe_unused dwc3_xlnx_resume(struct device *dev)
--- 384,409 ----
  static int __maybe_unused dwc3_xlnx_suspend(struct device *dev)
  {
  	struct dwc3_xlnx *priv_data = dev_get_drvdata(dev);
+ 	int ret;
+ 
+ 	ret = phy_power_off(priv_data->usb3_phy);
+ 	if (ret < 0)
+ 		return ret;
  
! 	ret = phy_exit(priv_data->usb3_phy);
! 	if (ret < 0)
! 		goto err_phy_power_on;
  
  	/* Disable the clocks */
  	clk_bulk_disable(priv_data->num_clocks, priv_data->clks);
  
  	return 0;
+ 
+ err_phy_power_on:
+ 	if (phy_power_on(priv_data->usb3_phy))
+ 		dev_err(dev, "failed to restore PHY power after suspend error\n");
+ 
+ 	return ret;
  }
  
  static int __maybe_unused dwc3_xlnx_resume(struct device *dev)
*************** static int __maybe_unused dwc3_xlnx_resu
*** 404,418 ****
  
  	ret = phy_init(priv_data->usb3_phy);
  	if (ret < 0)
! 		return ret;
  
  	ret = phy_power_on(priv_data->usb3_phy);
  	if (ret < 0) {
  		phy_exit(priv_data->usb3_phy);
! 		return ret;
  	}
  
  	return 0;
  }
  
  static const struct dev_pm_ops dwc3_xlnx_dev_pm_ops = {
--- 417,436 ----
  
  	ret = phy_init(priv_data->usb3_phy);
  	if (ret < 0)
! 		goto err_clk_disable;
  
  	ret = phy_power_on(priv_data->usb3_phy);
  	if (ret < 0) {
  		phy_exit(priv_data->usb3_phy);
! 		goto err_clk_disable;
  	}
  
  	return 0;
+ 
+ err_clk_disable:
+ 	clk_bulk_disable(priv_data->num_clocks, priv_data->clks);
+ 
+ 	return ret;
  }
  
  static const struct dev_pm_ops dwc3_xlnx_dev_pm_ops = {
```

###### drivers/usb/dwc3/ep0.c

```console
shell$ diff -p linux-6.12.117/drivers/usb/dwc3/ep0.c linux-6.12.120/drivers/usb/dwc3/ep0.c
*** linux-6.12.117/drivers/usb/dwc3/ep0.c	2026-12-01 05:44:47.487605749 +0900
--- linux-6.12.120/drivers/usb/dwc3/ep0.c	2026-12-02 03:25:16.971889265 +0900
*************** void dwc3_ep0_out_start(struct dwc3 *dwc
*** 315,321 ****
  		if (dwc->connected)
  			dwc3_stop_active_transfer(dwc3_ep, false, true);
  		else
! 			dwc3_remove_requests(dwc, dwc3_ep, -ESHUTDOWN);
  	}
  }
  
--- 315,321 ----
  		if (dwc->connected)
  			dwc3_stop_active_transfer(dwc3_ep, false, true);
  		else
! 			dwc3_remove_requests(dwc, dwc3_ep, -ESHUTDOWN, false);
  	}
  }
  
```

###### drivers/usb/dwc3/gadget.c

```console
shell$ diff -p linux-6.12.117/drivers/usb/dwc3/gadget.c linux-6.12.120/drivers/usb/dwc3/gadget.c
*** linux-6.12.117/drivers/usb/dwc3/gadget.c	2026-12-01 05:44:47.487605749 +0900
--- linux-6.12.120/drivers/usb/dwc3/gadget.c	2026-12-02 03:25:16.971889265 +0900
*************** static int dwc3_gadget_resize_tx_fifos(s
*** 891,896 ****
--- 891,944 ----
  	return 0;
  }
  
+ static int dwc3_gadget_ep_start_noop_transfer(struct dwc3_ep *dep)
+ {
+ 	struct dwc3_gadget_ep_cmd_params params;
+ 	struct dwc3		*dwc = dep->dwc;
+ 	struct dwc3_trb		*trb;
+ 	dma_addr_t		trb_dma;
+ 	u32			cmd;
+ 	int			ret;
+ 
+ 	memset(&params, 0, sizeof(params));
+ 	trb = &dep->trb_pool[0];
+ 	trb_dma = dwc3_trb_dma_offset(dep, trb);
+ 
+ 	params.param0 = upper_32_bits(trb_dma);
+ 	params.param1 = lower_32_bits(trb_dma);
+ 
+ 	cmd = DWC3_DEPCMD_STARTTRANSFER;
+ 
+ 	ret = dwc3_send_gadget_ep_cmd(dep, cmd, &params);
+ 	if (ret < 0)
+ 		return ret;
+ 
+ 	/*
+ 	 * For streams, at start, there maybe a race where the host primes the
+ 	 * endpoint before the function driver queues a request to initiate a
+ 	 * stream. In that case, the controller will not see the prime to
+ 	 * generate the ERDY and start stream. To workaround this, issue a
+ 	 * no-op TRB as normal, but end it immediately. As a result, when the
+ 	 * function driver queues the request, the next START_TRANSFER command
+ 	 * will cause the controller to generate an ERDY to initiate the
+ 	 * stream.
+ 	 */
+ 	dwc3_stop_active_transfer(dep, false, true);
+ 
+ 	/*
+ 	 * All stream eps will reinitiate stream on NoStream rejection.
+ 	 *
+ 	 * However, if the controller is capable of TXF_FLUSH_BYPASS, then IN
+ 	 * direction endpoints will automatically restart the stream without
+ 	 * the driver initiation.
+ 	 */
+ 	if (!dep->direction ||
+ 	    !(dwc->hwparams.hwparams9 & DWC3_GHWPARAMS9_DEV_TXF_FLUSH_BYPASS))
+ 		dep->flags |= DWC3_EP_FORCE_RESTART_STREAM;
+ 
+ 	return 0;
+ }
+ 
  /**
   * __dwc3_gadget_ep_enable - initializes a hw endpoint
   * @dep: endpoint to be initialized
*************** static int __dwc3_gadget_ep_enable(struc
*** 958,1011 ****
  	 * Issue StartTransfer here with no-op TRB so we can always rely on No
  	 * Response Update Transfer command.
  	 */
! 	if (usb_endpoint_xfer_bulk(desc) ||
! 			usb_endpoint_xfer_int(desc)) {
! 		struct dwc3_gadget_ep_cmd_params params;
! 		struct dwc3_trb	*trb;
! 		dma_addr_t trb_dma;
! 		u32 cmd;
! 
! 		memset(&params, 0, sizeof(params));
! 		trb = &dep->trb_pool[0];
! 		trb_dma = dwc3_trb_dma_offset(dep, trb);
! 
! 		params.param0 = upper_32_bits(trb_dma);
! 		params.param1 = lower_32_bits(trb_dma);
! 
! 		cmd = DWC3_DEPCMD_STARTTRANSFER;
! 
! 		ret = dwc3_send_gadget_ep_cmd(dep, cmd, &params);
! 		if (ret < 0)
! 			return ret;
! 
! 		if (dep->stream_capable) {
! 			/*
! 			 * For streams, at start, there maybe a race where the
! 			 * host primes the endpoint before the function driver
! 			 * queues a request to initiate a stream. In that case,
! 			 * the controller will not see the prime to generate the
! 			 * ERDY and start stream. To workaround this, issue a
! 			 * no-op TRB as normal, but end it immediately. As a
! 			 * result, when the function driver queues the request,
! 			 * the next START_TRANSFER command will cause the
! 			 * controller to generate an ERDY to initiate the
! 			 * stream.
! 			 */
! 			dwc3_stop_active_transfer(dep, false, true);
! 
! 			/*
! 			 * All stream eps will reinitiate stream on NoStream
! 			 * rejection.
! 			 *
! 			 * However, if the controller is capable of
! 			 * TXF_FLUSH_BYPASS, then IN direction endpoints will
! 			 * automatically restart the stream without the driver
! 			 * initiation.
! 			 */
! 			if (!dep->direction ||
! 			    !(dwc->hwparams.hwparams9 &
! 			      DWC3_GHWPARAMS9_DEV_TXF_FLUSH_BYPASS))
! 				dep->flags |= DWC3_EP_FORCE_RESTART_STREAM;
  		}
  	}
  
--- 1006,1019 ----
  	 * Issue StartTransfer here with no-op TRB so we can always rely on No
  	 * Response Update Transfer command.
  	 */
! 	if (dep->stream_capable) {
! 		if (dep->flags & (DWC3_EP_END_TRANSFER_PENDING |
! 				  DWC3_EP_DELAY_STOP)) {
! 			dep->flags |= DWC3_EP_PENDING_NOOP_START;
! 		} else {
! 			ret = dwc3_gadget_ep_start_noop_transfer(dep);
! 			if (ret < 0)
! 				return ret;
  		}
  	}
  
*************** out:
*** 1015,1030 ****
  	return 0;
  }
  
! void dwc3_remove_requests(struct dwc3 *dwc, struct dwc3_ep *dep, int status)
  {
  	struct dwc3_request		*req;
  
! 	dwc3_stop_active_transfer(dep, false, false);
  
  	/* If endxfer is delayed, avoid unmapping requests */
  	if (dep->flags & DWC3_EP_DELAY_STOP)
  		return;
  
  	/* - giveback all requests to gadget driver */
  	while (!list_empty(&dep->started_list)) {
  		req = next_request(&dep->started_list);
--- 1023,1043 ----
  	return 0;
  }
  
! void dwc3_remove_requests(struct dwc3 *dwc, struct dwc3_ep *dep, int status,
! 			  bool interrupt)
  {
  	struct dwc3_request		*req;
  
! 	dwc3_stop_active_transfer(dep, false, interrupt);
  
  	/* If endxfer is delayed, avoid unmapping requests */
  	if (dep->flags & DWC3_EP_DELAY_STOP)
  		return;
  
+ 	/* Give the controller time to stop accessing the request buffers */
+ 	if (dep->flags & DWC3_EP_END_TRANSFER_PENDING)
+ 		mdelay(1);
+ 
  	/* - giveback all requests to gadget driver */
  	while (!list_empty(&dep->started_list)) {
  		req = next_request(&dep->started_list);
*************** static int __dwc3_gadget_ep_disable(stru
*** 1071,1077 ****
  	reg &= ~DWC3_DALEPENA_EP(dep->number);
  	dwc3_writel(dwc->regs, DWC3_DALEPENA, reg);
  
! 	dwc3_remove_requests(dwc, dep, -ESHUTDOWN);
  
  	dep->stream_capable = false;
  	dep->type = 0;
--- 1084,1092 ----
  	reg &= ~DWC3_DALEPENA_EP(dep->number);
  	dwc3_writel(dwc->regs, DWC3_DALEPENA, reg);
  
! 	dep->flags &= ~DWC3_EP_ENABLED;
! 
! 	dwc3_remove_requests(dwc, dep, -ESHUTDOWN, true);
  
  	dep->stream_capable = false;
  	dep->type = 0;
*************** static int __dwc3_gadget_ep_disable(stru
*** 1083,1088 ****
--- 1098,1112 ----
  	 */
  	if (dep->flags & DWC3_EP_DELAY_STOP)
  		mask |= (DWC3_EP_DELAY_STOP | DWC3_EP_TRANSFER_STARTED);
+ 
+ 	/*
+ 	 * The End Transfer command is still in progress.  Do not clear the
+ 	 * flags, so that the ep is only rearmed once the command completes.
+ 	 */
+ 	if (dep->flags & DWC3_EP_END_TRANSFER_PENDING)
+ 		mask |= (DWC3_EP_END_TRANSFER_PENDING |
+ 			 DWC3_EP_TRANSFER_STARTED);
+ 
  	dep->flags &= mask;
  
  	/* Clear out the ep descriptors for non-ep0 */
*************** static int __dwc3_gadget_get_frame(struc
*** 1740,1745 ****
--- 1764,1771 ----
  	return DWC3_DSTS_SOFFN(reg);
  }
  
+ static void dwc3_schedule_err_recovery(struct dwc3 *dwc);
+ 
  /**
   * __dwc3_stop_active_transfer - stop the current active transfer
   * @dep: isoc endpoint
*************** static int __dwc3_stop_active_transfer(s
*** 1783,1793 ****
  		dev_err_ratelimited(dep->dwc->dev,
  				"end transfer failed: %d\n", ret);
  
  	dep->resource_index = 0;
  
! 	if (!interrupt)
  		dep->flags &= ~DWC3_EP_TRANSFER_STARTED;
! 	else if (!ret)
  		dep->flags |= DWC3_EP_END_TRANSFER_PENDING;
  
  	dep->flags &= ~DWC3_EP_DELAY_STOP;
--- 1809,1822 ----
  		dev_err_ratelimited(dep->dwc->dev,
  				"end transfer failed: %d\n", ret);
  
+ 	if (ret == -ETIMEDOUT && dep->dwc->err_state == DWC3_ERR_NONE)
+ 		dwc3_schedule_err_recovery(dep->dwc);
+ 
  	dep->resource_index = 0;
  
! 	if (!interrupt || (ret && ret != -ETIMEDOUT))
  		dep->flags &= ~DWC3_EP_TRANSFER_STARTED;
! 	else
  		dep->flags |= DWC3_EP_END_TRANSFER_PENDING;
  
  	dep->flags &= ~DWC3_EP_DELAY_STOP;
*************** static int __dwc3_gadget_ep_queue(struct
*** 1979,1985 ****
  {
  	struct dwc3		*dwc = dep->dwc;
  
! 	if (!dep->endpoint.desc || !dwc->pullups_connected || !dwc->connected) {
  		dev_dbg(dwc->dev, "%s: can't queue to disabled endpoint\n",
  				dep->name);
  		return -ESHUTDOWN;
--- 2008,2015 ----
  {
  	struct dwc3		*dwc = dep->dwc;
  
! 	if (!(dep->flags & DWC3_EP_ENABLED) || !dep->endpoint.desc ||
! 	    !dwc->pullups_connected || !dwc->connected) {
  		dev_dbg(dwc->dev, "%s: can't queue to disabled endpoint\n",
  				dep->name);
  		return -ESHUTDOWN;
*************** static void dwc3_stop_active_transfers(s
*** 2536,2542 ****
  		if (!dep)
  			continue;
  
! 		dwc3_remove_requests(dwc, dep, -ESHUTDOWN);
  	}
  }
  
--- 2566,2572 ----
  		if (!dep)
  			continue;
  
! 		dwc3_remove_requests(dwc, dep, -ESHUTDOWN, false);
  	}
  }
  
*************** static int __dwc3_gadget_start(struct dw
*** 2933,2938 ****
--- 2963,2969 ----
  {
  	struct dwc3_ep		*dep;
  	int			ret = 0;
+ 	u32			epnum;
  	u32			reg;
  
  	/*
*************** static int __dwc3_gadget_start(struct dw
*** 2990,2995 ****
--- 3021,3035 ----
  		return ret;
  	}
  
+ 	for (epnum = 2; epnum < dwc->num_eps; epnum++) {
+ 		dep = dwc->eps[epnum];
+ 		if (!dep)
+ 			continue;
+ 
+ 		dep->flags &= (DWC3_EP_TXFIFO_RESIZED |
+ 			       DWC3_EP_RESOURCE_ALLOCATED);
+ 	}
+ 
  	dep = dwc->eps[0];
  	dep->flags = 0;
  	ret = __dwc3_gadget_ep_enable(dep, DWC3_DEPCFG_ACTION_INIT);
*************** static void dwc3_gadget_endpoint_command
*** 3834,3839 ****
--- 3874,3880 ----
  	if (dep->stream_capable)
  		dep->flags |= DWC3_EP_IGNORE_NEXT_NOSTREAM;
  
+ 	dep->flags &= ~DWC3_EP_DELAY_STOP;
  	dep->flags &= ~DWC3_EP_END_TRANSFER_PENDING;
  	dep->flags &= ~DWC3_EP_TRANSFER_STARTED;
  	dwc3_gadget_ep_cleanup_cancelled_requests(dep);
*************** static void dwc3_gadget_endpoint_command
*** 3856,3862 ****
--- 3897,3912 ----
  			dwc3_ep0_send_delayed_status(dwc);
  	}
  
+ 	if (dep->flags & DWC3_EP_PENDING_NOOP_START) {
+ 		dep->flags &= ~DWC3_EP_PENDING_NOOP_START;
+ 
+ 		if (!(dep->flags & DWC3_EP_DELAY_START) &&
+ 		    (dep->flags & DWC3_EP_ENABLED))
+ 			dwc3_gadget_ep_start_noop_transfer(dep);
+ 	}
+ 
  	if ((dep->flags & DWC3_EP_DELAY_START) &&
+ 	    (dep->flags & DWC3_EP_ENABLED) &&
  	    !usb_endpoint_xfer_isoc(dep->endpoint.desc))
  		__dwc3_gadget_kick_transfer(dep);
  
```

###### Make 262_drivers-usb-dwc3.patch

```console
shell$ cd linux-6.12.120-xlnx-v2025.1
shell$ git checkout linux-6.12.120-xlnx-v2025.1-2
shell$ patch -p1 < ../patches/linux-6.12.117-xlnx-v2025.1/262_drivers-usb-dwc3.patch
patching file Documentation/devicetree/bindings/usb/dwc3-xilinx.yaml
patching file Documentation/devicetree/bindings/usb/snps,dwc3.yaml
patching file drivers/usb/dwc3/Kconfig
patching file drivers/usb/dwc3/Makefile
patching file drivers/usb/dwc3/core.c
patching file drivers/usb/dwc3/core.h
Hunk #7 succeeded at 1031 (offset 1 line).
Hunk #8 succeeded at 1060 (offset 1 line).
Hunk #9 succeeded at 1083 (offset 1 line).
Hunk #10 succeeded at 1134 (offset 1 line).
Hunk #11 succeeded at 1152 (offset 1 line).
Hunk #12 succeeded at 1193 (offset 1 line).
Hunk #13 succeeded at 1212 (offset 1 line).
Hunk #14 succeeded at 1229 (offset 1 line).
Hunk #15 succeeded at 1289 (offset 1 line).
Hunk #16 succeeded at 1304 (offset 1 line).
Hunk #17 succeeded at 1386 (offset 1 line).
Hunk #18 succeeded at 1412 (offset 1 line).
Hunk #19 succeeded at 1427 (offset 1 line).
Hunk #20 succeeded at 1453 (offset 1 line).
Hunk #21 succeeded at 1471 (offset 1 line).
Hunk #22 succeeded at 1646 (offset 1 line).
Hunk #23 succeeded at 1694 (offset 1 line).
Hunk #24 FAILED at 1722.
Hunk #25 succeeded at 1745 (offset 2 lines).
Hunk #26 succeeded at 1771 (offset 2 lines).
Hunk #27 succeeded at 1803 (offset 2 lines).
1 out of 27 hunks FAILED -- saving rejects to file drivers/usb/dwc3/core.h.rej
patching file drivers/usb/dwc3/debugfs.c
patching file drivers/usb/dwc3/dwc3-xilinx.c
Hunk #16 FAILED at 906.
Hunk #17 succeeded at 932 (offset 13 lines).
1 out of 17 hunks FAILED -- saving rejects to file drivers/usb/dwc3/dwc3-xilinx.c.rej
patching file drivers/usb/dwc3/ep0.c
Hunk #3 FAILED at 299.
1 out of 9 hunks FAILED -- saving rejects to file drivers/usb/dwc3/ep0.c.rej
patching file drivers/usb/dwc3/gadget.c
Hunk #3 succeeded at 947 (offset 48 lines).
Hunk #4 succeeded at 955 (offset 48 lines).
Hunk #5 succeeded at 971 (offset 48 lines).
Hunk #6 succeeded at 992 (offset 48 lines).
Hunk #7 FAILED at 966.
Hunk #8 FAILED at 999.
Hunk #9 FAILED at 1027.
Hunk #10 succeeded at 1076 (offset 13 lines).
Hunk #11 succeeded at 1689 (offset 24 lines).
Hunk #12 succeeded at 1745 (offset 24 lines).
Hunk #13 succeeded at 1778 (offset 26 lines).
Hunk #14 succeeded at 1791 (offset 26 lines).
Hunk #15 succeeded at 1821 with fuzz 2 (offset 29 lines).
Hunk #16 succeeded at 1923 (offset 29 lines).
Hunk #17 succeeded at 2013 (offset 29 lines).
Hunk #18 succeeded at 2057 (offset 30 lines).
Hunk #19 succeeded at 2078 (offset 30 lines).
Hunk #20 succeeded at 2230 (offset 30 lines).
Hunk #21 succeeded at 2307 (offset 30 lines).
Hunk #22 succeeded at 2504 (offset 30 lines).
Hunk #23 succeeded at 2691 (offset 30 lines).
Hunk #24 succeeded at 2766 (offset 30 lines).
Hunk #25 succeeded at 2827 (offset 30 lines).
Hunk #26 succeeded at 2858 (offset 30 lines).
Hunk #27 succeeded at 2905 (offset 30 lines).
Hunk #28 succeeded at 2916 (offset 30 lines).
Hunk #29 succeeded at 2929 (offset 30 lines).
Hunk #30 succeeded at 2943 (offset 30 lines).
Hunk #31 succeeded at 3046 (offset 31 lines).
Hunk #32 succeeded at 3109 (offset 40 lines).
Hunk #33 succeeded at 3127 (offset 40 lines).
Hunk #34 succeeded at 3474 (offset 40 lines).
Hunk #35 succeeded at 3576 (offset 40 lines).
Hunk #36 succeeded at 3809 (offset 40 lines).
Hunk #37 succeeded at 3819 (offset 40 lines).
Hunk #38 succeeded at 3879 (offset 40 lines).
Hunk #39 succeeded at 4076 (offset 50 lines).
Hunk #40 succeeded at 4130 (offset 50 lines).
Hunk #41 succeeded at 4193 (offset 50 lines).
Hunk #42 succeeded at 4237 (offset 50 lines).
Hunk #43 succeeded at 4312 (offset 50 lines).
Hunk #44 succeeded at 4366 (offset 50 lines).
Hunk #45 succeeded at 4492 (offset 50 lines).
Hunk #46 succeeded at 4531 (offset 50 lines).
Hunk #47 succeeded at 4544 (offset 50 lines).
Hunk #48 succeeded at 4687 (offset 50 lines).
Hunk #49 succeeded at 4730 (offset 50 lines).
Hunk #50 succeeded at 4772 (offset 50 lines).
Hunk #51 succeeded at 4797 (offset 50 lines).
Hunk #52 succeeded at 4810 (offset 50 lines).
Hunk #53 succeeded at 4873 (offset 50 lines).
Hunk #54 succeeded at 4937 (offset 50 lines).
Hunk #55 succeeded at 4956 (offset 50 lines).
Hunk #56 succeeded at 5050 (offset 50 lines).
Hunk #57 succeeded at 5145 (offset 50 lines).
Hunk #58 succeeded at 5238 (offset 50 lines).
3 out of 58 hunks FAILED -- saving rejects to file drivers/usb/dwc3/gadget.c.rej
patching file drivers/usb/dwc3/gadget.h
patching file drivers/usb/dwc3/gadget_hibernation.c
patching file drivers/usb/dwc3/host.c
patching file drivers/usb/dwc3/otg.c
patching file drivers/usb/dwc3/otg.h
patching file drivers/usb/dwc3/platform_data.h
```

####### drivers/usb/dwc3/core.h

```console
shell$ rm drivers/usb/dwc3/core.h.orig
shell$ rm drivers/usb/dwc3/core.h.rej
shell$ cp ../linux-6.12.117-xlnx-v2025.1/drivers/usb/dwc3/core.h drivers/usb/dwc3/core.h
shell$ patch drivers/usb/dwc3/core.h << 'EOT'
--- drivers/usb/dwc3/core.h	2026-12-02 13:37:56.894990543 +0900
+++ drivers/usb/dwc3/core.h	2026-12-02 13:41:29.266802294 +0900
@@ -791,6 +791,7 @@
 #define DWC3_EP_TXFIFO_RESIZED		BIT(12)
 #define DWC3_EP_DELAY_STOP             BIT(13)
 #define DWC3_EP_RESOURCE_ALLOCATED	BIT(14)
+#define DWC3_EP_PENDING_NOOP_START	BIT(15)
 
 	/* This last one is specific to EP0 */
 #define DWC3_EP0_DIR_IN			BIT(31)
@@ -1721,7 +1722,8 @@
 int dwc3_send_gadget_generic_command(struct dwc3 *dwc, unsigned int cmd,
 		u32 param);
 void dwc3_gadget_clear_tx_fifos(struct dwc3 *dwc);
-void dwc3_remove_requests(struct dwc3 *dwc, struct dwc3_ep *dep, int status);
+void dwc3_remove_requests(struct dwc3 *dwc, struct dwc3_ep *dep, int status,
+			  bool interrupt);
 void dwc3_gadget_enter_hibernation(struct dwc3 *dwc);
 void dwc3_gadget_exit_hibernation(void *_dwc);
 #else
EOT
```

####### drivers/usb/dwc3/ep0.c

```console
shell$ rm drivers/usb/dwc3/ep0.c.orig
shell$ rm drivers/usb/dwc3/ep0.c.rej
shell$ cp ../linux-6.12.117-xlnx-v2025.1/drivers/usb/dwc3/ep0.c drivers/usb/dwc3/ep0.c
```

####### drivers/usb/dwc3/dwc3-xilinx.c

```console
shell$ rm drivers/usb/dwc3/dwc3-xilinx.c.orig
shell$ rm drivers/usb/dwc3/dwc3-xilinx.c.rej
shell$ cp ../linux-6.12.117-xlnx-v2025.1/drivers/usb/dwc3/dwc3-xilinx.c drivers/usb/dwc3/dwc3-xilinx.c
shell$ patch drivers/usb/dwc3/dwc3-xilinx.c << 'EOT'
--- drivers/usb/dwc3/dwc3-xilinx.c	2026-12-02 13:59:04.977679330 +0900
+++ drivers/usb/dwc3/dwc3-xilinx.c	2026-12-02 14:03:27.856630734 +0900
@@ -941,15 +941,20 @@
 
 	ret = phy_init(priv_data->usb3_phy);
 	if (ret < 0)
-		return ret;
+		goto err_clk_disable;
 
 	ret = phy_power_on(priv_data->usb3_phy);
 	if (ret < 0) {
 		phy_exit(priv_data->usb3_phy);
-		return ret;
+		goto err_clk_disable;
 	}
 
 	return 0;
+
+err_clk_disable:
+	clk_bulk_disable(priv_data->num_clocks, priv_data->clks);
+
+	return ret;
 }
 
 static const struct dev_pm_ops dwc3_xlnx_dev_pm_ops = {
EOT
```

####### drivers/usb/dwc3/gadget.c

######## 1. Clear delayed stop on End Transfer completion

######### 問題が発生する仕組み

この修正は、DWC3 Gadget ドライバの drivers/usb/dwc3/gadget.c において、End Transfer コマンドがタイムアウトした後、遅れて正常完了した場合に、DWC3_EP_DELAY_STOP フラグをクリアし忘れる問題を修正するものです。

変更自体は非常に小さいですが、後続の USB 転送に影響する重要な修正です。
1. 問題が発生する仕組み
DWC3 では、エンドポイントの転送を停止するときに End Transfer コマンドを発行します。

このコマンドが SETUP フェーズ以外でタイムアウトした場合、ドライバはすぐに再発行せず、次の SETUP フェーズまで停止処理を延期します。

そのために使用するのが次のフラグです。

```C:drivers/usb/dwc3/core.h
 #define DWC3_EP_DELAY_STOP             BIT(13)
```

つまり、このフラグは、

「End Transfer がタイムアウトしたので、次の SETUP フェーズで停止処理を再試行する」

という状態を表します。

ところが、ここに問題があります。

End Transfer コマンドはタイムアウトしたからといって、必ずしもハードウェア側で失敗したわけではありません。タイムアウト後にコマンドが正常完了することもあります。

この場合、ドライバは End Transfer の完了を認識しても、DWC3_EP_DELAY_STOP をクリアしていませんでした。

その結果、不要になった停止要求が残ってしまいます。

######### 具体的に何が起こるか

問題の発生順序は次のようになります。

1. End Transfer を発行
   エンドポイントの転送を停止するため、End Transfer コマンドを発行します。

2. コマンドがタイムアウト
   SETUP フェーズ以外なので、DWC3_EP_DELAY_STOP をセットして、次の SETUP フェーズまで再試行を延期します。

3. 実はコマンドが正常完了
   ハードウェア側ではコマンドが完了します。しかし、ドライバ側では DWC3_EP_DELAY_STOP が残ったままになります。

4. 新しいリクエストをキューに登録
   DWC3_EP_DELAY_STOP がセットされているため、新しいリクエストの処理が延期されます。

5. 次の SETUP フェーズが発生
   残っていた DWC3_EP_DELAY_STOP によって、すでに停止済みのエンドポイントに対して End Transfer が再試行される可能性があります。

つまり、すでに完了した停止処理を、後からもう一度実行しようとすることが問題です。

######### 実際の修正内容

修正は dwc3_gadget_endpoint_command_complete() に1行追加するものです。

```console
shell$ patch drivers/usb/dwc3/gadget.c << 'EOT'
--- drivers/usb/dwc3/gadget.c	2026-12-02 14:09:52.018584824 +0900
+++ drivers/usb/dwc3/gadget.1.c	2026-12-02 15:37:00.375896634 +0900
@@ -3904,6 +3904,7 @@
 	if (dep->stream_capable)
 		dep->flags |= DWC3_EP_IGNORE_NEXT_NOSTREAM;
 
+	dep->flags &= ~DWC3_EP_DELAY_STOP;
 	dep->flags &= ~DWC3_EP_END_TRANSFER_PENDING;
 	dep->flags &= ~DWC3_EP_TRANSFER_STARTED;
 	dwc3_gadget_ep_cleanup_cancelled_requests(dep);
EOT
```

######### なぜこの場所でクリアするのか

dwc3_gadget_endpoint_command_complete() は、エンドポイントに対するコマンドの完了処理を行う関数です。

End Transfer が正常完了した時点で、遅延停止要求はもう必要ありません。

そのため、次のように状態を整理できます。

フラグ	                        完了後の状態
DWC3_EP_DELAY_STOP	        クリア
DWC3_EP_END_TRANSFER_PENDING	クリア
DWC3_EP_TRANSFER_STARTED	クリア

これにより、古い End Transfer 要求が新しい転送に影響することを防ぎます。

######## 2. Issue no-op Start Transfer only for stream endpoints

の修正は、drivers/usb/dwc3/gadget.c において、エンドポイントを有効化するときに発行していた no-op Start Transfer コマンドを、Stream 対応エンドポイントに限定するものです。

目的は、Bulk / Interrupt エンドポイントで不要な Start Transfer を発行しないようにして、End Transfer との競合による No Resource エラーを防ぐことです。

######### 従来の処理

修正前の __dwc3_gadget_ep_enable() では、次の条件で no-op Start Transfer を発行していました。


```C:drivers/usb/dwc3/gadget.c
static int __dwc3_gadget_ep_enable(struct dwc3_ep *dep, unsigned int action)
{
	/* 前略 */
	/*
	 * Issue StartTransfer here with no-op TRB so we can always rely on No
	 * Response Update Transfer command.
	 */
	if (usb_endpoint_xfer_bulk(desc) ||
			usb_endpoint_xfer_int(desc)) {
		struct dwc3_gadget_ep_cmd_params params;
		struct dwc3_trb	*trb;
		dma_addr_t trb_dma;
		u32 cmd;

		memset(&params, 0, sizeof(params));
		trb = &dep->trb_pool[0];
		trb_dma = dwc3_trb_dma_offset(dep, trb);

		params.param0 = upper_32_bits(trb_dma);
		params.param1 = lower_32_bits(trb_dma);

		cmd = DWC3_DEPCMD_STARTTRANSFER;

		ret = dwc3_send_gadget_ep_cmd(dep, cmd, &params);
		if (ret < 0)
			return ret;

		if (dep->stream_capable) {
			/*
			 * For streams, at start, there maybe a race where the
			 * host primes the endpoint before the function driver
			 * queues a request to initiate a stream. In that case,
			 * the controller will not see the prime to generate the
			 * ERDY and start stream. To workaround this, issue a
			 * no-op TRB as normal, but end it immediately. As a
			 * result, when the function driver queues the request,
			 * the next START_TRANSFER command will cause the
			 * controller to generate an ERDY to initiate the
			 * stream.
			 */
			dwc3_stop_active_transfer(dep, false, true);

			/*
			 * All stream eps will reinitiate stream on NoStream
			 * rejection.
			 *
			 * However, if the controller is capable of
			 * TXF_FLUSH_BYPASS, then IN direction endpoints will
			 * automatically restart the stream without the driver
			 * initiation.
			 */
			if (!dep->direction ||
			    !(dwc->hwparams.hwparams9 &
			      DWC3_GHWPARAMS9_DEV_TXF_FLUSH_BYPASS))
				dep->flags |= DWC3_EP_FORCE_RESTART_STREAM;
		}
	}
	/* 後略 */
}
```

つまり、

  - Bulk エンドポイント
  - Interrupt エンドポイント
  
の両方で、no-op Start Transfer を発行していました。

ここで no-op とは、実際のデータ転送を行うためではなく、ダミーの TRB を使用して転送を開始することです。

######### なぜ Stream エンドポイントだけでよいのか

ポイントは、Stream 対応エンドポイントと通常の Bulk / Interrupt エンドポイントでは、転送開始の仕組みが異なることです。

通常の Bulk / Interrupt エンドポイント

これらのエンドポイントは、function driver がリクエストをキューに登録したときに Start Transfer が発行され、転送が開始されます。したがって、エンドポイントを有効化した段階で、あらかじめ no-op Start Transfer を発行しておく必要はありません。

Stream 対応 Bulk エンドポイント
一方、Stream 対応エンドポイントでは、ホスト側が function driver より先に Stream の開始要求（Prime）を行う可能性があります。この場合、DWC3 コントローラがその要求を適切に認識できず、ERDY（Endpoint Ready）を送信できないことがあります。

そこで、次のような処理が必要になります。

  1. エンドポイント有効化時に no-op Start Transfer を発行する。
  2. ダミー TRB による転送を直ちに End Transfer で終了する。
  3. function driver が実際のリクエストをキューに登録する。
  4. 次の Start Transfer によって、コントローラが ERDY を送信し、Stream を開始できるようにする。
  
つまり、no-op Start Transfer は Stream の開始を正常に行うための準備処理です。

######### 実際の修正内容

```console
shell$ patch drivers/usb/dwc3/gadget.c << 'EOT'
--- drivers/usb/dwc3/gadget.1.c	2026-12-02 15:37:00.375896634 +0900
+++ drivers/usb/dwc3/gadget.2.c	2026-12-02 16:01:36.021231086 +0900
@@ -891,6 +891,54 @@
 	return 0;
 }
 
+static int dwc3_gadget_ep_start_noop_transfer(struct dwc3_ep *dep)
+{
+	struct dwc3_gadget_ep_cmd_params params;
+	struct dwc3		*dwc = dep->dwc;
+	struct dwc3_trb		*trb;
+	dma_addr_t		trb_dma;
+	u32			cmd;
+	int			ret;
+
+	memset(&params, 0, sizeof(params));
+	trb = &dep->trb_pool[0];
+	trb_dma = dwc3_trb_dma_offset(dep, trb);
+
+	params.param0 = upper_32_bits(trb_dma);
+	params.param1 = lower_32_bits(trb_dma);
+
+	cmd = DWC3_DEPCMD_STARTTRANSFER;
+
+	ret = dwc3_send_gadget_ep_cmd(dep, cmd, &params);
+	if (ret < 0)
+		return ret;
+
+	/*
+	 * For streams, at start, there maybe a race where the host primes the
+	 * endpoint before the function driver queues a request to initiate a
+	 * stream. In that case, the controller will not see the prime to
+	 * generate the ERDY and start stream. To workaround this, issue a
+	 * no-op TRB as normal, but end it immediately. As a result, when the
+	 * function driver queues the request, the next START_TRANSFER command
+	 * will cause the controller to generate an ERDY to initiate the
+	 * stream.
+	 */
+	dwc3_stop_active_transfer(dep, false, true, true);
+
+	/*
+	 * All stream eps will reinitiate stream on NoStream rejection.
+	 *
+	 * However, if the controller is capable of TXF_FLUSH_BYPASS, then IN
+	 * direction endpoints will automatically restart the stream without
+	 * the driver initiation.
+	 */
+	if (!dep->direction ||
+	    !(dwc->hwparams.hwparams9 & DWC3_GHWPARAMS9_DEV_TXF_FLUSH_BYPASS))
+		dep->flags |= DWC3_EP_FORCE_RESTART_STREAM;
+
+	return 0;
+}
+
 /**
  * __dwc3_gadget_ep_enable - initializes a hw endpoint
  * @dep: endpoint to be initialized
@@ -966,54 +1014,14 @@
 	 * Issue StartTransfer here with no-op TRB so we can always rely on No
 	 * Response Update Transfer command.
 	 */
-	if ((usb_endpoint_xfer_bulk(desc) || usb_endpoint_xfer_int(desc)) &&
-	     !dwc->is_hibernated) {
-		struct dwc3_gadget_ep_cmd_params params;
-		struct dwc3_trb	*trb;
-		dma_addr_t trb_dma;
-		u32 cmd;
-
-		memset(&params, 0, sizeof(params));
-		trb = &dep->trb_pool[0];
-		trb_dma = dwc3_trb_dma_offset(dep, trb);
-
-		params.param0 = upper_32_bits(trb_dma);
-		params.param1 = lower_32_bits(trb_dma);
-
-		cmd = DWC3_DEPCMD_STARTTRANSFER;
-
-		ret = dwc3_send_gadget_ep_cmd(dep, cmd, &params);
-		if (ret < 0)
-			return ret;
-
-		if (dep->stream_capable) {
-			/*
-			 * For streams, at start, there maybe a race where the
-			 * host primes the endpoint before the function driver
-			 * queues a request to initiate a stream. In that case,
-			 * the controller will not see the prime to generate the
-			 * ERDY and start stream. To workaround this, issue a
-			 * no-op TRB as normal, but end it immediately. As a
-			 * result, when the function driver queues the request,
-			 * the next START_TRANSFER command will cause the
-			 * controller to generate an ERDY to initiate the
-			 * stream.
-			 */
-			dwc3_stop_active_transfer(dep, false, true, true);
-
-			/*
-			 * All stream eps will reinitiate stream on NoStream
-			 * rejection.
-			 *
-			 * However, if the controller is capable of
-			 * TXF_FLUSH_BYPASS, then IN direction endpoints will
-			 * automatically restart the stream without the driver
-			 * initiation.
-			 */
-			if (!dep->direction ||
-			    !(dwc->hwparams.hwparams9 &
-			      DWC3_GHWPARAMS9_DEV_TXF_FLUSH_BYPASS))
-				dep->flags |= DWC3_EP_FORCE_RESTART_STREAM;
+	if (dep->stream_capable && !dwc->is_hibernated) {
+		if (dep->flags & (DWC3_EP_END_TRANSFER_PENDING |
+				  DWC3_EP_DELAY_STOP)) {
+			dep->flags |= DWC3_EP_PENDING_NOOP_START;
+		} else {
+			ret = dwc3_gadget_ep_start_noop_transfer(dep);
+			if (ret < 0)
+				return ret;
 		}
 	}
 
EOT
```

######### なぜ No Resource エラーが発生するのか

この修正の直接のきっかけは、エンドポイントの disable / enable が短時間に連続して実行される場合の競合です。

例えば、次の順序です。

1. Endpoint Disable
   End Transfer コマンドを発行する。

2. Endpoint Enable
   function driver が End Transfer の完了前にエンドポイントを再有効化する。

3. no-op Start Transfer
   再有効化時に no-op Start Transfer を発行する。

4. No Resource
   前の End Transfer がまだ完了していないため、DWC3 コントローラが新しい Start Transfer を受け付けられず、No Resource エラーになる。
   
Bulk / Interrupt エンドポイントでは、そもそも有効化時の no-op Start Transfer が不要です。

そのため、これらのエンドポイントについて no-op Start Transfer を省略することで、この競合が発生する機会をなくしています。

なお、Stream 対応エンドポイントについては no-op Start Transfer が必要なので、この修正だけでは同じ競合を完全には解決できません。これについては、別の修正 7. Wait for End Transfer completion on ep disable で対処しています。

######## 3. Recover from End Transfer timeout

この修正は、DWC3 Gadget ドライバで End Transfer コマンドがタイムアウトした場合に、USB Gadget コントローラ全体をエラー復旧処理に移行させる仕組みを追加するものです。

2. の修正が不要な no-op Start Transfer を抑制するものだったのに対し、3. は End Transfer がタイムアウトしてしまった場合に、コントローラをどのように復旧させるかという修正です。

######### なぜ復旧処理が必要なのか

End Transfer は、DWC3 のエンドポイントで実行中の転送を停止するためのコマンドです。

通常は、このコマンドの完了を待ってからエンドポイントの状態を変更します。

しかし、End Transfer がタイムアウトした場合、次の2つの状態を区別できません。

- コントローラ内部でコマンドがまだ実行中である。
- コマンドが何らかの理由で正常に完了できなくなっている。

特に問題なのは、タイムアウト後もハードウェア側でコマンドが処理されている可能性があることです。

この状態で新しい転送を開始したり、エンドポイントを再初期化したりすると、ハードウェアとドライバの状態が不一致になる可能性があります。

######### 実際の修正内容

中心となる変更は __dwc3_stop_active_transfer() にあります。

修正後の処理は次のようになっています。

```C:drivers/usb/dwc3/gadget.3.c
static int __dwc3_stop_active_transfer(struct dwc3_ep *dep, bool force, bool clear_index, bool interrupt)
{
	struct dwc3_gadget_ep_cmd_params params;
	u32 cmd;
	int ret;

	cmd = DWC3_DEPCMD_ENDTRANSFER;
	cmd |= force ? DWC3_DEPCMD_HIPRI_FORCERM : 0;
	cmd |= interrupt ? DWC3_DEPCMD_CMDIOC : 0;
	cmd |= DWC3_DEPCMD_PARAM(dep->resource_index);
	memset(&params, 0, sizeof(params));
	ret = dwc3_send_gadget_ep_cmd(dep, cmd, &params);
	/*
	 * If the End Transfer command was timed out while the device is
	 * not in SETUP phase, it's possible that an incoming Setup packet
	 * may prevent the command's completion. Let's retry when the
	 * ep0state returns to EP0_SETUP_PHASE.
	 */
	if (ret == -ETIMEDOUT && dep->dwc->ep0state != EP0_SETUP_PHASE) {
		dep->flags |= DWC3_EP_DELAY_STOP;
		return 0;
	}

	if (ret)
		dev_err_ratelimited(dep->dwc->dev,
				"end transfer failed: %d\n", ret);

	if (ret == -ETIMEDOUT && dep->dwc->err_state == DWC3_ERR_NONE)
		dwc3_schedule_err_recovery(dep->dwc);

	/*
	 * when transfer is stopped with force rm bit false, it can be
	 * restarted by passing resource_index in params; don't loose it
	 */
	if (clear_index)
		dep->resource_index = 0;

	if (!interrupt)
		dep->flags &= ~DWC3_EP_TRANSFER_STARTED;
	else if (!ret)
		dep->flags |= DWC3_EP_END_TRANSFER_PENDING;

	dep->flags &= ~DWC3_EP_DELAY_STOP;
	return ret;
}
```

重要なのは次の部分です。

```C:drivers/usb/dwc3/gadget.3.c
	if (ret == -ETIMEDOUT && dep->dwc->err_state == DWC3_ERR_NONE)
		dwc3_schedule_err_recovery(dep->dwc);
```

End Transfer がタイムアウトし、まだエラー復旧処理が開始されていない場合に、復旧処理をスケジュールします。

######### エラー復旧処理の内容

dwc3_schedule_err_recovery() は次の関数です。

```C:drivers/usb/dwc3/gadget.3.c
static void dwc3_schedule_err_recovery(struct dwc3 *dwc)
{
	dwc->err_state = DWC3_ERR_RECOVERY;
	schedule_work(&dwc->err_recovery_work);
}
```

ここでは、

1. err_state を DWC3_ERR_RECOVERY に設定する。
2. err_recovery_work を Workqueue に登録する。

という処理を行います。

実際の復旧処理は dwc3_err_recovery_work() が担当します。

主な処理は次のとおりです。

```C:drivers/usb/dwc3/gadget.3.c
static void dwc3_err_recovery_work(struct work_struct *work)
{
	struct dwc3 *dwc = container_of(work, struct dwc3, err_recovery_work);
	unsigned long flags;
	int ret;

	/* serializes against dwc3_gadget_pullup() */
	mutex_lock(&dwc->connect_mutex);

	ret = dwc3_gadget_soft_disconnect(dwc);

	dwc3_disconnect_gadget_sleepable(dwc);

	if (ret)
		goto err_unrecoverable;

	if (dwc->softconnect) {
		u32 count;
		/*
		 * Wait irq to finish before soft_connect resets evt->lpos and
		 * the event buffer registers to avoid racing with
		 * dwc3_process_event_buf().
		 */
		synchronize_irq(dwc->irq_gadget);

		spin_lock_irqsave(&dwc->lock, flags);
		count = ++dwc->err_recovery_count;
		spin_unlock_irqrestore(&dwc->lock, flags);

		if (count > DWC3_ERR_RECOVERY_MAX)
			goto err_unrecoverable;

		ret = dwc3_gadget_soft_connect(dwc);
		if (ret)
			goto err_unrecoverable;
	}
	mutex_unlock(&dwc->connect_mutex);

	spin_lock_irqsave(&dwc->lock, flags);
	dwc->err_state = DWC3_ERR_NONE;
	spin_unlock_irqrestore(&dwc->lock, flags);
	return;

err_unrecoverable:
	dev_err(dwc->dev, "Unable to recover the controller\n");
	mutex_unlock(&dwc->connect_mutex);
	spin_lock_irqsave(&dwc->lock, flags);
	dwc->err_state = DWC3_ERR_UNRECOVERABLE;
	spin_unlock_irqrestore(&dwc->lock, flags);
}
```

復旧処理の流れを整理すると次のようになります。

1. Soft Disconnect
   dwc3_gadget_soft_disconnect() によって USB ホストとの接続を切断します。
   
2. Gadget の切断処理
   dwc3_disconnect_gadget_sleepable() を呼び出し、Gadget 側の切断処理を実行します。
   
3. IRQ の同期
   synchronize_irq() によって、実行中の Gadget IRQ ハンドラが終了するのを待ちます。
   イベントバッファの初期化と IRQ 処理が競合するのを防ぐためです。
4. Soft Connect
   dwc->softconnect が有効なら、dwc3_gadget_soft_connect() によって再接続します。
   
5. 復旧状態の解除
   正常に復旧できれば err_state を DWC3_ERR_NONE に戻します。

復旧に失敗した場合や、復旧回数が DWC3_ERR_RECOVERY_MAX を超えた場合は、DWC3_ERR_UNRECOVERABLE に設定します

######### SETUP フェーズとの関係

ここは 1. の修正とも関係する重要な部分です。

実は、End Transfer のタイムアウトは、すべて同じように扱われるわけではありません。

タイムアウト発生時	        処理
EP0 が SETUP フェーズ以外	DWC3_EP_DELAY_STOP を設定して再試行を延期
EP0 が SETUP フェーズ	        エラー復旧処理をスケジュール

SETUP フェーズ以外では、受信した SETUP パケットによって End Transfer コマンドの完了が妨げられる可能性があるため、直ちにコントローラ全体の復旧処理には移行しません。

一方、SETUP フェーズでタイムアウトした場合は、通常の再試行だけでは解決できない可能性があるため、USB Gadget の切断・再接続による復旧を試みます。

######## 4. Reject requests to a disabled endpoint

この修正は、drivers/usb/dwc3/gadget.c において、エンドポイントを Disable している途中に、新しい USB リクエストが Queue されてしまう競合状態（Race Condition）を修正するものです。

修正のポイントは、DWC3_EP_ENABLED フラグをクリアするタイミングと、リクエストの Queue 時にこのフラグを確認する処理の2点です。

######### 従来の問題

対象となる関数は次の2つです。

- __dwc3_gadget_ep_disable()
- __dwc3_gadget_ep_queue()

まず、__dwc3_gadget_ep_disable() の処理を見てみます。
エンドポイントを Disable するとき、DWC3 はハードウェアの DWC3_DALEPENA レジスタから対象エンドポイントの Enable ビットをクリアします。
その後、登録済みのリクエストをキャンセルして返却します。
問題は、この処理の順序にありました。

修正前の処理は概念的に次のようになっています。

```C:drivers/usb/dwc3/gadget.c
static int __dwc3_gadget_ep_disable(struct dwc3_ep *dep)
{
	struct dwc3		*dwc = dep->dwc;
	u32			reg;
	u32			mask;

	trace_dwc3_gadget_ep_disable(dep);

	/* make sure HW endpoint isn't stalled */
	if (dep->flags & DWC3_EP_STALL)
		__dwc3_gadget_ep_set_halt(dep, 0, false);

	reg = dwc3_readl(dwc->regs, DWC3_DALEPENA);
	reg &= ~DWC3_DALEPENA_EP(dep->number);
	dwc3_writel(dwc->regs, DWC3_DALEPENA, reg);

	dwc3_remove_requests(dwc, dep, -ESHUTDOWN);

	dep->stream_capable = false;
	dep->type = 0;
	mask = DWC3_EP_TXFIFO_RESIZED | DWC3_EP_RESOURCE_ALLOCATED;
	/*
	 * dwc3_remove_requests() can exit early if DWC3 EP delayed stop is
	 * set.  Do not clear DEP flags, so that the end transfer command will
	 * be reattempted during the next SETUP stage.
	 */
	if (dep->flags & DWC3_EP_DELAY_STOP)
		mask |= (DWC3_EP_DELAY_STOP | DWC3_EP_TRANSFER_STARTED);
	dep->flags &= mask;

	/* Clear out the ep descriptors for non-ep0 */
	if (dep->number > 1) {
		dep->endpoint.comp_desc = NULL;
		dep->endpoint.desc = NULL;
	}

	return 0;
```

ここで重要なのは、dwc3_remove_requests() の実行中にロックが解放されることです。

つまり、次のような時間帯が存在します。

- ハードウェア上ではエンドポイントが Disable されている。
- ソフトウェア上では DWC3_EP_ENABLED がまだセットされている。

この間に別の処理から usb_ep_queue() が呼ばれると、問題が発生します。

######### 具体的な競合の発生

1. CPU 0：Endpoint Disable
   DWC3_DALEPENA の Enable ビットをクリアします。
   ハードウェア上ではエンドポイントが無効になります。
   
2. CPU 0：既存リクエストの返却
   dwc3_remove_requests() が実行されます。
   この処理ではロックが一時的に解放されます。

3. CPU 1：新しいリクエストを Queue
   function driver が usb_ep_queue() を呼び出します。
   しかし、DWC3_EP_ENABLED はまだセットされているため、従来のチェックでは Queue が許可されてしまいます。

4. CPU 1：Start Transfer
   ハードウェア上ではすでに無効になっているエンドポイントに対して、Start Transfer が発行される可能性があります。

5. CPU 0：Disable 完了
   最後に DWC3_EP_ENABLED がクリアされます。
   
この結果、ソフトウェアとハードウェアのエンドポイント状態が一致しなくなります。

######### 実際の修正内容

修正は2か所です。

########## 1. Disable 処理でフラグを早めにクリア

__dwc3_gadget_ep_disable() に次の1行を追加します。

```C:drivers/usb/dwc3/gadget.4.c
int __dwc3_gadget_ep_disable(struct dwc3_ep *dep)
{
	struct dwc3		*dwc = dep->dwc;
	u32			reg;
	u32			mask;

	trace_dwc3_gadget_ep_disable(dep);

	/* make sure HW endpoint isn't stalled */
	if (dep->flags & DWC3_EP_STALL)
		__dwc3_gadget_ep_set_halt(dep, 0, false);

	reg = dwc3_readl(dwc->regs, DWC3_DALEPENA);
	reg &= ~DWC3_DALEPENA_EP(dep->number);
	dwc3_writel(dwc->regs, DWC3_DALEPENA, reg);

	dep->flags &= ~DWC3_EP_ENABLED; /* 追加 */

	dwc3_remove_requests(dwc, dep, -ESHUTDOWN);

	dep->stream_capable = false;
	dep->type = 0;
	mask = DWC3_EP_TXFIFO_RESIZED | DWC3_EP_RESOURCE_ALLOCATED;
	/*
	 * dwc3_remove_requests() can exit early if DWC3 EP delayed stop is
	 * set.  Do not clear DEP flags, so that the end transfer command will
	 * be reattempted during the next SETUP stage.
	 */
	if (dep->flags & DWC3_EP_DELAY_STOP)
		mask |= (DWC3_EP_DELAY_STOP | DWC3_EP_TRANSFER_STARTED);
	dep->flags &= mask;

	/* Clear out the ep descriptors for non-ep0 */
	if (dep->number > 1) {
		dep->endpoint.comp_desc = NULL;
		dep->endpoint.desc = NULL;
	}

	return 0;
}
```

つまり、ハードウェアの Enable ビットをクリアした直後に、ソフトウェア側の DWC3_EP_ENABLED もクリアします。
これによって、リクエスト返却処理でロックが解放されても、エンドポイントが無効であることを正しく認識できます。

########## 1. Queue 処理で Enable フラグを確認

__dwc3_gadget_ep_queue() のチェック条件を変更します。

```C:drivers/usb/dwc3/gadget.4.c
static int __dwc3_gadget_ep_queue(struct dwc3_ep *dep, struct dwc3_request *req)
{
	struct dwc3		*dwc = dep->dwc;

	if (!(dep->flags & DWC3_EP_ENABLED) || !dep->endpoint.desc ||
	    !dwc->pullups_connected || !dwc->connected) {
		dev_dbg(dwc->dev, "%s: can't queue to disabled endpoint\n",
				dep->name);
		return -ESHUTDOWN;
	}

	if (WARN(req->dep != dep, "request %pK belongs to '%s'\n",
				&req->request, req->dep->name))
		return -EINVAL;

	if (WARN(req->status < DWC3_REQUEST_STATUS_COMPLETED,
				"%s: request %pK already in flight\n",
				dep->name, &req->request))
		return -EINVAL;

	pm_runtime_get(dwc->dev);

	req->request.actual	= 0;
	req->request.status	= -EINPROGRESS;

	trace_dwc3_ep_queue(req);

	list_add_tail(&req->list, &dep->pending_list);
	req->status = DWC3_REQUEST_STATUS_QUEUED;

	if (dep->flags & DWC3_EP_WAIT_TRANSFER_COMPLETE)
		return 0;

	/*
	 * Start the transfer only after the END_TRANSFER is completed
	 * and endpoint STALL is cleared.
	 */
	if ((dep->flags & DWC3_EP_END_TRANSFER_PENDING) ||
	    (dep->flags & DWC3_EP_WEDGE) ||
	    (dep->flags & DWC3_EP_STALL)) {
		dep->flags |= DWC3_EP_DELAY_START;
		return 0;
	}

	/* If core is hibernated, need to wakeup (remote wakeup) */
	if (dwc->is_hibernated) {
		dwc->force_hiber_wake = true;
		dwc3_gadget_exit_hibernation(dwc);
		dwc->force_hiber_wake = false;
	}

	/*
	 * NOTICE: Isochronous endpoints should NEVER be prestarted. We must
	 * wait for a XferNotReady event so we will know what's the current
	 * (micro-)frame number.
	 *
	 * Without this trick, we are very, very likely gonna get Bus Expiry
	 * errors which will force us issue EndTransfer command.
	 */
	if (usb_endpoint_xfer_isoc(dep->endpoint.desc)) {
		if (!(dep->flags & DWC3_EP_PENDING_REQUEST) &&
				!(dep->flags & DWC3_EP_TRANSFER_STARTED))
			return 0;

		if (dep->flags & DWC3_EP_PENDING_REQUEST) {
			if (dep->flags & DWC3_EP_TRANSFER_STARTED) {
				/*
				 * If there are not entries in request list
				 * then PENDING flag would be set, so that END
				 * TRANSFER is issued when an entry is added
				 * into request list.
				 */
				dwc3_stop_active_transfer(dep, true, true, true);
				dep->flags = DWC3_EP_ENABLED;
			}

			/* Rest is taken care by DWC3_DEPEVT_XFERNOTREADY */
			return 0;
		}
	}

	__dwc3_gadget_kick_transfer(dep);

	return 0;
}
```

追加された条件は次の部分です。

```C:drivers/usb/dwc3/gadget.4.c
	if (!(dep->flags & DWC3_EP_ENABLED) || !dep->endpoint.desc ||
	    !dwc->pullups_connected || !dwc->connected) {
		dev_dbg(dwc->dev, "%s: can't queue to disabled endpoint\n",
				dep->name);
		return -ESHUTDOWN;
	}
```

これにより、DWC3_EP_ENABLED がクリアされているエンドポイントへの Queue 要求は -ESHUTDOWN で拒否されます。

######## 5. Reset endpoint flags on controller start

の修正は、drivers/usb/dwc3/gadget.c において、DWC3 Gadget コントローラの起動時に、非 Control エンドポイントの古い状態フラグをリセットする修正です。

目的は、End Transfer コマンドが完了しないまま Soft Disconnect やエラー復旧が発生した場合でも、再接続後にエンドポイントを正常に使用できるようにすることです。

今回の修正は、1.〜4. で扱ってきた End Transfer のタイムアウト問題と密接に関係しています。

######### なぜ問題が発生するのか

まず、エンドポイントを Disable するときの状態を考えます。

通常、Disable 処理では End Transfer コマンドを発行し、その完了後にエンドポイントの状態フラグをクリアします。
ところが、End Transfer が完了しない場合、コマンドが Pending のまま残ることがあります。
このとき、エンドポイントの状態フラグをすぐにクリアすると、コントローラ内部でまだ処理中の End Transfer と矛盾する可能性があります。
そのため、以前の修正では、End Transfer が Pending の場合に一部の状態フラグを保持するように変更されました。
しかし、ここに別の問題がありました。
End Transfer が最後まで完了しなかった場合、保持されたフラグが Soft Disconnect やエラー復旧を越えて残ってしまうのです。
その結果、再接続してもエンドポイントが正常に使用できなくなる可能性があります。

######### 具体的な問題の発生順序

1. Endpoint Disable
      エンドポイントの転送を停止するため、End Transfer コマンドを発行します。
      
2. End Transfer が Pending
   コマンドがタイムアウトするなどして、完了しません。
   このため、エンドポイントの状態フラグが保持されます。

3. Soft Disconnect または Error Recovery
   USB Gadget の切断・再接続による復旧処理が実行されます。

4. Controller Start
   DWC3 Gadget コントローラが再起動します。
   しかし、以前のエンドポイントの状態フラグが残っています。

5. Endpoint が正常に使用できない
   古い状態フラグによって、新しい転送の開始やエンドポイントの再初期化が正常に行われない可能性があります。

つまり、コントローラを再起動しても、ソフトウェア側のエンドポイント状態が初期化されていなかったことが問題です。

######### 実際の修正内容

変更箇所は __dwc3_gadget_start() です。
修正前は、EP0 の初期化を行っていましたが、非 Control エンドポイントのフラグは明示的にリセットしていませんでした。
修正後は、EP0 の初期化に先立って、次のループが追加されました。

```C:drivers/usb/dwc3/gadget.5.c
static int __dwc3_gadget_start(struct dwc3 *dwc)
{
	struct dwc3_ep		*dep;
	int			ret = 0;
	u32			epnum;
	/* 前略 */

	ret = dwc3_gadget_start_config(dwc, 0);
	if (ret) {
		dev_err(dwc->dev, "failed to config endpoints\n");
		return ret;
	}

	for (epnum = 2; epnum < dwc->num_eps; epnum++) {
		dep = dwc->eps[epnum];
		if (!dep)
			continue;

		dep->flags &= (DWC3_EP_TXFIFO_RESIZED |
			       DWC3_EP_RESOURCE_ALLOCATED);
	}

	/* 後略 */
}
```

ポイントは次の3つです。

1. EP 番号 2 から処理する

```C:drivers/usb/dwc3/gadget.5.c
	for (epnum = 2; epnum < dwc->num_eps; epnum++) {
```

DWC3 では EP0 に OUT と IN の2つのエンドポイントが割り当てられています。

インデックス	エンドポイント
0	        EP0 OUT
1	        EP0 IN
2 以降	        非 Control エンドポイント

したがって、このループでは EP0 OUT / IN を除外しています。

2. 存在しないエンドポイントをスキップ

```C:drivers/usb/dwc3/gadget.5.c
		dep = dwc->eps[epnum];
		if (!dep)
			continue;
```

dwc->eps[] にエンドポイントが登録されていない場合は処理しません。

3. 必要なフラグだけを保持する

ここが最も重要です。

単純に、
```C:drivers/usb/dwc3/gadget.5.c
                dep->flags = 0;
```

としているわけではありません。

次の2つのフラグは保持します。

フラグ	                        意味
DWC3_EP_TXFIFO_RESIZED	        TX FIFO のサイズ変更が行われたことを示す
DWC3_EP_RESOURCE_ALLOCATED	エンドポイントのリソースが割り当て済みであることを示す

それ以外のフラグはすべてクリアされます。

例えば、次のような転送状態に関係するフラグはクリアされます。

- DWC3_EP_ENABLED
- DWC3_EP_TRANSFER_STARTED
- DWC3_EP_END_TRANSFER_PENDING
- DWC3_EP_DELAY_STOP

これによって、古い転送状態を持ち越さないようにします。

######### なぜ TXFIFO_RESIZED と RESOURCE_ALLOCATED は保持するのか

すべてのフラグをクリアしてしまうと、転送状態だけでなく、コントローラの構成やリソース管理に関する情報まで失われてしまいます。

この2つは、単なる転送状態ではありません。

- DWC3_EP_TXFIFO_RESIZED は TX FIFO の構成状態に関係します。
- DWC3_EP_RESOURCE_ALLOCATED はエンドポイントに割り当てられたハードウェアリソースの管理に関係します。

したがって、コントローラ起動時にリセットするのは、主に古い転送状態を示すフラグに限定しています。

######## 6. Track a timed out End Transfer

この修正は、drivers/usb/dwc3/gadget.c において、End Transfer コマンドがタイムアウトした場合に、そのコマンドがまだハードウェア側で処理中である可能性を考慮し、エンドポイントの状態を正しく管理する修正です。

特に重要なのは、タイムアウトした End Transfer コマンドについて、DWC3_EP_END_TRANSFER_PENDING をセットすることです。

これは1.の DWC3_EP_DELAY_STOP とは異なる状態管理です。

- DWC3_EP_DELAY_STOP：End Transfer の再試行を後の SETUP フェーズまで延期する。
- DWC3_EP_END_TRANSFER_PENDING：発行済みの End Transfer コマンドが完了していない可能性があることを示す。

######### 従来の問題

DWC3 の End Transfer コマンドには、コマンド完了を通知する割り込みを使用する方法があります。
この場合、ドライバはコマンド発行時に CMDIOC（Command Interrupt On Completion）を指定します。
しかし、コマンドがタイムアウトすると、ドライバはコマンドが完了したかどうかを確認できません。
ここで問題になるのが、エンドポイントの resource_index です。
End Transfer がタイムアウトすると、従来の処理では次のようになります。

```C:drivers/usb/dwc3/gadget.c
   dep->resource_index = 0;
```
しかし、これは必ずしもハードウェア側の転送リソースが解放されたことを意味しません。

つまり、

- ソフトウェア：リソースインデックスは 0
- ハードウェア：End Transfer がまだ処理中の可能性がある

という不整合が発生します。

######### 具体的に何が問題なのか

問題は、タイムアウトした End Transfer に対して、もう一度 End Transfer を発行してしまうことです。
例えば、次のような順序で発生します。

1. 最初の End Transfer
   CMDIOC を指定して End Transfer を発行します。

2. タイムアウト
   コマンドがタイムアウトします。ドライバは resource_index を 0 にしますが、ハードウェア側ではコマンドがまだ処理中の可能性があります。

3. 2回目の End Transfer
   その後、別の停止処理が実行されると、再び End Transfer が発行されます。
   このとき resource_index は 0 なので、リソースインデックス 0 を指定した End Transfer になってしまいます。

4. Start Transfer が失敗
   DWC3 が前の End Transfer を処理中であるため、次の Start Transfer が No Resource エラーになる可能性があります。

つまり、問題は単に End Transfer がタイムアウトすることではなく、タイムアウトしたコマンドが未完了である可能性を管理できず、後続のコマンドを発行してしまうことです。

この問題を修正するのが 6. です。

######### 実際の修正内容

修正対象は __dwc3_stop_active_transfer() です。
変更の中心は、End Transfer コマンドの結果に応じてフラグを設定する部分です。
修正前の処理は概ね次のようになっていました。

```C:drivers/usb/dwc3/gadget.c
static int __dwc3_stop_active_transfer(struct dwc3_ep *dep, bool force, bool interrupt)
{
	struct dwc3_gadget_ep_cmd_params params;
	u32 cmd;
	int ret;

	cmd = DWC3_DEPCMD_ENDTRANSFER;
	cmd |= force ? DWC3_DEPCMD_HIPRI_FORCERM : 0;
	cmd |= interrupt ? DWC3_DEPCMD_CMDIOC : 0;
	cmd |= DWC3_DEPCMD_PARAM(dep->resource_index);
	memset(&params, 0, sizeof(params));
	ret = dwc3_send_gadget_ep_cmd(dep, cmd, &params);
	/*
	 * If the End Transfer command was timed out while the device is
	 * not in SETUP phase, it's possible that an incoming Setup packet
	 * may prevent the command's completion. Let's retry when the
	 * ep0state returns to EP0_SETUP_PHASE.
	 */
	if (ret == -ETIMEDOUT && dep->dwc->ep0state != EP0_SETUP_PHASE) {
		dep->flags |= DWC3_EP_DELAY_STOP;
		return 0;
	}

	if (ret)
		dev_err_ratelimited(dep->dwc->dev,
				"end transfer failed: %d\n", ret);

	dep->resource_index = 0;

	if (!interrupt)
		dep->flags &= ~DWC3_EP_TRANSFER_STARTED;
	else if (!ret)
		dep->flags |= DWC3_EP_END_TRANSFER_PENDING;

	dep->flags &= ~DWC3_EP_DELAY_STOP;
	return ret;
}
```

修正後は次のようになります。

```C:drivers/usb/dwc3/gadget.6.c
	if (!interrupt || (ret && ret != -ETIMEDOUT))
		dep->flags &= ~DWC3_EP_TRANSFER_STARTED;
	else
		dep->flags |= DWC3_EP_END_TRANSFER_PENDING;

```

この条件によって、タイムアウトと、それ以外のエラーを区別するようになりました。

処理結果ごとの違い

interrupt	ret     	処理
false	        0       	TRANSFER_STARTED をクリア
true	        0       	END_TRANSFER_PENDING をセット
true	        -ETIMEDOUT	END_TRANSFER_PENDING をセット
true	        その他のエラー	TRANSFER_STARTED をクリア

ここで重要なのは、interrupt == true かつ ret == -ETIMEDOUT の場合です。

この場合、End Transfer コマンドがまだ処理中である可能性があるため、

```C:drivers/usb/dwc3/gadget.6.c
		dep->flags |= DWC3_EP_END_TRANSFER_PENDING;

```

を実行します。

一方、タイムアウト以外のエラーでは、未完了のコマンドが残っているとは考えないため、DWC3_EP_TRANSFER_STARTED をクリアします。

######### DWC3_EP_END_TRANSFER_PENDING が果たす役割

このフラグをセットすると、後続の処理が End Transfer の完了を待つようになります。

########## 1. 次の End Transfer を発行しない

dwc3_stop_active_transfer() では、次のようなチェックが行われます。

```C:drivers/usb/dwc3/gadget.6.c
void dwc3_stop_active_transfer(struct dwc3_ep *dep, bool force,
	bool clear_index, bool interrupt)
{
	/* 前略 */
	if (!(dep->flags & DWC3_EP_TRANSFER_STARTED) ||
	    (dep->flags & DWC3_EP_END_TRANSFER_PENDING))
		return;
	/* 後略 */
}
```

########## 2. 新しいリクエストの転送開始を延期する

```C:drivers/usb/dwc3/gadget.6.c
static int __dwc3_gadget_ep_queue(struct dwc3_ep *dep, struct dwc3_request *req)
{
	/* 前略 */
	/*
	 * Start the transfer only after the END_TRANSFER is completed
	 * and endpoint STALL is cleared.
	 */
	if ((dep->flags & DWC3_EP_END_TRANSFER_PENDING) ||
	    (dep->flags & DWC3_EP_WEDGE) ||
	    (dep->flags & DWC3_EP_DELAY_STOP) ||
	    (dep->flags & DWC3_EP_STALL)) {
		dep->flags |= DWC3_EP_DELAY_START;
		return 0;
	}
	/* 後略 */
}
```

End Transfer が Pending の間は、新しいリクエストを pending_list に登録するだけで、Start Transfer を発行しません。

つまり、End Transfer が完了するまで新しい転送を開始しない仕組みです。

########## 3. End Transfer 完了後にフラグをクリアする

End Transfer の完了通知を受け取ると、dwc3_gadget_endpoint_command_complete() が実行されます。

そこで、

```C:drivers/usb/dwc3/gadget.6.c
static void dwc3_gadget_endpoint_command_complete(struct dwc3_ep *dep,
		const struct dwc3_event_depevt *event)
{
	/* 前略 */
	dep->flags &= ~DWC3_EP_END_TRANSFER_PENDING;
	dep->flags &= ~DWC3_EP_TRANSFER_STARTED;
	/* 後略 */
}
```

######### Recover from End Transfer timeout との関係

Track a timed out End Transfer と Recover from End Transfer timeout は、同じタイムアウトを扱いますが、役割が異なります。

項目	        3. Recover from End Transfer timeout	6. Track a timed out End Transfer
目的	        コントローラのエラー復旧	                End Transfer の未完了状態を管理
処理	        Soft Disconnect / Reconnect	        Pending フラグをセット
対象	        Gadget コントローラ全体	                個々のエンドポイント
防止する問題	コントローラの状態不整合	                重複 End Transfer と不正な Start Transfer

なお、SETUP フェーズ以外でタイムアウトした場合は、既存の DWC3_EP_DELAY_STOP による延期処理が優先されます。6. の Pending 管理と 3. のエラー復旧処理に進むのは、その早期リターンに該当しない場合です。

######## 7. Wait for End Transfer completion on ep disable

この修正は、drivers/usb/dwc3/gadget.c において、エンドポイントの Disable 時に発行する End Transfer コマンドの完了を正しく待ち、再 Enable 後の Start Transfer が早すぎるタイミングで発行される問題を修正するものです。

Track a timed out End Transfer と非常に密接に関係しています。

今回の修正の核心は、End Transfer コマンドが完了するまで、

- DWC3_EP_END_TRANSFER_PENDING
- DWC3_EP_TRANSFER_STARTED

の状態を保持することです。

######### 従来の問題

対象は __dwc3_gadget_ep_disable() と dwc3_remove_requests() です。
従来の dwc3_remove_requests() は、エンドポイントの Disable 時に次のように End Transfer を発行していました。

```C:drivers/usb/dwc3/gadget.c
void dwc3_remove_requests(struct dwc3 *dwc, struct dwc3_ep *dep, int status)
{
	/* 前略 */
	dwc3_stop_active_transfer(dep, false, false);
	/* 後略 */
}
```

最後の false は、End Transfer コマンドの完了割り込みを要求しないことを意味します。
そのため、コマンドの完了をイベントで確認せず、一定時間待った後にエンドポイントの状態フラグをクリアしていました。
しかし、固定時間が経過しても、End Transfer コマンドが必ず完了しているとは限りません。
ここで問題が発生します。
例えば、

1. Endpoint Disable が実行される。
2. End Transfer コマンドが発行される。
3. 固定時間が経過する。
4. ドライバがエンドポイントの状態フラグをクリアする。
5. Function Driver が Endpoint Enable を実行する。
6. 新しいリクエストを Queue する。
7. 新しい Start Transfer が発行される。

このとき、前の End Transfer がまだハードウェア内部で処理中だと、Start Transfer が No Resource エラーで失敗する可能性があります。
つまり、End Transfer の完了を確認する前に、次の Start Transfer を発行してしまうことが問題です。

######### 修正1 End Transfer の完了割り込みを有効にする

__dwc3_gadget_ep_disable() の変更です。

```C:drivers/usb/dwc3/gadget.7.c
static int __dwc3_gadget_ep_disable(struct dwc3_ep *dep)
{
	/* 前略 */
	dwc3_remove_requests(dwc, dep, -ESHUTDOWN, true);
	/* 後略 */
}
```

第4引数の interrupt が追加されています。

そして dwc3_remove_requests() 内では、

```C:drivers/usb/dwc3/gadget.7.c
void dwc3_remove_requests(struct dwc3 *dwc, struct dwc3_ep *dep, int status,
			  bool interrupt)
{
	/* 前略 */
	dwc3_stop_active_transfer(dep, false, interrupt);
	/* 後略 */
}
```

これによって Endpoint Disable 時には End Transfer コマンドの完了割り込みが有効になります。
コマンド完了時には dwc3_gadget_endpoint_command_complete() が呼ばれ、Pending 状態を解除できます。

######### 修正2 End Transfer Pending の状態を保持する

__dwc3_gadget_ep_disable() では、従来から DWC3_EP_DELAY_STOP の場合に特定のフラグを保持する処理がありました。
今回、これに加えて次の処理が追加されました。

```C:drivers/usb/dwc3/gadget.7.c
static int __dwc3_gadget_ep_disable(struct dwc3_ep *dep)
{
	/* 前略 */
	/*
	 * The End Transfer command is still in progress.  Do not clear the
	 * flags, so that the ep is only rearmed once the command completes.
	 */
	if (dep->flags & DWC3_EP_END_TRANSFER_PENDING)
		mask |= (DWC3_EP_END_TRANSFER_PENDING |
			 DWC3_EP_TRANSFER_STARTED);

	dep->flags &= mask;
	/* 後略 */
}
```

ここが重要です。
DWC3_EP_END_TRANSFER_PENDING がセットされている場合、

- DWC3_EP_END_TRANSFER_PENDING
- DWC3_EP_TRANSFER_STARTED

の2つを保持します。
これによって、End Transfer が完了していないことをソフトウェア側で認識できるようにします。
単にエンドポイントを Disable したからといって、転送状態を表すフラグまで無条件にクリアしないようにしたわけです。

######### 修正3 Stream エンドポイントの no-op Start Transfer を延期する

ここも重要な変更です。

Issue no-op Start Transfer only for stream endpoints で説明したように、Stream 対応エンドポイントでは Enable 時に no-op Start Transfer が必要です。
しかし、前の End Transfer がまだ完了していない状態で no-op Start Transfer を発行すると、同じ No Resource エラーが発生する可能性があります。
そこで、新しいフラグが追加されました。

```C:drivers/usb/dwc3/core.h
/* 前略 */
#define DWC3_EP_PENDING_NOOP_START	BIT(15)
/* 後略 */
```

__dwc3_gadget_ep_enable() では、次のように処理します。

```C:drivers/usb/dwc3/gadget.7.c
static int __dwc3_gadget_ep_enable(struct dwc3_ep *dep, unsigned int action)
{
	/* 前略 */
	/*
	 * Issue StartTransfer here with no-op TRB so we can always rely on No
	 * Response Update Transfer command.
	 */
	if (dep->stream_capable) {
		if (dep->flags & (DWC3_EP_END_TRANSFER_PENDING |
				  DWC3_EP_DELAY_STOP)) {
			dep->flags |= DWC3_EP_PENDING_NOOP_START;
		} else {
			ret = dwc3_gadget_ep_start_noop_transfer(dep);
			if (ret < 0)
				return ret;
		}
	}
	/* 後略 */
}
```

つまり、

状態	                                処理
End Transfer が Pending ではない	直ちに no-op Start Transfer
End Transfer が Pending	DWC3_EP_PENDING_NOOP_START をセットして延期

そして、End Transfer の完了通知を受け取ったときに、次の処理を行います。

```C:drivers/usb/dwc3/gadget.7.c
static void dwc3_gadget_endpoint_command_complete(struct dwc3_ep *dep,
		const struct dwc3_event_depevt *event)
{
	/* 前略 */
	if (dep->flags & DWC3_EP_PENDING_NOOP_START) {
		dep->flags &= ~DWC3_EP_PENDING_NOOP_START;

		if (!(dep->flags & DWC3_EP_DELAY_START) &&
		    (dep->flags & DWC3_EP_ENABLED))
			dwc3_gadget_ep_start_noop_transfer(dep);
	}
	/* 後略 */
}
```

これによって、End Transfer 完了後に no-op Start Transfer を発行します。
なお、すでに通常のリクエストによる Start Transfer が必要な状態（DWC3_EP_DELAY_START）なら、no-op Start Transfer は発行しません。

######### 修正4 リクエストバッファへのアクセスにも配慮する

dwc3_remove_requests() にも変更があります。

```C:drivers/usb/dwc3/gadget.7.c
void dwc3_remove_requests(struct dwc3 *dwc, struct dwc3_ep *dep, int status,
			  bool interrupt)
{
	struct dwc3_request		*req;

	dwc3_stop_active_transfer(dep, false, interrupt);

	/* If endxfer is delayed, avoid unmapping requests */
	if (dep->flags & DWC3_EP_DELAY_STOP)
		return;

	/* Give the controller time to stop accessing the request buffers */
	if (dep->flags & DWC3_EP_END_TRANSFER_PENDING)
		mdelay(1);

	/* - giveback all requests to gadget driver */
	while (!list_empty(&dep->started_list)) {
		req = next_request(&dep->started_list);

		dwc3_gadget_giveback(dep, req, status);
	}

	while (!list_empty(&dep->pending_list)) {
		req = next_request(&dep->pending_list);

		dwc3_gadget_giveback(dep, req, status);
	}

	while (!list_empty(&dep->cancelled_list)) {
		req = next_request(&dep->cancelled_list);

		dwc3_gadget_giveback(dep, req, status);
	}
}
```

ここでは、End Transfer が Pending の場合に、

```C:drivers/usb/dwc3/gadget.7.c
	/* 前略 */
	if (dep->flags & DWC3_EP_END_TRANSFER_PENDING)
		mdelay(1);
	/* 後略 */
}
```

を実行します。
これは、コントローラが DMA によってリクエストバッファにアクセスしている可能性を考慮したものです。
End Transfer の完了を待つ間、バッファを直ちにアンマップしたり解放したりすると、DMA アクセスとの競合が発生する可能性があります。
そのため、コントローラがバッファへのアクセスを停止するための時間を確保しています。
ただし、重要な点として、この1msの待ち時間そのものが End Transfer の完了を保証するわけではありません。
コマンドの完了管理は、あくまで End Transfer 完了割り込みと Pending フラグによって行います。


######### Track a timed out End Transfer との関係

Track a timed out End Transfer と Wait for End Transfer completion on ep disable は、同じ状態管理の仕組みを使っていますが、対象となる場面が異なります。

項目     	6. Track a timed out End Transfer	7. Wait for End Transfer completion
主な対象	End Transfer のタイムアウト	        Endpoint Disable
完了通知	Pending 状態を管理	                割り込みを有効化
フラグ保持	Pending / Transfer Started	        Pending / Transfer Started
再転送	        完了まで延期	                        完了まで延期
Stream	        関連する状態管理                  	no-op Start Transfer も延期

なお、⑦は③のエラー復旧処理とは異なり、通常の Endpoint Disable / Enable の競合を防ぐ修正です。

######### まとめ

Wait for End Transfer completion の本質は、End Transfer の完了と次の Start Transfer の順序を保証することです。

従来は固定時間を待つだけだったため、ハードウェア側のコマンド完了を保証できませんでした。

今回の修正では、

1. End Transfer の完了割り込みを有効にする。
2. 完了するまで Pending 状態を保持する。
3. Stream エンドポイントの no-op Start Transfer を延期する。
4. 完了通知を受け取ってから後続の処理を進める。

という方式に変更しています。

######## drivers/usb/dwc3/gadget.c の生成

```console
shell$ rm drivers/usb/dwc3/gadget.c.orig
shell$ rm drivers/usb/dwc3/gadget.c.rej
shell$ cp ../linux-6.12.117-xlnx-v2025.1/drivers/usb/dwc3/gadget.c drivers/usb/dwc3/gadget.c
shell$ patch drivers/usb/dwc3/gadget.c << 'EOT'
--- drivers/usb/dwc3/gadget.c	2026-12-03 12:16:48.802202187 +0900
+++ drivers/usb/dwc3/gadget.c	2026-12-03 12:20:32.433337822 +0900
@@ -891,6 +891,54 @@
 	return 0;
 }
 
+static int dwc3_gadget_ep_start_noop_transfer(struct dwc3_ep *dep)
+{
+	struct dwc3_gadget_ep_cmd_params params;
+	struct dwc3		*dwc = dep->dwc;
+	struct dwc3_trb		*trb;
+	dma_addr_t		trb_dma;
+	u32			cmd;
+	int			ret;
+
+	memset(&params, 0, sizeof(params));
+	trb = &dep->trb_pool[0];
+	trb_dma = dwc3_trb_dma_offset(dep, trb);
+
+	params.param0 = upper_32_bits(trb_dma);
+	params.param1 = lower_32_bits(trb_dma);
+
+	cmd = DWC3_DEPCMD_STARTTRANSFER;
+
+	ret = dwc3_send_gadget_ep_cmd(dep, cmd, &params);
+	if (ret < 0)
+		return ret;
+
+	/*
+	 * For streams, at start, there maybe a race where the host primes the
+	 * endpoint before the function driver queues a request to initiate a
+	 * stream. In that case, the controller will not see the prime to
+	 * generate the ERDY and start stream. To workaround this, issue a
+	 * no-op TRB as normal, but end it immediately. As a result, when the
+	 * function driver queues the request, the next START_TRANSFER command
+	 * will cause the controller to generate an ERDY to initiate the
+	 * stream.
+	 */
+	dwc3_stop_active_transfer(dep, false, true, true);
+
+	/*
+	 * All stream eps will reinitiate stream on NoStream rejection.
+	 *
+	 * However, if the controller is capable of TXF_FLUSH_BYPASS, then IN
+	 * direction endpoints will automatically restart the stream without
+	 * the driver initiation.
+	 */
+	if (!dep->direction ||
+	    !(dwc->hwparams.hwparams9 & DWC3_GHWPARAMS9_DEV_TXF_FLUSH_BYPASS))
+		dep->flags |= DWC3_EP_FORCE_RESTART_STREAM;
+
+	return 0;
+}
+
 /**
  * __dwc3_gadget_ep_enable - initializes a hw endpoint
  * @dep: endpoint to be initialized
@@ -966,54 +1014,14 @@
 	 * Issue StartTransfer here with no-op TRB so we can always rely on No
 	 * Response Update Transfer command.
 	 */
-	if ((usb_endpoint_xfer_bulk(desc) || usb_endpoint_xfer_int(desc)) &&
-	     !dwc->is_hibernated) {
-		struct dwc3_gadget_ep_cmd_params params;
-		struct dwc3_trb	*trb;
-		dma_addr_t trb_dma;
-		u32 cmd;
-
-		memset(&params, 0, sizeof(params));
-		trb = &dep->trb_pool[0];
-		trb_dma = dwc3_trb_dma_offset(dep, trb);
-
-		params.param0 = upper_32_bits(trb_dma);
-		params.param1 = lower_32_bits(trb_dma);
-
-		cmd = DWC3_DEPCMD_STARTTRANSFER;
-
-		ret = dwc3_send_gadget_ep_cmd(dep, cmd, &params);
-		if (ret < 0)
-			return ret;
-
-		if (dep->stream_capable) {
-			/*
-			 * For streams, at start, there maybe a race where the
-			 * host primes the endpoint before the function driver
-			 * queues a request to initiate a stream. In that case,
-			 * the controller will not see the prime to generate the
-			 * ERDY and start stream. To workaround this, issue a
-			 * no-op TRB as normal, but end it immediately. As a
-			 * result, when the function driver queues the request,
-			 * the next START_TRANSFER command will cause the
-			 * controller to generate an ERDY to initiate the
-			 * stream.
-			 */
-			dwc3_stop_active_transfer(dep, false, true, true);
-
-			/*
-			 * All stream eps will reinitiate stream on NoStream
-			 * rejection.
-			 *
-			 * However, if the controller is capable of
-			 * TXF_FLUSH_BYPASS, then IN direction endpoints will
-			 * automatically restart the stream without the driver
-			 * initiation.
-			 */
-			if (!dep->direction ||
-			    !(dwc->hwparams.hwparams9 &
-			      DWC3_GHWPARAMS9_DEV_TXF_FLUSH_BYPASS))
-				dep->flags |= DWC3_EP_FORCE_RESTART_STREAM;
+	if (dep->stream_capable && !dwc->is_hibernated) {
+		if (dep->flags & (DWC3_EP_END_TRANSFER_PENDING |
+				  DWC3_EP_DELAY_STOP)) {
+			dep->flags |= DWC3_EP_PENDING_NOOP_START;
+		} else {
+			ret = dwc3_gadget_ep_start_noop_transfer(dep);
+			if (ret < 0)
+				return ret;
 		}
 	}
 
@@ -1023,16 +1031,21 @@
 	return 0;
 }
 
-void dwc3_remove_requests(struct dwc3 *dwc, struct dwc3_ep *dep, int status)
+void dwc3_remove_requests(struct dwc3 *dwc, struct dwc3_ep *dep, int status,
+			  bool interrupt)
 {
 	struct dwc3_request		*req;
 
-	dwc3_stop_active_transfer(dep, false, true, false);
+	dwc3_stop_active_transfer(dep, false, true, interrupt);
 
 	/* If endxfer is delayed, avoid unmapping requests */
 	if (dep->flags & DWC3_EP_DELAY_STOP)
 		return;
 
+	/* Give the controller time to stop accessing the request buffers */
+	if (dep->flags & DWC3_EP_END_TRANSFER_PENDING)
+		mdelay(1);
+
 	/* - giveback all requests to gadget driver */
 	while (!list_empty(&dep->started_list)) {
 		req = next_request(&dep->started_list);
@@ -1079,7 +1092,9 @@
 	reg &= ~DWC3_DALEPENA_EP(dep->number);
 	dwc3_writel(dwc->regs, DWC3_DALEPENA, reg);
 
-	dwc3_remove_requests(dwc, dep, -ESHUTDOWN);
+	dep->flags &= ~DWC3_EP_ENABLED;
+
+	dwc3_remove_requests(dwc, dep, -ESHUTDOWN, true);
 
 	dep->stream_capable = false;
 	dep->type = 0;
@@ -1091,6 +1106,15 @@
 	 */
 	if (dep->flags & DWC3_EP_DELAY_STOP)
 		mask |= (DWC3_EP_DELAY_STOP | DWC3_EP_TRANSFER_STARTED);
+
+	/*
+	 * The End Transfer command is still in progress.  Do not clear the
+	 * flags, so that the ep is only rearmed once the command completes.
+	 */
+	if (dep->flags & DWC3_EP_END_TRANSFER_PENDING)
+		mask |= (DWC3_EP_END_TRANSFER_PENDING |
+			 DWC3_EP_TRANSFER_STARTED);
+
 	dep->flags &= mask;
 
 	/* Clear out the ep descriptors for non-ep0 */
@@ -1748,6 +1772,8 @@
 	return DWC3_DSTS_SOFFN(reg);
 }
 
+static void dwc3_schedule_err_recovery(struct dwc3 *dwc);
+
 /**
  * __dwc3_stop_active_transfer - stop the current active transfer
  * @dep: isoc endpoint
@@ -1792,6 +1818,9 @@
 		dev_err_ratelimited(dep->dwc->dev,
 				"end transfer failed: %d\n", ret);
 
+	if (ret == -ETIMEDOUT && dep->dwc->err_state == DWC3_ERR_NONE)
+		dwc3_schedule_err_recovery(dep->dwc);
+
 	/*
 	 * when transfer is stopped with force rm bit false, it can be
 	 * restarted by passing resource_index in params; don't loose it
@@ -1799,9 +1828,9 @@
 	if (clear_index)
 		dep->resource_index = 0;
 
-	if (!interrupt)
+	if (!interrupt || (ret && ret != -ETIMEDOUT))
 		dep->flags &= ~DWC3_EP_TRANSFER_STARTED;
-	else if (!ret)
+	else
 		dep->flags |= DWC3_EP_END_TRANSFER_PENDING;
 
 	dep->flags &= ~DWC3_EP_DELAY_STOP;
@@ -1993,7 +2022,8 @@
 {
 	struct dwc3		*dwc = dep->dwc;
 
-	if (!dep->endpoint.desc || !dwc->pullups_connected || !dwc->connected) {
+	if (!(dep->flags & DWC3_EP_ENABLED) || !dep->endpoint.desc ||
+	    !dwc->pullups_connected || !dwc->connected) {
 		dev_dbg(dwc->dev, "%s: can't queue to disabled endpoint\n",
 				dep->name);
 		return -ESHUTDOWN;
@@ -2027,6 +2057,7 @@
 	 */
 	if ((dep->flags & DWC3_EP_END_TRANSFER_PENDING) ||
 	    (dep->flags & DWC3_EP_WEDGE) ||
+	    (dep->flags & DWC3_EP_DELAY_STOP) ||
 	    (dep->flags & DWC3_EP_STALL)) {
 		dep->flags |= DWC3_EP_DELAY_START;
 		return 0;
@@ -2564,7 +2595,7 @@
 		if (!dep)
 			continue;
 
-		dwc3_remove_requests(dwc, dep, -ESHUTDOWN);
+		dwc3_remove_requests(dwc, dep, -ESHUTDOWN, false);
 	}
 }
 
@@ -2967,6 +2998,7 @@
 {
 	struct dwc3_ep		*dep;
 	int			ret = 0;
+	u32			epnum;
 	u32			reg;
 
 	/*
@@ -3034,6 +3066,15 @@
 		return ret;
 	}
 
+	for (epnum = 2; epnum < dwc->num_eps; epnum++) {
+		dep = dwc->eps[epnum];
+		if (!dep)
+			continue;
+
+		dep->flags &= (DWC3_EP_TXFIFO_RESIZED |
+			       DWC3_EP_RESOURCE_ALLOCATED);
+	}
+
 	dep = dwc->eps[0];
 	dep->flags = 0;
 	ret = __dwc3_gadget_ep_enable(dep, DWC3_DEPCFG_ACTION_INIT);
@@ -3536,6 +3577,7 @@
 		}
 
 		dwc3_debugfs_remove_endpoint_dir(dep);
+		cancel_delayed_work_sync(&dep->nostream_work);
 		kfree(dep);
 	}
 }
@@ -3904,6 +3946,7 @@
 	if (dep->stream_capable)
 		dep->flags |= DWC3_EP_IGNORE_NEXT_NOSTREAM;
 
+	dep->flags &= ~DWC3_EP_DELAY_STOP;
 	dep->flags &= ~DWC3_EP_END_TRANSFER_PENDING;
 	dep->flags &= ~DWC3_EP_TRANSFER_STARTED;
 	dwc3_gadget_ep_cleanup_cancelled_requests(dep);
@@ -3926,7 +3969,16 @@
 			dwc3_ep0_send_delayed_status(dwc);
 	}
 
+	if (dep->flags & DWC3_EP_PENDING_NOOP_START) {
+		dep->flags &= ~DWC3_EP_PENDING_NOOP_START;
+
+		if (!(dep->flags & DWC3_EP_DELAY_START) &&
+		    (dep->flags & DWC3_EP_ENABLED))
+			dwc3_gadget_ep_start_noop_transfer(dep);
+	}
+
 	if ((dep->flags & DWC3_EP_DELAY_START) &&
+	    (dep->flags & DWC3_EP_ENABLED) &&
 	    !usb_endpoint_xfer_isoc(dep->endpoint.desc))
 		__dwc3_gadget_kick_transfer(dep);
 
@@ -4026,9 +4078,12 @@
 
 static void dwc3_disconnect_gadget(struct dwc3 *dwc)
 {
-	if (dwc->async_callbacks && dwc->gadget_driver->disconnect) {
+	struct usb_gadget_driver *driver;
+	struct usb_gadget *gadget;
+
+	if (dwc3_prepare_disconnect_gadget(dwc, &driver, &gadget)) {
 		spin_unlock(&dwc->lock);
-		dwc->gadget_driver->disconnect(dwc->gadget);
+		driver->disconnect(gadget);
 		spin_lock(&dwc->lock);
 	}
 }
EOT
```

####### Make 262_drivers-usb-dwc3.patch

```console
shell$ git add --all
shell$ git commit -m "[patch] 262_drivers-usb-dwc3.patch"
shell$ git diff HEAD^ > ../patches/linux-6.12.120-xlnx-v2025.1/262_drivers-usb-dwc3.patch
```

##### 301_sound-soc-xilinx.patch

###### sound/soc/xilinx/xlnx_formatter_pcm.c

```console
shell$ diff -p linux-6.12.117/sound/soc/xilinx/xlnx_formatter_pcm.c linux-6.12.120/sound/soc/xilinx/xlnx_formatter_pcm.c
*** linux-6.12.117/sound/soc/xilinx/xlnx_formatter_pcm.c	2026-12-01 05:44:48.939644611 +0900
--- linux-6.12.120/sound/soc/xilinx/xlnx_formatter_pcm.c	2026-12-02 03:25:18.230724218 +0900
***************
*** 6,11 ****
--- 6,12 ----
  //
  // Author: Maruthi Srinivas Bayyavarapu <maruthis@xilinx.com>
  
+ #include <linux/bitfield.h>
  #include <linux/clk.h>
  #include <linux/io.h>
  #include <linux/module.h>
***************
*** 57,64 ****
  #define CFG_S2MM_XFER_SHIFT	29
  #define CFG_S2MM_PKG_MASK	BIT(28)
  
! #define AUD_CTRL_DATA_WIDTH_SHIFT	16
! #define AUD_CTRL_ACTIVE_CH_SHIFT	19
  #define PERIOD_CFG_PERIODS_SHIFT	16
  
  #define PERIODS_MIN		2
--- 58,65 ----
  #define CFG_S2MM_XFER_SHIFT	29
  #define CFG_S2MM_PKG_MASK	BIT(28)
  
! #define AUD_CTRL_DATA_WIDTH_MASK	GENMASK(18, 16)
! #define AUD_CTRL_ACTIVE_CH_MASK		GENMASK(22, 19)
  #define PERIOD_CFG_PERIODS_SHIFT	16
  
  #define PERIODS_MIN		2
*************** static int xlnx_formatter_pcm_hw_params(
*** 509,536 ****
  	writel(high, stream_data->mmio + XLNX_AUD_BUFF_ADDR_MSB);
  
  	val = readl(stream_data->mmio + XLNX_AUD_CTRL);
  	bits_per_sample = params_width(params);
  	switch (bits_per_sample) {
  	case 8:
! 		val |= (BIT_DEPTH_8 << AUD_CTRL_DATA_WIDTH_SHIFT);
  		break;
  	case 16:
! 		val |= (BIT_DEPTH_16 << AUD_CTRL_DATA_WIDTH_SHIFT);
  		break;
  	case 20:
! 		val |= (BIT_DEPTH_20 << AUD_CTRL_DATA_WIDTH_SHIFT);
  		break;
  	case 24:
! 		val |= (BIT_DEPTH_24 << AUD_CTRL_DATA_WIDTH_SHIFT);
  		break;
  	case 32:
! 		val |= (BIT_DEPTH_32 << AUD_CTRL_DATA_WIDTH_SHIFT);
  		break;
  	default:
  		return -EINVAL;
  	}
  
! 	val |= active_ch << AUD_CTRL_ACTIVE_CH_SHIFT;
  	writel(val, stream_data->mmio + XLNX_AUD_CTRL);
  
  	val = (params_periods(params) << PERIOD_CFG_PERIODS_SHIFT)
--- 510,538 ----
  	writel(high, stream_data->mmio + XLNX_AUD_BUFF_ADDR_MSB);
  
  	val = readl(stream_data->mmio + XLNX_AUD_CTRL);
+ 	val &= ~(AUD_CTRL_DATA_WIDTH_MASK | AUD_CTRL_ACTIVE_CH_MASK);
  	bits_per_sample = params_width(params);
  	switch (bits_per_sample) {
  	case 8:
! 		val |= FIELD_PREP(AUD_CTRL_DATA_WIDTH_MASK, BIT_DEPTH_8);
  		break;
  	case 16:
! 		val |= FIELD_PREP(AUD_CTRL_DATA_WIDTH_MASK, BIT_DEPTH_16);
  		break;
  	case 20:
! 		val |= FIELD_PREP(AUD_CTRL_DATA_WIDTH_MASK, BIT_DEPTH_20);
  		break;
  	case 24:
! 		val |= FIELD_PREP(AUD_CTRL_DATA_WIDTH_MASK, BIT_DEPTH_24);
  		break;
  	case 32:
! 		val |= FIELD_PREP(AUD_CTRL_DATA_WIDTH_MASK, BIT_DEPTH_32);
  		break;
  	default:
  		return -EINVAL;
  	}
  
! 	val |= FIELD_PREP(AUD_CTRL_ACTIVE_CH_MASK, active_ch);
  	writel(val, stream_data->mmio + XLNX_AUD_CTRL);
  
  	val = (params_periods(params) << PERIOD_CFG_PERIODS_SHIFT)
```

```console
shell$ diff -p linux-6.12.117/sound/soc/xilinx/xlnx_formatter_pcm.c linux-6.12.117-xlnx-v2025.1/sound/soc/xilinx/xlnx_formatter_pcm.c
*** linux-6.12.117/sound/soc/xilinx/xlnx_formatter_pcm.c	2026-12-01 05:44:48.939644611 +0900
--- linux-6.12.117-xlnx-v2025.1/sound/soc/xilinx/xlnx_formatter_pcm.c	2026-12-02 03:23:21.396876315 +0900
***************
*** 1,22 ****
  // SPDX-License-Identifier: GPL-2.0
! //
! // Xilinx ASoC audio formatter support
! //
! // Copyright (C) 2018 Xilinx, Inc.
! //
! // Author: Maruthi Srinivas Bayyavarapu <maruthis@xilinx.com>
  
  #include <linux/clk.h>
  #include <linux/io.h>
  #include <linux/module.h>
  #include <linux/of_address.h>
  #include <linux/of_irq.h>
  #include <linux/sizes.h>
  
  #include <sound/asoundef.h>
  #include <sound/soc.h>
  #include <sound/pcm_params.h>
  
  #define DRV_NAME "xlnx_formatter_pcm"
  
  #define XLNX_S2MM_OFFSET	0
--- 1,26 ----
  // SPDX-License-Identifier: GPL-2.0
! /*
!  * Xilinx ASoC audio formatter support
!  *
!  * Copyright (C) 2018 Xilinx, Inc.
!  *
!  */
  
  #include <linux/clk.h>
+ #include <linux/dma-mapping.h>
  #include <linux/io.h>
  #include <linux/module.h>
  #include <linux/of_address.h>
  #include <linux/of_irq.h>
+ #include <linux/platform_device.h>
  #include <linux/sizes.h>
  
  #include <sound/asoundef.h>
  #include <sound/soc.h>
  #include <sound/pcm_params.h>
  
+ #include "xlnx_snd_common.h"
+ 
  #define DRV_NAME "xlnx_formatter_pcm"
  
  #define XLNX_S2MM_OFFSET	0
***************
*** 57,63 ****
--- 61,69 ----
  #define CFG_S2MM_XFER_SHIFT	29
  #define CFG_S2MM_PKG_MASK	BIT(28)
  
+ #define AUD_CTRL_DATA_WIDTH_MASK	GENMASK(18, 16)
  #define AUD_CTRL_DATA_WIDTH_SHIFT	16
+ #define AUD_CTRL_ACTIVE_CH_MASK		GENMASK(22, 19)
  #define AUD_CTRL_ACTIVE_CH_SHIFT	19
  #define PERIOD_CFG_PERIODS_SHIFT	16
  
*************** struct xlnx_pcm_drv_data {
*** 83,89 ****
--- 89,100 ----
  	int mm2s_irq;
  	struct snd_pcm_substream *play_stream;
  	struct snd_pcm_substream *capture_stream;
+ 	struct platform_device *pdev;
+ 	struct device_node *nodes[XLNX_MAX_PATHS];
  	struct clk *axi_clk;
+ 	struct clk *mm2s_axis_clk;
+ 	struct clk *s2mm_axis_clk;
+ 	struct clk *aud_mclk;
  	unsigned int sysclk;
  };
  
*************** static const struct snd_pcm_hardware xln
*** 110,116 ****
  	.formats = SNDRV_PCM_FMTBIT_S8 | SNDRV_PCM_FMTBIT_S16_LE |
  		   SNDRV_PCM_FMTBIT_S24_LE,
  	.channels_min = 2,
! 	.channels_max = 2,
  	.rates = SNDRV_PCM_RATE_8000_192000,
  	.rate_min = 8000,
  	.rate_max = 192000,
--- 121,127 ----
  	.formats = SNDRV_PCM_FMTBIT_S8 | SNDRV_PCM_FMTBIT_S16_LE |
  		   SNDRV_PCM_FMTBIT_S24_LE,
  	.channels_min = 2,
! 	.channels_max = 8,
  	.rates = SNDRV_PCM_RATE_8000_192000,
  	.rate_min = 8000,
  	.rate_max = 192000,
*************** static int xlnx_formatter_pcm_reset(void
*** 248,263 ****
  {
  	u32 val, retries = 0;
  
! 	val = readl(mmio_base + XLNX_AUD_CTRL);
  	val |= AUD_CTRL_RESET_MASK;
! 	writel(val, mmio_base + XLNX_AUD_CTRL);
  
! 	val = readl(mmio_base + XLNX_AUD_CTRL);
  	/* Poll for maximum timeout of approximately 100ms (1 * 100)*/
  	while ((val & AUD_CTRL_RESET_MASK) && (retries < 100)) {
  		mdelay(1);
  		retries++;
! 		val = readl(mmio_base + XLNX_AUD_CTRL);
  	}
  	if (val & AUD_CTRL_RESET_MASK)
  		return -ENODEV;
--- 259,274 ----
  {
  	u32 val, retries = 0;
  
! 	val = ioread32(mmio_base + XLNX_AUD_CTRL);
  	val |= AUD_CTRL_RESET_MASK;
! 	iowrite32(val, mmio_base + XLNX_AUD_CTRL);
  
! 	val = ioread32(mmio_base + XLNX_AUD_CTRL);
  	/* Poll for maximum timeout of approximately 100ms (1 * 100)*/
  	while ((val & AUD_CTRL_RESET_MASK) && (retries < 100)) {
  		mdelay(1);
  		retries++;
! 		val = ioread32(mmio_base + XLNX_AUD_CTRL);
  	}
  	if (val & AUD_CTRL_RESET_MASK)
  		return -ENODEV;
*************** static void xlnx_formatter_disable_irqs(
*** 269,280 ****
  {
  	u32 val;
  
! 	val = readl(mmio_base + XLNX_AUD_CTRL);
  	val &= ~AUD_CTRL_IOC_IRQ_MASK;
  	if (stream == SNDRV_PCM_STREAM_CAPTURE)
  		val &= ~AUD_CTRL_TOUT_IRQ_MASK;
  
! 	writel(val, mmio_base + XLNX_AUD_CTRL);
  }
  
  static irqreturn_t xlnx_mm2s_irq_handler(int irq, void *arg)
--- 280,291 ----
  {
  	u32 val;
  
! 	val = ioread32(mmio_base + XLNX_AUD_CTRL);
  	val &= ~AUD_CTRL_IOC_IRQ_MASK;
  	if (stream == SNDRV_PCM_STREAM_CAPTURE)
  		val &= ~AUD_CTRL_TOUT_IRQ_MASK;
  
! 	iowrite32(val, mmio_base + XLNX_AUD_CTRL);
  }
  
  static irqreturn_t xlnx_mm2s_irq_handler(int irq, void *arg)
*************** static irqreturn_t xlnx_mm2s_irq_handler
*** 284,292 ****
  	struct xlnx_pcm_drv_data *adata = arg;
  
  	reg = adata->mmio + XLNX_MM2S_OFFSET + XLNX_AUD_STS;
! 	val = readl(reg);
  	if (val & AUD_STS_IOC_IRQ_MASK) {
! 		writel(val & AUD_STS_IOC_IRQ_MASK, reg);
  		if (adata->play_stream)
  			snd_pcm_period_elapsed(adata->play_stream);
  		return IRQ_HANDLED;
--- 295,303 ----
  	struct xlnx_pcm_drv_data *adata = arg;
  
  	reg = adata->mmio + XLNX_MM2S_OFFSET + XLNX_AUD_STS;
! 	val = ioread32(reg);
  	if (val & AUD_STS_IOC_IRQ_MASK) {
! 		iowrite32(val & AUD_STS_IOC_IRQ_MASK, reg);
  		if (adata->play_stream)
  			snd_pcm_period_elapsed(adata->play_stream);
  		return IRQ_HANDLED;
*************** static irqreturn_t xlnx_s2mm_irq_handler
*** 302,310 ****
  	struct xlnx_pcm_drv_data *adata = arg;
  
  	reg = adata->mmio + XLNX_S2MM_OFFSET + XLNX_AUD_STS;
! 	val = readl(reg);
  	if (val & AUD_STS_IOC_IRQ_MASK) {
! 		writel(val & AUD_STS_IOC_IRQ_MASK, reg);
  		if (adata->capture_stream)
  			snd_pcm_period_elapsed(adata->capture_stream);
  		return IRQ_HANDLED;
--- 313,321 ----
  	struct xlnx_pcm_drv_data *adata = arg;
  
  	reg = adata->mmio + XLNX_S2MM_OFFSET + XLNX_AUD_STS;
! 	val = ioread32(reg);
  	if (val & AUD_STS_IOC_IRQ_MASK) {
! 		iowrite32(val & AUD_STS_IOC_IRQ_MASK, reg);
  		if (adata->capture_stream)
  			snd_pcm_period_elapsed(adata->capture_stream);
  		return IRQ_HANDLED;
*************** static int xlnx_formatter_pcm_open(struc
*** 330,336 ****
  	u32 ch_count_mask, ch_count_shift, data_xfer_mode, data_xfer_shift;
  	struct xlnx_pcm_stream_param *stream_data;
  	struct snd_pcm_runtime *runtime = substream->runtime;
! 	struct xlnx_pcm_drv_data *adata = dev_get_drvdata(component->dev);
  
  	if (substream->stream == SNDRV_PCM_STREAM_PLAYBACK &&
  	    !adata->mm2s_presence)
--- 341,352 ----
  	u32 ch_count_mask, ch_count_shift, data_xfer_mode, data_xfer_shift;
  	struct xlnx_pcm_stream_param *stream_data;
  	struct snd_pcm_runtime *runtime = substream->runtime;
! 	struct xlnx_pcm_drv_data *adata;
! 
! 	if (!component)
! 		return -ENODEV;
! 
! 	adata = dev_get_drvdata(component->dev);
  
  	if (substream->stream == SNDRV_PCM_STREAM_PLAYBACK &&
  	    !adata->mm2s_presence)
*************** static int xlnx_formatter_pcm_open(struc
*** 362,371 ****
  		adata->capture_stream = substream;
  	}
  
! 	val = readl(adata->mmio + XLNX_AUD_CORE_CONFIG);
  
  	if (!(val & data_format_mode))
  		stream_data->interleaved = true;
  
  	stream_data->xfer_mode = (val & data_xfer_mode) >> data_xfer_shift;
  	stream_data->ch_limit = (val & ch_count_mask) >> ch_count_shift;
--- 378,389 ----
  		adata->capture_stream = substream;
  	}
  
! 	val = ioread32(adata->mmio + XLNX_AUD_CORE_CONFIG);
  
  	if (!(val & data_format_mode))
  		stream_data->interleaved = true;
+ 	else
+ 		stream_data->interleaved = false;
  
  	stream_data->xfer_mode = (val & data_xfer_mode) >> data_xfer_shift;
  	stream_data->ch_limit = (val & ch_count_mask) >> ch_count_shift;
*************** static int xlnx_formatter_pcm_open(struc
*** 407,415 ****
  	}
  
  	/* enable DMA IOC irq */
! 	val = readl(stream_data->mmio + XLNX_AUD_CTRL);
  	val |= AUD_CTRL_IOC_IRQ_MASK;
! 	writel(val, stream_data->mmio + XLNX_AUD_CTRL);
  
  	return 0;
  
--- 425,433 ----
  	}
  
  	/* enable DMA IOC irq */
! 	val = ioread32(stream_data->mmio + XLNX_AUD_CTRL);
  	val |= AUD_CTRL_IOC_IRQ_MASK;
! 	iowrite32(val, stream_data->mmio + XLNX_AUD_CTRL);
  
  	return 0;
  
*************** static int xlnx_formatter_pcm_close(stru
*** 429,434 ****
--- 447,455 ----
  	struct xlnx_pcm_stream_param *stream_data =
  			substream->runtime->private_data;
  
+ 	if (!component)
+ 		return -ENODEV;
+ 
  	ret = xlnx_formatter_pcm_reset(stream_data->mmio);
  	if (ret) {
  		dev_err(component->dev, "audio formatter reset failed\n");
*************** xlnx_formatter_pcm_pointer(struct snd_so
*** 449,455 ****
  	struct snd_pcm_runtime *runtime = substream->runtime;
  	struct xlnx_pcm_stream_param *stream_data = runtime->private_data;
  
! 	pos = readl(stream_data->mmio + XLNX_AUD_XFER_COUNT);
  
  	if (pos >= stream_data->buffer_size)
  		pos = 0;
--- 470,476 ----
  	struct snd_pcm_runtime *runtime = substream->runtime;
  	struct xlnx_pcm_stream_param *stream_data = runtime->private_data;
  
! 	pos = ioread32(stream_data->mmio + XLNX_AUD_XFER_COUNT);
  
  	if (pos >= stream_data->buffer_size)
  		pos = 0;
*************** static int xlnx_formatter_pcm_hw_params(
*** 461,472 ****
  					struct snd_pcm_substream *substream,
  					struct snd_pcm_hw_params *params)
  {
! 	u32 low, high, active_ch, val, bytes_per_ch, bits_per_sample;
  	u32 aes_reg1_val, aes_reg2_val;
  	u64 size;
  	struct snd_pcm_runtime *runtime = substream->runtime;
  	struct xlnx_pcm_stream_param *stream_data = runtime->private_data;
! 	struct xlnx_pcm_drv_data *adata = dev_get_drvdata(component->dev);
  
  	active_ch = params_channels(params);
  	if (active_ch > stream_data->ch_limit)
--- 482,501 ----
  					struct snd_pcm_substream *substream,
  					struct snd_pcm_hw_params *params)
  {
! 	u32 low, high, active_ch, val, bits_per_sample, bytes_per_ch;
  	u32 aes_reg1_val, aes_reg2_val;
+ 	int status;
  	u64 size;
+ 	struct pl_card_data *prv;
  	struct snd_pcm_runtime *runtime = substream->runtime;
  	struct xlnx_pcm_stream_param *stream_data = runtime->private_data;
! 	struct xlnx_pcm_drv_data *adata;
! 	struct snd_soc_pcm_runtime *rtd = substream->private_data;
! 
! 	if (!component)
! 		return -ENODEV;
! 
! 	adata = dev_get_drvdata(component->dev);
  
  	active_ch = params_channels(params);
  	if (active_ch > stream_data->ch_limit)
*************** static int xlnx_formatter_pcm_hw_params(
*** 486,498 ****
  	}
  
  	if (substream->stream == SNDRV_PCM_STREAM_CAPTURE &&
! 	    stream_data->xfer_mode == AES_TO_PCM) {
! 		val = readl(stream_data->mmio + XLNX_AUD_STS);
  		if (val & AUD_STS_CH_STS_MASK) {
! 			aes_reg1_val = readl(stream_data->mmio +
! 					     XLNX_AUD_CH_STS_START);
! 			aes_reg2_val = readl(stream_data->mmio +
! 					     XLNX_AUD_CH_STS_START + 0x4);
  
  			xlnx_parse_aes_params(aes_reg1_val, aes_reg2_val,
  					      component->dev);
--- 515,534 ----
  	}
  
  	if (substream->stream == SNDRV_PCM_STREAM_CAPTURE &&
! 	    stream_data->xfer_mode == AES_TO_PCM &&
! 	    ((strstr(adata->nodes[XLNX_CAPTURE]->name, "hdmi")) ||
! 	    (strstr(adata->nodes[XLNX_CAPTURE]->name, "sdi")) ||
! 	    (strstr(adata->nodes[XLNX_CAPTURE]->name, "dp")))) {
! 		/*
! 		 * If formatter is in AES_PCM mode for HDMI/SDI capture path,
! 		 * parse AES header
! 		 */
! 		val = ioread32(stream_data->mmio + XLNX_AUD_STS);
  		if (val & AUD_STS_CH_STS_MASK) {
! 			aes_reg1_val = ioread32(stream_data->mmio +
! 					 XLNX_AUD_CH_STS_START);
! 			aes_reg2_val = ioread32(stream_data->mmio +
! 					 XLNX_AUD_CH_STS_START + 0x4);
  
  			xlnx_parse_aes_params(aes_reg1_val, aes_reg2_val,
  					      component->dev);
*************** static int xlnx_formatter_pcm_hw_params(
*** 500,514 ****
  	}
  
  	size = params_buffer_bytes(params);
  
  	stream_data->buffer_size = size;
  
  	low = lower_32_bits(runtime->dma_addr);
  	high = upper_32_bits(runtime->dma_addr);
! 	writel(low, stream_data->mmio + XLNX_AUD_BUFF_ADDR_LSB);
! 	writel(high, stream_data->mmio + XLNX_AUD_BUFF_ADDR_MSB);
  
! 	val = readl(stream_data->mmio + XLNX_AUD_CTRL);
  	bits_per_sample = params_width(params);
  	switch (bits_per_sample) {
  	case 8:
--- 536,554 ----
  	}
  
  	size = params_buffer_bytes(params);
+ 	status = snd_pcm_lib_malloc_pages(substream, size);
+ 	if (status < 0)
+ 		return status;
  
  	stream_data->buffer_size = size;
  
  	low = lower_32_bits(runtime->dma_addr);
  	high = upper_32_bits(runtime->dma_addr);
! 	iowrite32(low, stream_data->mmio + XLNX_AUD_BUFF_ADDR_LSB);
! 	iowrite32(high, stream_data->mmio + XLNX_AUD_BUFF_ADDR_MSB);
  
! 	val = ioread32(stream_data->mmio + XLNX_AUD_CTRL);
! 	val &= ~AUD_CTRL_DATA_WIDTH_MASK;
  	bits_per_sample = params_width(params);
  	switch (bits_per_sample) {
  	case 8:
*************** static int xlnx_formatter_pcm_hw_params(
*** 526,550 ****
  	case 32:
  		val |= (BIT_DEPTH_32 << AUD_CTRL_DATA_WIDTH_SHIFT);
  		break;
- 	default:
- 		return -EINVAL;
  	}
  
  	val |= active_ch << AUD_CTRL_ACTIVE_CH_SHIFT;
! 	writel(val, stream_data->mmio + XLNX_AUD_CTRL);
  
  	val = (params_periods(params) << PERIOD_CFG_PERIODS_SHIFT)
  		| params_period_bytes(params);
! 	writel(val, stream_data->mmio + XLNX_AUD_PERIOD_CONFIG);
  	bytes_per_ch = DIV_ROUND_UP(params_period_bytes(params), active_ch);
! 	writel(bytes_per_ch, stream_data->mmio + XLNX_BYTES_PER_CH);
  
  	return 0;
  }
  
  static int xlnx_formatter_pcm_trigger(struct snd_soc_component *component,
! 				      struct snd_pcm_substream *substream,
! 				      int cmd)
  {
  	u32 val;
  	struct xlnx_pcm_stream_param *stream_data =
--- 566,600 ----
  	case 32:
  		val |= (BIT_DEPTH_32 << AUD_CTRL_DATA_WIDTH_SHIFT);
  		break;
  	}
  
+ 	val &= ~AUD_CTRL_ACTIVE_CH_MASK;
  	val |= active_ch << AUD_CTRL_ACTIVE_CH_SHIFT;
! 	iowrite32(val, stream_data->mmio + XLNX_AUD_CTRL);
  
  	val = (params_periods(params) << PERIOD_CFG_PERIODS_SHIFT)
  		| params_period_bytes(params);
! 	iowrite32(val, stream_data->mmio + XLNX_AUD_PERIOD_CONFIG);
  	bytes_per_ch = DIV_ROUND_UP(params_period_bytes(params), active_ch);
! 	iowrite32(bytes_per_ch, stream_data->mmio + XLNX_BYTES_PER_CH);
! 
! 	if (substream->stream == SNDRV_PCM_STREAM_PLAYBACK) {
! 		prv = snd_soc_card_get_drvdata(rtd->card);
! 		iowrite32(prv->mclk_ratio,
! 			  stream_data->mmio + XLNX_AUD_FS_MULTIPLIER);
! 	}
  
  	return 0;
  }
  
+ static int xlnx_formatter_pcm_hw_free(struct snd_soc_component *component,
+ 				      struct snd_pcm_substream *substream)
+ {
+ 	return snd_pcm_lib_free_pages(substream);
+ }
+ 
  static int xlnx_formatter_pcm_trigger(struct snd_soc_component *component,
! 				      struct snd_pcm_substream *substream, int cmd)
  {
  	u32 val;
  	struct xlnx_pcm_stream_param *stream_data =
*************** static int xlnx_formatter_pcm_trigger(st
*** 554,569 ****
  	case SNDRV_PCM_TRIGGER_START:
  	case SNDRV_PCM_TRIGGER_PAUSE_RELEASE:
  	case SNDRV_PCM_TRIGGER_RESUME:
! 		val = readl(stream_data->mmio + XLNX_AUD_CTRL);
  		val |= AUD_CTRL_DMA_EN_MASK;
! 		writel(val, stream_data->mmio + XLNX_AUD_CTRL);
  		break;
  	case SNDRV_PCM_TRIGGER_STOP:
  	case SNDRV_PCM_TRIGGER_PAUSE_PUSH:
  	case SNDRV_PCM_TRIGGER_SUSPEND:
! 		val = readl(stream_data->mmio + XLNX_AUD_CTRL);
  		val &= ~AUD_CTRL_DMA_EN_MASK;
! 		writel(val, stream_data->mmio + XLNX_AUD_CTRL);
  		break;
  	}
  
--- 604,619 ----
  	case SNDRV_PCM_TRIGGER_START:
  	case SNDRV_PCM_TRIGGER_PAUSE_RELEASE:
  	case SNDRV_PCM_TRIGGER_RESUME:
! 		val = ioread32(stream_data->mmio + XLNX_AUD_CTRL);
  		val |= AUD_CTRL_DMA_EN_MASK;
! 		iowrite32(val, stream_data->mmio + XLNX_AUD_CTRL);
  		break;
  	case SNDRV_PCM_TRIGGER_STOP:
  	case SNDRV_PCM_TRIGGER_PAUSE_PUSH:
  	case SNDRV_PCM_TRIGGER_SUSPEND:
! 		val = ioread32(stream_data->mmio + XLNX_AUD_CTRL);
  		val &= ~AUD_CTRL_DMA_EN_MASK;
! 		iowrite32(val, stream_data->mmio + XLNX_AUD_CTRL);
  		break;
  	}
  
*************** static int xlnx_formatter_pcm_trigger(st
*** 573,600 ****
  static int xlnx_formatter_pcm_new(struct snd_soc_component *component,
  				  struct snd_soc_pcm_runtime *rtd)
  {
! 	snd_pcm_set_managed_buffer_all(rtd->pcm,
! 			SNDRV_DMA_TYPE_DEV, component->dev,
! 			xlnx_pcm_hardware.buffer_bytes_max,
! 			xlnx_pcm_hardware.buffer_bytes_max);
  	return 0;
  }
  
  static const struct snd_soc_component_driver xlnx_asoc_component = {
! 	.name			= DRV_NAME,
! 	.set_sysclk		= xlnx_formatter_set_sysclk,
! 	.open			= xlnx_formatter_pcm_open,
! 	.close			= xlnx_formatter_pcm_close,
! 	.hw_params		= xlnx_formatter_pcm_hw_params,
! 	.trigger		= xlnx_formatter_pcm_trigger,
! 	.pointer		= xlnx_formatter_pcm_pointer,
! 	.pcm_construct		= xlnx_formatter_pcm_new,
  };
  
  static int xlnx_formatter_pcm_probe(struct platform_device *pdev)
  {
  	int ret;
  	u32 val;
  	struct xlnx_pcm_drv_data *aud_drv_data;
  	struct device *dev = &pdev->dev;
  
--- 623,761 ----
  static int xlnx_formatter_pcm_new(struct snd_soc_component *component,
  				  struct snd_soc_pcm_runtime *rtd)
  {
! 	if (!component)
! 		return -ENODEV;
! 
! 	snd_pcm_lib_preallocate_pages_for_all(rtd->pcm,
! 					      SNDRV_DMA_TYPE_DEV,
! 					      component->dev,
! 					      xlnx_pcm_hardware.buffer_bytes_max,
! 					      xlnx_pcm_hardware.buffer_bytes_max);
  	return 0;
  }
  
  static const struct snd_soc_component_driver xlnx_asoc_component = {
! 	.name		= DRV_NAME,
! 	.set_sysclk	= xlnx_formatter_set_sysclk,
! 	.open		= xlnx_formatter_pcm_open,
! 	.close		= xlnx_formatter_pcm_close,
! 	.hw_params	= xlnx_formatter_pcm_hw_params,
! 	.hw_free	= xlnx_formatter_pcm_hw_free,
! 	.trigger	= xlnx_formatter_pcm_trigger,
! 	.pointer	= xlnx_formatter_pcm_pointer,
! 	.pcm_construct	= xlnx_formatter_pcm_new,
  };
  
+ static int configure_mm2s(struct xlnx_pcm_drv_data *aud_drv_data,
+ 			  struct platform_device *pdev)
+ {
+ 	int ret;
+ 	struct device *dev = &pdev->dev;
+ 
+ 	aud_drv_data->mm2s_axis_clk = devm_clk_get_enabled(dev, "m_axis_mm2s_aclk");
+ 	if (IS_ERR(aud_drv_data->mm2s_axis_clk)) {
+ 		ret = PTR_ERR(aud_drv_data->mm2s_axis_clk);
+ 		dev_err(dev, "failed to get m_axis_mm2s_aclk(%d)\n", ret);
+ 		return ret;
+ 	}
+ 
+ 	aud_drv_data->aud_mclk = devm_clk_get_enabled(dev, "aud_mclk");
+ 	if (IS_ERR(aud_drv_data->aud_mclk)) {
+ 		ret = PTR_ERR(aud_drv_data->aud_mclk);
+ 		dev_err(dev, "failed to get aud_mclk(%d)\n", ret);
+ 		return ret;
+ 	}
+ 
+ 	aud_drv_data->mm2s_irq = platform_get_irq_byname(pdev,
+ 							 "irq_mm2s");
+ 	if (aud_drv_data->mm2s_irq < 0)
+ 		return aud_drv_data->mm2s_irq;
+ 
+ 	ret = devm_request_irq(dev, aud_drv_data->mm2s_irq,
+ 			       xlnx_mm2s_irq_handler, 0,
+ 			       "xlnx_formatter_pcm_mm2s_irq", aud_drv_data);
+ 	if (ret) {
+ 		dev_err(dev, "xlnx audio mm2s irq request failed\n");
+ 		return ret;
+ 	}
+ 	ret = xlnx_formatter_pcm_reset(aud_drv_data->mmio +
+ 				       XLNX_MM2S_OFFSET);
+ 	if (ret) {
+ 		dev_err(dev, "audio formatter reset failed\n");
+ 		return ret;
+ 	}
+ 	xlnx_formatter_disable_irqs(aud_drv_data->mmio +
+ 				    XLNX_MM2S_OFFSET,
+ 				    SNDRV_PCM_STREAM_PLAYBACK);
+ 
+ 	aud_drv_data->nodes[XLNX_PLAYBACK] =
+ 		of_parse_phandle(dev->of_node, "xlnx,tx", 0);
+ 	if (!aud_drv_data->nodes[XLNX_PLAYBACK])
+ 		dev_err(dev, "tx node not found\n");
+ 	else
+ 		dev_info(dev,
+ 			 "sound card device will use DAI link: %s\n",
+ 			 (aud_drv_data->nodes[XLNX_PLAYBACK])->name);
+ 	of_node_put(aud_drv_data->nodes[XLNX_PLAYBACK]);
+ 
+ 	aud_drv_data->mm2s_presence = true;
+ 	return 0;
+ }
+ 
+ static int configure_s2mm(struct xlnx_pcm_drv_data *aud_drv_data,
+ 			  struct platform_device *pdev)
+ {
+ 	int ret;
+ 	struct device *dev = &pdev->dev;
+ 
+ 	aud_drv_data->s2mm_axis_clk = devm_clk_get_enabled(dev, "s_axis_s2mm_aclk");
+ 	if (IS_ERR(aud_drv_data->s2mm_axis_clk)) {
+ 		ret = PTR_ERR(aud_drv_data->s2mm_axis_clk);
+ 		dev_err(dev, "failed to get s_axis_s2mm_aclk(%d)\n", ret);
+ 		return ret;
+ 	}
+ 
+ 	aud_drv_data->s2mm_irq = platform_get_irq_byname(pdev,
+ 							 "irq_s2mm");
+ 	if (aud_drv_data->s2mm_irq < 0)
+ 		return aud_drv_data->s2mm_irq;
+ 
+ 	ret = devm_request_irq(dev, aud_drv_data->s2mm_irq,
+ 			       xlnx_s2mm_irq_handler, 0,
+ 			       "xlnx_formatter_pcm_s2mm_irq",
+ 			       aud_drv_data);
+ 	if (ret) {
+ 		dev_err(dev, "xlnx audio s2mm irq request failed\n");
+ 		return ret;
+ 	}
+ 	ret = xlnx_formatter_pcm_reset(aud_drv_data->mmio +
+ 				       XLNX_S2MM_OFFSET);
+ 	if (ret) {
+ 		dev_err(dev, "audio formatter reset failed\n");
+ 		return ret;
+ 	}
+ 	xlnx_formatter_disable_irqs(aud_drv_data->mmio +
+ 				    XLNX_S2MM_OFFSET,
+ 				    SNDRV_PCM_STREAM_CAPTURE);
+ 
+ 	aud_drv_data->nodes[XLNX_CAPTURE] =
+ 		of_parse_phandle(dev->of_node, "xlnx,rx", 0);
+ 	if (!aud_drv_data->nodes[XLNX_CAPTURE])
+ 		dev_err(dev, "rx node not found\n");
+ 	else
+ 		dev_info(dev, "sound card device will use DAI link: %s\n",
+ 			 (aud_drv_data->nodes[XLNX_CAPTURE])->name);
+ 	of_node_put(aud_drv_data->nodes[XLNX_CAPTURE]);
+ 
+ 	aud_drv_data->s2mm_presence = true;
+ 	return 0;
+ }
+ 
  static int xlnx_formatter_pcm_probe(struct platform_device *pdev)
  {
  	int ret;
  	u32 val;
+ 	size_t pdata_size;
  	struct xlnx_pcm_drv_data *aud_drv_data;
  	struct device *dev = &pdev->dev;
  
*************** static int xlnx_formatter_pcm_probe(stru
*** 602,680 ****
  	if (!aud_drv_data)
  		return -ENOMEM;
  
! 	aud_drv_data->axi_clk = devm_clk_get(dev, "s_axi_lite_aclk");
  	if (IS_ERR(aud_drv_data->axi_clk)) {
  		ret = PTR_ERR(aud_drv_data->axi_clk);
  		dev_err(dev, "failed to get s_axi_lite_aclk(%d)\n", ret);
  		return ret;
  	}
- 	ret = clk_prepare_enable(aud_drv_data->axi_clk);
- 	if (ret) {
- 		dev_err(dev,
- 			"failed to enable s_axi_lite_aclk(%d)\n", ret);
- 		return ret;
- 	}
  
  	aud_drv_data->mmio = devm_platform_ioremap_resource(pdev, 0);
  	if (IS_ERR(aud_drv_data->mmio)) {
  		dev_err(dev, "audio formatter ioremap failed\n");
! 		ret = PTR_ERR(aud_drv_data->mmio);
! 		goto clk_err;
  	}
  
! 	val = readl(aud_drv_data->mmio + XLNX_AUD_CORE_CONFIG);
  	if (val & AUD_CFG_MM2S_MASK) {
! 		aud_drv_data->mm2s_presence = true;
! 		ret = xlnx_formatter_pcm_reset(aud_drv_data->mmio +
! 					       XLNX_MM2S_OFFSET);
! 		if (ret) {
! 			dev_err(dev, "audio formatter reset failed\n");
! 			goto clk_err;
! 		}
! 		xlnx_formatter_disable_irqs(aud_drv_data->mmio +
! 					    XLNX_MM2S_OFFSET,
! 					    SNDRV_PCM_STREAM_PLAYBACK);
! 
! 		aud_drv_data->mm2s_irq = platform_get_irq_byname(pdev,
! 								 "irq_mm2s");
! 		if (aud_drv_data->mm2s_irq < 0) {
! 			ret = aud_drv_data->mm2s_irq;
! 			goto clk_err;
! 		}
! 		ret = devm_request_irq(dev, aud_drv_data->mm2s_irq,
! 				       xlnx_mm2s_irq_handler, 0,
! 				       "xlnx_formatter_pcm_mm2s_irq", aud_drv_data);
! 		if (ret) {
! 			dev_err(dev, "xlnx audio mm2s irq request failed\n");
! 			goto clk_err;
! 		}
  	}
  	if (val & AUD_CFG_S2MM_MASK) {
! 		aud_drv_data->s2mm_presence = true;
! 		ret = xlnx_formatter_pcm_reset(aud_drv_data->mmio +
! 					       XLNX_S2MM_OFFSET);
! 		if (ret) {
! 			dev_err(dev, "audio formatter reset failed\n");
! 			goto clk_err;
! 		}
! 		xlnx_formatter_disable_irqs(aud_drv_data->mmio +
! 					    XLNX_S2MM_OFFSET,
! 					    SNDRV_PCM_STREAM_CAPTURE);
! 
! 		aud_drv_data->s2mm_irq = platform_get_irq_byname(pdev,
! 								 "irq_s2mm");
! 		if (aud_drv_data->s2mm_irq < 0) {
! 			ret = aud_drv_data->s2mm_irq;
! 			goto clk_err;
! 		}
! 		ret = devm_request_irq(dev, aud_drv_data->s2mm_irq,
! 				       xlnx_s2mm_irq_handler, 0,
! 				       "xlnx_formatter_pcm_s2mm_irq",
! 				       aud_drv_data);
! 		if (ret) {
! 			dev_err(dev, "xlnx audio s2mm irq request failed\n");
! 			goto clk_err;
! 		}
  	}
  
  	dev_set_drvdata(dev, aud_drv_data);
--- 763,798 ----
  	if (!aud_drv_data)
  		return -ENOMEM;
  
! 	ret = dma_set_mask_and_coherent(dev, DMA_BIT_MASK(64));
! 	if (ret) {
! 		dev_err(dev, "higher dma address mapping failed %d\n", ret);
! 		return ret;
! 	}
! 
! 	aud_drv_data->axi_clk = devm_clk_get_enabled(dev, "s_axi_lite_aclk");
  	if (IS_ERR(aud_drv_data->axi_clk)) {
  		ret = PTR_ERR(aud_drv_data->axi_clk);
  		dev_err(dev, "failed to get s_axi_lite_aclk(%d)\n", ret);
  		return ret;
  	}
  
  	aud_drv_data->mmio = devm_platform_ioremap_resource(pdev, 0);
  	if (IS_ERR(aud_drv_data->mmio)) {
  		dev_err(dev, "audio formatter ioremap failed\n");
! 		return PTR_ERR(aud_drv_data->mmio);
  	}
  
! 	val = ioread32(aud_drv_data->mmio + XLNX_AUD_CORE_CONFIG);
  	if (val & AUD_CFG_MM2S_MASK) {
! 		ret = configure_mm2s(aud_drv_data, pdev);
! 		if (ret)
! 			return ret;
  	}
+ 
  	if (val & AUD_CFG_S2MM_MASK) {
! 		ret = configure_s2mm(aud_drv_data, pdev);
! 		if (ret)
! 			return ret;
  	}
  
  	dev_set_drvdata(dev, aud_drv_data);
*************** static int xlnx_formatter_pcm_probe(stru
*** 683,696 ****
  					      NULL, 0);
  	if (ret) {
  		dev_err(dev, "pcm platform device register failed\n");
! 		goto clk_err;
  	}
  
! 	return 0;
  
! clk_err:
! 	clk_disable_unprepare(aud_drv_data->axi_clk);
! 	return ret;
  }
  
  static void xlnx_formatter_pcm_remove(struct platform_device *pdev)
--- 801,823 ----
  					      NULL, 0);
  	if (ret) {
  		dev_err(dev, "pcm platform device register failed\n");
! 		return ret;
  	}
  
! 	pdata_size = sizeof(aud_drv_data->nodes);
! 	if (aud_drv_data->nodes[XLNX_PLAYBACK] ||
! 	    aud_drv_data->nodes[XLNX_CAPTURE])
! 		aud_drv_data->pdev =
! 			platform_device_register_resndata(dev, "xlnx_snd_card",
! 							  PLATFORM_DEVID_AUTO,
! 							  NULL, 0,
! 							  &aud_drv_data->nodes,
! 							  pdata_size);
! 	if (!aud_drv_data->pdev)
! 		dev_err(dev, "sound card device creation failed\n");
  
! 	dev_info(dev, "pcm platform device registered\n");
! 	return 0;
  }
  
  static void xlnx_formatter_pcm_remove(struct platform_device *pdev)
*************** static void xlnx_formatter_pcm_remove(st
*** 698,703 ****
--- 825,832 ----
  	int ret = 0;
  	struct xlnx_pcm_drv_data *adata = dev_get_drvdata(&pdev->dev);
  
+ 	platform_device_unregister(adata->pdev);
+ 
  	if (adata->s2mm_presence)
  		ret = xlnx_formatter_pcm_reset(adata->mmio + XLNX_S2MM_OFFSET);
  
*************** static void xlnx_formatter_pcm_remove(st
*** 707,714 ****
  
  	if (ret)
  		dev_err(&pdev->dev, "audio formatter reset failed\n");
- 
- 	clk_disable_unprepare(adata->axi_clk);
  }
  
  static const struct of_device_id xlnx_formatter_pcm_of_match[] = {
--- 836,841 ----
```

###### Make 301_sound-soc-xilinx.patch

```console
shell$ rm sound/soc/xilinx/xlnx_formatter_pcm.c.orig
shell$ rm sound/soc/xilinx/xlnx_formatter_pcm.c.rej
shell$ cp ../linux-6.12.117-xlnx-v2025.1/sound/soc/xilinx/xlnx_formatter_pcm.c sound/soc/xilinx/xlnx_formatter_pcm.c
shell$ patch sound/soc/xilinx/xlnx_formatter_pcm.c << 'EOT'
--- sound/soc/xilinx/xlnx_formatter_pcm.c	2026-12-03 11:23:47.244606421 +0900
+++ sound/soc/xilinx/xlnx_formatter_pcm.c	2026-12-03 11:23:29.565871977 +0900
@@ -6,6 +6,7 @@
  *
  */
 
+#include <linux/bitfield.h>
 #include <linux/clk.h>
 #include <linux/dma-mapping.h>
 #include <linux/io.h>
@@ -62,9 +63,7 @@
 #define CFG_S2MM_PKG_MASK	BIT(28)
 
 #define AUD_CTRL_DATA_WIDTH_MASK	GENMASK(18, 16)
-#define AUD_CTRL_DATA_WIDTH_SHIFT	16
 #define AUD_CTRL_ACTIVE_CH_MASK		GENMASK(22, 19)
-#define AUD_CTRL_ACTIVE_CH_SHIFT	19
 #define PERIOD_CFG_PERIODS_SHIFT	16
 
 #define PERIODS_MIN		2
@@ -548,28 +547,27 @@
 	iowrite32(high, stream_data->mmio + XLNX_AUD_BUFF_ADDR_MSB);
 
 	val = ioread32(stream_data->mmio + XLNX_AUD_CTRL);
-	val &= ~AUD_CTRL_DATA_WIDTH_MASK;
+	val &= ~(AUD_CTRL_DATA_WIDTH_MASK | AUD_CTRL_ACTIVE_CH_MASK);
 	bits_per_sample = params_width(params);
 	switch (bits_per_sample) {
 	case 8:
-		val |= (BIT_DEPTH_8 << AUD_CTRL_DATA_WIDTH_SHIFT);
+		val |= FIELD_PREP(AUD_CTRL_DATA_WIDTH_MASK, BIT_DEPTH_8);
 		break;
 	case 16:
-		val |= (BIT_DEPTH_16 << AUD_CTRL_DATA_WIDTH_SHIFT);
+		val |= FIELD_PREP(AUD_CTRL_DATA_WIDTH_MASK, BIT_DEPTH_16);
 		break;
 	case 20:
-		val |= (BIT_DEPTH_20 << AUD_CTRL_DATA_WIDTH_SHIFT);
+		val |= FIELD_PREP(AUD_CTRL_DATA_WIDTH_MASK, BIT_DEPTH_20);
 		break;
 	case 24:
-		val |= (BIT_DEPTH_24 << AUD_CTRL_DATA_WIDTH_SHIFT);
+		val |= FIELD_PREP(AUD_CTRL_DATA_WIDTH_MASK, BIT_DEPTH_24);
 		break;
 	case 32:
-		val |= (BIT_DEPTH_32 << AUD_CTRL_DATA_WIDTH_SHIFT);
+		val |= FIELD_PREP(AUD_CTRL_DATA_WIDTH_MASK, BIT_DEPTH_32);
 		break;
 	}
 
-	val &= ~AUD_CTRL_ACTIVE_CH_MASK;
-	val |= active_ch << AUD_CTRL_ACTIVE_CH_SHIFT;
+	val |= FIELD_PREP(AUD_CTRL_ACTIVE_CH_MASK, active_ch);
 	iowrite32(val, stream_data->mmio + XLNX_AUD_CTRL);
 
 	val = (params_periods(params) << PERIOD_CFG_PERIODS_SHIFT)
@@ -635,15 +633,15 @@
 }
 
 static const struct snd_soc_component_driver xlnx_asoc_component = {
-	.name		= DRV_NAME,
-	.set_sysclk	= xlnx_formatter_set_sysclk,
-	.open		= xlnx_formatter_pcm_open,
-	.close		= xlnx_formatter_pcm_close,
-	.hw_params	= xlnx_formatter_pcm_hw_params,
-	.hw_free	= xlnx_formatter_pcm_hw_free,
-	.trigger	= xlnx_formatter_pcm_trigger,
-	.pointer	= xlnx_formatter_pcm_pointer,
-	.pcm_construct	= xlnx_formatter_pcm_new,
+	.name			= DRV_NAME,
+	.set_sysclk		= xlnx_formatter_set_sysclk,
+	.open			= xlnx_formatter_pcm_open,
+	.close			= xlnx_formatter_pcm_close,
+	.hw_params		= xlnx_formatter_pcm_hw_params,
+	.hw_free        	= xlnx_formatter_pcm_hw_free,
+	.trigger		= xlnx_formatter_pcm_trigger,
+	.pointer		= xlnx_formatter_pcm_pointer,
+	.pcm_construct		= xlnx_formatter_pcm_new,
 };
 
 static int configure_mm2s(struct xlnx_pcm_drv_data *aud_drv_data,
EOT
```

```console
shell$ git add --all
shell$ git commit -m "[patch] 301_sound-soc-xilinx.patch"
shell$ git diff HEAD^ > ../patches/linux-6.12.120-xlnx-v2025.1/301_sound-soc-xilinx.patch
```
##### 999_other-document.patch

###### MAINTAINERS

```console
shell$ diff -p linux-6.12.117/MAINTAINERS linux-6.12.120/MAINTAINERS
*** linux-6.12.117/MAINTAINERS	2026-12-01 05:44:43.959568768 +0900
--- linux-6.12.120/MAINTAINERS	2026-12-02 03:25:13.122054230 +0900
*************** T:	git https://gitlab.freedesktop.org/dr
*** 7245,7250 ****
--- 7245,7251 ----
  F:	Documentation/devicetree/bindings/display/msm/
  F:	drivers/gpu/drm/ci/xfails/msm*
  F:	drivers/gpu/drm/msm/
+ F:	include/dt-bindings/clock/qcom,dsi-phy-28nm.h
  F:	include/uapi/drm/msm_drm.h
  
  DRM DRIVER FOR NOVATEK NT35510 PANELS
```

###### Make 999_other-document.patch

```
shell$ cd linux-6.12.120-xlnx-v2025.1
shell$ git checkout linux-6.12.120-xlnx-v2025.1-2
shell$ patch -p1 < ../patches/linux-6.12.117-xlnx-v2025.1/999_other-document.patch
patching file MAINTAINERS
Hunk #3 succeeded at 7837 (offset 1 line).
Hunk #4 succeeded at 9006 (offset 1 line).
Hunk #5 succeeded at 11172 (offset 1 line).
Hunk #6 succeeded at 19817 (offset 1 line).
Hunk #7 succeeded at 21140 (offset 1 line).
Hunk #8 succeeded at 23848 (offset 1 line).
Hunk #9 succeeded at 24244 (offset 1 line).
Hunk #10 succeeded at 24271 (offset 1 line).
Hunk #11 succeeded at 25482 (offset 1 line).
Hunk #12 succeeded at 25544 (offset 1 line).
Hunk #13 succeeded at 25624 (offset 1 line).
Hunk #14 succeeded at 25732 (offset 1 line).
Hunk #15 succeeded at 25845 (offset 1 line).
Hunk #16 succeeded at 25881 (offset 1 line).
Hunk #17 succeeded at 25911 (offset 1 line).
```

```console
shell$ rm MAINTAINERS.orig
shell$ git add --all
shell$ git commit -m '[patch] 999_other-document.patch'
shell$ git diff HEAD^ > ../patches/linux-6.12.120-xlnx-v2025.1/999_other-document.patch
```

##### 226_drivers-misc-fix.patch

###### Make 226_drivers-misc-fix.patch

```console
shell$ cd linux-6.12.120-xlnx-v2025.1
shell$ git checkout linux-6.12.120-xlnx-v2025.1-2
shell$ patch -p1 < ../patches/linux-6.12.117-xlnx-v2025.1/226_drivers-misc-fix.patch
patching file include/linux/xlnx-ai-engine.h
patching file include/uapi/linux/xlnx-ai-engine.h
```

```console
shell$ git add --all
shell$ git commit -m '[patch] 226_drivers-misc-fix.patch'
shell$ git diff HEAD^ > ../patches/linux-6.12.120-xlnx-v2025.1/226_drivers-misc-fix.patch
```

##### 001_Makefile.patch

###### Make 001_Makefile.patch

```console
shell$ cp patches/linux-6.12.117-xlnx-v2025.1/001_Makefile.patch patches/linux-6.12.120-xlnx-v2025.1/001_Makefile.patch
shell$ patch patches/linux-6.12.120-xlnx-v2025.1/001_Makefile.patch << 'EOT'
*** patches/linux-6.12.117-xlnx-v2025.1/001_Makefile.patch	2026-12-01 05:36:39.819028821 +0900
--- patches/linux-6.12.120-xlnx-v2025.1/001_Makefile.patch	2026-12-01 12:22:19.735986897 +0900
*************** index 02c02eda6..d83d0edfa 100644
*** 5,11 ****
  @@ -2,7 +2,7 @@
   VERSION = 6
   PATCHLEVEL = 12
!  SUBLEVEL = 117
  -EXTRAVERSION =
  +EXTRAVERSION = -zynqmp-fpga
   NAME = Baby Opossum Posse
--- 5,11 ----
  @@ -2,7 +2,7 @@
   VERSION = 6
   PATCHLEVEL = 12
!  SUBLEVEL = 120
  -EXTRAVERSION =
  +EXTRAVERSION = -zynqmp-fpga
   NAME = Baby Opossum Posse
EOT
```
