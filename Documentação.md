# 1. Primeiro Dia (14/05/2026)

### 1.1 Preparação e Organização
Começamos o dia organizando os equipamentos que seriam usados no projeto. Primeiro, escolhemos e etiquetamos dois computadores e, logo em seguida, o roteador e os cabos de internet. Depois, pegamos um notebook para criar um pendrive bootável do Windows Server.

### 1.2 Windows Server
Depois de criar o pendrive bootável com o Windows Server, fizemos a instalação e configuramos os seguintes pontos:
* Instalação e configuração do Active Directory (AD);
* Configuração de IP fixo;
* Criação do domínio.

### 1.3 Linux Server
* **Problema encontrado:** Tivemos problemas com a instalação do Linux Server. O sistema ficava reiniciando o tempo todo sozinho, por isso não conseguimos concluir a instalação neste primeiro dia.

---

# 2. Segundo Dia (15/05/2026)

### 2.1 Windows Server
* **Problema encontrado:** Tentamos mudar o nome do servidor, mas tivemos dificuldades técnicas para aplicar a alteração.

### 2.2 Linux Server
* **Resolução:** Depois dos problemas do primeiro dia, conseguimos instalar o Linux Server com sucesso. Na sequência, instalamos e configuramos o Tomcat e o banco de dados MySQL.

---

# 3. Terceiro Dia (18/05/2026)

### 3.1 Windows Server
* **Problema encontrado:** Ao tentar mudar o nome do servidor novamente, perdemos o acesso e não conseguimos mais fazer login no sistema.
* **Solução:** Por conta disso, decidimos formatar e instalar o Windows Server do zero. Refizemos as seguintes configurações:
  * Active Directory (AD);
  * DNS;
  * IP fixo: `192.168.0.10`;
  * DHCP;
  * IIS.

### 3.2 Cisco Packet Tracer
* **Conclusão:** Finalizamos toda a configuração e a montagem da planta de rede no simulador Cisco Packet Tracer.

---

# 4. Quarto Dia (19/05/2026)

### 4.1 Integração Windows Server e Linux Server
* **Problema encontrado:** Tivemos dificuldades para fazer o Windows Server entregar o endereço IP para o Linux Server via DHCP.
* **Tentativa de solução:** Primeiro, entramos nas configurações do roteador e desativamos o DHCP dele, mas mesmo assim o problema continuou.
* **Resolução:** Decidimos refazer alguns passos e reconfigurar tudo do início: o DHCP, as placas de rede (NIC) e o DNS. Depois dessa revisão, o servidor começou a distribuir os IPs corretamente.

### 4.2 Slides
* **Ajustes:** Fizemos testes para ver como estava visualmente a apresentação e realizamos os ajustes necessários nos slides.

---

# 5. Quinto Dia (20/05/2026)

### 5.1 Windows
* **Instalação:** Realizamos a instalação do Windows 11 em dois notebooks que serão usados no projeto.

### 5.2 Windows Server
* **Problema encontrado:** Tentamos usar o IIS para subir um servidor web, mas tivemos problemas. Primeiro, foi difícil configurar o DNS para dar um nome ao site. Depois que resolvemos isso, a página até abria, mas dava erro e não mostrava o conteúdo do site.

### 5.3 Testes no Monitor Touch
- Testamos o funcionamento dos monitores touch screen e tudo funcionou perfeitamente, sem nenhum problema.

---

# 6. Sexto Dia (21/05/2026)

### 6.1 Windows Server
* **Manutenção:** O Windows Server estava operando de forma muito lenta neste dia. Para resolver isso, colocamos o sistema para atualizar. Esse processo de atualização acabou demorando bastante e ocupou o tempo de toda a aula.

# 7. Sétimo Dia (22/05/2026)

# Windows Server

Neste dia começamos criando 30 usuarios conforme foi pedido, depois colocamos esses usuarios em grupos, em seguida criamos pastas de acordo com o que foi solicitado,e atribuimos os usuarios as pastas correspondentes. Também neste conseguimos consertar os problemas do ISS(WEB Server), que ao ativar a pesquisa de diretório no gerenciador de IIS ele conseguiu ler os arquivos de dentro da pasta e abriu o site.  

