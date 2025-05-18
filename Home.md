Welcome to the wiki-5- wiki!
<img width="728" alt="Captura de Tela 2025-05-18 às 18 47 43" src="https://github.com/user-attachments/assets/ba90c8b9-211c-471b-8679-e610ff070a97" />



--- 

### 1️⃣ Frontend Web AgendeJá → Backend API AgendeJá

#### Motivo da Conexão:

- O **Frontend Web** representa a interface gráfica utilizada pelos usuários (navegador ou aplicativo web).  
- Ele **não executa regras de negócio** nem **armazena dados permanentes**; sua função é apenas **exibir informações** e **coletar entradas dos usuários**.  
- Sempre que o usuário realiza uma ação (como **agendar uma consulta**), o Frontend precisa **enviar esses dados ao Backend**, que será responsável por processar a lógica da aplicação e persistir os dados no banco.

#### Tipo de Interface:

- O **Frontend utiliza uma _Required Interface_**, pois **depende dos serviços expostos pelo Backend** (como APIs REST para criar, buscar ou cancelar agendamentos).  
- O **Backend expõe uma _Provided Interface_**, pois **oferece esses serviços** através de suas APIs.


### 2️⃣ Backend API AgendeJá → Serviço de Autenticação

#### Motivo da Conexão:

- Quando o usuário tenta acessar ou realizar alguma ação no sistema, o **Backend precisa verificar se ele está autenticado (logado) e autorizado**.

**Exemplo de Fluxo:**

1. O usuário acessa o **Frontend**.  
2. O Frontend envia a requisição para o **Backend**.  
3. O Backend consulta o **Serviço de Autenticação**:  
   *“Esse usuário está logado? Tem permissão?”*

#### Tipo de Interface:

- O **Backend utiliza uma _Required Interface_**, pois **precisa do serviço de autenticação**.  
- O **Serviço de Autenticação expõe uma _Provided Interface_**, pois **fornece o serviço de validação de usuários**.




### 3️⃣ Backend API AgendeJá → Banco de Dados AgendeJá

#### Motivo da Conexão:

- Após validar o usuário, o **Backend precisa acessar ou armazenar dados**.

**Exemplos de Ações:**

- Buscar lista de médicos.  
- Salvar uma nova consulta agendada.  
- Consultar histórico de consultas.

- O **Backend não armazena diretamente os dados**, ele **solicita ao Banco de Dados** para realizar essas operações.

#### Tipo de Interface:

- O **Backend utiliza uma _Required Interface_**, pois **precisa buscar ou gravar dados**.  
- O **Banco de Dados expõe uma _Provided Interface_**, pois **fornece o serviço de persistência de dados**.




### 4️⃣ Backend API AgendeJá → Serviço de Notificação

#### Motivo da Conexão:

- Quando uma **ação importante acontece** (como o agendamento de uma consulta), o **Backend precisa enviar uma notificação ao paciente**.

**Exemplo de Fluxo:**

1. O paciente agenda uma consulta.  
2. O Backend registra a consulta no **Banco de Dados**.  
3. O Backend chama o **Serviço de Notificação** para **enviar um e-mail ou SMS de confirmação**.

#### Tipo de Interface:

- O **Backend utiliza uma _Required Interface_**, pois **precisa solicitar o envio da notificação**.  
- O **Serviço de Notificação expõe uma _Provided Interface_**, pois **fornece o serviço de envio de mensagens**.
