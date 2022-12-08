# TUTORIAL DE INSTALAÇÃO E IMPLEMENTAÇÃO DO APACHE
 ***


### 1 PASSO - baixar as atualizações e informações dos pacotes de todas as fontes.


## `Sudo apt update`

![1](https://user-images.githubusercontent.com/120048969/206277388-d74ce82b-c5f4-46a3-af1b-339d3abdefb5.jpg)

### 2 PASSO - Instalar as atualizações disponíveis dos pacotes instalados no sistema

## `Sudo apt upgrade -y`

![2](https://user-images.githubusercontent.com/120048969/206277454-3aef6c97-e4b2-49ad-9df1-0ebf5f168461.jpg)

### 3 PASSO - Instalação do apache 

## `Sudo apt install apache2 -y `

![3](https://user-images.githubusercontent.com/120048969/206277494-b4215603-d6ce-47e2-a739-9ec68879b3c1.jpg)

### 4 PASSO - Iniciar o serviço do apache 

## `Systemctl start apache2 `

![4](https://user-images.githubusercontent.com/120048969/206277541-54eef777-78f4-49ee-aef7-fdb65bbbcabb.jpg)

### 5 PASSO - Para ver se serviço está rodando corretamente basta usar o comando 

## `Systemctl status apache2`

![5](https://user-images.githubusercontent.com/120048969/206277576-8fb1580c-99f9-43ba-a599-21fe7a9cdf49.jpg)
![11](https://user-images.githubusercontent.com/94864206/206329092-bcf7226d-4e14-4004-9086-b81400dd8904.PNG)



### --> Jogamos o IP do nosso servidor no navegador fora da máquina virtual para ver se estava funcionando

![Imagem do WhatsApp de 2022-12-07 à(s) 16 14 31](https://user-images.githubusercontent.com/120048969/206278171-3698214d-c69a-4864-b10b-2453fde06c70.jpg)

## Conteúdo
***

`/var/www/html:` O conteúdo Web em si

## Configuração do Servidor
***

`/etc/apache2:` O diretório de configuração do Apache.

`/etc/apache2/apache2.conf:` O arquivo de configuração principal do Apache. 

`/etc/apache2/ports.conf:` Este arquivo especifica as portas nas quais o Apache irá escutar. Por padrão, o Apache escuta na porta 80 e adicionalmente escuta na porta 443 quando um módulo que fornece capacidades SSL está ativo.

`/etc/apache2/sites-available/`: O diretório onde hosts virtuais de cada site podem ser armazenados.

`/etc/apache2/sites-enabled/:` O diretório onde hosts virtuais habilitados de cada site são armazenados.

`/etc/apache2/conf-available/, /etc/apache2/conf-enabled/:` Estes diretórios têm a mesma relação que os diretórios sites-available e sites-enabled, mas são usados para armazenar fragmentos de configuração que não pertencem em um host virtual.

`/etc/apache2/mods-available/, /etc/apache2/mod-enabled/:` Estes diretórios contêm os módulos disponíveis e habilitados, respectivamente. 

## Registros do Servidor
***

`/var/log/apache2/access.log:` Por padrão, cada solicitação feita para seu servidor é gravada neste arquivo de registro a menos que o Apache esteja configurado para fazer de outro modo.

`/var/log/apache2/error.log:` Por padrão, todos os erros são gravados neste arquivo. A diretiva LogLevel na configuração do Apache especifica quanto detalhe os registros de erros irão conter.

## Gerenciando o Processo Apache

**Agora que você tem seu servidor Web funcionamento, vamos ver alguns comandos básicos de gerenciamento.**

* Para parar seu servidor Web, digite:

`sudo systemctl stop apache2`

* Para iniciar o servidor quando ele for parado, digite:

`sudo systemctl start apache2`

* Para parar e então iniciar o serviço novamente, digite:

`sudo systemctl restart apache2`

* Se você estiver simplesmente fazendo alterações de configuração, o Apache geralmente pode recarregar sem quedas na conexão. Para fazer isso, utilize este comando:

`sudo systemctl reload apache2`

* Por padrão, o Apache está configurado para iniciar automaticamente quando o servidor for iniciado. Se isso não é o que você quer, desative este comportamento digitando:

`sudo systemctl disable apache2`

* Para reativar o serviço de inicialização no boot, digite:

`sudo systemctl enable apache2`

O Apache deve começar automaticamente quando o servidor for iniciado outra vez.



