[![](https://github.com/TechTutoPPT/Android-No-Root-Install-Docker/blob/main/IMG_8239.PNG)](https://youtu.be/Z0KBLfd-adY)

準備材料:
建議使用近5年內Snapdragon 7系以上的Android手機
模擬Linux環境工具-Termux

於Termux下安裝Docker服務:
更新Termux的套件清單並升級已安裝的套件:
```
pkg update && pkg upgrade -y
```
安裝QEMU模擬器:
```
pkg install qemu-utils qemu-common qemu-system-x86-64-headless wget nano
```
下載Alpine Linux的ISO映像檔:
```
wget http://dl-cdn.alpinelinux.org/alpine/v3.12/releases/x86_64/alpine-virt-3.12.3-x86_64.iso
```
建立一個4GB大小的虛擬硬碟映像:
```
qemu-img create -f qcow2 alpine.img 4G
```
建立Alpine Linux安裝腳本:
```
nano alpine
```
於腳本中添加以下內容:
```
qemu-system-x86_64 -machine q35 -m 2048 -smp cpus=2 -cpu qemu64 \
-drive if=pflash,format=raw,read-only=on,file=$PREFIX/share/qemu/edk2-x86_64-code.fd \
-netdev user,id=n1,hostfwd=tcp::2222-:22 \
-device virtio-net,netdev=n1 \
-cdrom alpine-virt-3.12.3-x86_64.iso \
-nographic alpine.img
#qemu-system-x86_64啟動虛擬機, 參數為：
#-machine q35：設定機種
#-m 2048：分配2GB記憶體
#-smp cpus=2：設定2個CPU核心
#-cpu qemu64：使用qemu64 CPU模擬
#-drive if=pflash,format=raw,read-only=on,file=$PREFIX/share/qemu/edk2-x86_64-code.fd ：載入UEFI固件
#-netdev user,id=n1,hostfwd=tcp::2222-:22：將QEMU的22端口映射到主機的2222端口，方便SSH連線
#-device virtio-net,netdev=n1：啟用virtio網路設備
#-cdrom alpine-virt-3.12.3-x86_64.iso：掛載Alpine安裝ISO檔
#-nographic alpine.img：無圖形介面，使用終端機輸入
```
賦予alpine腳本執行權限:
```
chmod +x alpine
```
執行安裝腳本:
```
./alpine
```
設定網絡配置:
```
setup-interfaces
```
互動應答中回應以下內容:
eth0
dhcp
n
啟用網絡介面:
```
ifup eth0
```
下載自動安裝應答文件:
```
wget https://gist.githubusercontent.com/oofnikj/e79aef095cd08756f7f26ed244355d62/raw/answerfile
```
修改/sbin/setup-disk內kernel參數, 用於console輸出:
```
sed -i -E 's/(local kernel_opts)=.*/\1="console=ttyS0"/' /sbin/setup-disk
```
使用自動安裝應答文件去安裝Alpine Linux:
```
setup-alpine -f answerfile
```
完成安裝後關閉虛擬機:
```
poweroff
```
修改alpine腳本, 由安裝變為一般啟動:
```
nano alpine
```
於腳本中刪除所有內容後, 重新添加以下內容:
```
qemu-system-x86_64 -machine q35 -m 2048 -smp cpus=2 -cpu qemu64 \
-drive if=pflash,format=raw,read-only=on,file=$PREFIX/share/qemu/edk2-x86_64-code.fd \
-netdev user,id=n1,hostfwd=tcp::2222-:22,hostfwd=tcp::8888-:8080 \
-device virtio-net,netdev=n1 \
-nographic alpine.img
#添加了8888端口映射到虛擬機的8080, 用於HTTP服務, 若有其他需要可自行添加相關端口
```
保存腳本後便可執行腳本進入Alpine虛擬機:
```
./alpine
```
更新Alpine的套件清單:
```
apk update
```
安裝Docker:
```
apk add docker nano
```
啟動Docker服務:
```
service docker start
```
將Docker設為開機自動啟用:
```
rc-update add docker 
```
至此已完成整個於Android手機免Root安裝Docker的過程, 親身於POCO X3 NFC手機測試應用是沒有問題的, 
但由於是以虛擬機運行, 效能一定折損不少, 所以選用的Docker應用不能需求太高的本機運算, 但手機發展迅速, 
可能當代的手機已有不錯的效能, 有新機的朋友測試後不防告訴大家效果如何.
