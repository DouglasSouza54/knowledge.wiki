Se você migrar um sistema baseado em CentOS ou RHEL para um novo hardware, ou fizer alguma alteração de hardware, poderá acabar vendo algo assim depois de tentar inicializar o sistema:

dracut-initqueue[402]: Warning: dracut-initqueue timeout - starting timeout scripts
dracut-initqueue[402]: Warning: dracut-initqueue timeout - starting timeout scripts
dracut-initqueue[402]: Warning: dracut-initqueue timeout - starting timeout scripts
Warning: Could not boot.
Warning: /dev/centos/root does not exist
Warning: /dev/centos/swap does not exist
Starting Dracut Emergency Shell... 

Warning: /dev/mapper/centos-root does not exist
Warning: /dev/centos/root does not exist
Warning: /dev/centos/swap does not exist
Warning /dev/mapper/centos-root does not exist

Generating "/run/initramfs/rdsosreport.txt"



Entering emergency mode. Exit the shell to continue.
Type "journalctl" to view system logs.
You might want to save "/run/initramfs/rdsosreport.txt" to a USB stick or /boot after mounting them and attach it to a bug report.
O motivo pelo qual você está vendo isso é porque a imagem do kernel do initramfs está sendo construída para o sistema específico em que está sendo executado, então migrar para um novo hardware fará com que ele falhe na inicialização. Também precisamos consertar o UUID das unidades e reconstruir o GRUB2.

Reconstruindo o initramfs em modo de emergência
Após inicializar no modo de emergência, digite sua senha de root e liste as imagens initramfs que você possui

ls -lah /boot/initramfs-*

Localize a versão do kernel que você está usando e crie um backup dela

cp /boot/initramfs-3.10.0-957.1.3.el7.x86_64.img /boot/initramfs-3.10.0-957.1.3.el7.x86_64.img.bak

Então execute dracut -fpara reconstruir a imagem do kernel para aquele kernel específico. Como estamos no modo de recuperação, temos que especificar também a versão do kernel.

dracut -f /boot/initramfs-3.10.0-957.1.3.el7.x86_64.img 3.10.0-957.1.3.el7.x86_64



Reconstruindo /etc/fstab
Se clonarmos a unidade em vez de movê-la fisicamente para um novo sistema, temos que consertar nosso /etc/fstab. Use blkidpara obter os UUIDs da partição e substituí-los no /etc/fstabarquivo. /bootdeve ter o UUID da partição de inicialização. Com LVM, a partição de inicialização é /dev/sda1.





Vemos que 4f5df47a-116d-4ab0-80cb-da1e8d952c1eé o UUID de /dev/sda1 e o UUID do LVM é Q2WUZi-wyfb-KfaW-1muf-ee9Z-wGL0-doUXZA. Como /dev/sda1 é nossa partição de boot, coloque o UUID nela.

Reconstruindo GRUB2
Eu recomendo ter um disco de instalação à mão caso tenha problemas com esta etapa.

Se você estiver usando LVM, PARE! Vá para a próxima seção.

Primeiro temos que identificar qual comando é usado para instalação do grub.

ls /sbin | grep grub2

Veremos que grub2-installé usado para isso. Execute-o. Após terminar, reinicie o sistema com systemctl reboot. Se as coisas quebrarem, inicialize em um livecd e tente reparar.



Reconstruindo GRUB2 com LVM
Se estiver usando LVM2, você precisa baixar o ISO live e inicializar a partir dele. O GRUB2 não gosta muito do LVM2 e acabará estragando-o completamente, a menos que você faça alguma mágica.
Após inicializar a partir dele, vá para Troubleshootinge Rescue a CentOS systementão continue para obter o shell.

Se você vir isso, não entre em pânico e continue até o shell.



Encontre o nome do grupo de volumes executando vgdisplaye disponibilize o grupo de volumes executando vgchange -ay <volume group name>.



Após executar, lvscanpodemos ver as partições LVM. Neste caso, terminamos com estas:

trocar em/dev/centos/swap
casa em/dev/centos/home
raiz em/dev/centos/root
Crie um ponto de montagem e monte o LV raiz. Substitua centospelo nome do grupo de volume, rootpelo nome do LV raiz e sda1pela partição de inicialização.

sudo mkdir /mnt/centos-root
sudo mount /dev/centos/root /mnt/centos-root
sudo mount /dev/sda1 /mnt/centos-root/boot
sudo mount -obind /dev /mnt/centos-root/dev
Altere a raiz do seu sistema.

chroot /mnt/centos-root

Identifique qual comando é usado para instalação do grub.

ls /sbin | grep grub2

Veremos o que grub2-installé usado.
Execute /sbin/grub2-install /dev/sda.

Saia do shell e reinicie. Você deve ver o GRUB aparecer e inicializar normalmente.

[rebuild-initramfs-centos](https://thunderysteak.github.io/rebuild-initramfs-centos)