# Servidor de Minecraft

Este documento fornece um guia passo a passo para configurar e executar um servidor de Minecraft nesta pasta.

## Pré-requisitos

O único pré-requisito essencial é ter o Java instalado em seu sistema. Este servidor é compatível com Java 17 ou superior.

### Instalando o Java (Linux - Debian/Ubuntu)

1.  **Atualize seus pacotes:**
    ```bash
    sudo apt update
    ```

2.  **Instale o OpenJDK (JRE - Java Runtime Environment):**
    ```bash
    sudo apt install openjdk-17-jre -y
    ```

3.  **Verifique a instalação:**
    ```bash
    java -version
    ```
    A saída deve mostrar a versão do OpenJDK 17.

## Instalação e Configuração

Siga estes passos para colocar seu servidor no ar.

### 1. Acordo de Licença (EULA)

Antes de iniciar o servidor pela primeira vez, você precisa aceitar o Acordo de Licença de Usuário Final da Mojang.

1.  Abra o arquivo `eula.txt`.
2.  Altere a linha `eula=false` para `eula=true`.
3.  Salve o arquivo.

Se você não fizer isso, o servidor não será iniciado.

### 2. Iniciando o Servidor

Para iniciar o servidor, você executará o arquivo `server.jar`. É recomendado especificar a quantidade de memória RAM que o servidor pode usar.

-   **Comando Básico (4GB de RAM):**
    ```bash
    java -Xmx4G -Xms4G -jar server.jar nogui
    ```

    - `-Xmx4G`: Aloca um máximo de 4GB de RAM.
    - `-Xms4G`: Aloca um mínimo de 4GB de RAM.
    - `nogui`: Executa o servidor em modo de linha de comando, o que consome menos recursos.

O servidor começará a gerar o mundo e os arquivos de configuração. A primeira inicialização pode demorar alguns minutos.

### 3. Configurando o `server.properties`

O arquivo `server.properties` é o coração do seu servidor. Nele, você pode alterar todas as configurações principais, como modo de jogo, dificuldade e o IP.

#### Encontrando e Configurando o IP

A configuração `server-ip=` no arquivo `server.properties` define em qual endereço de IP o servidor irá operar.

1.  **Para jogar em uma rede local (LAN):**
    - Você deve usar o endereço IP local (IPv4) da máquina que está rodando o servidor.
    - **Como encontrar seu IP Local (Linux):** Abra o terminal e digite:
      ```bash
      hostname -I
      ```
      O comando retornará um ou mais IPs. Geralmente é o primeiro da lista (ex: `192.168.1.15`).
    - No arquivo `server.properties`, altere a linha para:
      ```
      server-ip=192.168.1.15
      ```
      (Substitua pelo seu IP local).

2.  **Para jogar pela Internet (WAN):**
    - **Importante:** Na maioria dos casos, você deve deixar a configuração `server-ip=` **em branco**.
      ```
      server-ip=
      ```
    - Deixar em branco faz com que o servidor escute em todos os endereços de IP disponíveis na máquina.
    - Para que outras pessoas se conectem pela internet, você precisará fazer o **redirecionamento de portas** (Port Forwarding) no seu roteador. Você deve redirecionar a porta padrão do Minecraft (`25565`) para o IP **local** da máquina onde o servidor está rodando.
    - **Como encontrar seu IP Público:** Seus amigos usarão seu IP público para se conectar. Você pode encontrá-lo acessando um site como [MeuIP.com.br](https://www.meuip.com.br/) ou usando o terminal:
      ```bash
      curl ifconfig.me
      ```
    - **Aviso:** Nunca compartilhe seu IP público com pessoas que você não confia.

### Outras Configurações Importantes em `server.properties`

-   `motd=A Minecraft Server`: A "mensagem do dia" que aparece na lista de servidores.
-   `gamemode=survival`: Modo de jogo (`survival`, `creative`, `adventure`, `spectator`).
-   `difficulty=easy`: Dificuldade do jogo (`peaceful`, `easy`, `normal`, `hard`).
-   `max-players=20`: Número máximo de jogadores que podem se conectar simultaneamente.

Após qualquer alteração no `server.properties`, você deve reiniciar o servidor para que as mudanças tenham efeito.
