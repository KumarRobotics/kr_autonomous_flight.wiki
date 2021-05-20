This page explains how to setup the Jetson NX for the quad, installing the main system in the NVME drive.

## Image setup

1. Download the Jetson NX SD Card image from [https://developer.nvidia.com/embedded/downloads](https://developer.nvidia.com/embedded/downloads). 

2. Insert an SD card that has at least 16 GB. It is not required to have a fast card, as we will only use it to boot into the NVME drive.

3. Flash the image as follows:
    ```
    unzip jetson-nx-jp451-sd-card-image.zip
    dd if=sd-blob.img of=/dev/mmcblk0 status=progress bs=1M
    ```

4. Insert the SD card into the Jetson NX. Connect an HDMI monitor. Power the board.

## NVME setup
1. The NVME disk has to be connected into the Jetson before running any command. You can check that the disk is currently connected with
    ```
    blkid | grep nvme
    ```
2. Create two partitions in the disk, a root partition and a swap partition. **The root partition has to be the first one, leaving 16 GB for the swap partition**. Format the root partition with ext4.

3. Download the rootOnNVME repo, and copy the rootfs into the NVME
    ```
    https://github.com/jetsonhacks/rootOnNVMe.git
    cd rootOnNVME
    ./copy-rootfs-ssd.sh
    ./setup-service.sh
    ```
4. Reboot
5. Check that your rootfs is in nvme with
    ```
    df -h | grep nvme
    ```