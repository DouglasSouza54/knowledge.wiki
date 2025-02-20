Esse comando força o sistema a reescanear o barramento SCSI e detectar novos dispositivos.

ls /sys/class/scsi_host/

1. Identificar o Disco
Primeiro, identifique o nome do novo disco. Use o comando:

`lsblk`

Suponha que o novo disco seja /dev/sdb.

2. Criar uma Partição no Disco

Use fdisk para criar uma nova partição:

`sudo fdisk /dev/sdb`

Dentro do fdisk:

Pressione n para criar uma nova partição.
Escolha p para uma partição primária.
Aceite os padrões para usar todo o espaço disponível.
Pressione t para definir o tipo da partição e escolha 8e para LVM.
Pressione w para escrever as alterações.

3. Configurar LVM
Crie um volume físico (PV) no disco:

`sudo pvcreate /dev/sdb1`

Crie um grupo de volumes (VG). Vamos chamar de vg_midia:

`sudo vgcreate vg_midia /dev/sdb1`

Crie um volume lógico (LV) no grupo de volumes. Vamos chamar de lv_midia:

`sudo lvcreate -l 100%FREE -n lv_midia vg_midia`

4. Formatar a Partição como Ext4

Formate o volume lógico com o sistema de arquivos Ext4:

`sudo mkfs.ext4 /dev/vg_midia/lv_midia`

5. Montar a Partição

Crie o diretório de montagem:

`sudo mkdir /midia`

Monte o volume lógico no diretório /midia:

`sudo mount /dev/vg_midia/lv_midia /midia`

6. Configurar Montagem Automática

Para montar automaticamente durante a inicialização, edite o arquivo /etc/fstab:

`sudo nano /etc/fstab`

Adicione a seguinte linha ao final do arquivo:

`/dev/vg_midia/lv_midia /midia ext4 defaults 0 2`

7. Verificar a Montagem

Confirme se a partição está montada corretamente:

`df -h /midia`

Depois disso, o novo disco de 1.5 TB estará configurado e montado como /midia com LVM e sistema de arquivos Ext4.