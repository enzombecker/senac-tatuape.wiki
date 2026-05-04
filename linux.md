# Servidores no Mundo Corporativo
No ambiente corporativo, os servidores são computadores especializados que fornecem serviços para outros dispositivos da rede (clientes).

Esses serviços podem incluir:

de arrotos
Hospedagem de sites
Banco de dados
Autenticação de usuários
Aplicações empresariais
E-mail corporativo
Analogia:
Um servidor funciona como uma central de serviços .
Assim como um restaurante atende vários clientes ao mesmo tempo, o servidor atende vários computadores na rede.

Servidores de Rede
Um servidor de rede é responsável por disponibilizar recursos para outros dispositivos conectados.

Exemplos:

Servidor de arquivos → armazena documentos da empresa
Servidor web → sites hospedados e aplicações
Servidor de e-mail → gerenciamento de correios eletrônicos
Servidor de banco de dados → guarda informações de sistemas
Exemplo prático:
Quando um funcionário abre um arquivo compartilhado da empresa, ele está acessando um servidor de arquivos .

Centro de dados
Um data center é um local projetado para armazenar e operar grandes quantidades de servidores.

Ele possui infraestrutura especializada como:

Sistemas de refrigeração
Energia redundante
Conexões de internet de alta velocidade
físico
Monitoramento constante
Analogia:
Um data center funciona como uma grande biblioteca digital , onde milhares de servidores armazenam e processam informações ao mesmo tempo.

Servidor Linux
Grande parte dos servidores no mundo utiliza Linux .

Isso acontece porque ele é:

Estabelecimento
Seguro
Flexível
Muito usado no mercado corporativo
O que é Linux?
O Linux é baseado em um kernel .

Kernel
O kernel é o núcleo do sistema operacional.
Ele é responsável por:

Controlar o hardware
Gerenciar prêmio
Gerenciar
Grandes controles
Analogia:
Se o sistema operacional fosse um carro, o kernel seria o motor que faz tudo funcionar.

O Linux possui código aberto (open source) , ou seja, qualquer pessoa pode estudar, modificar e distribuir o sistema.

Sobre as distribuições Linux
Uma distribuição Linux é um sistema operacional completo construído em cima do kernel Linux.

Ela inclui:

Interface gráfica (em alguns casos)
Programas básicos
Ferramentas de ferramentas
Vítimas de garota
Cada distribuição possui características próprias.

Distribuições Linux populares para servidores
Red Hat Enterprise Linux (RHEL)
Distribuição corporativa
profissional
Muito usado em grandes empresas
É uma distribuição paga , mas muito confiável.

Servidor Ubuntu
Possui duas versões principais:

Servidor Ubuntu gratuito
Ubuntu Pro (com suporte pago)
Características:

bloco de usar
Muito popular
Grande comunidade
Debian
Uma das distribuições mais antigas e benéficas.

Características:

Totalmente livre
Muito
Atualizações cuidadosas
O Debian prioriza estabilidade em vez de novidades , por isso as versões podem demorar alguns anos para serem atualizadas.

Curiosidade:
O Ubuntu foi originalmente baseado no Debian .

Android
O Android , sistema usado em celulares, também utiliza o kernel Linux .

Isso significa que ele compartilha a mesma base tecnológica, embora tenha sido adaptado para dispositivos móveis.

Linux no Mercado Corporativo
Linux é extremamente forte no mercado corporativo porque:

Consome poucos recursos
É muito
grande segurança
Pode ser altamente personalizado
Por isso ele domina áreas como:

servidores web
computação em
supercomputadores
infraestrutura de internet
Instalação do Debian 13.3.0 para Servidor
A seguir está um exemplo de instalação do Debian Server .

Passo 1 — Iniciar a instalação
Selecione:


Graphical Install

Isso inicia o instalador com interface gráfica.

Passo 2 — Configurações iniciais
Durante a instalação você irá configurar:

idioma
região
teclado
rede
Na parte do nome de domínio , você pode deixar em branco e configurar depois, se necessário.

Passo 3 —Senha do administrador
Durante a instalação será definida a senha do usuário root .

O root é o administrador do sistema e possui acesso total ao servidor.

É importante salvar essa senha com segurança.

Passo 4 — Particionamento de discoteca
Selecione:


Assistido - usar disco inteiro e configurar LVM

O que é LVM?

LVM (Logical Volume Manager) permite gerenciar discos de forma mais flexível.

Analogia:
É como dividir um grande armário em várias gavetas que podem ser aumentadas ou diminuídas quando necessário.

Passo 5 — Esquema de Partições
Selecione:


Partições /home, /var e /tmp separadas

Isso melhora a organização e a segurança do sistema.

função de cada diretório

/home → arquivos dos usuários
/var → logs e dados variáveis ​​do sistema
/tmp → arquivos temporários
Passo 6 — Gerenciador de Pacotes
Quando aparecer:

Ler mídia de instalação adicional
Selecione:

Não
Repositório Debian
Selecione um espelho do Debian para baixar atualizações.

Normalmente a primeira opção funciona bem.

Proxy HTTP
Se aparecer a configuração do proxy HTTP , deixe em branco caso não utilize proxy na rede.

Participação no concurso de utilização de pacotes
—:

Participar do concurso de utilização de pacotes?
Você pode selecionar Não se quiser enviar estatísticas de uso.

Seleção de Software
Selecione apenas:

Servidor SSH
Utilitários do sistema padrão
Desmarque as outras opções se a intenção for manter o servidor mais leve.

O que é SSH?

SSH (Secure Shell) permite acessar o servidor remotamente.

Exemplo:

Um administrador pode controlar o servidor de outro computador pela rede .

Analogia:
É como ter um controle remoto seguro para administrar o servidor.

Finalizando uma instalação
Durante a instalação aparecerão algumas telas solicitando confirmação.

Normalmente basta selecionar Sim para continuar.

Após isso, o sistema encerrará a instalação e reiniciará.

Login no sistema
Após iniciar o sistema:


login: root

Digite o usuário:


root

Depois digite a senha definida na instalação.

‡r o servidor
Para desligar o sistema de segurança:

shutdown -h now
Isso encerra todos os processos antes de desligar a máquina.

Observação Importante

Servidores geralmente não são desligados com frequência , pois muitos sistemas não funcionam continuamente.

Por isso, os data centers utilizam:

energia redundante
geradores
sem pausas (UPS)
para manter os servidores sempre ativos.

Conclusão
Servidores são fundamentais para a infraestrutura de tecnologia das empresas.

Eles:

dados
executar sistemas corporativos
online
conectar milhares de usuários
E o Linux , especialmente distribuições como Debian, Ubuntu e Red Hat , é uma das principais bases dessa infraestrutura no mundo moderno.

Tipos de usuário no Linux (Debian)
No Linux existem diferentes níveis de usuário.

Usuário

Representado pelo símbolo:

$
Esse usuário possui permissões limitadas .

Ele pode:

acessar arquivos pessoais
executar programas
navegar pelos diretórios permitidos
Mas não é possível alterar configurações importantes do sistema .

Usuário administrador (Raiz)

Representado pelo símbolo:

#
O root é o administrador do sistema.

Ele pode:

instalar programas
alterar configurações do sistema
gerenciar usuários
modificar qualquer arquivo
Por isso, o uso do root deve ser controlado , pois qualquer comando de segurança executado pode alterar o sistema inteiro.

Diretório Padrão do Usuário

O símbolo:

~
representa o diretório pessoal do usuário .

Exemplo:


/home/usuario

Analogia:
É como a pasta pessoal do usuário dentro de um computador compartilhado .

Sair da Sessão (Logout)

Para sair da sessão atual:

exit
Atalhos Úteis do Terminal
comandos de autocompletar

Pressione:

TAB
O terminal tenta completar automaticamente o comando ou nome do arquivo .

Exemplo:

cd Doc + TAB
Pode descida para:

cd Documentos
Histórico de comandos

Use as setas do teclado :

seta para cima → mostra comandos anteriores
seta para baixo → navegar para comandos mais recentes
Informações de Rede
Quando você executa:

ip a
Algumas informações importantes aparecem.

link/ether

Mostra o endereço MAC da interface de rede.

O endereço MAC é um identificador físico único da placa de rede .

Analogia: É como o CPF da placa de rede .

inet

Mostra o endereço IP atribuído à interface.

O IP permite que o computador se comunique com outros dispositivos da rede .

Comandos básicos do Linux
pwd

pwd
Mostra em qual diretório você está atualmente .

Exemplo de saída:

/home/usuario
ls

ls
Lista:

arquivos
diretórios
presentes na pasta atual.

cd

O comando cd significa alterar diretório (mudar diretório).

Ir para a raiz do sistema

cd /
A raiz( /) é o diretório principal do Linux .

Entrar no diretório home

cd /home
Voltar um nível

cd ..
Voltar para o diretório pessoal

cd
ou

cd ~
clear

clear
Limpa a tela do terminal.

history

history
Mostra o histórico de comandos executados no terminal.

Isso é útil para:

repetir comandos
revisar atividades
automatizador tarefa
cat

cat arquivo
Mostre o conteúdo de um arquivo diretamente no terminal.

Exemplo:

cat arquivo.txt
ip a

ip a
Mostrar:

Endereço IP
interfaces de rede
Endereço MAC
Comandos de Sistema
‡r o servidor

shutdown -h now
Encerre o sistema de forma segura .

Reiniciar o servidor

reboot
Reinicia o sistema.

Gerenciamento de Pacotes (APT)
O Debian utiliza o APT para gerenciar programas.

Atualizar lista de rez

apt update
Atualiza a lista de softwares disponíveis em repositórios.

um pacote

apt install nome-do-pacote
Exemplo:

apt install linuxlogo
( linuxlogo

O pacote linuxlogo :

o logotipo do Linux
informações do sistema
Exemplo de execução:

linuxlogo
Diretórios importantes do Linux
/etc

Diretório que guarda arquivos de configuração do sistema .

Exemplo:

rede
usuários
serviços
/home

Contém as pastas dos usuários do sistema .

Exemplo:

/home/joao
/home/maria
/root

Diretório pessoal do usuário root .

/lost+found

Diretório utilizado pelo sistema para recuperação de arquivos em caso de erros no disco .

Ele é usado por ferramentas de verificação do sistema de arquivos.

Instalação linuxlogoe configuração
o pacote:

apt install linuxlogo
Ir para o diretório de configuração:

cd /etc
Listar arquivos:

ls
Configure o banner do sistema:

cat issue.linuxlogo > issue
Isso faz com que o logotipo do Linux aplique na tela de login do sistema .

Windows no Ambiente Corporativo
Nenhum ambiente empresarial também possui versões específicas do Windows.

Uma delas é:

Windows 11 Enterprise LTSC

Características:

suporte de longo prazo
estabilidade
menos atualizações solicitadas
foco em empresas e infraestruturas críticas
O suporte pode durar aproximadamente 10 anos , dependendo da versão.

Esse tipo de sistema é comum em:

servidores corporativos
equipamentos industriais
sistemas
Conclusão
Aprender os comandos básicos do Linux é essencial para quem trabalha com:

servidores
redes
infraestrutura de TI
segurança da informação
O terminal Linux oferece controle total do sistema , permitindo administrar servidores de forma eficiente e profissional.

Comandos e Serviços no Linux (Debian)
Este guia apresenta comandos importantes para administração de servidores Linux , especialmente no Debian .
Eles são usados ​​para identificar o sistema, gerenciar serviços e acessar servidores remotamente .

Informações do Sistema
hostname

hostname
Mostra o nome do computador (host) na rede.

Exemplo de saída:

server01
Analogia: O hostname é como o nome de uma pessoa em uma empresa , usado para identificar o computador dentro da rede.

hostnamectl

hostnamectl
Mostra informações mais completas sobre o sistema, como:

hostname do computador
sistema operacional
versão do kernel
arquitetura do sistema
Exemplo de saída simplificada:

Static hostname: servidor01
Operating System: Debian GNU/Linux
Kernel: Linux 6.x
Architecture: x86_64
Esse comando também permite alterar o nome do computador .

Gerenciamento de Serviços no Linux
Nos sistemas Linux modernos, o gerenciamento de serviços é feito pelo systemd , usando o comando:

systemctl
Ele controla serviços que rodam em segundo plano , chamados de daemons .

Exemplos de:

servidor SSH
servidor web
banco de dados
servidor de arquivos
Analogia: Pense nesses serviços como funcionários operando nos bastidores do sistema .

Verifique o status de um serviço
systemctl status nome-do-servico
Exemplo:

systemctl status ssh
Mostrar informações como:

se o serviço está ativo
se está parado
registros do serviço
Parar um anjo
systemctl stop nome-do-servico
Exemplo:

systemctl stop ssh
Isso interrompeu o funcionamento do serviço .

Iniciar um ai
systemctl start nome-do-servico
Exemplo:

systemctl start ssh
Inicie o serviço novamente.

Reiniciar um anjo
systemctl restart nome-do-servico
Exemplo:

systemctl restart ssh
Isso desliga e inicia o novo serviço , sendo útil após mudanças de configuração.

SSH — Acesso Remoto Seguro
SSH (Secure Shell) é um protocolo que permite acessar um servidor remotamente de forma segura .

Ele utiliza criptografia para proteger a comunicação.

Estrutura básica
Cliente  ----->  Servidor SSH (Debian)
Ou seja:

um computador cliente te
um servidor Linux
através do protocolo SSH
Cliente SSH
Para acessar um servidor SSH, é necessário um cliente SSH .

Um dos mais conhecidos no Windows é:

PuTTY

Ele é amplamente utilizado porque é:

nível
simples
gratuito
Conectando ao servidor com PuTTY
Passos

Abra o PuTTY
Insira o endereço IP do servidor Debian
Usar a porta padrão do SSH
22
Clique em Abrir
Login não servidor
Após conectar, aparecerá o terminal solicitando login.

Exemplo:

login as: usuario
Digite o nome do usuário criado no sistema .

Depois digite a senha.

Acesso administrativo
Em muitos servidores, o login direto como root pode ser desativado por segurança.

Nesse caso, você entra com um usuário comum e depois usa:

su
ou

su -
Depois disso, será solicitada uma senha do root .

Se você estiver correto, o usuário receberá permissões administrativas .

Por que o SSH é importante?
O SSH é essencial para administrar servidores porque permite:

controlar servidores remotamente
executar comandos
instalar programas
corrigir problemas
transferir arquivos
Tudo isso sem precisar estar fisicamente perto do servidor .

Informação Adicional Importante
O serviço SSH precisa estar instalado e ativo no servidor .

Para verificar:

systemctl status ssh
Se não estiverem instalados:

apt install openssh-server
Depois iniciar:

systemctl start ssh
Conclusão
Comandos como:

hostname
hostnamectl
systemctl
são fundamentais para administrar servidores Linux .

Já o SSH permite que administradores controlem servidores de qualquer lugar da rede ou da internet , tornando a gestão de sistemas muito mais prática e eficiente.

Instalação Debian — Servidor Web
Instalação do Debian (Modo Servidor Web)

Durante a instalação do Debian:

Nome de domínio
Quando aparecer a opção:

Nome de domínio

Digite:

domínio.com.br

Você pode alterar isso depois, se quiser.

Outras opções
Ler mídia adicional: bóia
Proxy: deixe em branco
Perguntas (Sim/Não): você pode seguir com Sim , como na instalação padrão
Seleção de Software
Selecione apenas:

Servidor Web
Servidor SSH
Utilitários do sistema padrão
Desmarque o restante para manter o sistema leve.

quarto IP Fixo no Debian
Exemplo usado:

IP: 10.26.44.222/24 Gateway: 10.26.44.1

Passo 1 — Acessar o diretório da rede

cd /etc/network
Passo 2 — Criar backup do arquivo

cp interfaces interfaces.bkp
Analogia: É como fazer uma cópia de segurança antes de editar um documento importante.

Passo 3 — Editar o arquivo de rede

nano interfaces
Alterações no arquivo

Procure por algo como:

iface enp0s3 inet dhcp
E altere para:

iface enp0s3 inet static
    address 10.26.44.222
    netmask 255.255.255.0
    gateway 10.26.44.1
Agora comente a linha:

A linha automática ipv6, com o sinal#

Salvar alterações
Ctrl + O → salvar

Digite → confirmar

Ctrl + X → sair

DNS
serviço DNS local

apt install systemd-resolved
Status do verificador:

systemctl status systemd-resolved
Se travar:

Pressione Q ou Ctrl + C

DNS
cd /etc/systemd
cp resolved.conf resolved.conf.bkp
nano resolved.conf
Dentro do arquivo, configure:

[Resolve]
DNS=8.8.8.8 8.8.4.4
Salvar

Ctrl + O

Digitar

Ctrl + X

Reiniciar serviço DNS
systemctl restart systemd-resolved
Reiniciar Rede
Você pode:

systemctl restart networking
ou reiniciar tudo:

reboot
Testes de Funcionamento
Verificar IP

ip a
Se aparecer:

10.26.44.222

Está correto

Testar DNS

ping google.com
Responder → DNS funcionando

Teste na rede (Windows)

Sem CMD:

ping 10.26.44.222
Se responder → comunicação funcionando

Testar Servidor Web
Abra o navegador e digite:

http://10.26.44.222/

Se aparecer uma página → servidor funcionando

Gerenciar Servidor Web (Apache)
Para servidor

systemctl stop apache2
Iniciar servidor

systemctl start apache2
Criar Página Web
Ir para pasta do site

cd /var/www/html
Remover página

rm index.html
Criar nova página

nano index.html
Exemplo de código HTML

<!DOCTYPE html>
<html>
<head>
<title>Hello World</title>
</head>
<body>
<h1>Hello World</h1>
<p>SEUNOME</p>
</body>
</html>
Salvar

Ctrl + O

Digitar

Ctrl + X

Resultado Final

Agora, ao explorar:

http://10.26.44.222/

Você verá sua página personalizada.

Resumo

Foi configurou:

Servidor Debian

IP

DNS

Servidor Web (Apache)

Página HTML

Conclusão
Com esses passos, foi criado um servidor web completo.

Analogia final: Você basicamente:

Montou um computador (servidor)

Deu um endereço padrão (IP)

Configurei uma internet (DNS)

E abri um site (Apache + HTML)

WordPress + LAMP
O que é WordPress?
O WordPress é uma plataforma usada para criar:

Sites
Blogs
Lojas virtuais (E-commerce)
Aproximadamente 43% dos sites da internet usam WordPress .

Analogia:
O WordPress é como um “construtor de sites pronto” , onde você monta tudo sem precisar programar do zero.

O que é LAMP?
LAMP é um conjunto de tecnologias usadas para rodar sites:

L → Linux (sistema operacional)
A → Apache (Servidor web)
M → MariaDB / MySQL (Banco de dados)
P → PHP (Linguagem do servidor)
Analogia:
É como montar uma casa:

Linux → terreno
Apache → estrutura
Banco de dados → armazenamento
PHP → funcionamento da casa
Etapas para montar o WordPress
1. Preparação inicial

Antes de tudo, você deve:

Instalar o Debian (Servidor Web)
um IP
Verifique se o Apache está ativo:
systemctl status apache2
2. Instalar o Banco de Dados (MariaDB)

Instalação
apt install mariadb-server
Verificar se está ativo
systemctl status mariadb
Segurança do banco

mariadb-secure-installation
Durante o processo:

Defina a senha do root
Responder Y (sim) para as opções de segurança

Isso protege o banco contra acessos indevidos.

3. Crie Banco de Dados do WordPress

Entrar no banco:

mariadb
Criar banco

CREATE DATABASE wordpress;
Criar usuário

CREATE USER 'admin'@'localhost' IDENTIFIED BY '123@senac';
Dar

GRANT ALL PRIVILEGES ON wordpress.* TO 'admin'@'localhost';
FLUSH PRIVILEGES;
Verificador

select User,Db,Host from mysql.db;
Sair

quit
4. Instalar PHP + phpMyAdmin

apt install php phpmyadmin
Durante a instalação:
Selecione apache2

Configurar senha do banco

Reiniciar Apache

systemctl restart apache2
Verificar versão do PHP

php -v
Acessar phpMyAdmin

No navegador:

http://IP_DO_SERVIDOR/phpmyadmin

Conecte-se:

Usuário: admin

Senha: a que você criou

5. Ajustar Memória do PHP (Importante)

Valores recomendados:

Padrão → 128M

Uso comum → 256M

Comércio eletrônico → 512 milhões

Acessar configuração

cd /etc/php/8.x/apache2/
(Substitua 8.x pela sua versão)

Backup
cp php.ini php.ini.bkp
Editar

nano php.ini
Adquirir:

memory_limit = 128M
Altere para:

memory_limit = 512M
Salvar

Ctrl + O

Digitar

Ctrl + X

Reiniciar Apache

systemctl restart apache2
6. Instalar o WordPress

Ir para diretório do site

cd /var/www/html
Remover página

rm index.html
Baixar WordPress

cd ..
wget https://wordpress.org/latest.tar.gz
Extrair arquivos

tar -xzvf latest.tar.gz
Copiar arquivos

rsync -avP wordpress/ /var/www/html/
Permissões

chown -R www-data:www-data /var/www/html
7. Finalizar pelo Navegador

:

http://IP_DO_SERVIDOR

Configuração inicial

Escolha idioma

Clique em “Vamos lá”

Configurar:

Nome do banco → wordpress

Usuário → administrador

Senha → definida anteriormente

Criar site

Título do site

Administrador do usuário

Senha

E-mail

Se tudo estiver certo → aparecerá Sucesso!

8. Personalização

No painel do WordPress:

Vá em Aparência → Temas

Instale um tema (ex: Astra)

Personalize como quiser

Hospedagem gratuita (Front-end)
Você pode hospedar sites simples (HTML, CSS, JS) gratuitamente usando o GitHub Pages da Microsoft.

WordPress NÃO funciona no GitHub Pages (preciso de servidor PHP).

Criar página HTML simples

<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hello World</title>
</head>
<body>
<h1>Hello World</h1>
<p>Seu Nome</p>
</body>
</html>
Publicar no GitHub Pages

Criar

Enviar index.html

Ir em Configurações → Páginas

filial principal

Salvar

Após alguns minutos, o site estará online.

Domínio

Você pode comprar domínio em:

Registro.br
Exemplo:

seusite.com.br

Depois, você pode conectar-se ao GitHub Pages ou ao seu servidor.

Conclusão
Você montou um ambiente completo com:

Linux (Debian)

Apache

MariaDB

PHP

WordPress

Analogia final: Você construiu:

o síncope (Linux)

uma casa (Apache + PHP)

o banco de dados (MariaDB)

e decorou tudo (WordPress)

Isso é exatamente como a maioria dos sites profissionais funciona hoje.

Apache Tomcat
O que é o Tomcat?
O Apache Tomcat é um servidor que executa aplicações Java na web.

Ele é muito usado para rodar:

Sistemas web em Java
APIs
Aplicações corporativas
Analogia

Se o Apache (servidor web) entrega páginas HTML, o Tomcat é como um motor inteligente , que executa código Java e gera páginas dinâmicas.

Etapas Gerais
Debian
rede
caro Java
Gato
acesso
Debian

Durante a instalação:

Escolha Graphic Install
Domínio → pode deixar em branco (configurar depois)
Defina a senha do root
Particionamento

Selecionar:
Assistido - usar disco inteiro com LVM

Depois:
/home, /var e /tmp separados

Seleção de software

Marcar apenas:

Servidor SSH
Utilitários padrão
Finalização

Finalize uma instalação
login como:
root
Passo 2 — Configurar Rede

problema IP e DNS
Depois de configurar:

Testes
ping google.com
Testar internet (DNS funcionando)
ip a
Verifique o IP configurado
Teste também de outro computador:

ping IP_DO_SERVIDOR
caro Java
O Tomcat precisa do Java para funcionar.

-Instalar

apt install default-jdk
Verificador
java -version
javac -version
o Apache Tomcat
Instalação
apt install tomcat11 tomcat11-admin tomcat11-examples tomcat11-docs
Verificar serviço
systemctl status tomcat11
Acessar no navegador

Digite:

http://IP_DO_SERVIDOR:8080

Exemplo:

http://10.26.44.222:8080/

Se aparecer na página, o Tomcat está funcionando.
Criar usuário administrador
Acessar diretório

cd /etc/tomcat11
Fazer backup

cp tomcat-users.xml tomcat-users.xml.bkp
arquivo

nano tomcat-users.xml
Último usuário

Dentro do arquivo,†:

<user username="admin" password="SUA_SENHA" roles="manager-gui,admin-gui"/>
Salvar

Ctrl + O

Digitar

Ctrl + X

Reiniciar serviço

systemctl restart tomcat11
Acessar painel administrativo

Abra no navegador:
http://IP_DO_SERVIDOR:8080

Clique em:
Aplicativo de gerenciamento

login com:
Usuário: admin

Senha: definida anteriormente

MySQL (Oracle)
O MySQL é um banco de dados usado para armazenar informações da aplicação.

Analogia

Se o Tomcat é o “motor” da aplicação, o banco de dados é o arquivo onde tudo é salvo (usuários, dados, registros, etc).

Instalar dependência (chaves)
apt install gnupg
Serve para validar pacotes com segurança (assinatura digital).
Baixar repositório oficial do MySQL

:
https://mysql.com/

Vá em:
Downloads → MySQL Community Edition → Repositório APT do MySQL

Copie o link para baixar
Baixar no Debian

wget LINK_COPIADO

Exemplo:

wget https://dev.mysql.com/get/mysql-apt-config_0.8.xx.deb
pacote

dpkg -i mysql-apt-config*.deb
Use TAB e ENTER para confirmar as opções padrão.
Atualizar

apt update
MySQL

apt install mysql-server
Durante a instalação:
Defina a senha do usuário root do banco

Verificar instalação

mysql -V
Usando o MySQL (exemplo prático)

Acessar o banco
mysql -u root -p
configurando uma senha.

Limpar tela
Ctrl + L

Ver bancos existentes
SHOW DATABASES;
Criar banco de dados

CREATE DATABASE agenda;
Usar banco

USE agenda;
Ver.s

SHOW TABLES;
Criar

CREATE TABLE contatos (
  idcon INT PRIMARY KEY AUTO_INCREMENT,
  nome VARCHAR(30) NOT NULL,
  fone VARCHAR(15) NOT NULL,
  email VARCHAR(30)
);
Descrever g

DESCRIBE contatos;
Sair do MySQL

Ctrl + D

Implantar aplicação Java (.WAR)
O que é um arquivo WAR?

É um pacote de aplicativo Java

Contém tudo que o sistema precisa para rodar

Analogia

Um arquivo .war é como um arquivo compactado (.zip) com um sistema pronto dentro.

Aplicação implantar no Tomcat
Abra o navegador:
http://IP_DO_SERVIDOR:8080

Clique em:
Aplicativo de gerenciamento

Faça login com usuário admin
Fazer upload do WAR

Na seção:

Arquivo WAR para implantação

Clique em Selecionar arquivo

Selecione seu arquivo .war

Clique em:

Implantar

Aplicação implantada

Após a implantação, aparecerá algo como:

/agenda

Acessar aplicação

No navegador:

http://IP_DO_SERVIDOR:8080/agenda

‐l

Integração Tomcat + MySQL
Muitas aplicações Java usam:

Tomcat → executar o sistema

MySQL → armazenar dados

Eles trabalham juntos o tempo todo.

Segurança básica
Após instalar o MySQL, é recomendado:

mysql_secure_installation
Isso melhorou a segurança do banco.

Conclusão 1
Agora você tem um ambiente completo com:

Servidor Linux (Debian)
Tomcat (aplicações Java)
MySQL (banco de dados)
Aplicação rodando (.WAR)
Resumo Final

MySQL → guardar dados

Tomcat → aplicação executável

GUERRA → sistema pronto

Isso é uma base de sistemas web Java usados ​​em empresas

‐l

Porta 8080
É a porta padrão do Tomcat

Diferente do Apache (porta 80)

Você pode mudar isso depois na configuração.
Segurança
Por:

O acesso administrativo pode ser restrito

Em produção, recomenda-se limitar o acesso por IP

Conclusão 2
Foi configurado:

Debian (sistema base)
Rede (IP + DNS)
Java (necessário para rodar aplicações)
Tomcat (servidor de aplicações)
Analogia Final

Você montou:

O terreno → Debian

Energia → Java

Máquina → Tomcat

Agora você tem um servidor pronto para rodar aplicações Java na web

Continuação Tomcat - MySQL (Usuários, Workbench e Backup)
Criar usuário administrador no MySQL
Acessar o MySQL
Sem Debian:

mysql -u root -p
Digite a senha do root.

Criar usuário

CREATE USER 'dba'@'%' IDENTIFIED BY '123@senac';
% significa que o usuário pode acessar de qualquer IP.

Dar
GRANT ALL PRIVILEGES ON *.* TO 'dba'@'%';
FLUSH PRIVILEGES;
Analogia

Esse usuário é como administrador geral do banco, com acesso total a tudo.

Ambiente de trabalho MySQL
O MySQL Workbench é uma ferramenta gráfica para gerenciar bancos de dados.

É como um “VS Code do banco de dados”.

Criar

Clique em + (Nova)

lagarta:

Nome da conexão: qualquer (ex: ServidorDB)

Host: IP do servidor

Usuário: dba

Clique em OK
Conectar

Clique na criada

Digite uma senha

Executar comandos

Diferente do terminal:
Usar:

Ctrl + Enter

Para executar comandos

Exemplos de comandos
SHOW DATABASES;
USE agenda;
SELECT * FROM contatos;
Backup de Banco de Dados
Passo a passo (Exportar)

Vá em:
Administração → Exportação de dados

Selecione o banco (ex: agenda)

Escolha:

Estrutura e dados do despejo
Clique em:
Iniciar Exportação

Analogia

Backup é como tirar uma foto do banco de dados para salvar caso algo dê errado.

Apagar banco de dados
DROP DATABASE agenda;
Isso apagou tudo permanentemente.

Restaurar Backup (Importar)
Importante
** Você precisa criar o banco antes de restaurar.

Criar banco

CREATE DATABASE agenda;
Importar no Workbench (Restaurar Backup)
Vá em:
Administração → Importação/Restauração de Dados

Clique nos 3 pontinhos e selecione o backup

Escolha o banco (agenda)

Clique em:

Iniciar Importação

‐l

Segurança
Permitir acesso com '%' é prático, mas:

Na produção, o ideal é limitado por IP:

'dba'@'192.168.0.%'
Isso aumenta a segurança.

Uso real
Esse tipo de configuração é comum em:

Sistemas web (Tomcat + MySQL)

Aplicações empresariais

APIs

Conclusão
Você |

Criar usuários no MySQL

Acessar remotamente

Gerenciar banco com interface gráfica

Fazer backup e restaurar

Resumo final

Usuário dba → administrador do banco

Bancada de trabalho → interface visual

Backup → segurança dos dados

Restaurar → recuperação

Isso completa o ambiente profissional com Tomcat + Banco de Dados.

Páginas9
Encontre uma página ou seção…
[Lar](https://github.com/lbruss/senac-tatuape/wiki)
[Eletrônica Baga Arduino](https://github.com/lbruss/senac-tatuape/wiki/Eletr%C3%B4nica-B%C3%A1sica-Arduino)
[Elétrica Bagina](https://github.com/lbruss/senac-tatuape/wiki/El%C3%A9trica-B%C3%A1sica)
[Git GitHub Básico](https://github.com/lbruss/senac-tatuape/wiki/Git-GitHub-B%C3%A1sico)
[Servidor Linux](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server)
[Servidores no Mundo Corporativo](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#servidores-no-mundo-corporativo)
[Servidores de Rede](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#servidores-de-rede)
[Centro de dados](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#data-center)
[Servidor Linux](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#linux-server)
[O que é Linux?](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#o-que-%C3%A9-linux)
[Distribuições Linux populares para servidores](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#distribui%C3%A7%C3%B5es-linux-populares-para-servidores)
[Linux no Mercado Corporativo](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#linux-no-mercado-corporativo)
[Instalação do Debian 13.3.0 para Servidor](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#instala%C3%A7%C3%A3o-do-debian-1330-para-servidor)
[Login no sistema](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#login-no-sistema)
[Conclusão](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#conclus%C3%A3o)
[Tipos de usuário no Linux (Debian)](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#tipos-de-usu%C3%A1rio-no-linux-debian)
[Atalhos Úteis do Terminal](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#atalhos-%C3%BAteis-do-terminal)
[Informações de Rede](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#informa%C3%A7%C3%B5es-de-rede)
[Comandos básicos do Linux](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#comandos-b%C3%A1sicos-do-linux)
[Comandos de Sistema](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#comandos-de-sistema)
[Gerenciamento de Pacotes (APT)](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#gerenciamento-de-pacotes-apt)
[Diretórios importantes do Linux](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#diret%C3%B3rios-importantes-do-linux)
[Instalação do linuxlogo e configuração](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#instala%C3%A7%C3%A3o-do-linuxlogo-e-configura%C3%A7%C3%A3o)
[Windows no Ambiente Corporativo](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#windows-no-ambiente-corporativo)
[Conclusão](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#conclus%C3%A3o-1)
[Comandos e Serviços no Linux (Debian)](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#comandos-e-servi%C3%A7os-no-linux-debian)
[Informações do Sistema](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#informa%C3%A7%C3%B5es-do-sistema)
[Gerenciamento de Serviços no Linux](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#gerenciamento-de-servi%C3%A7os-no-linux)
[Verifique o status de um serviço](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#verificar-status-de-um-servi%C3%A7o)
[Parar um anjo](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#parar-um-servi%C3%A7o)
[Iniciar um ai](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#iniciar-um-servi%C3%A7o)
[Reiniciar um anjo](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#reiniciar-um-servi%C3%A7o)
[SSH — Acesso Remoto Seguro](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#ssh--acesso-remoto-seguro)
[Estrutura básica](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#estrutura-b%C3%A1sica)
[Cliente SSH](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#cliente-ssh)
[Conectando ao servidor com PuTTY](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#conectando-ao-servidor-com-putty)
[Login não servidor](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#login-no-servidor)
[Acesso administrativo](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#acesso-administrativo)
[Por que o SSH é importante?](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#por-que-o-ssh-%C3%A9-importante)
[Informação Adicional Importante](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#informa%C3%A7%C3%A3o-adicional-importante)
[Conclusão](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#conclus%C3%A3o-2)
[Instalação Debian — Servidor Web](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#instala%C3%A7%C3%A3o-debian--servidor-web)
[Nome de domínio](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#nome-de-dom%C3%ADnio)
[Outras opções](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#outras-op%C3%A7%C3%B5es)
[Seleção de Software](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#sele%C3%A7%C3%A3o-de-software)
[quarto IP Fixo no Debian](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#definir-ip-fixo-no-debian)
[Salvar alterações](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#salvar-altera%C3%A7%C3%B5es)
[DNS](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#configurar-dns)
[DNS](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#configurar-dns-1)
[Reiniciar serviço DNS](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#reiniciar-servi%C3%A7o-dns)
[Reiniciar Rede](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#reiniciar-rede)
[Testes de Funcionamento](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#testes-de-funcionamento)
[Testar Servidor Web](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#testar-servidor-web)
[Gerenciar Servidor Web (Apache)](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#gerenciar-servidor-web-apache)
[Criar Página Web](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#criar-p%C3%A1gina-web)
[Conclusão](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#conclus%C3%A3o-3)
[WordPress + LAMP](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#wordpress--lamp)
[O que é WordPress?](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#o-que-%C3%A9-wordpress)
[O que é LAMP?](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#o-que-%C3%A9-lamp)
[Etapas para montar o WordPress](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#etapas-para-montar-o-wordpress)
[Hospedagem gratuita (Front-end)](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#hospedagem-gratuita-front-end)
[Conclusão](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#conclus%C3%A3o-4)
[Apache Tomcat](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#apache-tomcat)
[O que é o Tomcat?](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#o-que-%C3%A9-o-tomcat)
[Etapas Gerais](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#etapas-gerais)
[Testes](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#testes)
[caro Java](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#instalar-java)
[o Apache Tomcat](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#instalar-apache-tomcat)
[Criar usuário administrador](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#criar-usu%C3%A1rio-administrador)
[MySQL (Oracle)](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#instalar-mysql-oracle)
[Instalar dependência (chaves)](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#instalar-depend%C3%AAncia-chaves)
[Implantar aplicação Java (.WAR)](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#deploy-de-aplica%C3%A7%C3%A3o-java-war)
[Aplicação implantar no Tomcat](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#implantar-aplica%C3%A7%C3%A3o-no-tomcat)
[Conclusão 1](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#conclus%C3%A3o-1-1)
[Conclusão 2](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#conclus%C3%A3o-2-1)
[Continuação Tomcat - MySQL (Usuários, Workbench e Backup)](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#continua%C3%A7%C3%A3o-tomcat---mysql-usu%C3%A1rios-workbench-e-backup)
[Criar usuário administrador no MySQL](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#criar-usu%C3%A1rio-administrador-no-mysql)
[Acessar o MySQL](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#acessar-o-mysql)
[Ambiente de trabalho MySQL](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#mysql-workbench)
[Exemplos de comandos](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#exemplos-de-comandos)
[Backup de Banco de Dados](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#backup-de-banco-de-dados)
[Apagar banco de dados](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#apagar-banco-de-dados)
[Restaurar Backup (Importar)](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#restaurar-backup-importar)
[Importar no Workbench (Restaurar Backup)](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#importar-no-workbench-restaurar-backup)
[Conclusão](https://github.com/lbruss/senac-tatuape/wiki/Linux-Server#conclus%C3%A3o-5)
[Redes](https://github.com/lbruss/senac-tatuape/wiki/Redes)
[Sistemas Operacionais](https://github.com/lbruss/senac-tatuape/wiki/Sistemas-Operacionais)
[Teoria de Hardware](https://github.com/lbruss/senac-tatuape/wiki/Teoria-de-Hardware)
[Servidor Windows](https://github.com/lbruss/senac-tatuape/wiki/Windows-Server)
Clone esta wiki localmente
https://github.com/lbruss/senac-tatuape.wiki.git
Rodapé
© 2026 GitHub, Inc.
Navegação do rodapé
[Termos](https://docs.github.com/site-policy/github-terms/github-terms-of-service)
[Privacidade](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
[Segurança](https://github.com/security)
[Status](https://www.githubstatus.com/)Servidores no Mundo Corporativo
No ambiente corporativo, os servidores são computadores especializados que fornecem serviços para outros dispositivos da rede (clientes).

Esses serviços podem incluir:

de arrotos
Hospedagem de sites
Banco de dados
Autenticação de usuários
Aplicações empresariais
E-mail corporativo
Analogia:
Um servidor funciona como uma central de serviços .
Assim como um restaurante atende vários clientes ao mesmo tempo, o servidor atende vários computadores na rede.

Servidores de Rede
Um servidor de rede é responsável por disponibilizar recursos para outros dispositivos conectados.

Exemplos:

Servidor de arquivos → armazena documentos da empresa
Servidor web → sites hospedados e aplicações
Servidor de e-mail → gerenciamento de correios eletrônicos
Servidor de banco de dados → guarda informações de sistemas
Exemplo prático:
Quando um funcionário abre um arquivo compartilhado da empresa, ele está acessando um servidor de arquivos .

Centro de dados
Um data center é um local projetado para armazenar e operar grandes quantidades de servidores.

Ele possui infraestrutura especializada como:

Sistemas de refrigeração
Energia redundante
Conexões de internet de alta velocidade
físico
Monitoramento constante
Analogia:
Um data center funciona como uma grande biblioteca digital , onde milhares de servidores armazenam e processam informações ao mesmo tempo.

Servidor Linux
Grande parte dos servidores no mundo utiliza Linux .

Isso acontece porque ele é:

Estabelecimento
Seguro
Flexível
Muito usado no mercado corporativo
O que é Linux?
O Linux é baseado em um kernel .

Kernel
O kernel é o núcleo do sistema operacional.
Ele é responsável por:

Controlar o hardware
Gerenciar prêmio
Gerenciar
Grandes controles
Analogia:
Se o sistema operacional fosse um carro, o kernel seria o motor que faz tudo funcionar.

O Linux possui código aberto (open source) , ou seja, qualquer pessoa pode estudar, modificar e distribuir o sistema.

Sobre as distribuições Linux
Uma distribuição Linux é um sistema operacional completo construído em cima do kernel Linux.

Ela inclui:

Interface gráfica (em alguns casos)
Programas básicos
Ferramentas de ferramentas
Vítimas de garota
Cada distribuição possui características próprias.

Distribuições Linux populares para servidores
Red Hat Enterprise Linux (RHEL)
Distribuição corporativa
profissional
Muito usado em grandes empresas
É uma distribuição paga , mas muito confiável.

Servidor Ubuntu
Possui duas versões principais:

Servidor Ubuntu gratuito
Ubuntu Pro (com suporte pago)
Características:

bloco de usar
Muito popular
Grande comunidade
Debian
Uma das distribuições mais antigas e benéficas.

Características:

Totalmente livre
Muito
Atualizações cuidadosas
O Debian prioriza estabilidade em vez de novidades , por isso as versões podem demorar alguns anos para serem atualizadas.

Curiosidade:
O Ubuntu foi originalmente baseado no Debian .

Android
O Android , sistema usado em celulares, também utiliza o kernel Linux .

Isso significa que ele compartilha a mesma base tecnológica, embora tenha sido adaptado para dispositivos móveis.

Linux no Mercado Corporativo
Linux é extremamente forte no mercado corporativo porque:

Consome poucos recursos
É muito
grande segurança
Pode ser altamente personalizado
Por isso ele domina áreas como:

servidores web
computação em
supercomputadores
infraestrutura de internet
Instalação do Debian 13.3.0 para Servidor
A seguir está um exemplo de instalação do Debian Server .

Passo 1 — Iniciar a instalação
Selecione:


Graphical Install

Isso inicia o instalador com interface gráfica.

Passo 2 — Configurações iniciais
Durante a instalação você irá configurar:

idioma
região
teclado
rede
Na parte do nome de domínio , você pode deixar em branco e configurar depois, se necessário.

Passo 3 —Senha do administrador
Durante a instalação será definida a senha do usuário root .

O root é o administrador do sistema e possui acesso total ao servidor.

É importante salvar essa senha com segurança.

Passo 4 — Particionamento de discoteca
Selecione:


Assistido - usar disco inteiro e configurar LVM

O que é LVM?

LVM (Logical Volume Manager) permite gerenciar discos de forma mais flexível.

Analogia:
É como dividir um grande armário em várias gavetas que podem ser aumentadas ou diminuídas quando necessário.

Passo 5 — Esquema de Partições
Selecione:


Partições /home, /var e /tmp separadas

Isso melhora a organização e a segurança do sistema.

função de cada diretório

/home → arquivos dos usuários
/var → logs e dados variáveis ​​do sistema
/tmp → arquivos temporários
Passo 6 — Gerenciador de Pacotes
Quando aparecer:

Ler mídia de instalação adicional
Selecione:

Não
Repositório Debian
Selecione um espelho do Debian para baixar atualizações.

Normalmente a primeira opção funciona bem.

Proxy HTTP
Se aparecer a configuração do proxy HTTP , deixe em branco caso não utilize proxy na rede.

Participação no concurso de utilização de pacotes
—:

Participar do concurso de utilização de pacotes?
Você pode selecionar Não se quiser enviar estatísticas de uso.

Seleção de Software
Selecione apenas:

Servidor SSH
Utilitários do sistema padrão
Desmarque as outras opções se a intenção for manter o servidor mais leve.

O que é SSH?

SSH (Secure Shell) permite acessar o servidor remotamente.

Exemplo:

Um administrador pode controlar o servidor de outro computador pela rede .

Analogia:
É como ter um controle remoto seguro para administrar o servidor.

Finalizando uma instalação
Durante a instalação aparecerão algumas telas solicitando confirmação.

Normalmente basta selecionar Sim para continuar.

Após isso, o sistema encerrará a instalação e reiniciará.

Login no sistema
Após iniciar o sistema:


login: root

Digite o usuário:


root

Depois digite a senha definida na instalação.

‡r o servidor
Para desligar o sistema de segurança:

shutdown -h now
Isso encerra todos os processos antes de desligar a máquina.

Observação Importante

Servidores geralmente não são desligados com frequência , pois muitos sistemas não funcionam continuamente.

Por isso, os data centers utilizam:

energia redundante
geradores
sem pausas (UPS)
para manter os servidores sempre ativos.

Conclusão
Servidores são fundamentais para a infraestrutura de tecnologia das empresas.

Eles:

dados
executar sistemas corporativos
online
conectar milhares de usuários
E o Linux , especialmente distribuições como Debian, Ubuntu e Red Hat , é uma das principais bases dessa infraestrutura no mundo moderno.

Tipos de usuário no Linux (Debian)
No Linux existem diferentes níveis de usuário.

Usuário

Representado pelo símbolo:

$
Esse usuário possui permissões limitadas .

Ele pode:

acessar arquivos pessoais
executar programas
navegar pelos diretórios permitidos
Mas não é possível alterar configurações importantes do sistema .

Usuário administrador (Raiz)

Representado pelo símbolo:

#
O root é o administrador do sistema.

Ele pode:

instalar programas
alterar configurações do sistema
gerenciar usuários
modificar qualquer arquivo
Por isso, o uso do root deve ser controlado , pois qualquer comando de segurança executado pode alterar o sistema inteiro.

Diretório Padrão do Usuário

O símbolo:

~
representa o diretório pessoal do usuário .

Exemplo:


/home/usuario

Analogia:
É como a pasta pessoal do usuário dentro de um computador compartilhado .

Sair da Sessão (Logout)

Para sair da sessão atual:

exit
Atalhos Úteis do Terminal
comandos de autocompletar

Pressione:

TAB
O terminal tenta completar automaticamente o comando ou nome do arquivo .

Exemplo:

cd Doc + TAB
Pode descida para:

cd Documentos
Histórico de comandos

Use as setas do teclado :

seta para cima → mostra comandos anteriores
seta para baixo → navegar para comandos mais recentes
Informações de Rede
Quando você executa:

ip a
Algumas informações importantes aparecem.

link/ether

Mostra o endereço MAC da interface de rede.

O endereço MAC é um identificador físico único da placa de rede .

Analogia: É como o CPF da placa de rede .

inet

Mostra o endereço IP atribuído à interface.

O IP permite que o computador se comunique com outros dispositivos da rede .

Comandos básicos do Linux
pwd

pwd
Mostra em qual diretório você está atualmente .

Exemplo de saída:

/home/usuario
ls

ls
Lista:

arquivos
diretórios
presentes na pasta atual.

cd

O comando cd significa alterar diretório (mudar diretório).

Ir para a raiz do sistema

cd /
A raiz( /) é o diretório principal do Linux .

Entrar no diretório home

cd /home
Voltar um nível

cd ..
Voltar para o diretório pessoal

cd
ou

cd ~
clear

clear
Limpa a tela do terminal.

history

history
Mostra o histórico de comandos executados no terminal.

Isso é útil para:

repetir comandos
revisar atividades
automatizador tarefa
cat

cat arquivo
Mostre o conteúdo de um arquivo diretamente no terminal.

Exemplo:

cat arquivo.txt
ip a

ip a
Mostrar:

Endereço IP
interfaces de rede
Endereço MAC
Comandos de Sistema
‡r o servidor

shutdown -h now
Encerre o sistema de forma segura .

Reiniciar o servidor

reboot
Reinicia o sistema.

Gerenciamento de Pacotes (APT)
O Debian utiliza o APT para gerenciar programas.

Atualizar lista de rez

apt update
Atualiza a lista de softwares disponíveis em repositórios.

um pacote

apt install nome-do-pacote
Exemplo:

apt install linuxlogo
( linuxlogo

O pacote linuxlogo :

o logotipo do Linux
informações do sistema
Exemplo de execução:

linuxlogo
Diretórios importantes do Linux
/etc

Diretório que guarda arquivos de configuração do sistema .

Exemplo:

rede
usuários
serviços
/home

Contém as pastas dos usuários do sistema .

Exemplo:

/home/joao
/home/maria
/root

Diretório pessoal do usuário root .

/lost+found

Diretório utilizado pelo sistema para recuperação de arquivos em caso de erros no disco .

Ele é usado por ferramentas de verificação do sistema de arquivos.

Instalação linuxlogoe configuração
o pacote:

apt install linuxlogo
Ir para o diretório de configuração:

cd /etc
Listar arquivos:

ls
Configure o banner do sistema:

cat issue.linuxlogo > issue
Isso faz com que o logotipo do Linux aplique na tela de login do sistema .

Windows no Ambiente Corporativo
Nenhum ambiente empresarial também possui versões específicas do Windows.

Uma delas é:

Windows 11 Enterprise LTSC

Características:

suporte de longo prazo
estabilidade
menos atualizações solicitadas
foco em empresas e infraestruturas críticas
O suporte pode durar aproximadamente 10 anos , dependendo da versão.

Esse tipo de sistema é comum em:

servidores corporativos
equipamentos industriais
sistemas
Conclusão
Aprender os comandos básicos do Linux é essencial para quem trabalha com:

servidores
redes
infraestrutura de TI
segurança da informação
O terminal Linux oferece controle total do sistema , permitindo administrar servidores de forma eficiente e profissional.

Comandos e Serviços no Linux (Debian)
Este guia apresenta comandos importantes para administração de servidores Linux , especialmente no Debian .
Eles são usados ​​para identificar o sistema, gerenciar serviços e acessar servidores remotamente .

Informações do Sistema
hostname

hostname
Mostra o nome do computador (host) na rede.

Exemplo de saída:

server01
Analogia: O hostname é como o nome de uma pessoa em uma empresa , usado para identificar o computador dentro da rede.

hostnamectl

hostnamectl
Mostra informações mais completas sobre o sistema, como:

hostname do computador
sistema operacional
versão do kernel
arquitetura do sistema
Exemplo de saída simplificada:

Static hostname: servidor01
Operating System: Debian GNU/Linux
Kernel: Linux 6.x
Architecture: x86_64
Esse comando também permite alterar o nome do computador .

Gerenciamento de Serviços no Linux
Nos sistemas Linux modernos, o gerenciamento de serviços é feito pelo systemd , usando o comando:

systemctl
Ele controla serviços que rodam em segundo plano , chamados de daemons .

Exemplos de:

servidor SSH
servidor web
banco de dados
servidor de arquivos
Analogia: Pense nesses serviços como funcionários operando nos bastidores do sistema .

Verifique o status de um serviço
systemctl status nome-do-servico
Exemplo:

systemctl status ssh
Mostrar informações como:

se o serviço está ativo
se está parado
registros do serviço
Parar um anjo
systemctl stop nome-do-servico
Exemplo:

systemctl stop ssh
Isso interrompeu o funcionamento do serviço .

Iniciar um ai
systemctl start nome-do-servico
Exemplo:

systemctl start ssh
Inicie o serviço novamente.

Reiniciar um anjo
systemctl restart nome-do-servico
Exemplo:

systemctl restart ssh
Isso desliga e inicia o novo serviço , sendo útil após mudanças de configuração.

SSH — Acesso Remoto Seguro
SSH (Secure Shell) é um protocolo que permite acessar um servidor remotamente de forma segura .

Ele utiliza criptografia para proteger a comunicação.

Estrutura básica
Cliente  ----->  Servidor SSH (Debian)
Ou seja:

um computador cliente te
um servidor Linux
através do protocolo SSH
Cliente SSH
Para acessar um servidor SSH, é necessário um cliente SSH .

Um dos mais conhecidos no Windows é:

PuTTY

Ele é amplamente utilizado porque é:

nível
simples
gratuito
Conectando ao servidor com PuTTY
Passos

Abra o PuTTY
Insira o endereço IP do servidor Debian
Usar a porta padrão do SSH
22
Clique em Abrir
Login não servidor
Após conectar, aparecerá o terminal solicitando login.

Exemplo:

login as: usuario
Digite o nome do usuário criado no sistema .

Depois digite a senha.

Acesso administrativo
Em muitos servidores, o login direto como root pode ser desativado por segurança.

Nesse caso, você entra com um usuário comum e depois usa:

su
ou

su -
Depois disso, será solicitada uma senha do root .

Se você estiver correto, o usuário receberá permissões administrativas .

Por que o SSH é importante?
O SSH é essencial para administrar servidores porque permite:

controlar servidores remotamente
executar comandos
instalar programas
corrigir problemas
transferir arquivos
Tudo isso sem precisar estar fisicamente perto do servidor .

Informação Adicional Importante
O serviço SSH precisa estar instalado e ativo no servidor .

Para verificar:

systemctl status ssh
Se não estiverem instalados:

apt install openssh-server
Depois iniciar:

systemctl start ssh
Conclusão
Comandos como:

hostname
hostnamectl
systemctl
são fundamentais para administrar servidores Linux .

Já o SSH permite que administradores controlem servidores de qualquer lugar da rede ou da internet , tornando a gestão de sistemas muito mais prática e eficiente.

Instalação Debian — Servidor Web
Instalação do Debian (Modo Servidor Web)

Durante a instalação do Debian:

Nome de domínio
Quando aparecer a opção:

Nome de domínio

Digite:

domínio.com.br

Você pode alterar isso depois, se quiser.

Outras opções
Ler mídia adicional: bóia
Proxy: deixe em branco
Perguntas (Sim/Não): você pode seguir com Sim , como na instalação padrão
Seleção de Software
Selecione apenas:

Servidor Web
Servidor SSH
Utilitários do sistema padrão
Desmarque o restante para manter o sistema leve.

quarto IP Fixo no Debian
Exemplo usado:

IP: 10.26.44.222/24 Gateway: 10.26.44.1

Passo 1 — Acessar o diretório da rede

cd /etc/network
Passo 2 — Criar backup do arquivo

cp interfaces interfaces.bkp
Analogia: É como fazer uma cópia de segurança antes de editar um documento importante.

Passo 3 — Editar o arquivo de rede

nano interfaces
Alterações no arquivo

Procure por algo como:

iface enp0s3 inet dhcp
E altere para:

iface enp0s3 inet static
    address 10.26.44.222
    netmask 255.255.255.0
    gateway 10.26.44.1
Agora comente a linha:

A linha automática ipv6, com o sinal#

Salvar alterações
Ctrl + O → salvar

Digite → confirmar

Ctrl + X → sair

DNS
serviço DNS local

apt install systemd-resolved
Status do verificador:

systemctl status systemd-resolved
Se travar:

Pressione Q ou Ctrl + C

DNS
cd /etc/systemd
cp resolved.conf resolved.conf.bkp
nano resolved.conf
Dentro do arquivo, configure:

[Resolve]
DNS=8.8.8.8 8.8.4.4
Salvar

Ctrl + O

Digitar

Ctrl + X

Reiniciar serviço DNS
systemctl restart systemd-resolved
Reiniciar Rede
Você pode:

systemctl restart networking
ou reiniciar tudo:

reboot
Testes de Funcionamento
Verificar IP

ip a
Se aparecer:

10.26.44.222

Está correto

Testar DNS

ping google.com
Responder → DNS funcionando

Teste na rede (Windows)

Sem CMD:

ping 10.26.44.222
Se responder → comunicação funcionando

Testar Servidor Web
Abra o navegador e digite:

http://10.26.44.222/

Se aparecer uma página → servidor funcionando

Gerenciar Servidor Web (Apache)
Para servidor

systemctl stop apache2
Iniciar servidor

systemctl start apache2
Criar Página Web
Ir para pasta do site

cd /var/www/html
Remover página

rm index.html
Criar nova página

nano index.html
Exemplo de código HTML

<!DOCTYPE html>
<html>
<head>
<title>Hello World</title>
</head>
<body>
<h1>Hello World</h1>
<p>SEUNOME</p>
</body>
</html>
Salvar

Ctrl + O

Digitar

Ctrl + X

Resultado Final

Agora, ao explorar:

http://10.26.44.222/

Você verá sua página personalizada.

Resumo

Foi configurou:

Servidor Debian

IP

DNS

Servidor Web (Apache)

Página HTML

Conclusão
Com esses passos, foi criado um servidor web completo.

Analogia final: Você basicamente:

Montou um computador (servidor)

Deu um endereço padrão (IP)

Configurei uma internet (DNS)

E abri um site (Apache + HTML)

WordPress + LAMP
O que é WordPress?
O WordPress é uma plataforma usada para criar:

Sites
Blogs
Lojas virtuais (E-commerce)
Aproximadamente 43% dos sites da internet usam WordPress .

Analogia:
O WordPress é como um “construtor de sites pronto” , onde você monta tudo sem precisar programar do zero.

O que é LAMP?
LAMP é um conjunto de tecnologias usadas para rodar sites:

L → Linux (sistema operacional)
A → Apache (Servidor web)
M → MariaDB / MySQL (Banco de dados)
P → PHP (Linguagem do servidor)
Analogia:
É como montar uma casa:

Linux → terreno
Apache → estrutura
Banco de dados → armazenamento
PHP → funcionamento da casa
Etapas para montar o WordPress
1. Preparação inicial

Antes de tudo, você deve:

Instalar o Debian (Servidor Web)
um IP
Verifique se o Apache está ativo:
systemctl status apache2
2. Instalar o Banco de Dados (MariaDB)

Instalação
apt install mariadb-server
Verificar se está ativo
systemctl status mariadb
Segurança do banco

mariadb-secure-installation
Durante o processo:

Defina a senha do root
Responder Y (sim) para as opções de segurança

Isso protege o banco contra acessos indevidos.

3. Crie Banco de Dados do WordPress

Entrar no banco:

mariadb
Criar banco

CREATE DATABASE wordpress;
Criar usuário

CREATE USER 'admin'@'localhost' IDENTIFIED BY '123@senac';
Dar

GRANT ALL PRIVILEGES ON wordpress.* TO 'admin'@'localhost';
FLUSH PRIVILEGES;
Verificador

select User,Db,Host from mysql.db;
Sair

quit
4. Instalar PHP + phpMyAdmin

apt install php phpmyadmin
Durante a instalação:
Selecione apache2

Configurar senha do banco

Reiniciar Apache

systemctl restart apache2
Verificar versão do PHP

php -v
Acessar phpMyAdmin

No navegador:

http://IP_DO_SERVIDOR/phpmyadmin

Conecte-se:

Usuário: admin

Senha: a que você criou

5. Ajustar Memória do PHP (Importante)

Valores recomendados:

Padrão → 128M

Uso comum → 256M

Comércio eletrônico → 512 milhões

Acessar configuração

cd /etc/php/8.x/apache2/
(Substitua 8.x pela sua versão)

Backup
cp php.ini php.ini.bkp
Editar

nano php.ini
Adquirir:

memory_limit = 128M
Altere para:

memory_limit = 512M
Salvar

Ctrl + O

Digitar

Ctrl + X

Reiniciar Apache

systemctl restart apache2
6. Instalar o WordPress

Ir para diretório do site

cd /var/www/html
Remover página

rm index.html
Baixar WordPress

cd ..
wget https://wordpress.org/latest.tar.gz
Extrair arquivos

tar -xzvf latest.tar.gz
Copiar arquivos

rsync -avP wordpress/ /var/www/html/
Permissões

chown -R www-data:www-data /var/www/html
7. Finalizar pelo Navegador

:

http://IP_DO_SERVIDOR

Configuração inicial

Escolha idioma

Clique em “Vamos lá”

Configurar:

Nome do banco → wordpress

Usuário → administrador

Senha → definida anteriormente

Criar site

Título do site

Administrador do usuário

Senha

E-mail

Se tudo estiver certo → aparecerá Sucesso!

8. Personalização

No painel do WordPress:

Vá em Aparência → Temas

Instale um tema (ex: Astra)

Personalize como quiser

Hospedagem gratuita (Front-end)
Você pode hospedar sites simples (HTML, CSS, JS) gratuitamente usando o GitHub Pages da Microsoft.

WordPress NÃO funciona no GitHub Pages (preciso de servidor PHP).

Criar página HTML simples

<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hello World</title>
</head>
<body>
<h1>Hello World</h1>
<p>Seu Nome</p>
</body>
</html>
Publicar no GitHub Pages

Criar

Enviar index.html

Ir em Configurações → Páginas

filial principal

Salvar

Após alguns minutos, o site estará online.

Domínio

Você pode comprar domínio em:

Registro.br
Exemplo:

seusite.com.br

Depois, você pode conectar-se ao GitHub Pages ou ao seu servidor.

Conclusão
Você montou um ambiente completo com:

Linux (Debian)

Apache

MariaDB

PHP

WordPress

Analogia final: Você construiu:

o síncope (Linux)

uma casa (Apache + PHP)

o banco de dados (MariaDB)

e decorou tudo (WordPress)

Isso é exatamente como a maioria dos sites profissionais funciona hoje.

Apache Tomcat
O que é o Tomcat?
O Apache Tomcat é um servidor que executa aplicações Java na web.

Ele é muito usado para rodar:

Sistemas web em Java
APIs
Aplicações corporativas
Analogia

Se o Apache (servidor web) entrega páginas HTML, o Tomcat é como um motor inteligente , que executa código Java e gera páginas dinâmicas.

Etapas Gerais
Debian
rede
caro Java
Gato
acesso
Debian

Durante a instalação:

Escolha Graphic Install
Domínio → pode deixar em branco (configurar depois)
Defina a senha do root
Particionamento

Selecionar:
Assistido - usar disco inteiro com LVM

Depois:
/home, /var e /tmp separados

Seleção de software

Marcar apenas:

Servidor SSH
Utilitários padrão
Finalização

Finalize uma instalação
login como:
root
Passo 2 — Configurar Rede

problema IP e DNS
Depois de configurar:

Testes
ping google.com
Testar internet (DNS funcionando)
ip a
Verifique o IP configurado
Teste também de outro computador:

ping IP_DO_SERVIDOR
caro Java
O Tomcat precisa do Java para funcionar.

-Instalar

apt install default-jdk
Verificador
java -version
javac -version
o Apache Tomcat
Instalação
apt install tomcat11 tomcat11-admin tomcat11-examples tomcat11-docs
Verificar serviço
systemctl status tomcat11
Acessar no navegador

Digite:

http://IP_DO_SERVIDOR:8080

Exemplo:

http://10.26.44.222:8080/

Se aparecer na página, o Tomcat está funcionando.
Criar usuário administrador
Acessar diretório

cd /etc/tomcat11
Fazer backup

cp tomcat-users.xml tomcat-users.xml.bkp
arquivo

nano tomcat-users.xml
Último usuário

Dentro do arquivo,†:

<user username="admin" password="SUA_SENHA" roles="manager-gui,admin-gui"/>
Salvar

Ctrl + O

Digitar

Ctrl + X

Reiniciar serviço

systemctl restart tomcat11
Acessar painel administrativo

Abra no navegador:
http://IP_DO_SERVIDOR:8080

Clique em:
Aplicativo de gerenciamento

login com:
Usuário: admin

Senha: definida anteriormente

MySQL (Oracle)
O MySQL é um banco de dados usado para armazenar informações da aplicação.

Analogia

Se o Tomcat é o “motor” da aplicação, o banco de dados é o arquivo onde tudo é salvo (usuários, dados, registros, etc).

Instalar dependência (chaves)
apt install gnupg
Serve para validar pacotes com segurança (assinatura digital).
Baixar repositório oficial do MySQL

:
https://mysql.com/

Vá em:
Downloads → MySQL Community Edition → Repositório APT do MySQL

Copie o link para baixar
Baixar no Debian

wget LINK_COPIADO

Exemplo:

wget https://dev.mysql.com/get/mysql-apt-config_0.8.xx.deb
pacote

dpkg -i mysql-apt-config*.deb
Use TAB e ENTER para confirmar as opções padrão.
Atualizar

apt update
MySQL

apt install mysql-server
Durante a instalação:
Defina a senha do usuário root do banco

Verificar instalação

mysql -V
Usando o MySQL (exemplo prático)

Acessar o banco
mysql -u root -p
configurando uma senha.

Limpar tela
Ctrl + L

Ver bancos existentes
SHOW DATABASES;
Criar banco de dados

CREATE DATABASE agenda;
Usar banco

USE agenda;
Ver.s

SHOW TABLES;
Criar

CREATE TABLE contatos (
  idcon INT PRIMARY KEY AUTO_INCREMENT,
  nome VARCHAR(30) NOT NULL,
  fone VARCHAR(15) NOT NULL,
  email VARCHAR(30)
);
Descrever g

DESCRIBE contatos;
Sair do MySQL

Ctrl + D

Implantar aplicação Java (.WAR)
O que é um arquivo WAR?

É um pacote de aplicativo Java

Contém tudo que o sistema precisa para rodar

Analogia

Um arquivo .war é como um arquivo compactado (.zip) com um sistema pronto dentro.

Aplicação implantar no Tomcat
Abra o navegador:
http://IP_DO_SERVIDOR:8080

Clique em:
Aplicativo de gerenciamento

Faça login com usuário admin
Fazer upload do WAR

Na seção:

Arquivo WAR para implantação

Clique em Selecionar arquivo

Selecione seu arquivo .war

Clique em:

Implantar

Aplicação implantada

Após a implantação, aparecerá algo como:

/agenda

Acessar aplicação

No navegador:

http://IP_DO_SERVIDOR:8080/agenda

‐l

Integração Tomcat + MySQL
Muitas aplicações Java usam:

Tomcat → executar o sistema

MySQL → armazenar dados

Eles trabalham juntos o tempo todo.

Segurança básica
Após instalar o MySQL, é recomendado:

mysql_secure_installation
Isso melhorou a segurança do banco.

Conclusão 1
Agora você tem um ambiente completo com:

Servidor Linux (Debian)
Tomcat (aplicações Java)
MySQL (banco de dados)
Aplicação rodando (.WAR)
Resumo Final

MySQL → guardar dados

Tomcat → aplicação executável

GUERRA → sistema pronto

Isso é uma base de sistemas web Java usados ​​em empresas

‐l

Porta 8080
É a porta padrão do Tomcat

Diferente do Apache (porta 80)

Você pode mudar isso depois na configuração.
Segurança
Por:

O acesso administrativo pode ser restrito

Em produção, recomenda-se limitar o acesso por IP

Conclusão 2
Foi configurado:

Debian (sistema base)
Rede (IP + DNS)
Java (necessário para rodar aplicações)
Tomcat (servidor de aplicações)
Analogia Final

Você montou:

O terreno → Debian

Energia → Java

Máquina → Tomcat

Agora você tem um servidor pronto para rodar aplicações Java na web

Continuação Tomcat - MySQL (Usuários, Workbench e Backup)
Criar usuário administrador no MySQL
Acessar o MySQL
Sem Debian:

mysql -u root -p
Digite a senha do root.

Criar usuário

CREATE USER 'dba'@'%' IDENTIFIED BY '123@senac';
% significa que o usuário pode acessar de qualquer IP.

Dar
GRANT ALL PRIVILEGES ON *.* TO 'dba'@'%';
FLUSH PRIVILEGES;
Analogia

Esse usuário é como administrador geral do banco, com acesso total a tudo.

Ambiente de trabalho MySQL
O MySQL Workbench é uma ferramenta gráfica para gerenciar bancos de dados.

É como um “VS Code do banco de dados”.

Criar

Clique em + (Nova)

lagarta:

Nome da conexão: qualquer (ex: ServidorDB)

Host: IP do servidor

Usuário: dba

Clique em OK
Conectar

Clique na criada

Digite uma senha

Executar comandos

Diferente do terminal:
Usar:

Ctrl + Enter

Para executar comandos

Exemplos de comandos
SHOW DATABASES;
USE agenda;
SELECT * FROM contatos;
Backup de Banco de Dados
Passo a passo (Exportar)

Vá em:
Administração → Exportação de dados

Selecione o banco (ex: agenda)

Escolha:

Estrutura e dados do despejo
Clique em:
Iniciar Exportação

Analogia

Backup é como tirar uma foto do banco de dados para salvar caso algo dê errado.

Apagar banco de dados
DROP DATABASE agenda;
Isso apagou tudo permanentemente.

Restaurar Backup (Importar)
Importante
** Você precisa criar o banco antes de restaurar.

Criar banco

CREATE DATABASE agenda;
Importar no Workbench (Restaurar Backup)
Vá em:
Administração → Importação/Restauração de Dados

Clique nos 3 pontinhos e selecione o backup

Escolha o banco (agenda)

Clique em:

Iniciar Importação

‐l

Segurança
Permitir acesso com '%' é prático, mas:

Na produção, o ideal é limitado por IP:

'dba'@'192.168.0.%'
Isso aumenta a segurança.

Uso real
Esse tipo de configuração é comum em:

Sistemas web (Tomcat + MySQL)

Aplicações empresariais

APIs

Conclusão
Você |

Criar usuários no MySQL

Acessar remotamente

Gerenciar banco com interface gráfica

Fazer backup e restaurar

Resumo final

Usuário dba → administrador do banco

Bancada de trabalho → interface visual

Backup → segurança dos dados

Restaurar → recuperação

Isso completa o ambiente profissional com Tomcat + Banco de Dados.
