# Dia 1 (14/05/2026)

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

# Dia 2 (15/05/2026)

### 2.1 Windows Server
* **Problema encontrado:** Tentamos mudar o nome do servidor, mas tivemos dificuldades técnicas para aplicar a alteração.

### 2.2 Linux Server
* **Resolução:** Depois dos problemas do primeiro dia, conseguimos instalar o Linux Server com sucesso. Na sequência, instalamos e configuramos o Tomcat e o banco de dados MySQL.

---

# Dia 3 (18/05/2026)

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

# Dia 4 (19/05/2026)

### 4.1 Integração Windows Server e Linux Server
* **Problema encontrado:** Tivemos dificuldades para fazer o Windows Server entregar o endereço IP para o Linux Server via DHCP.
* **Tentativa de solução:** Primeiro, entramos nas configurações do roteador e desativamos o DHCP dele, mas mesmo assim o problema continuou.
* **Resolução:** Decidimos refazer alguns passos e reconfigurar tudo do início: o DHCP, as placas de rede (NIC) e o DNS. Depois dessa revisão, o servidor começou a distribuir os IPs corretamente.

### 4.2 Slides
* **Ajustes:** Fizemos testes para ver como estava visualmente a apresentação e realizamos os ajustes necessários nos slides.

---

# Dia 5 (20/05/2026)

### 5.1 Windows
* **Instalação:** Realizamos a instalação do Windows 11 em dois notebooks que serão usados no projeto.

### 5.2 Windows Server
* **Problema encontrado:** Tentamos usar o IIS para subir um servidor web, mas tivemos problemas. Primeiro, foi difícil configurar o DNS para dar um nome ao site. Depois que resolvemos isso, a página até abria, mas dava erro e não mostrava o conteúdo do site.

### 5.3 Testes no Monitor Touch
* **Homologação:** Testamos o funcionamento dos monitores touch screen e tudo funcionou perfeitamente, sem nenhum problema.

---

# Dia 6 (21/05/2026)

### 6.1 Windows Server
* **Manutenção:** O Windows Server estava operando de forma muito lenta neste dia. Para resolver isso, colocamos o sistema para atualizar. Esse processo de atualização acabou demorando bastante e ocupou o tempo de toda a aula.

---

# Dia 7 (22/05/2026)

### 7.1 Windows Server
* **Criação de Usuários e Permissões:** Começamos o dia criando os 30 usuários conforme solicitado. Na sequência, organizamos esses usuários em seus respectivos grupos. Depois, criamos as pastas de acordo com o que foi pedido e vinculamos os usuários às suas pastas correspondentes.
* **Resolução do IIS:** Também neste dia, conseguimos corrigir os problemas do servidor web (IIS). O ajuste foi feito ativando a opção de "Pesquisa de Diretório" (*Directory Browsing*) dentro do gerenciador do IIS. Com isso, o servidor conseguiu ler os arquivos da pasta e abriu o site corretamente.

---

# Dia 8 (25/05/2026)

### 8.1 Windows Server
* **Scripts e Mapeamento:** Começamos o dia organizando a estrutura de como seriam feitos os scripts para o mapeamento automático das pastas para os usuários.
* **Inserção no Domínio:** Na sequência, realizamos o processo de colocar as estações e os usuários criados dentro do domínio.
* **Serviço Web (IIS):** Em seguida, adicionamos e configuramos mais um site no servidor: o sistema de abertura de chamados.

### 8.2 Linux Server
* **Homologação:** Realizamos os testes de funcionamento e validação da aplicação hospedada no servidor Linux.

---

# Dia 9 (26/05/2026)

### 9.1 Windows Server
* **Automação:** Desenvolvemos e aplicamos os scripts necessários para realizar o mapeamento automático das pastas para os usuários.

### 9.2 Linux Server
* **Problema encontrado:** Dedicamos o período da aula tentando configurar e fazer a impressora imprimir através do servidor Linux, mas não conseguimos concluir a configuração com sucesso.

---

# Dia 10 (27/05/2026)

### 10.1 Windows Server
* **Testes de Scripts:** Realizamos os testes com os scripts de mapeamento de pastas, mas eles não funcionaram de início. Fizemos algumas alterações no código, porém as pastas continuaram sem mapear.
* **Problema com as Impressoras:** Tentamos fixar o endereço IP das impressoras na rede, mas encontramos problemas de conectividade. Elas não apareciam no Windows Server para o gerenciamento e estavam pegando uma faixa de IP diferente da nossa rede local. No final, apenas uma das impressoras funcionou corretamente.

---

# Dia 11 (28/05/2026)

### 11.1 Impressora e Windows Server
* **Diagnóstico das Impressoras:** Começamos o dia tentando resolver o problema de IP das impressoras. A primeira tentativa foi acessar as configurações físicas da impressora para ativar o DHCP, que estava desabilitado, mas o problema persistiu.
* **Resolução:** Após uma análise detalhada, descobrimos que a impressora até recebia o IP correto via DHCP e aparecia no Windows Server, mas na hora de enviar a impressão, ela tentava usar o seu IP padrão de fábrica. Para resolver isso, fixamos manualmente no sistema o IP que o Windows Server tinha fornecido, o que solucionou o problema definitivamente.

# Dia 12 (01/06/2026)

### 12.1 Testes e Preparação
* **Montagem do Cenário:** Começamos o dia focados na preparação para a apresentação. Montamos o cenário físico onde o projeto será exibido, posicionando todos os equipamentos de acordo com o planejado.
* **Testes de Infraestrutura e Falha nas Impressoras:** Logo após a montagem, iniciamos os testes gerais para validar o funcionamento de tudo. Nesse momento, identificamos que duas impressoras funcionaram normalmente, mas uma apresentou falha. Tentamos reiniciar a rede e refazer a configuração de IP fixo nela, mas o problema persistiu.
* **Scripts de Mapeamento:** Por fim, realizamos novas tentativas de ajuste nos scripts do Windows Server para o mapeamento automático das pastas, porém ainda sem sucesso.

# Dia 13 (02/06/2026)

### 13.1 Testes e Preparação
* **Resolução das Impressoras:** Começamos o dia focados em resolver o problema da impressora que havia falhado. Fixamos os IPs diretamente nelas, o que corrigiu a falha de conexão e restabeleceu o teste de ping.
* **Instalação e Validação de Telas:** Na sequência, instalamos o MySQL Workbench e realizamos os testes de impressão através das telas touch screen. Todo esse processo funcionou conforme o esperado.
* **Diagnóstico dos Scripts e Solução Alternativa:** Enquanto isso, continuamos tentando corrigir o mapeamento automático das pastas no Windows Server. Descobrimos que o problema provavelmente foi causado pelo uso do caractere especial "ç" no nome do servidor ("recepção"), o que impedia o reconhecimento pelo sistema. Como solução alternativa para a apresentação, alteramos o script para que ele abra diretamente o site da recepção desenvolvido pela outra turma, o que funcionou com sucesso.

# Dia 14 (08/06/2026)

### 14.1 Preparativos Finais
* **Montagem e Testes Finais:** Faltando apenas um dia para a apresentação oficial, realizamos os últimos testes de validação e finalizamos a montagem física da estrutura no local do evento.
* **Problema Encontrado:** Durante as verificações, identificamos um pequeno problema na impressão dos ingressos/crachás: quando um visitante realizava o cadastro e mandava imprimir, o sistema emitia o papel, mas não mostrava a informação impressa de que ele era um "visitante".
* **Status Geral:** Com exceção desse detalhe na impressão, toda a infraestrutura de rede, servidores e equipamentos funcionou perfeitamente.

# Dia 15 (09/06/2026)

### 15.1 Apresentação
* **Conclusão do Projeto:** Depois de todo o esforço, dedicação e trabalho em equipe ao longo das semanas, realizamos a apresentação oficial do Projeto Integrador. Toda a infraestrutura e a simulação do evento rodaram perfeitamente, e a apresentação ocorreu com sucesso, sem nenhum tipo de problema ou imprevisto técnico.

### Tabela de Endereçamento IP da Rede

| Equipamento / Ativo | Endereço IP | Tipo de Atribuição |
| :--- | :--- | :--- |
| **Windows Server** | `192.168.0.10` | Estático (Fixo) |
| **Linux Debian Server** | `192.168.0.108` | Estático (Fixo) |
| **Impressora 1** | `192.168.0.104` | Estático (Fixo) |
| **Impressora 2** | `192.168.0.102` | Estático (Fixo) |
| **Impressora 3** | `192.168.0.105` | Estático (Fixo) |
| **Notebook Cliente 1** | Dinâmico | DHCP (Windows Server) |
| **Notebook Cliente 2** | Dinâmico | DHCP (Windows Server) |