<p align="center">
  <img src="https://www.controle.net/novo/assets/img/faq/o-que-e-nfs-faq-o-que-e-nfs-network-file-system-controlenet.webp" />
</p>

# Introdução

Essa wiki documenta todas as etapas de implementação de um sistema de arquivos NFS proposto pelo professor [Paulo Henrique Sousa Barbosa](https://github.com/agenteph) na disciplina de Sistemas Distribuídos do curso de Ciência da Computação do Instituto Federal de Educação, Ciência e Tecnologia do Maranhão - Campus Imperatriz (IFMA). Projeto implementado pelos os discentes do 7º período [Pedro Gabriel Silva Fernandes Lima](https://github.com/pedrogabriel2002) e [Faymerson Alves de Sousa](https://github.com/Faymer).

## NFS

O Network File System (NFS) é um protocolo de sistema de arquivos distribuído desenvolvido inicialmente pela Sun Microsystems em 1984. Ele permite que os usuários em um sistema de computador acessem arquivos através de uma rede da mesma maneira que acessariam arquivos locais. Ele permite que os usuários em um sistema de computador acessem arquivos através de uma rede da mesma maneira que acessariam arquivos locais.

# Especificações Técnicas
### Pedro Gabriel
Processador: Intel i5-10300h CPU @ 4.50GHz × 8

Memória RAM: 16GB

Sistema Operacional: Windows 10

Disco: SSD SATA 3 512GB

Placa de rede: Gigabit

### Faymerson
Processador: Intel(R) Core(TM) i5-8265U CPU @ 1.60GHz 1.80 GHz

Memória RAM: 8GB

Sistema Operacional: Windows 11

Disco: SSD SATA 3 256GB

Placa de rede: Gigabit

# Instalação e Configuração

Estaremos utilizando máquinas virtuais com o sistema operacional Linux [Pop!_OS](https://pop.system76.com/) para fazer a instalação e configuração do cliente e servidor NFS.

## Servidor

1. Começaremos baixando e instalando o servidor NFS com o seguinte comando: `sudo apt-get install nfs-kernel-server`.

![VirtualBox_popos_20_06_2024_17_44_14](https://github.com/pedrogabriel2002/nfs-linux/assets/71792990/7a6983b0-6f2a-441f-a6c6-b27c0ccf0b9e)

## Configuração

1. Criaremos a pasta ser compartilhada com o comando: `mkdir /nomedapasta`.
![image](https://github.com/pedrogabriel2002/nfs-linux/assets/71792990/0294f01c-a7f1-4f6f-9a9d-9cfe0e5e824c)

2. O próximo passo é configurar o arquivo `exports` para isso vamos utilizar o comando `nano /etc/exports`.
![VirtualBox_popos_20_06_2024_17_49_34](https://github.com/pedrogabriel2002/nfs-linux/assets/71792990/8285a0e5-c407-43fb-b662-9b9140c7bb83)

3. Adicionaremos a nossa pasta criada com as seguintes permissões: 

- rw: leitura e escrita;
- sync: atualização automática;
- no_subtree_check: não verificação de sub-árvore;
- no_root_squash: permite que root remotos possam ser capazes de mudar quaisquer arquivos no sistema de arquivos compartilhados;

Após fazer essas mudanças no arquivo certifique-se de salvar.
![image](https://github.com/pedrogabriel2002/nfs-linux/assets/71792990/17b2f8ac-3406-43d9-a2b5-18e858889bd5)

4. Agora vamos negar todas as permissões de host, para fazer isso basta ir no arquivo `hosts.deny` para modificar usaremos `nano /etc/hosts.deny`.
```
portmap: ALL
lockd: ALL
mountd: ALL
rquotad: ALL
```
![VirtualBox_popos_20_06_2024_18_03_06](https://github.com/pedrogabriel2002/nfs-linux/assets/71792990/70e01e89-7844-4b84-9a7f-7b94edfa29cc)

5. Agora vamos liberar o acesso a hosts específicos modificando o arquivo `hosts.allow`. Adicionando as linhas de acordo com nossa rede.
```
portmap: 10.0.0.0/24
lockd: 10.0.0.0/24
mountd: 10.0.0.0/24
rquotad: 10.0.0.0/24
```
![VirtualBox_popos_20_06_2024_18_15_51](https://github.com/pedrogabriel2002/nfs-linux/assets/71792990/0c8960dd-b78a-4eff-bca3-027889174178)

6. Por último vamos reiniciar o serviço do NFS, usando o seguinte comando: `/etc/init.d/nfs-kernel-server restart`.
![image](https://github.com/pedrogabriel2002/nfs-linux/assets/71792990/7f517d03-8db6-4ffd-bc53-51fd581a0489)

Desta forma o servidor já está pronto para o uso.

## Cliente

1. Baixe e instale o cliente NFS usando o seguinte comando: `sudo apt-get install nfs-common`.
![VirtualBox_poposfaymer_20_06_2024_19_00_44](https://github.com/pedrogabriel2002/nfs-linux/assets/71792990/4026b16f-7710-4983-82b7-e737c0f420aa)

## Configuração

1. Criaremos a pasta que será utilizada no acesso usando `mkdir /media/intranet`.

2. Configuraremos o arquivo `fstab` para adicionar o link do servidor NFS feito anteriormente. Perceba que na imagem após o caminho da pasta que criei para ser montada há nfs rw 0 0. Os significados são os seguintes: nfs - Network System File, rw - sistema de arquivos para leitura e escrita, o primeiro 0- Este campo define se o dump do utilitário de backup fará backup do sistema de arquivos. Se definido como o sistema de arquivos "0" ignorado, o sistema de arquivos "1" será copiado e o segundo 0 - o Fsck order informa ao fsck qual ordem verificar os sistemas de arquivos, se definido como "0" o sistema de arquivos será ignorado.

![VirtualBox_popfaymer_20_06_2024_20_10_43](https://github.com/pedrogabriel2002/nfs-linux/assets/71792990/66153b53-a085-4a81-8ece-803b999c7288)

3. Antes de montar o diretório tenha certeza que está na mesma rede e na mesma faixa de IP do servidor.
![image](https://github.com/pedrogabriel2002/nfs-linux/assets/71792990/f9cdb723-dabe-488a-b00a-70ee0cb630ae)
![image](https://github.com/pedrogabriel2002/nfs-linux/assets/71792990/edad42a3-900c-4b78-b5f5-692e6d148039)

4. Agora é só montar o diretório com o seguinte comando: `sudo mount ip-do-servidor:/intranet home/nomedousuario/media/intranet`.
![image](https://github.com/pedrogabriel2002/nfs-linux/assets/71792990/3106a351-7354-4bd8-bfd6-5f9c9fefe0f8)

Com a pasta montada podemos iniciar os testes.

# Testes

Iremos realizar o teste do NFS utilizando a rede WiFi local e serão transferidos arquivos de aproximadamente 1MB, 10MB, 50MB, 100MB, 1GB, 5GB e 10GB entre o cliente(Faymerson) e o servidor(Pedro Gabriel). A medição do tempo será feita utilizando o seguinte comando: `time rsync -avh --info=progress2 --stats pastaorigem pastadestino`. 

![image](https://github.com/pedrogabriel2002/nfs-linux/assets/71792990/2e643f3a-9dc3-4b6c-b99c-7f5da0d634f1)

Segue abaixo print dos teste:

- 1MB
![image](https://github.com/pedrogabriel2002/nfs-linux/assets/71792990/c56812f9-b166-41a9-a846-27f791347edd)

- 10MB
![image](https://github.com/pedrogabriel2002/nfs-linux/assets/71792990/1a7438bf-b862-44a6-a88f-c122a255fa1f)

- 50MB
![image](https://github.com/pedrogabriel2002/nfs-linux/assets/71792990/6e3f59fa-3a2b-42eb-8b72-e090a740573e)

- 100MB
![image](https://github.com/pedrogabriel2002/nfs-linux/assets/71792990/795f6470-a1b7-4736-80b5-c99b83a152a9)

- 1GB
![image](https://github.com/pedrogabriel2002/nfs-linux/assets/71792990/6f991747-6cc3-43a4-9b87-a867ba2e604c)

- 5GB
![image](https://github.com/pedrogabriel2002/nfs-linux/assets/71792990/4ffdb926-1059-4710-b3cb-9007e164072b)

- 10GB
![image](https://github.com/pedrogabriel2002/nfs-linux/assets/71792990/66edf64d-3545-4519-ba09-ff0f72465b1f)


A tabela a seguir mostra os resultados de maneira resumida:

| Tamanho do arquivo | Tempo de transferência |  Taxa de transferência |
|----------|:-------------:|------:|
| 1MB | 00.09 | 96MB/s |
| 10MB | 00.13 | 146MB/s |
| 50MB | 00.56 | 98MB/s |
| 100MB | 01.66 | 62MB/s |
| 1GB | 14.74 | 57MB/s |
| 5GB | 35.61 | 144MB/s |
| 10GB | 56.76 | 180MB/s |


